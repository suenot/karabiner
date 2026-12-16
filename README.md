# Karabiner Configuration Files

This repository contains various Karabiner-Elements configuration files for macOS keyboard customization.

## What is Karabiner-Elements?

Karabiner-Elements is a powerful keyboard customization tool for macOS that allows you to:
- Remap keys
- Create complex keyboard shortcuts
- Modify modifier key behavior
- Add custom functionality to your keyboard

## Installation

1. Install [Karabiner-Elements](https://karabiner-elements.pqrs.org/)
2. Open Karabiner-Elements preferences
3. Navigate to the "Complex modifications" tab
4. Click "Add rule" and import the desired JSON files from this repository

## Available Configurations

### Key Mapping Files

| File | Description | Functionality |
|------|-------------|---------------|
| `caps_lock_to_left_shift.json` | Caps Lock to Left Shift | Converts caps lock key to left shift |
| `_right_command_to_shift.json` | Right Command to Shift | Maps right command key to shift |

### Navigation Files

| File | Description | Functionality |
|------|-------------|---------------|
| `catboard_arrows.json` | Catboard Arrows (IJKL) | Hold left Command: IJKL arrows, U/O Home/End, P/; Page Up/Down, H Enter, Y Escape, M Backspace, comma Delete |
| `catboard_arrows_right.json` | Catboard Arrows (IJKL) - Right Command | Same as above but using right command |
| `iso_to_ansi.json` | ISO to ANSI Layout | Converts ISO keyboard layout to ANSI |

### Special Function Files

| File | Description | Functionality |
|------|-------------|---------------|
| `numpad.json` | Numpad | Hold right Command for a numpad under the left hand: Z X C V = 0 1 2 3, S D F = 4 5 6, W E R = 7 8 9, Q = *, T = -, A = /, G = +, B = Enter |

## Usage Instructions

1. **Download Configuration**: Choose the configuration file(s) you want to use from this repository
2. **Import to Karabiner**:
   - Open Karabiner-Elements
   - Go to "Complex modifications" tab
   - Click "Add rule"
   - Click "Import more rules" and select the JSON file
3. **Enable the Rule**: Find the imported rule in the list and click "Enable"

## Linux and Windows

Every rule also has ports for other remappers, generated from the JSON by [karabiner-visualizer](https://github.com/suenot/karabiner-visualizer) (`scripts/generate-ports.ts`). Edit the JSON, then regenerate; do not edit the ports by hand.

| Tool | OS | Folder | How to use |
|------|----|--------|------------|
| [kanata](https://github.com/jtroo/kanata) | Linux, Windows, macOS | `kanata/` | `kanata --cfg kanata/catboard_arrows.kbd` |
| [AutoHotkey v2](https://www.autohotkey.com/) | Windows | `ahk/` | Run the `.ahk` file |
| [keyd](https://github.com/rvaiya/keyd) | Linux | `keyd/` | Copy to `/etc/keyd/`, then `sudo keyd reload` |
| [xremap](https://github.com/xremap/xremap) | Linux | `xremap/` | Merge into `~/.config/xremap/config.yml` |
| [KMonad](https://github.com/kmonad/kmonad) | Linux, Windows, macOS | `kmonad/` | Add to your config next to a `defcfg` block |

Notes:

- Command becomes the Win/Super key. Many PC keyboards have no right Win key; for `numpad` and `catboard_arrows_right`, change `rmet` / `rightmeta` / `RWin` / `Super_R` to right Alt (`ralt` / `rightalt` / `RAlt` / `Alt_R`).
- macOS shortcuts are translated: Command + Left/Right becomes Home/End, so U and O in `catboard_arrows` move to the start and end of the line instead of snapping windows.
- Windows locks the screen on Win + L before AutoHotkey sees it, so L (right arrow) in `catboard_arrows.ahk` does not work. Use the right Command variant or kanata.
- The kanata ports are checked with `kanata --check`.

## File Structure

Each configuration file follows the Karabiner-Elements JSON format:

```json
{
  "title": "Configuration Name",
  "rules": [
    {
      "description": "Rule Description",
      "manipulators": [
        {
          "type": "basic",
          "from": { /* key input conditions */ },
          "to": [ /* output actions */ ]
        }
      ]
    }
  ]
}
```

## Contributing

Feel free to submit new configurations or improvements to existing ones. Please ensure:

1. Configuration files are properly formatted JSON
2. Descriptions are clear and descriptive
3. Files follow the naming convention: `description.json`
4. Test your configurations before submitting

## Troubleshooting

- **Rule not working**: Ensure the rule is enabled in Karabiner-Elements
- **Conflicts**: Some rules may conflict with each other. Disable conflicting rules
- **macOS updates**: After major macOS updates, you may need to re-enable Karabiner-Elements

## License

This repository is provided as-is for educational and personal use.