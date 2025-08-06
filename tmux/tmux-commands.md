# Tmux Configuration Commands

## Key Bindings (Prefix: Ctrl+A)

### Window Management
- `Ctrl+A + Ctrl+C` - Create new window (opens in $HOME)
- `Ctrl+A + H` (uppercase) - Previous window
- `Ctrl+A + L` (uppercase) - Next window
- `Ctrl+A + Ctrl+A` - Switch to last window
- `Ctrl+A + r` (lowercase) - Rename current window
- `Ctrl+A + w` (lowercase) or `Ctrl+A + Ctrl+W` - List windows
- `Ctrl+A + "` - Choose window from list

### Pane Management
- `Ctrl+A + s` (lowercase) - Split window vertically (horizontal pane)
- `Ctrl+A + v` (lowercase) - Split window horizontally (vertical pane)
- `Ctrl+A + |` - Split window (default)
- `Ctrl+A + h` (lowercase) - Navigate to left pane
- `Ctrl+A + j` (lowercase) - Navigate to pane below
- `Ctrl+A + k` (lowercase) - Navigate to pane above
- `Ctrl+A + l` (lowercase) - Navigate to right pane
- `Ctrl+A + z` (lowercase) - Toggle pane zoom
- `Ctrl+A + c` (lowercase) - Kill current pane
- `Ctrl+A + x` (lowercase) - Swap pane down
- `Ctrl+A + *` - Toggle pane synchronization

### Pane Resizing (repeatable)
- `Ctrl+A + ,` - Resize pane left (20 units)
- `Ctrl+A + .` - Resize pane right (20 units)
- `Ctrl+A + -` - Resize pane down (7 units)
- `Ctrl+A + =` - Resize pane up (7 units)

### Session Management
- `Ctrl+A + Ctrl+D` - Detach from session
- `Ctrl+A + S` (uppercase) - Choose session
- `Ctrl+A + o` (lowercase) - SessionX plugin (custom session manager)

### Utility Commands
- `Ctrl+A + R` (uppercase) - Reload tmux config
- `Ctrl+A + K` (uppercase) - Clear screen and send Enter
- `Ctrl+A + P` (uppercase) - Toggle pane border status
- `Ctrl+A + Ctrl+L` or `Ctrl+A + l` (lowercase) - Refresh client
- `Ctrl+A + :` - Command prompt
- `Ctrl+A + Ctrl+X` - Lock server

### Plugin-Specific Commands
- `Ctrl+A + p` (lowercase) - Floax plugin (floating window)
- `Ctrl+A + Ctrl+Y` - SessionX bind for new window with zoxide
- Copy mode uses vi keys (`v` lowercase to begin selection)

## Configuration Settings

### Basic Settings
- **Prefix key**: Changed from default `Ctrl+B` to `Ctrl+A`
- **Base index**: Windows start at 1 instead of 0
- **Status position**: Top (macOS style)
- **Mode keys**: Vi mode enabled
- **Clipboard**: System clipboard integration enabled
- **History limit**: 1,000,000 lines
- **Escape time**: 0ms (zero delay)
- **Renumber windows**: Automatically renumber when windows are closed
- **Detach on destroy**: Stay in tmux when closing sessions

### Visual Settings
- **Terminal**: screen-256color with RGB support
- **Active pane border**: Magenta foreground
- **Inactive pane border**: Bright black foreground
- **Catppuccin theme**: Custom window and status bar styling

### Plugin Configuration

#### Installed Plugins
- `tmux-plugins/tpm` - Tmux Plugin Manager
- `tmux-plugins/tmux-sensible` - Sensible defaults
- `tmux-plugins/tmux-yank` - Copy to system clipboard
- `tmux-plugins/tmux-resurrect` - Save/restore sessions
- `tmux-plugins/tmux-continuum` - Automatic session saving
- `fcsonline/tmux-thumbs` - Copy/paste with hints
- `sainnhe/tmux-fzf` - Fuzzy finder integration
- `wfxr/tmux-fzf-url` - URL fuzzy finder
- `omerxx/catppuccin-tmux` - Theme with custom scripts
- `omerxx/tmux-sessionx` - Enhanced session manager
- `omerxx/tmux-floax` - Floating windows

#### Plugin Settings
- **Floax**: 80% width, 80% height, magenta border, blue text
- **SessionX**: Custom paths, zoxide integration, 85% height, 75% width
- **Continuum**: Auto-restore enabled
- **Resurrect**: Neovim session strategy
- **FZF URL**: 60% width, 30% height, 2000 history limit

## File Locations
- Main config: `~/.config/tmux/tmux.conf`
- Reset config: `~/.config/tmux/tmux.reset.conf`
- Calendar script: `~/.config/tmux/scripts/cal.sh`
- Plugin manager: `~/.tmux/plugins/tpm/tpm`
