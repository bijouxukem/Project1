# Architecture

## Overview

```
Phone ──┐
        ├── Tailscale private network ── VPS (Ubuntu 24.04)
Laptop ─┘                                  ├─ systemd: agent gateway
                                           ├─ systemd: dashboard (tailnet-bound, basic-auth)
                                           ├─ cron automation
                                           ├─ knowledge vault (structured files)
                                           └─ Docker (installed; sandboxing deferred)
```

## Access model

- Administration over SSH with key authentication, reached through the
  Tailscale network linking the VPS, laptop, and phone.
- Dashboards bind to the tailnet interface with basic authentication —
  they are not exposed as public web services.
- Earlier iteration reached the dashboard through an SSH tunnel, then
  Tailscale Serve / MagicDNS.

## Services

| Service | Role | Management |
|---|---|---|
| Agent gateway | Messaging interfaces (Telegram, Discord), task intake | systemd, boot-enabled |
| Agent dashboard | Status and control UI | systemd, tailnet-bound, basic-auth |
| Cron jobs | Scheduled automation and health checks | crontab |
| Knowledge vault | Structured intake-to-filing storage | Filesystem, verified on disk |

## Model routing

- Primary model with a provider fallback chain (Anthropic, xAI, OpenRouter
  have all been in the rotation).
- Cheapest-capable-model routing and hard spend caps keep a runaway loop
  from becoming a billing incident. A self-imposed spend cap once locked
  the agent out — the control working as designed.

## Notes

- 4 GB swap configured for the ~8 GB RAM host.
- Docker is installed but intentionally idle; container sandboxing is a
  planned step, not a current claim.
