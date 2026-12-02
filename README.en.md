# NotchBar

<a href="README.en.md"><kbd><b>English</b></kbd></a> <a href="README.md"><kbd>简体中文</kbd></a>

Paints the macOS menu bar black so the notch blends into it. The wallpaper and the display resolution stay as they are.

Only shows up on MacBooks with a notch; external monitors never get the extra black strip.

![NotchBar in action](docs/notchbar-demo.gif)

> The clip covers the menu bar strip only: bar on → off → on, with the menu on the last frame.
> The application menus and status items have been removed from the shots so only the strip is left,
> and macOS screenshots never include the camera housing — the notch in the middle is drawn on at its
> real size (200 × 40 pt).
> With the bar on, the notch and the bar are both pure black and merge into one another, which is
> exactly what this tool is for.

## Requirements

- macOS 13 or later
- A Mac with a notch (other Macs show nothing)
- **No permissions at all** — no accessibility access, no screen recording

## Install

Open `NotchBar-x.y.z.dmg`, drag NotchBar into Applications, then launch it from the menu bar icon.

The app is not signed, so the first launch of a downloaded copy needs right-click → Open.

## Menu

| Item | What it does |
| --- | --- |
| Hide Notch | turns the black bar on and off |
| Corner Radius | radius of the two arcs along the bottom edge: square, 12, 18, 22 (default), 26, 32 pt |
| Launch at Login | registers a login item |
| Show Menu Bar Icon | turning it off removes the icon; use ⌃⌥N to open the menu |
| Show in Dock | off by default, the app lives only in the menu bar |
| Language | System Default / 中文 / English, applies immediately |
| About / Quit | the About panel shows the version and a link to the project |

## Language

The menu has both Chinese and English copy. It follows the **system** by default: if the system's
preferred language is `zh-*` the menu is Chinese, otherwise English.

To pin it, open Language → 中文 / English. The change applies immediately, no restart needed.
The setting lives in the `language` key (`system` / `chinese` / `english`).

## Hiding the menu bar icon

The menu lives on the status item, so hiding the icon leaves nowhere to click. To keep the settings
reachable, turning the icon off registers a global shortcut:

- **⌃⌥N** — brings up the NotchBar menu from any app, just below the right end of the menu bar
- **Reopening NotchBar** — launching it again from Applications also pops the menu
- A one-off notice appears when the icon is hidden, listing the two ways back in

Turning the icon back on unregisters the shortcut at once and gives the combination back.

## How it works

A borderless transparent window is placed just below the menu bar window (layer 23, the menu bar is
24) and draws nothing but a black strip at the top. The system menu bar is transparent, so the strip
shows through as one black edge. The system paints the menu text on top of it, in its usual colour.

The details:

- The strip height comes from the real menu bar window, so it follows when the display scale changes
- Both bottom corners are drawn as outward arcs, covering the rounded corners of a maximised window
  so no wallpaper leaks through at the edges
- The window is 1pt wider than the screen on each side, so the outermost pixel column is fully covered
- Nothing is drawn when the screen has no notch (`safeAreaInsets.top == 0`)

The arcs default to 22pt: a standard window corner is about 20pt, and 1–2pt of margin absorbs the
antialiasing. If an app draws a larger corner of its own, raise the radius one step from the menu.

The bar is ordered with `orderFront`, which keeps it below the system menu bar window. The menu text
and the status items are therefore drawn by the system on top of the black and stay clearly readable.
`orderFrontRegardless` would lift the bar to the front of its layer and hide that text behind it.

## Known limitations

- **The menu bar text colour is decided by the system from the brightness at the top of the wallpaper.**
  On a light-topped wallpaper the text turns dark grey and is hard to read against the black bar.
  Use a darker wallpaper, or turn the bar off from the menu.
- The strip stays while apps are full screen.
- The strip sits directly under the menu bar; its position follows the menu bar height and cannot be dragged.
- The shortcut for the hidden-icon case is fixed at ⌃⌥N for now. If another app owns it, turn Show Menu Bar Icon back on to release the combination.

## Building from source

You need the Swift toolchain from Command Line Tools (`xcode-select --install`); there is no Xcode
project.

```bash
scripts/build.sh        # builds .build/NotchBar.app (a staging artefact only)
scripts/make-dmg.sh     # produces dist/NotchBar-<version>.dmg (the only shippable file)
```

Neither `.build/` nor `dist/` is in the repository.

The icon can be regenerated with `scripts/mkicon.swift`:

```bash
swift scripts/mkicon.swift Resources/icon_1024.png 1024
# then slice it to the sizes iconutil wants and package it as AppIcon.icns
```

The icon is drawn in code (the shape definitions live in `mkicon.swift`), not traced from an image,
so the repository only keeps `icon_1024.png` and `AppIcon.icns` and a normal build never needs to
redo it.

## Uninstall

```bash
rm -rf /Applications/NotchBar.app
defaults delete io.github.notchbar
```

Then remove NotchBar from System Settings → General → Login Items & Extensions.

## Icon

`Resources/icon_1024.png` is the 1024px icon and `Resources/AppIcon.icns` is sliced from it; both come from the vector code in `scripts/mkicon.swift`.

## License

MIT
