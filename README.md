# haos-recovery

A [Claude Code](https://claude.com/claude-code) skill for recovering a **Home
Assistant OS** box that boots but serves nothing — no web UI on 8123, no SSH
add-on, containers that never start, or a machine stuck in a reboot loop after
a power cut.

Written after a real recovery: a hard power loss corrupted containerd's bbolt
metadata database, which put a Raspberry Pi 5 into an 18-hour reboot loop. The
fix turned out to be renaming a single 4 MB file. No reflash, no restore, no
data loss.

## What it covers

- **Reading the failure from outside** — which ports answer tells you whether
  the host or the container layer is broken, before you touch anything
- **Getting a root shell without a keyboard** — developer SSH on port 22222 via
  a USB `CONFIG` stick, including why the old `hassos-boot` method silently
  stopped working
- **Recognising the reboot loop** — HAOS reboots the host when Docker fails, so
  every SSH session dies after seconds, and `systemctl mask` can't stop it
  because the root filesystem is read-only
- **Diagnosing in the right order** — Docker hanging at `Loading containers`
  means containerd is at fault, not Docker
- **The containerd metadata repair**, and bringing Supervisor back afterwards
- **Aftercare and prevention** — ext4 repair, UPS, NVMe instead of SD, and
  verifying that encrypted backups are actually decryptable

## Install

Clone anywhere and point Claude Code at it, or drop the skill directly:

```bash
git clone https://github.com/f-hoedl/haos-recovery.git
cp -r haos-recovery/skills/haos-recovery ~/.claude/skills/
```

It also carries a `.claude-plugin/plugin.json`, so it can be consumed as a
plugin from a marketplace catalogue.

## Scope and honesty

This is a field runbook, not vendor documentation. It reflects **HAOS 18 on a
Raspberry Pi 5**; unit names and boot behaviour differ on older releases — the
Supervisor unit, for instance, was renamed from `hassos-supervisor` to
`haos-supervisor`. Verify against your own system before acting, and prefer the
[official Home Assistant developer docs](https://developers.home-assistant.io/docs/operating-system/debugging/)
where they disagree.

Every step is reversible by design: rename rather than delete, and treat
reflashing as the last resort rather than the first move.

## Author

Built by [Florian Hödl](https://hoedl.co) — infrastructure, AI agents, and
self-hosted systems. There's a write-up of the underlying incident on
[hoedl.co](https://hoedl.co/blog).

## License

MIT — see [LICENSE](LICENSE).
