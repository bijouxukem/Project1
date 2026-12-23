# homelab-vps

A personal technical lab: a self-hosted Linux VPS running AI agent
infrastructure, documented the way I would document a production system —
architecture, security controls, and incident postmortems included.

## What this is

- **Host:** Hostinger VPS, Ubuntu 24.04, 2 vCPU / ~8 GB RAM
- **Access:** Tailscale private network (VPS, laptop, phone); SSH key
  authentication; dashboards bound to the tailnet, not the public internet
- **Services:** AI agents run as `systemd` services (gateway + dashboard,
  boot-enabled), scheduled automation via cron, structured knowledge vault
- **Interfaces:** Telegram and Discord bots; model routing across providers
  with fallback chains and spend caps

## Timeline

- **Feb–Mar 2026:** OpenClaw agent deployed on the VPS with Telegram/Discord
  interfaces; dashboard reached via SSH tunnel, later Tailscale Serve.
- **Jun–Jul 2026:** Hermes agent running as systemd services with a
  Tailscale-bound, basic-auth dashboard; intake-to-vault filing loop proven
  end to end; agent self-authored a production skill.
- **2026:** Diagnosed a silent tool-resolution failure (see
  [postmortem](docs/incidents/silent-tool-failure.md)); fix verified on disk
  and across reboot.

## Docs

- [Architecture](docs/architecture.md) — network layout and access model
- [Security controls](docs/security-controls.md) — what is in place vs. planned
- [Incident postmortems](docs/incidents/) — what broke, root cause, fix
- [Changelog](CHANGELOG.md)

## Operating principles

- Per-action approval gate for sudo, installs, and credential changes
- Secrets never in chat, docs, or this repo
- Config backups before edits; verify on disk, not from memory
- Cheapest capable model first; hard spend caps
- Claims match verified state — planned controls are labeled planned
