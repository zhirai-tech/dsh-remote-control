# DSH Remote Control

Control DeepSeek Harness from a phone: QR pairing, LAN or tunnel, desktop takeover mask.

<p>
  <a href="https://zhirai.cloud/#work/dsh-remote-control"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <a href="https://github.com/zhirai-tech/dsh-remote-control/releases"><img src="https://img.shields.io/badge/version-v0.3.0-2f9e44" alt="version"></a>
  <img src="https://img.shields.io/badge/license-Custom-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> Project page: https://zhirai.cloud/#work/dsh-remote-control · [Releases](https://github.com/zhirai-tech/dsh-remote-control/releases) · [中文文档](README.zh-CN.md)

Harness runs on the desktop; when you are away you take over from a phone: scan a QR code and connect over the LAN or through the bundled Cloudflare tunnel.

Once connected the desktop window is covered by a mask and the phone can lock it with one tap; unlocking uses a one-time TOTP code.

## Features

- LAN direct and Cloudflare tunnel access
- QR pairing, takeover mask on the desktop once connected
- TOTP time-limited unlock codes, pairing secret used once
- One-tap lock and workspace file browsing on the phone
- Voice alerts, haptics, phone Wake Lock
- Sleep prevention and tunnel auto-reconnect (v0.3.0)

## Requirements

| Item | Requirement |
| --- | --- |
| Platforms | Windows / DeepSeek Harness |
| Stack | Node.js / Cloudflare Tunnel |
| DeepSeek Harness | 0.2.x (v0.3.0 build; 0.3.x not verified) |
| System | Windows desktop (lock and mask need it) |
| Phone | A browser on the same LAN, or a working tunnel |
| Bundled | bin/cloudflared.exe ships with the repository |

## Install

1. **Install the plugin**

   ```bash
   dsh plugin --profile <profile> add github:zhirai-tech/dsh-remote-control#v0.3.0
   ```

2. **Or from a local folder**

   ```bash
   dsh plugin --profile <profile> add "file:<repo-path>"
   dsh <profile> --no-open
   ```

3. **Enable the plugin** — Restart the profile, open settings, enable it manually and pick local or remote mode.

4. **Pair with the QR code** — Scan the code shown by the plugin with the phone browser. The service listens on port 7466 by default.

## Usage

- Skip the build: grab the [release package](https://github.com/zhirai-tech/dsh-remote-control/releases/download/v0.3.0/dsh-remote-control-0.3.0.zip)
- Runs on: Windows / DeepSeek Harness
- Scan the code shown by the plugin with the phone browser. The service listens on port 7466 by default.

## FAQ

**Q: How is security handled?**

The plugin is off by default and must be enabled; the pairing code is single use and only a shared secret is stored; unlock codes are shown on the phone, not the desktop; the proxy injects local auth and never hands the Harness API token to the phone.

**Q: Is the mask the same as a system lock?**

No. It only covers the Harness window; OS-level protection still needs the Windows lock screen.

**Q: Does remote mode cost anything?**

No. The bundled quick tunnel needs no Cloudflare account or paid plan, but it does need outbound network.

**Q: Is Harness 0.3.x supported?**

This build was only verified on 0.2.x; 0.3.x compatibility is untested.

## Changelog

| Version | Date |
| --- | --- |
| `v0.3.0` | 2026-12-17 |
| `v0.2.6` | 2026-12-03 |

Full history and assets: [Releases](https://github.com/zhirai-tech/dsh-remote-control/releases).

## Known issues

- Verified only on Harness 0.2.x; 0.3.x compatibility is untested.
- The desktop mask only covers the Harness window, not the system lock screen.

## License

Custom (see LICENSE)

## Author & Contact

ZHIRAI Studio · <https://zhirai.cloud> · [All works](https://zhirai.cloud/#works)

## More documentation

- [STANDARD.md](STANDARD.md)
- [docs/SPEC.md](docs/SPEC.md)
- [docs/THIRD-PARTY-NOTICES.md](docs/THIRD-PARTY-NOTICES.md)
- [CHANGELOG.md](CHANGELOG.md)
