# Security controls

An honest split: what is in place, and what is planned. Nothing in the
"planned" list is claimed as done.

## In place

- **Private network access:** Tailscale links VPS, laptop, and phone;
  dashboards bind to the tailnet, not the public internet.
- **SSH key authentication** for administration.
- **Dashboard basic authentication** on top of tailnet binding.
- **Per-action approval gate:** sudo, installs, and credential changes
  require explicit approval before execution.
- **Secrets discipline:** credentials kept out of chat and documentation;
  rotation plan maintained for provider keys and bot tokens.
- **Config backups** taken before edits; changes verified on disk.
- **Spend caps** on model providers, with cheapest-capable routing.

## Planned (not yet done)

- Host firewall (UFW / provider firewall) enabled and documented.
- fail2ban for SSH brute-force protection.
- SSH hardening pass (disable password auth paths, restrict users).
- Unattended security upgrades.
- Monitoring / alerting (e.g. uptime checks, log review cadence).
- Automated, tested backups.

Completing the planned list is the next lab sprint; each item lands here
with a dated changelog entry when it is actually done.
