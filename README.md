<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HarperZ9/wol-pi/main/docs/art/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/HarperZ9/wol-pi/main/docs/art/hero-light.svg" alt="wol-pi: Wake a Windows PC from your phone through a Pi on your tailnet. Bundles of fine lines carry the work through 5 stations, phone, tailnet, relay, magic packet and wake, along a sweeping path into a bright core." width="100%">
</picture>

# wol-pi

Wake a Windows workstation from your phone through a Raspberry Pi relay on your private Tailscale network.

[![CI](https://github.com/HarperZ9/wol-pi/actions/workflows/ci.yml/badge.svg)](https://github.com/HarperZ9/wol-pi/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT-e6e1d6?style=flat-square&labelColor=1a1712)](https://github.com/HarperZ9/wol-pi/blob/main/LICENSE)
![python 3.11+](https://img.shields.io/badge/python-3.11%2B-e6e1d6?style=flat-square&labelColor=1a1712)

## Tools Are Philosophy

Sovereign computing starts with owning your own hardware and power state without routing wake credentials through third-party cloud brokers. `wol-pi` keeps remote workstation power control private, inspectable, and zero-dependency: a Raspberry Pi on your LAN listens only over an encrypted Tailscale tailnet and emits a deterministic Layer-2 magic packet on command.

Part of Zain Dana Harper's Sovereign Epistemics Stack ([harperz9.github.io](https://harperz9.github.io/)), alongside [BuildLang v2.1.0](https://github.com/HarperZ9/buildlang), [The Playground (Superframe v2.1.0)](https://github.com/HarperZ9/superframe), [The Flywheel v2.2.0](https://github.com/HarperZ9/flywheel), and [The Commons (CMMNS v3.12.0)](https://github.com/HarperZ9/cmmns).

```text
phone or tablet
  -> Tailscale tailnet
  -> Raspberry Pi relay (wol_server.py)
  -> LAN broadcast magic packet
  -> Windows workstation wakes
```

## Capabilities

- **Zero runtime dependencies:** Pure Python 3.11+ standard library HTTP and UDP broadcast relay (`wol_server.py`).
- **Hardened Linux service:** `systemd/wol-pi.service` enforces `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, and `PrivateTmp`.
- **Mobile UI and REST API:** One-tap mobile web interface plus `/health`, `/targets`, and `POST /wake`.
- **Optional shared-token gate:** Supports an explicit shared-token header layered over Tailscale tailnet authentication.
- **Automated Windows NIC preparation:** `scripts/windows-wol-prep.ps1` configures adapter wake capabilities and power settings cleanly.

## Getting Started (User Walkthrough)

### 1. Hardware Prerequisites

- Raspberry Pi Zero 2 W (or any Raspberry Pi) on the same Layer-2 LAN broadcast domain as the target Windows PC. Ethernet is preferred; Wi-Fi works when the router forwards UDP broadcast packets.
- Tailscale installed on both the Raspberry Pi and your phone or laptop.

### 2. Install on the Raspberry Pi

```bash
curl -fsSL https://tailscale.com/install.sh | sudo bash
sudo tailscale up

git clone https://github.com/HarperZ9/wol-pi.git
cd wol-pi
sudo ./install.sh

sudo nano /etc/wol-pi/config.json
sudo systemctl restart wol-pi
```

Configure `/etc/wol-pi/config.json` locally on the Pi (never commit real MAC addresses, tailnet hostnames, or tokens):

```json
{
  "token": "",
  "broadcast": "255.255.255.255",
  "targets": {
    "workstation": "AA:BB:CC:DD:EE:FF"
  }
}
```

Inspect live service logs at any time:

```bash
journalctl -u wol-pi -f
```

### 3. Prepare the Windows Workstation

Run once from an elevated PowerShell prompt on the target Windows PC, then enable Wake on LAN (PCIe Wake-Up) in UEFI/BIOS:

```powershell
.\scripts\windows-wol-prep.ps1
```

### 4. Wake from Your Phone

1. Connect your phone to your Tailscale tailnet.
2. Open `http://<pi-tailnet-ip>:8080/` in your mobile browser and pin it to your home screen.
3. Tap the target button to broadcast the magic packet and wake the workstation for SSH, RDP, or local GPU compute jobs.

## Developer Walkthrough and Verification

Repository layout:

- `wol_server.py`: HTTP API and UDP magic-packet broadcaster.
- `web/`: mobile-first static control surface.
- `config.example.json` and `examples/config.demo.json`: validated configuration schemas.
- `systemd/wol-pi.service`: hardened Linux unit definition.
- `scripts/windows-wol-prep.ps1`: Windows NIC power configuration script.

Run the full verification suite locally before opening a pull request:

```bash
python -m json.tool config.example.json > /dev/null
python -m json.tool examples/config.demo.json > /dev/null
python -m py_compile wol_server.py
python scripts/check_art_receipts.py
```

Full API routes and operational notes live in [USAGE.md](USAGE.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

## Sovereign Stack and BuildLang v2.1.0 Migration Bridge

`wol-pi` serves as the physical homelab power-orchestration node for remote RTX 4090 and local cluster builds across the Sovereign Epistemics Stack:

- **Porting to BuildLang v2.1.0 (`BuildSDK` and `buildc port`):** The 102-byte IEEE 802.3 magic-packet framing (`6x 0xFF` sync stream + `16x` 48-bit MAC repetition) and deterministic config parser map directly into zero-C `BuildLang v2.1.0` (`HarperZ9/buildlang`, `GAPS=0`, `BuildOS` bare-metal/ARM64/x86-64 network stack) via `buildc port` or `BuildSDK` (`N109`) for single-binary static deployment with zero Python runtime footprint.
- **Accountable Execution:** Pair `POST /wake` workflows with [The Flywheel v2.2.0](https://github.com/HarperZ9/flywheel) (`accountable-surface` default-deny capability approvals and `engine-receipt/1` action trails) when waking GPU nodes for automated evaluation or rendering batches.

## Security Posture

- Bind the relay strictly to your private Tailscale interface or local LAN; never port-forward `wol-pi` to the public internet.
- Keep `/etc/wol-pi/config.json`, hardware MAC addresses, tailnet hostnames, and shared tokens untracked on local storage only.
- Enable a high-entropy local `token` whenever multiple devices share the same tailnet.

## License

MIT License. Copyright (c) 2026 Zain Dana Harper. See [LICENSE](LICENSE).

Built by **[Zain Dana Harper](https://harperz9.github.io/)** in Seattle. Explore the full Sovereign Epistemics Stack at [harperz9.github.io](https://harperz9.github.io/).
