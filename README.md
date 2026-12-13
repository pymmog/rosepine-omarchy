# Omarchy Rosé Pine Theme

A [Rosé Pine](https://rosepinetheme.com) color scheme for [Omarchy](https://omarchy.org), available in three variants:

| Variant | Description | Install repo |
|---------|-------------|--------------|
| **base** | Rosé Pine — the original dark theme | [rosepine-omarchy-base](https://github.com/pymmog/rosepine-omarchy-base) |
| **moon** | Rosé Pine Moon — a softer dark theme | [rosepine-omarchy-moon](https://github.com/pymmog/rosepine-omarchy-moon) |
| **dawn** | Rosé Pine Dawn — warm light (matches Omarchy built-in Rose Pine) | [rosepine-omarchy-dawn](https://github.com/pymmog/rosepine-omarchy-dawn) |

## Installation (Omarchy 4 / quattro)

Use **Install → Style → Theme** in the Omarchy menu (`Super + Space`) and paste one of the git URLs above (one repo per variant).

From a terminal:

```bash
omarchy theme install https://github.com/pymmog/rosepine-omarchy-base.git   # dark base
omarchy theme install https://github.com/pymmog/rosepine-omarchy-moon.git   # dark moon
omarchy theme install https://github.com/pymmog/rosepine-omarchy-dawn.git   # light dawn
```

Then pick the theme under **Appearance → Theme** or run `omarchy theme set rosepine-omarchy-base` (or `-moon` / `-dawn`).

On Omarchy 4, **Neovim** and **VS Code** use Omarchy’s **generated** theme from `colors.toml` (not `neovim.lua` / `vscode.json` from the git repo). See [Making your own theme](https://github.com/omacom/omarchy/blob/quattro/manual/43-making-your-own-theme.md).

### Clone this umbrella repo (all variants)

```bash
git clone --recurse-submodules https://github.com/pymmog/rosepine-omarchy.git /tmp/rosepine-omarchy
```

Copy a variant into your themes directory (manual install — without `.git`, Omarchy may apply additional files if you add them yourself):

```bash
# base (dark)
cp -r /tmp/rosepine-omarchy/rosepine-omarchy-base ~/.config/omarchy/themes/rosepine-base

# moon
cp -r /tmp/rosepine-omarchy/rosepine-omarchy-moon ~/.config/omarchy/themes/rosepine-moon

# dawn (light)
cp -r /tmp/rosepine-omarchy/rosepine-omarchy-dawn ~/.config/omarchy/themes/rosepine-dawn
```

## Theme files

Each variant ships:

- `colors.toml` — semantic palette (Omarchy 4); drives most of the desktop when installed via `omarchy theme install`
- `btop.theme` — hand-tuned Activity Monitor (btop) colours
- `preview.png` — theme picker preview
- `backgrounds/` — optional wallpapers

**Palette policy:** **base** and **moon** use official [Rosé Pine ingredients](https://rosepinetheme.com/palette/ingredients) only. **Dawn** matches Omarchy’s built-in [`themes/rose-pine/colors.toml`](https://github.com/omacom/omarchy/blob/quattro/themes/rose-pine/colors.toml).

## Credits

- [Rosé Pine](https://rosepinetheme.com) for the color palette
- [Omarchy](https://omarchy.org) for the desktop environment