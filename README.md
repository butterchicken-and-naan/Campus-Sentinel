# CampusSentinel — Portable Wireless Intrusion Detection System (WIDS)

Detects unauthorized access to campus Wi-Fi, centered on rogue-AP / evil-twin
detection: an attacker cloning the campus SSID and presenting a fake captive
portal to steal credentials. Passive-only on real infrastructure, enforced by
a capture filter that restricts capture to 802.11 management frames at the
driver level — the system structurally cannot see user data traffic.

## Start here

- [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) — architecture, constraints,
  allowed/prohibited technologies, coding rules. The authoritative reference
  for anyone writing code against this repo.
- [`BUILD_PLAN.md`](BUILD_PLAN.md) — the week-by-week execution plan,
  hardware-compatibility fixes, and troubleshooting playbook.

## Architecture (three machines)

- **Kali VM** — private-lab attacker only, never touches the college network.
- **Raspberry Pi** — portable field sensor (Kismet + capture filter + Python
  MAC-authorization module).
- **Ubuntu VM** — centralized SOC (Wazuh manager + indexer + dashboard).

## Hard rule

Only passive sensing ever touches the real college network, enforced
technically by the capture filter, not team discipline. Active attack
simulation runs exclusively against the private lab.

## Repository layout

See the `REPOSITORY STRUCTURE` section in `PROJECT_CONTEXT.md`.
