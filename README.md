# CoryDora Keymap

My personal layout for the CoryDora 3×3 QMK macropad, configured with VIA on macOS.

[Open the visual reference](index.html)

## Layers

Click the rotary encoder to cycle through layers `0 → 1 → 2 → 3 → 0`.

### Layer 0: Everyday

| | | |
|---|---|---|
| Zoom audio `⌘⇧A` | Maccy clipboard `⌘⇧C` | iTerm dropdown `F10` |
| Emoji picker `⌃⌘Space` | Play/Pause | Mute |
| Previous track | Next track | Enter |

Zoom's mute shortcut needs **Enable Global Shortcut** enabled in Zoom's Keyboard Shortcuts settings to work while another application is focused.

### Layer 1: Apps

| | | |
|---|---|---|
| OpenCode `⌃⌥⌘O` | Claude `⌃⌥⌘C` | Raycast `⌘Space` |
| VSCode recent projects `⌥C` | Copy `⌘C` | Paste `⌘V` |
| Undo `⌘Z` | Redo `⌘⇧Z` | Enter |

OpenCode and Claude use macOS Shortcuts with an **Open App** action. Their launcher shortcuts are configured in each shortcut's details, not in System Settings' App Shortcuts.

### Layer 2: VSCode / Editing

| | | |
|---|---|---|
| Back `⌃-` | Forward `⌃=` | Command Palette `⇧⌘P` |
| Quick Open `⌘P` | Sidebar `⌘B` | Panel `⌘J` |
| Global Search `⇧⌘F` | Source Control `⇧⌘G` | Format Document `⌃⇧I` |

Forward navigation uses a custom VSCode binding: `⌃=`. The default `⌃⇧-` binding has been removed in my VSCode configuration.

### Layer 3: Numpad

| | | |
|---|---|---|
| 7 | 8 | 9 |
| 4 | 5 | 6 |
| 1 | 2 | 3 |

These are dedicated numpad keycodes, not the number keys above a keyboard's letters.

## Files

- `index.html`: standalone visual keymap reference, with a one-page A4 print layout.
- `corydora-via.json`: V3 VIA definition for the nine-key, three-row matrix.
- `backups/original-keymap.json`: original factory-style mappings read from the device before customization.

## VIA setup

1. Open [usevia.app](https://usevia.app/) in Chrome.
2. Authorize CoryDora.
3. In **Settings**, enable **Show Design tab**.
4. In **Design**, click **Load** and select `corydora-via.json`.
5. Return to **Configure** and authorize CoryDora if needed.

The manufacturer's definition includes an extra matrix row and a misplaced bottom-right key. The definition in this repository uses the actual three-row matrix and a conventional left-to-right visual layout.

## Notes

- The current firmware does not support VIA encoder-map queries. The encoder's mappings are not editable through VIA without a firmware update.
- The visual reference shows key functions, not raw QMK keycodes.
- The backup contains raw QMK keycode values in **matrix order**, where columns run right-to-left relative to the physical layout.
- VIA can persist a draft definition in the browser. Keep `corydora-via.json` if it needs to be loaded again.

## Repository setup

From this directory, initialize and publish the repository using your preferred git hosting workflow.
