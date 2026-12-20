# Changelog

## 1.0.2 Beta
- Flags for all countries in the VPN server list (public-domain flag images added at build time).
- Update download uses the Android download manager (no install permission), to avoid Play Protect warnings.
- Importing a subscription from the clipboard no longer crashes silently: errors are caught, and if the app ever closes unexpectedly it offers a crash report on the next launch.

## 1.0.1 Beta
- Update download and install inside the app, with a progress bar.
- "Import from clipboard" now detects subscription links and creates a subscription automatically.
- Fixed: deleting the selected config left a stale selection.
- Fixed: ping showed "-1 ms" before the first measurement.
- Longer connection timeout for slow networks.

## 1.0.0 Beta
- First public beta.
- VLESS, VMess, Trojan and Shadowsocks on the Xray core.
- Built-in servers with Auto selection by lowest ping.
- Subscriptions with usage and expiry, config editor, ping test.
- Per-app proxy, DNS, routing rules, TLS fragment, Mux, IPv6.
- Notification with speed and a disconnect button, home screen widget, Quick Settings tile.
- Material 3 Expressive design with dynamic color.
