# Wasp

Wasp is a Valley theme: charcoal panes, cream ink and golden-yellow accents in Dark; cream paper, sand chrome and the same golden yellow in Light. The design specification lives in the development realm at `research/wasp/theme-spec.md`.

## Decisions

- Wasp is a yellow-and-charcoal theme (18 Dec): neutral charcoal surfaces (editor `#242424`, chrome `#191919`), never yellow-tinted greys; gold `#f8c537` hairlines separate the panes; Light is its warm sibling (paper `#faf6f0`, chrome `#efe8d6`, rules `#c08f0a`). No stripes or offset shadows from Wasp 2.
- Headings step through the gold family (Dark: gold, pale gold, amber, then neutral greys; Light: deep golden browns from `#7a5400`). External links and inline code are sage (`#83a598` Dark, `#3d6b5c` Light); internal links, tags and indicators take the accent.
- The editing view uses the monospace font, the viewing view the text font (`.md-editor` sets `--md-note-font`). A user's own monospace choice still applies.
- The active file, Icon Rail item and inspector tab use a solid fill (Dark: deep amber `#7a5c14` with white; Light: deep gold `#dba514` with dark ink). Primary buttons, switches, checkboxes and the selected Settings row use gold with dark text in both modes (Dark `#f8c537`, Light the deeper `#dba514`, 7.7:1 with the ink; 18 Dec).
- Light uses the same gold as Dark, never orange (18 Dec). Gold is only 1.5:1 on cream, so wherever the accent is text (links, tags, "Apply theme") Light uses deep golden brown `#7a5a00`.
- The gold rule under the tab strip continues under the right sidebar's icon tab bar (18 Dec).
- No accent edge bars (18 Dec): no stripe on the active tab, no side or underline bar on Icon Rail, top bar or panel headers, no coloured left border on quotes or callouts. Pane dividers are 1px structural rules, not indicators.
- Every corner is square, 90° with no radius (18 Dec, replacing the chamfers tried earlier that day): all radius tokens are 0 and one `border-radius: 0 !important` rule covers tabs, code blocks, callouts, quotes, tags, menus, buttons, switches, checkboxes and modals. The active tab's corner-curve pseudo-elements are hidden because a square corner leaves them as stray dots. Plugin surfaces that draw their own circles (calendar day, event dots) are the plugin's.
- The theme ships its own icon for every system icon id (18 Dec), registered in `config.json`; `-active` variants only for bookmarks, home, data-hub and panels-menu. Icon language: 24px grid, 1.75 stroke, miter joins, chamfered boxes instead of rounded ones, hexagons instead of circular frames, one body tinted at 20% (40% when active), honeycomb cells, striped bodies and stinger tips as motifs. Only things that must turn (refresh, reset, clock, moon, volume waves) keep arcs. Plugin rail icons belong to their plugins and are not themed.
- The horizontal rule is a 1px line that fades from the accent to transparent at both ends.
- Selection is the accent at 32% so the text keeps its colour and at least 4.5:1; the `==highlight==` colour is a deep ember in Dark and pale wheat in Light, distinct from selection.
- Syntax colours are low-chroma earth tones (gold, olive, rose, sage, teal, orange) at least 4.5:1 on the code background in both modes.
- Tooltips follow the theme: a near-black chip with a gold keycap in both modes (`--tooltip-*` tokens in both appearance blocks), no edge bar.
- Every Light and Dark text pair stays at least 4.5:1 and every control border at least 3:1; recheck both modes after any colour change.
- Everything bundled is redistributable: theme code and artwork are MIT; fonts are Inter and JetBrains Mono under the SIL Open Font License 1.1 with their licence texts in `assets/fonts/`.
- Public files name no other application, theme or author: describe the look, never its origin.
- Nothing copyrighted enters the repository (18 Dec): CSS is written from scratch in Valley tokens, no code, artwork, font file or wording is copied from another theme, and gallery screenshots show only synthetic content (hide plugin footer surfaces that show real media titles).
