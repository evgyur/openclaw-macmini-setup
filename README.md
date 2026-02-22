# OpenClaw on Mac Mini (VPN setup)

Public notes and a **Cursor/IDE skill** for setting up [OpenClaw](https://openclaw.ai) gateway on a Mac Mini when access is over VPN (e.g. from Windows or another network).

**Always use the official docs:** https://docs.openclaw.ai

---

## What’s in this repo

| File | Purpose |
|------|--------|
| **SKILL.md** | Cursor/IDE agent skill: when to use it, docs links, what works and what doesn’t with VPN + SSH, commands. Copy to your skills folder or use as reference. |
| **DOCS-OPENCLAW.md** | Quick links to OpenClaw documentation sections. |

No secrets, IPs, or credentials — only generic setup patterns and pitfalls.

---

## Quick reference

- **Gateway** runs on the Mac Mini; you reach it over **VPN** (e.g. WireGuard, Amnezia). Use the VPN IP for SSH, not Tailscale IP if both VPNs conflict (e.g. same 100.64.0.0/10 range).
- **Device pairing:** approve devices **on the Mac Mini** where the gateway runs: `openclaw devices list` → `openclaw devices approve <requestId>`.
- **SSH non-login shells** often have empty PATH: set `PATH` (include Homebrew and node) or use full path to `openclaw` when running over SSH.

See **SKILL.md** for full checklist and **DOCS-OPENCLAW.md** for doc links.
