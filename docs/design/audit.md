# Code audit

Where the code still differs from the system, as of 3 December 2026. The Studio themes only; Charcoal and the other themes are unchanged, checked pixel for pixel.

## Done

- **Tokens in `theme.slint`** for every size the Studio themes use (`radius-group`, `inset-panel`, `inset-toolbar`, `card-header`, `slider-row`, `segment-height`, `toolbar-button`, `sidebar-head`, `checkbox`, `status-dot`, `knob-size`, `scope-height`, `icon-small`, `title-large`) and the style tokens `body-or-xs`, `body-or-sm`, `callout-or-xs` (the style's size under Studio, the old one elsewhere).
- **No numbers in Studio branches**: held by `tests/studio_tokens.rs`.
- **Type in the main window** by role: labels and lists 13 px, filter bar, status lines and values 12 px, notes and counts 11 px.
- **Components** as specified: segmented controls, cards, status dots, checkboxes, sliders, sidebar headings, the toolbar.

## Open

- **Sheets** (Settings, Export, Import, Lightroom, Match and the small dialogs): still the old sizes, some 200 sites at 11 and 12 px. Not designed yet; design first, then change. The Settings sheet's theme row stays at 11 px until it becomes a menu.
- **Tooltips, menus, the grid's date headings**: not specified yet.
- **Capitals**: two mask headings and the defringe colours (Purple, Green).
- **Folder tree**: held to half the sidebar's height and scrolled to the open folder (needs Rust).
