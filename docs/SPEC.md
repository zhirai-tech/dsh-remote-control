# DSH Remote Control — architecture and security notes

This document replaces the original v0.1 design draft. It describes the published **v0.3.0** release; older text about a 花生壳 (PeanutHull) tunnel is superseded by the bundled Cloudflare tunnel shipped in v0.2.0+.

## What it does

- Runs a local HTTP proxy (default port **7466**) and exposes a phone UI for DeepSeek Harness.
- Provides two access modes: local LAN and remote through the bundled Cloudflare quick tunnel (`bin/cloudflared.exe`).
- Lets the phone pair via QR code, unlock the desktop with a time-based code, lock the PC, browse workspace files and receive voice alerts.
- Shows a full-window takeover mask on the desktop while a phone is connected.

## Authentication and boundaries

- Disabled by default; the user must explicitly enable the plugin in configuration.
- Pairing is protected by a one-time code; after pairing, a shared secret is stored locally.
- The unlock code is shown on the phone only and validated locally with a ±5 minute TOTP window.
- The desktop applies a Harness-window mask, not a system-level keyboard lock. System security still depends on the OS lock screen.
- The proxy injects local authentication for the loopback Harness instance. The phone must not receive the Harness API token directly.
- The service is not a sandbox. Do not expose it to untrusted networks beyond the mechanisms described above.

## State and lifecycle

- State is kept locally under `%USERPROFILE%\.dsh\dsh-remote-control\`.
- The connection persists across short interruptions; v0.3.0 adds sleep prevention, resume after restart and tunnel auto-reconnect.
- Stopping the plugin, disabling the service or idle timeout stops the local service and removes the mask.

## Known compatibility gap

The published v0.3.0 build uses `connection.authenticatedUrl`, which was present in DSH 0.2.x but was removed in DSH 0.3.0. The build has not been verified against DSH 0.3.x. A newer local 0.4.x source tree exists but is not yet part of this repository; do not assume the GitHub 0.3.0 release works on DSH 0.3 without checking.

## Third-party binary

`bin/cloudflared.exe` is the Cloudflare Tunnel client, licensed under the Apache License 2.0. See `docs/THIRD-PARTY-NOTICES.md` and the included licence text for attribution and the upstream source link. The binary reports a locally built pseudo-version ending in `+dirty`; verify the exact provenance before redistributing a new build.
