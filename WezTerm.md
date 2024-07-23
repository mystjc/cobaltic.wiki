
## WezTerm

Stylistic color scheme for [WezTerm](https://wezfurlong.org/wezterm/index.html)

![](https://github.com/mystjc/cobaltic-themes/blob/main/assets/wezterm.png)

## Manual Installation

**WezTerm:**
- Navigate to `~/.config/wezterm/`
    - Move the file, `colorscheme.lua`, into the directory
- Open `wezterm.lua` and add the lines:
    - `local colorscheme = require 'colorscheme'`
    - `colorscheme.apply_colors(config)`
