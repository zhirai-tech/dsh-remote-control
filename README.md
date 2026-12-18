# DSH Remote Control

[English](README.md) | [简体中文](README.zh-CN.md) | [Personal Website](https://zhirai.cloud)

Take control of a DeepSeek Harness desktop from a phone browser: pair with a QR code, unlock the desktop with a time-based code, lock the PC, browse workspace files and receive voice alerts.

**Status:** BETA · **Latest release:** [v0.3.0](https://github.com/zhirai-tech/dsh-remote-control/releases/tag/v0.3.0) · **License:** proprietary (UNLICENSED)

> **Compatibility note:** the public v0.3.0 build targets DeepSeek Harness 0.2.x and uses the `connection.authenticatedUrl` API. DSH 0.3 removed that API, so compatibility with DSH 0.3.x has not been verified. A newer 0.4.x source tree exists locally but is not in this repository yet.

## Features

- Local (LAN) and remote access through a bundled Cloudflare tunnel
- QR pairing for the phone browser; the desktop shows a takeover mask while connected
- Time-based unlock code (TOTP) with a one-time pairing secret
- One-tap PC lock and a phone-side workspace file browser
- Voice alerts, authorization voice/vibration and phone Wake Lock
- Prevent-sleep persistence and tunnel auto-reconnect (v0.3.0)

## Requirements

- DeepSeek Harness 0.2.x (v0.3.0; see the compatibility note above)
- Windows desktop for the lock-screen/desktop-mask features
- A phone browser on the same LAN, or a working Cloudflare tunnel
- The repository bundles `bin/cloudflared.exe`; see [third-party notices](docs/THIRD-PARTY-NOTICES.md)

## Install

```bash
dsh plugin --profile <profile> add github:zhirai-tech/dsh-remote-control#v0.3.0
```

Then restart the `profile` you use. For a local clone install:

```bash
dsh plugin --profile <profile> add "file:<absolute-path-to-this-repo>"
dsh <profile> --no-open
```

After restart, open the plugin's settings, **enable** it explicitly and choose local or remote mode. Scan the QR code shown by the plugin with a phone browser. The service listens on port 7466 by default.

## Security

- Disabled by default; it starts only after the user enables it.
- The pairing code is one-time; after pairing the plugin stores a shared secret.
- The unlock code is shown on the phone, not on the desktop.
- The takeover mask covers the Harness window only; OS-level protection still depends on the system lock screen.
- The proxy injects local authentication; it does not expose the Harness API token to the phone.

## Limitations

- DSH 0.3.x compatibility is not verified for this published build (see above).
- The desktop mask is not a system-level keyboard lock and is not a hardened sandbox.
- Remote mode requires outbound network access to Cloudflare; no account or paid plan is required by the bundled quick tunnel.
- No real UI screenshots are included in this repository snapshot yet.

## Documentation and licence

- [Architecture and security notes](docs/SPEC.md)
- [Changelog](CHANGELOG.md)
- [Third-party notices](docs/THIRD-PARTY-NOTICES.md)

This is a proprietary distribution build, not an open-source repository. See [LICENSE](LICENSE); no permission is granted to copy, modify or redistribute without written permission.

---

## Author & Contact

**ZHIRAI · 智睿科技 · Independent Developer**

- Website: [zhirai.cloud](https://zhirai.cloud)
- GitHub: [github.com/zhirai-tech](https://github.com/zhirai-tech)
- Email: [xtang3125@gmail.com](mailto:xtang3125@gmail.com)
