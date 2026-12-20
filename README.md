# Cyberdream for Discord

A [BetterDiscord](https://betterdiscord.app/) theme using the
[cyberdream](https://github.com/scottmckendry/cyberdream.nvim) palette.

## Install

Download a theme file from this repository.

| Theme | Download | Appearance |
| --- | --- | --- |
| Cyberdream | [`cyberdream.theme.css`](cyberdream.theme.css) | Opaque Cyberdream theme |
| Cyberdream Glass | [`cyberdream-glass.theme.css`](cyberdream-glass.theme.css) | Translucent window frame and server rail with opaque chat and video areas |

Put either or both files in your BetterDiscord themes folder
(`~/.config/BetterDiscord/themes/` on Linux, or *Settings → Themes → Open Themes Folder*).
Enable one Cyberdream variant at a time in *Settings → Themes*.

For **Cyberdream Glass**, turn on *BetterDiscord → Settings → Window Preferences → Enable Transparency*
and restart Discord after changing that setting. Keep the compositor's Discord window opacity at 100%
so screenshares and camera feeds stay opaque. Your compositor controls any blur behind the window.

To load the standard variant through *Settings → Custom CSS*, paste this line:

```css
@import url('https://ultherego.github.io/cyberdream-discord/cyberdream.css');
```

Both theme files import the same stylesheet from GitHub Pages. Reload Discord (`Ctrl+R`)
to pick up changes to the shared stylesheet.

## Customise

Every colour comes from a `--cd-*` variable. Override them in the `:root`
block of your installed `.theme.css` file, below the `@import`:

```css
:root {
    --cd-accent: var(--cd-magenta);
    --cd-notification: var(--cd-pink);
}
```

| Variable | Default | Used for |
| --- | --- | --- |
| `--cd-glass-opacity` | `90%` (Glass) | window frame and server rail background opacity |
| `--cd-accent` | green | buttons, switches, selected channel, server list icons |
| `--cd-link` | blue | links |
| `--cd-mention` | cyan | mentions and mentioned messages |
| `--cd-notification` | red | unread and mention badges |
| `--cd-online` / `--cd-idle` / `--cd-dnd` / `--cd-streaming` / `--cd-offline` | green / yellow / red / purple / grey | status indicators |

The terminal look has its own switches: `--cd-radius` for corners,
`--cd-font-mono` for timestamps, headers and code, and `--cd-font-ui`
(set it to `var(--cd-font-mono)` for a fully monospace interface).

The palette itself (`--cd-bg`, `--cd-cyan`, …) is listed at the top of
[`cyberdream.css`](cyberdream.css).

## Development

Run `./dev.sh` after editing `cyberdream.css`. It installs the working copy as
a separate **Cyberdream (dev)** theme, which BetterDiscord reloads at once;
enable it instead of the regular one while you work. The hosted copy is served
by GitHub Pages from the `main` branch and can lag up to ten minutes behind a
push because of caching.
