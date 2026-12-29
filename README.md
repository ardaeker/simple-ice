# Simple Ice

A simplified version of [Ice](https://github.com/jordanbaird/Ice), the macOS menu bar manager by Jordan Baird.

It hides and shows menu bar items, and only needs the Accessibility permission. The app itself is still named Ice.

## Installation

```sh
brew install --cask ardaeker/tap/simple-ice
```

The app is not notarized by Apple, so macOS blocks it the first time you open it. To allow it, go to System Settings > Privacy & Security and click Open Anyway.

If you have the original Ice installed, uninstall it first.

## Usage

- Click the Ice icon to show or hide the hidden items.
- Hold Command and drag an item to move it between sections.
- Right-click the Ice icon to open the settings.

## Changes from Ice

Modified by [ardaeker](https://github.com/ardaeker) since December 2026, based on Ice 0.11.12.

Removed:

- Screen Recording permission
- Menu Bar Layout settings
- Menu Bar Appearance settings
- Ice Bar
- Menu bar item search
- Built-in updater

## Requirements

macOS 14 or later.

## License

[GPL-3.0](LICENSE), same as the original project.
