# Quantix Official Scoop Bucket

Official [Scoop](https://scoop.sh/) bucket for the **Quantix Enterprise IT & Security Suite** ([www.2048quantix.com](https://www.2048quantix.com)).

## Quick Start

```powershell
scoop bucket add quantix https://github.com/devpik/quantix-scoop
scoop install quantix/quantix-backup quantix/quantix-pdf quantix/quantix-remote
```

## Available Packages

| Package | Version | Description | Homepage |
|---|---|---|---|
| `quantix-asset-tracker` | `1.3.5` | Automated IT Asset Management (ITAM) agent with hardware/EDID discovery, offline QR labels and SHA-256 digital custody terms. | [www.2048quantix.com/en/solutions/asset-tracker](https://www.2048quantix.com/en/solutions/asset-tracker) |
| `quantix-backup` | `3.2.1` | Enterprise 3-2-1 backup with Zstandard deduplication, client-side AES-256 encryption, anti-ransomware Backup Shield and Microsoft 365 support. | [www.2048quantix.com/en/solutions/backup](https://www.2048quantix.com/en/solutions/backup) |
| `quantix-defense` | `3.0.0` | Lightweight server & endpoint antivirus, behavioral EDR, centralized anti-lockout firewall, CIS hardening and Backup Shield. | [www.2048quantix.com/en/solutions/defense](https://www.2048quantix.com/en/solutions/defense) |
| `quantix-pdf` | `4.0.2.0` | Enterprise browser PDF studio and native Windows PKI / X.509 (PAdES) / ICP-Brasil digital signature platform with Intune & AD GPO deployment. | [www.2048quantix.com/en/solutions/pdf](https://www.2048quantix.com/en/solutions/pdf) |
| `quantix-remote` | `1.5.5` | Low-latency remote desktop and unattended IT support with dedicated relay servers, UAC elevation, corporate address books and audit logs. | [www.2048quantix.com/en/solutions/remote](https://www.2048quantix.com/en/solutions/remote) |
| `quantix-rmm` | `1.6.0` | Zero-RCE 24/7 Remote Monitoring and Management (RMM) agent with synthetic HTTP/SSL/TCP checks, maintenance windows and patch management. | [www.2048quantix.com/en/solutions/rmm](https://www.2048quantix.com/en/solutions/rmm) |

## Links

- **Website:** https://www.2048quantix.com
- **Quantix Suite Showcase & Winget/Chocolatey Manifests:** https://github.com/devpik/quantix-suite

## Quantix Free Tools (13 Signed Portable Utilities + Toolkit)

```powershell
scoop bucket add quantix https://github.com/devpik/quantix-scoop

# Install the full 10-app SysAdmin Toolkit at once
scoop install quantix/quantix-sysadmin-toolkit

# Or install individual tools
scoop install quantix/quantix-portwatch quantix/quantix-disklens quantix/quantix-foldersync
scoop install quantix/quantix-winfix quantix/quantix-netdiag quantix/quantix-specsnap
scoop install quantix/quantix-startup-guard quantix/quantix-hash-verify quantix/quantix-quickwake quantix/quantix-screen-ocr
scoop install quantix/quantix-daydesk quantix/quantix-stickyboard quantix/quantix-minikanban
```

- Release: https://github.com/devpik/quantix-suite/releases/tag/free-tools-v1.2.0.0
- Portal: https://www.2048quantix.com/en/free-tools
