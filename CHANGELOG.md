# Changelog

## Unreleased
- Material 3 Expressive 1.5.0 (stable): new theme, spring motion and shape morphing across every screen.
- Short navigation bar, navigation rail on wide screens, floating toolbar on the Config page.
- Server list and config editor open with container transforms; the editor is now full screen.
- Undo after deleting a config; messages show as snackbars.
- Widget and Quick Settings tile show the connection state; the widget can be widened.
- Animations now also turn off with the system "remove animations" setting.
- Build: compileSdk 37.1, AGP 9.4, Gradle 9.6, Kotlin 2.4.21.

## 1.0.3 Beta
- Custom app color: pick a color or type a hex code, or keep using the phone's dynamic color.
- Per-app VPN: app icons, clearer modes, and ticking an app now turns the VPN off for it right away.
- New Telegram channel link.
- Subscriptions imported from the clipboard are named "Import sub".
- The subscription card shows the service name (from the provider, when sent) above the remaining data.
- Quick Settings tile and widget connect the config selected on the Config page.
- Fixed a crash when the VPN service was started with an invalid or missing config.
- Built-in drawn flags for Ukraine and the United Kingdom, so they show even if the flag pack is missing.
- The build log now prints how many flags were bundled.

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
