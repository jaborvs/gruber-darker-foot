# Gruber Darker for foot

A [Gruber Darker](https://github.com/blazkowolf/gruber-darker.nvim) colour theme for the [foot](https://codeberg.org/dnkl/foot) terminal. It uses the same palette as the Neovim colorscheme, so the terminal and the editor match.

- Background `#181818`, foreground `#e4e4e4`.
- Yellow block cursor (`#ffdd33`), as in Neovim.
- Selection `#453d41`, the same as the Neovim Visual highlight.

## Install

```sh
mkdir -p ~/.config/foot/themes
curl -fsSL https://raw.githubusercontent.com/jaborvs/gruber-darker-foot/main/gruber-darker.ini \
  -o ~/.config/foot/themes/gruber-darker.ini
```

Then add this line to `~/.config/foot/foot.ini`, outside any section:

```ini
include=~/.config/foot/themes/gruber-darker.ini
```

Open a new foot window to see it. Run `foot --check-config` to validate the file.

## Palette

Gruber Darker has no cyan and no bright variants of green, yellow, blue or magenta, so some slots repeat a colour.

| Slot | Colour | Normal | Bright |
|---|---|---|---|
| 0 | black | `#282828` | `#565f73` |
| 1 | red | `#f43841` | `#ff4f58` |
| 2 | green | `#73d936` | `#73d936` |
| 3 | yellow | `#ffdd33` | `#ffdd33` |
| 4 | blue (niagara) | `#96a6c8` | `#96a6c8` |
| 5 | magenta (wisteria) | `#9e95c7` | `#9e95c7` |
| 6 | cyan (quartz) | `#95a99f` | `#95a99f` |
| 7 | white | `#e4e4e4` | `#ffffff` |

## Related

- [gruber-darker-omp](https://github.com/jaborvs/gruber-darker-omp): the same palette for the omp coding agent.
- [gruber-minimal-obsidian](https://github.com/jaborvs/gruber-minimal-obsidian): a minimal Obsidian theme on the same palette.
- [gruber-darker-sway](https://github.com/jaborvs/gruber-darker-sway): the same palette for sway window borders and the swaybar.
- [gruber-darker-waybar](https://github.com/jaborvs/gruber-darker-waybar): the same palette for Waybar.
- [gruber-darker-mako](https://github.com/jaborvs/gruber-darker-mako): the same palette for mako notifications.
- [gruber-darker-rofi](https://github.com/jaborvs/gruber-darker-rofi): the same palette for the rofi launcher.
- [gruber-darker-swaylock](https://github.com/jaborvs/gruber-darker-swaylock): the same palette for the swaylock-effects lock screen.
- [gruber-darker-minimal](https://github.com/jaborvs/gruber-darker-minimal): the same palette for the minimal zsh prompt.

## Credits

The palette comes from [blazkowolf/gruber-darker.nvim](https://github.com/blazkowolf/gruber-darker.nvim), based on the Emacs theme by Jason Blevins and its update by rexim. MIT licence.
