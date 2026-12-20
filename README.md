<p align="center">
  <img src="gallery/icon.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Wasp</h1>

<p align="center">
  Write and read in warm, crisp gold: golden yellow on charcoal or cream paper, square corners, gold pane rules, monospace drafting and honeycomb icons.
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://img.shields.io/badge/Valley-theme-4163e4" alt="Valley theme"></a>
  <a href="manifest.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fnausicaa-io%2Fvalley-theme-wasp%2Fmain%2Fmanifest.json&query=%24.version&label=version&color=4163e4" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/nausicaa-io/valley-theme-wasp?color=4163e4" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://github.com/nausicaa-io.png?size=56" width="28" height="28" alt="" align="center"></a>&nbsp;
  A theme for <a href="https://github.com/valley-app">Valley</a> by <a href="https://github.com/nausicaa-io">nausicaa</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/note.png">
  <img src="gallery/light/note.png" alt="A beekeeping field note in reading view with headings, a checklist, a table, a tip and a code block, beside the file tree.">
</picture>

## Gold headings, monospace drafts

Notes read in Inter, with headings stepping from gold through pale gold to amber. Internal links and tags take the gold, external links and inline code a muted sage, and quotes and callouts are tinted square blocks with no coloured edge. The horizontal rule is a thin gold line that fades out at both ends.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/editing.png">
  <img src="gallery/light/editing.png" alt="The same beekeeping note in editing mode, showing its checklist, table and code block in a monospace font.">
</picture>

Switch to editing and the same note turns to JetBrains Mono, with Markdown and code in low-chroma earth tones and square gold checkboxes. A monospace font you choose yourself in Valley still applies.

## Plugins in gold and charcoal

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/calendar.png">
  <img src="gallery/light/calendar.png" alt="A week of studio events in Calendar's hour grid, with the sidebars open.">
</picture>

Calendar and every other plugin page take the same surfaces, the 1px gold rules between panes, square controls and Inter. The gold rule under the tab strip runs on under the right sidebar's icon bar, so the line crosses the whole window.

## Charcoal at night, cream by day

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/modes.png">
  <img src="gallery/light/modes.png" alt="The same note in Dark and Light, split diagonally: Dark on the left, Light on the right.">
</picture>

Dark sets cream text and bright gold on charcoal. Light keeps the same gold for fills such as buttons, switches and the selected Settings row, and turns it into a deep golden brown wherever the accent is text. The theme follows Valley's Light and Dark appearance, which you switch in the status bar.

## What the theme includes

- **Icons.** Every system icon redrawn for the theme: 335 icons in `assets/icons/`, with chamfered boxes, hexagon frames, honeycomb cells and striped bodies.
- **Details.** Every corner is square. The active file and Icon Rail item are a solid fill (deep amber with white text in Dark, gold with dark ink in Light); primary buttons and the selected Settings row are gold with dark text. Selection is a gold wash that keeps the text colour, `==highlight==` marks are a deep ember in Dark and pale wheat in Light, and tooltips are a near-black chip with a gold keycap. No accent edge bars anywhere.

## Palette

| Colour | Light | Dark | Used for |
| --- | --- | --- | --- |
| Page | `#faf6f0` | `#242424` | Note page |
| Chrome | `#efe8d6` | `#191919` | Icon Rail, sidebars, tab strip |
| Well | `#f4eee1` | `#2e2e2e` | Wells, table headers |
| Elevated | `#fffcf7` | `#2a2a2a` | Menus, modals |
| Code | `#f3eddf` | `#1d1d1d` | Code blocks |
| Text | `#2c2419` | `#ebe2c4` | Body text |
| Secondary | `#5c5044` | `#bdae93` | Secondary text |
| Gold | `#dba514` | `#f8c537` | Buttons, switches, checkboxes, selected Settings row |
| Accent text | `#7a5a00` | `#f8c537` | Internal links, tags |
| Active fill | `#dba514` | `#7a5c14` | Active file, Icon Rail item |
| Pane rules | `#c08f0a` | `#f8c537` | Lines between panes |
| Headings 1–3 | `#7a5400`, `#6e5208`, `#8a5e00` | `#f8c537`, `#e8d49a`, `#d49335` | First three heading levels |
| Sage | `#3d6b5c` | `#83a598` | External links, inline code |
| Highlight | `#f3d98a` | `#58261a` | `==highlight==` background |
| Control border | `#8a7b62` | `#8a8274` | Inputs, checkboxes |

## Fonts

- **Inter** (interface and reading view; regular, italic, medium, semibold, bold and bold italic) — SIL Open Font License 1.1, text in `assets/fonts/inter-ofl.txt`.
- **JetBrains Mono** (editing view and code; regular and bold) — SIL Open Font License 1.1, text in `assets/fonts/jetbrains-mono-ofl.txt`.

## Contrast

| Pair | Light | Dark |
| --- | --- | --- |
| Body text on the note page | 14.20:1 | 11.98:1 |
| Secondary text | 6.39:1 (on the sidebar) | 7.12:1 (on the note page) |
| Internal links and tags on the note page | 5.92:1 | 9.63:1 |
| External links on the note page | 5.64:1 | 5.76:1 |
| Control borders on the note page | 3.83:1 | 4.08:1 |

Body text meets 4.5:1 in both modes.

---

## About this repository

- `manifest.json` defines the theme identity: id `wasp`, name, version, description and author.
- `config.json` declares the bundled fonts (eight WOFF2 files in `assets/fonts/`) and registers the icon set: 331 system icon ids, drawn as 335 SVG files in `assets/icons/` because bookmarks, home, data-hub and panels-menu also have an active variant.
- `theme.css` holds the whole look as Valley design tokens scoped to `[data-design-theme='wasp']`, with one block for Light and one for Dark. The editing view switches the note to the monospace font through `--md-note-font`.
- `icon.svg` is the theme's icon in Valley; `gallery/icon.svg` is the header tile of this page.
- `SHOWCASE.md` and `gallery/` are the Community and website previews; `tests/showcase/shots.json` lists the four gallery shots.
- `community.json` carries the Community listing metadata.

## Installation

Download [this repository](https://github.com/nausicaa-io/valley-theme-wasp) (or its release ZIP), copy the folder into `.valley/design/themes/local/` of your realm, open **Settings → Themes** and choose **Apply theme**. Once it is listed in the Valley Community, it can also be installed from **Settings → Themes → Community**.

Themes are free.

## License

MIT — see [LICENSE](LICENSE). Fonts: SIL Open Font License 1.1, texts in `assets/fonts/`.
