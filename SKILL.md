---
name: openclaw-macmini
description: OpenClaw on Mac Mini with VPN access. Use when setting up OpenClaw gateway on Mac Mini, device pairing, TUI, or SSH over VPN. Always check official OpenClaw docs first.
---

**Documentation:** https://docs.openclaw.ai — always refer to it when working with OpenClaw.

# OpenClaw on Mac Mini (with VPN)

## When to use this skill

- Questions about OpenClaw on Mac Mini, TUI, device pairing.
- SSH to Mac Mini and environment setup on the Mac.
- Errors like "pairing required", "gateway connect failed", device not approved.
- Need to run openclaw commands on the host where the Gateway runs.

## Official documentation (required)

- **Main:** https://docs.openclaw.ai  
- **Page index:** https://docs.openclaw.ai/llms.txt  
- **CLI devices (pairing):** https://docs.openclaw.ai/cli/devices  
- **Gateway pairing:** https://docs.openclaw.ai/gateway/pairing  
- **Nodes:** https://docs.openclaw.ai/nodes  
- **TUI:** https://docs.openclaw.ai/web/tui  
- **Troubleshooting:** https://docs.openclaw.ai/help/troubleshooting  

## Typical setup (VPN scenario)

- **Gateway** runs on **Mac Mini** (Apple Silicon: M1/M2/M4, etc.).
- Access from another machine (e.g. Windows) is over **VPN** — e.g. WireGuard, Amnezia, or another VPN that gives you a private IP to the Mac Mini.
- SSH by key to your user on the Mac Mini, e.g. `ssh YOUR_USER@YOUR_MAC_VPN_IP`.
- If you use **Tailscale** on the client and another VPN (e.g. Amnezia) that uses 100.64.0.0/10, routes can conflict: traffic to Tailscale IPs may go through the other VPN and fail (e.g. "Permission denied"). In that case use the other VPN’s IP for SSH instead of the Tailscale IP.

## What usually works

1. **SSH to Mac Mini** over your VPN: `ssh YOUR_USER@MAC_VPN_IP` (use the VPN IP, not Tailscale if there’s a conflict).
2. **Mac Mini (Apple Silicon)** — Homebrew: `/opt/homebrew`, node@22: `/opt/homebrew/opt/node@22/bin`.
3. **PATH on Mac Mini** — set in `~/.zprofile` and `~/.zshrc`:
   ```bash
   export PATH="/opt/homebrew/opt/node@22/bin:/opt/homebrew/bin:$PATH"
   ```
4. **OpenClaw device pairing** — Gateway on Mac Mini; TUI and other clients register as devices. Approval is done **on the Gateway host** (on the Mac Mini):
   - `openclaw devices list` — see pending and paired;
   - `openclaw devices approve <requestId>` or `openclaw devices approve --latest`.
5. **Running openclaw over SSH** — in non-login shells PATH is often empty. Set it explicitly:
   ```bash
   PATH=/opt/homebrew/opt/node@22/bin:/opt/homebrew/bin:/usr/bin:/bin /opt/homebrew/bin/openclaw <cmd>
   ```
   Or run `export PATH=...` first, then `openclaw <cmd>`.

## What often fails and why

1. **SSH over Tailscale from Windows** — "Permission denied" or connection issues. If the Windows machine also runs another VPN using 100.64.0.0/10 (e.g. Amnezia), that VPN can take precedence; use the other VPN’s IP for SSH.
2. **Tailscale SSH on macOS** — not available in the sandboxed GUI build: "The Tailscale SSH server does not run in sandboxed Tailscale GUI builds". Use system SSH (Remote Login) on the Mac instead.
3. **`tailscale` CLI on macOS** — not in PATH when run via sudo. Use full path: `/Applications/Tailscale.app/Contents/MacOS/Tailscale`.
4. **Homebrew install over non-interactive SSH** — installers may need sudo and a TTY for password. Run install manually on the Mac or in an interactive SSH session.
5. **openclaw over SSH** — "command not found" or "node: No such file or directory" because PATH is not set in non-login shells. Always set PATH or use the full path to `openclaw` and ensure `node` is on PATH.

## Useful commands (on Mac Mini)

```bash
# List devices and pending requests
openclaw devices list

# Approve latest pending
openclaw devices approve
# or by requestId
openclaw devices approve <requestId>

# Reject
openclaw devices reject <requestId>
```

When running these over SSH from another machine, set PATH explicitly (see above).
