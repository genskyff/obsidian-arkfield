# Changelog

## [1.0.3](https://github.com/genskyff/obsidian-arkfield/releases/tag/1.0.3) - 2027-01-01

### Fixed

- Notices, such as the ones shown while plugins and themes update, are now dark text on a light panel instead of light text on a black one. On black, success messages were hard to read, and actions and progress bars were almost invisible ([42d875a](https://github.com/genskyff/obsidian-arkfield/commit/42d875a)).
- In dark mode, notices are now light text on a dark panel instead of dark text on a light one ([42d875a](https://github.com/genskyff/obsidian-arkfield/commit/42d875a)).
- The action in a notice is underlined, so you can tell it from the message ([42d875a](https://github.com/genskyff/obsidian-arkfield/commit/42d875a)).

## [1.0.2](https://github.com/genskyff/obsidian-arkfield/releases/tag/1.0.2) - 2027-01-01

### Fixed

- The original look is back on Obsidian 1.16, which styled several elements differently ([f6864d3](https://github.com/genskyff/obsidian-arkfield/commit/f6864d3)).
- Inline code has a full ink border again instead of just the bottom edge. In Live Preview, the border also stays complete on the line you are editing.
- Callout text lines up with the icon again instead of the title, with the original spacing after the icon and between callouts.
- Footnote references have square corners again instead of round ones.
- In Live Preview, a heading directly below another heading has its full side bar again, and the square marker lines up with the text.
- Web pages embedded in Reading view have their thin border again.

## [1.0.1](https://github.com/genskyff/obsidian-arkfield/releases/tag/1.0.1) - 2026-10-09

### Fixed

- The active tab in the Settings sidebar is now shaded with the same gray tint as active items in the file list and outline, instead of keeping the paper background that made it hard to distinguish on desktop ([8e28313](https://github.com/genskyff/obsidian-arkfield/commit/8e28313)).

## [1.0.0] - 2026-10-09

### Added

- Arkfield for Obsidian, a light theme ported from [Arkfield for Typora](https://github.com/genskyff/typora-arkfield): paper-white notes on a faint engineering grid, charcoal ink, signal-yellow accents, square corners and hard offset shadows. Requires Obsidian 1.14.4 or later. ([87cbdbd](https://github.com/genskyff/obsidian-arkfield/commit/87cbdbd))
- Styling for the whole document surface in Reading view and Live Preview: inline title, headings 1–6 with signal rules and bars, body text, links and wikilinks, tags, lists and task lists, blockquotes, callouts, tables, inline and fenced code, math, Mermaid, note properties, footnotes, embeds, and HTML details, definition lists and ruby.
- Bullets cycle filled circle, open circle and square by nesting depth and now match between Reading view and Live Preview down to the sixth level ([30c68fb](https://github.com/genskyff/obsidian-arkfield/commit/30c68fb)), and checked checkboxes keep their ink border when hovered ([3a24b7a](https://github.com/genskyff/obsidian-arkfield/commit/3a24b7a)).
- Callouts keep GitHub's icons and colors for NOTE, TIP, IMPORTANT, WARNING and CAUTION, with CAUTION colored separately from WARNING (Obsidian aliases the two by default).
- App shell styling: the active note tab carries a signal-yellow rule that wipes in when you switch tabs, plus styled sidebars and file explorer, outline, command palette, menus, modals, popovers, notices, status bar and visible focus outlines for keyboard navigation.
- Three variable fonts are embedded in `theme.css`: Inter for text and interface, Space Grotesk for headings and technical labels, Fira Code for code. CJK text falls back to the system font stack.
- PDF export handles pagination: headings stay clear of page breaks, code blocks wrap instead of overflowing, long tables repeat their header row, and bold highlights print as an opaque yellow band rather than a translucent gradient ([02d2701](https://github.com/genskyff/obsidian-arkfield/commit/02d2701)). `<div style="page-break-after: always;"></div>` shows a `PAGE BREAK` marker in Reading view and is not printed.
- Dark mode has no dedicated palette: Arkfield's rules and signal yellow are layered on top of Obsidian's default dark colors.
- Narrow panes and phones get smaller headings, and animations are disabled under `prefers-reduced-motion`.
- Releases attach `manifest.json` and `theme.css` next to `arkfield-<version>.zip`, and tags use the plain version (`1.0.0`) because Obsidian resolves a theme release by the version in its manifest ([9e5641d](https://github.com/genskyff/obsidian-arkfield/commit/9e5641d), [e8a90a8](https://github.com/genskyff/obsidian-arkfield/commit/e8a90a8)).
- An English README and a showcase note (`assets/coverage.md` with `assets/coverage-figure.svg`) document the theme and let you check formatting and mixed Chinese, Japanese and English text inside a vault ([87bc38a](https://github.com/genskyff/obsidian-arkfield/commit/87bc38a)).
