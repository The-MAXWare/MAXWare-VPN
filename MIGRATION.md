# Material 3 Expressive migration

Status: written and partly checked, **not yet compiled**. The first GitHub Actions run is the first real build.

## Audit of the old UI
- `MaterialExpressiveTheme` on material3 1.4.0-alpha15, with few Expressive components.
- Config editor in a dialog, flat settings list, widget with no state.
- The system "remove animations" setting was not checked.

## Versions
| | Old | New |
|---|---|---|
| material3 | 1.4.0-alpha15 | 1.5.0 (BOM 2026.12.00) |
| AGP / Gradle | 8.9.1 / 8.11.1 | 9.4.0 / 9.6.0 |
| Kotlin | 2.1.20 | 2.4.21 |
| compileSdk | 36 | 37.1 |
| minSdk / targetSdk | 24 / 35 | unchanged |

New dependencies: compose animation, graphics-shapes 1.1.0. `material-icons-core` is pinned to 1.7.8.
Loading indicators and MaterialShapes are still experimental in 1.5.0.

## What changed
- Theme: expressive type, shapes and color; spring motion; no motion when animations are off.
- Home: morphing connect button, halo, haptics, grouped stats; location card transforms into the server list.
- Config: connected group tabs, segmented list, floating toolbar, full-screen editor, undo on delete.
- Navigation: short bar; modal rail menu; fixed rail at 600dp and wider.
- Settings, per-app, subscriptions, about, forced update, splash: redesigned.
- Notification: state title, server name, connection timer. Widget and tile: show state.
- VPN connection logic, link parsing and preference keys: unchanged.

## Test on a device
1. Upgrade over the old version: configs and settings are still there.
2. Connect and disconnect from the app, notification, widget and tile.
3. Server list and editor open and close, including with Back.
4. Light, dark, custom color, animations off, large font, a small screen.
5. Android 7 (API 24) if you still support it.
6. Forced update screen.

## Known issue from before (not changed)
The VMess editor drops fields it does not show (for example `scy`, `fp`) when saving.
