---
name: haos-recovery
description: Use when a Home Assistant OS box is unreachable or half-dead after a power cut or unclean shutdown — the web UI on 8123 is gone, SSH add-on is down, containers never start, the host pings but serves nothing, or it reboots in a loop. Covers getting a root shell without a keyboard, breaking the docker-failure reboot loop, and repairing corrupted containerd metadata.
---

# Home Assistant OS recovery

For a HAOS box that boots but doesn't serve. Written after a real power-cut
recovery where a corrupted containerd database put the machine in a reboot
loop for 18 hours. Everything here is reversible; no reflash, no restore.

## Read the symptom from outside first

Before touching anything, port-scan the box. **Which ports answer tells you
which layer is broken**, because on HAOS nearly everything user-facing runs in
a container:

| Port | Service | Layer |
|------|---------|-------|
| 8123 | Home Assistant | container |
| 22 | Advanced SSH add-on | container |
| 4357 | Supervisor observer | container |
| 111 | rpcbind (network storage) | **host** |
| 22222 | Developer SSH | **host** |

Host-level ports alive + every container port dead = the OS is fine and the
container runtime is broken. That is a repair, not a reinstall. Do not
conclude "corrupted storage" from the outside — that mistake costs a night.

**macOS `ping -W` is milliseconds, not seconds.** `ping -c 3 -W 2` always
times out and fakes a dead host. Use `-W 1000`.

Also confirm the IP still belongs to the box you think it does — check the
MAC in your ARP table, and scan the subnet for 8123 in case DHCP moved it.

## Step 1 — get a root shell without a keyboard

HDMI + USB keyboard gives a console (`ha >` prompt, then `login`). Without a
keyboard, use the **developer SSH on port 22222**, which runs at host level and
does not depend on Docker, Supervisor, or the SSH add-on.

Official method — a USB stick:

1. Format a stick as FAT32 with the partition named exactly `CONFIG`
   (case-sensitive):
   `diskutil eraseDisk MS-DOS CONFIG MBRFormat /dev/diskN`   (macOS)
2. Put your public key in a file named exactly `authorized_keys` — no
   extension, LF line endings, ASCII only:
   `tr -d '\r' < ~/.ssh/id_ed25519.pub > /Volumes/CONFIG/authorized_keys`
3. Plug it in and **power-cycle** — the import happens at boot; a running
   system will not read it.
4. `ssh root@<HA-IP> -p 22222`

**The legacy method of dropping `authorized_keys` in the root of the
`hassos-boot` SD partition no longer works on HAOS 18.** The file is accepted
and silently ignored. Don't waste a boot cycle on it.

## Step 2 — recognise the reboot loop

If SSH connects and then dies within a minute, and `uptime` reads `0 min`
every time you get in, **the box is rebooting, not crashing your session**.

Cause: `/usr/lib/systemd/system/docker.service.d/failure.conf` reboots the
host when Docker fails. Broken container runtime → Docker fails → reboot →
repeat.

`systemctl mask docker` **does not help** — the HAOS root filesystem is
read-only (erofs), so the mask silently fails. Verify with
`systemctl is-enabled docker`; it will still say `enabled`.

Work inside the ~60-second windows instead. A retry loop lands one on the
first or second try:

```bash
for i in $(seq 1 60); do
  ssh -o ConnectTimeout=4 -o BatchMode=yes -p 22222 root@<HA-IP> '<command>' && break
  sleep 3
done
```

Keep the command short — one fix, not an interactive session.

## Step 3 — diagnose in this order

```bash
systemctl --failed                        # often empty; absence proves nothing
systemctl is-active docker containerd
journalctl -u containerd -b --no-pager | tail -30
journalctl -u docker -b --no-pager | tail -30
dmesg | grep -iE "mmc|I/O error|EXT4-fs error"   # rules the storage in or out
```

**Docker stuck in `activating` at `Loading containers: start.` means
containerd is the problem, not Docker.** Docker is waiting on a containerd
that never comes up. Always read the containerd journal first.

No `mmc` or `blk_update` errors in `dmesg` means the card is healthy —
whatever else is wrong, it isn't the storage.

## Step 4 — the containerd metadata fix

A hard power cut while containerd writes its bbolt database leaves a
half-written page:

```
panic: assertion failed: Page expected to be: 603, but self identifies as 0
containerd.service: Main process exited, code=exited, status=2/INVALIDARGUMENT
```

The database is disposable — it is an index of images and snapshots, not your
configuration. Move it aside and let containerd rebuild:

```bash
B=/mnt/data/docker/containerd/daemon/io.containerd.metadata.v1.bolt
mv "$B/meta.db" "$B/meta.db.corrupt" && systemctl restart containerd
```

Rename rather than delete — it stays reversible, and the file is only ~4 MB.

Docker then starts, but existing containers fail with
`RWLayer of container ... is unexpectedly nil`: their read-write layers lived
in the database you just discarded. That is expected. Supervisor rebuilds
them.

## Step 5 — bring Supervisor back

**The unit is `haos-supervisor.service`.** It was renamed from
`hassos-supervisor` — HAOS 18 uses the `haos-` prefix throughout
(`haos-agent`, `haos-config`, `haos-data`). Check with
`systemctl list-unit-files | grep -i haos` rather than guessing.

```bash
systemctl start haos-supervisor
journalctl -u haos-supervisor -b --no-pager | tail -20
docker ps --format "{{.Names}}  {{.Status}}"
```

Supervisor pulls its own image, creates its container, then rebuilds the core
plugins (`hassio_dns`, `hassio_audio`, `hassio_cli`, `hassio_multicast`,
`hassio_observer`), then the add-ons, then Home Assistant Core last. The Core
image is the big one — expect a long download before 8123 answers.

Watch progress from inside Supervisor, not from systemd:

```bash
docker logs hassio_supervisor --tail 30
```

`Image ... not found` and `App ... exited with non-zero exit code 255` during
this phase are Supervisor cleaning up dead shells and re-pulling. Not errors.

Nothing in `/mnt/data/supervisor` is touched by any of this — configuration,
database, and local backups survive intact. Recovery costs bandwidth, not data.

## Aftercare

An unclean shutdown usually also leaves ext4 metadata damage:

```
EXT4-fs error (mmcblk0p8): ext4_validate_block_bitmap: bg N: bad block bitmap checksum
```

The data partition can't be unmounted on a running system. Either let the
boot-time `fsck.repair=yes` handle it, or read the card offline with
`e2fsck -fy /dev/<data-partition>` from another machine. On macOS,
`brew install e2fsprogs` provides `e2fsck`, `dumpe2fs` and `debugfs` —
`debugfs -c` reads ext4 read-only even when bitmaps are inconsistent, which is
enough to confirm your config and backups are intact before you decide
anything drastic.

## Prevention

- **A UPS ends this entire failure class.** The root cause is always power
  lost mid-write.
- **Boot from NVMe or SSD instead of SD**, especially on a Pi 5. HA's recorder
  database writes continuously.
- **Keep the `CONFIG` stick.** Then host access is a five-second job instead of
  an hour of research.
- **Verify backups are decryptable, not just present.** Automatic backups are
  encrypted; without the emergency-kit key they restore nothing. The key lives
  in `/supervisor/homeassistant/.storage/backup` on the data partition, which
  is recoverable offline — but only while you still have the card.

## Order of escalation

1. Read the ports from outside — decide host vs container
2. Get a shell (22222 via USB `CONFIG`)
3. Break or work around the reboot loop
4. containerd journal → docker journal → dmesg
5. Targeted fix, rename don't delete
6. Reflash + restore only if the storage is genuinely dead

Steps 1–5 preserve everything. Step 6 costs whatever happened since the last
backup — go there last, not first.
