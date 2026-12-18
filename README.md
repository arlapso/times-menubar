# Times

A tiny macOS menu bar app. Click the × in the menu bar and the multiplication sign (×) is copied to your clipboard.

- **Left-click**: copies × (the icon flashes ✓ to confirm)
- **Right-click**: Quit
- No Dock icon; it lives only in the menu bar

## Build

Requires Xcode or the Command Line Tools (`swiftc`), macOS 12+.

```
./build.command
```

Or double-click `build.command` in Finder. It compiles `main.swift` into `Times.app` next to the script, ad-hoc signs it and launches it.

## Start at login

Add `Times.app` under System Settings → General → Login Items.

## Changing the symbol

Edit `symbol` at the top of `AppDelegate` in `main.swift` and rebuild.
