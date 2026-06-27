# Zed Editor Configuration

My personal Zed editor configuration with custom keybindings optimized for Vim mode and productivity.

## Files

- `keymap.json` - Custom keybindings
- `settings.json` - Editor settings

## Keybindings

### Navigation

| Key | Action |
|-----|--------|
| `Alt+P` | Tab Switcher (search & switch tabs) |
| `Alt+I` | Agent Thread Switcher |
| `Alt+A` | Toggle Left Dock |
| `Alt+W` | Close Buffer |

### Pane Navigation (Ctrl+K prefix)

| Key | Action |
|-----|--------|
| `Ctrl+K` → `H` | Move to left pane |
| `Ctrl+K` → `J` | Move to down pane |
| `Ctrl+K` → `K` | Move to up pane |
| `Ctrl+K` → `L` | Move to right pane |

### Split

| Key | Action |
|-----|--------|
| `Ctrl+Shift+-` | Split Down |
| `Ctrl+\` | Split Right (default) |

### Vim Mode

| Key | Action |
|-----|--------|
| `j k` (insert mode) | Return to Normal mode |
| `Alt+J` | Move line down (normal mode) |
| `Alt+K` | Move line up (normal mode) |
| `Alt+Shift+J` | Duplicate line down (normal mode) |

### Global

| Key | Action |
|-----|--------|
| `Ctrl+V` | Paste (works everywhere) |

## Features

- ✅ Vim mode enabled
- ✅ Custom pane navigation (Ctrl+K + H/J/K/L)
- ✅ Quick tab switching with search
- ✅ Agent sidebar thread switcher
- ✅ Split pane management
- ✅ VS Code base keybindings

## Installation

1. Clone this repository
2. Copy `keymap.json` and `settings.json` to:
   - **Windows**: `%APPDATA%\Zed\`
   - **macOS**: `~/Library/Application Support/Zed/`
   - **Linux**: `~/.config/zed/`

## Author

Susanto Santo
