# Changelog

All notable changes to `@aurelia-ui-toolkits/headless` and
`@aurelia-ui-toolkits/headless-tailwind` are documented here. The two packages
are versioned in lockstep.

## [1.4.3]

### Fixed
- The `ui-table` pager no longer stalls the UI when a large total is bound. Its
  page select rendered one option per page; when there are more pages than
  `maxPageOptions` (default 100, set per table with `max-page-options` or for
  every table through `c.table.maxPageOptions`), the pager shows a page-number
  input instead, limited with `min`/`max` to the page range. A typed page outside
  that range, fractional, or not a number is discarded and the current page restored.

### Added
- `ui-input` now has `min` and `max` bindables, passed to the native input.

## [1.4.2]

### Fixed
- `ui-list` now supports keyboard navigation, typeahead, and selection of
  `undefined` options, keeping an active empty option distinct from no active row.
- List, popup, and menu selection events now preserve `undefined` values instead
  of converting them to `null`, allowing `ui-select` clear options to work by keyboard.
- Active list highlights now follow their values when virtualized rows are
  rebound or replaced, while preserving the hovered row for duplicate values.

## [1.4.1]

### Added
- Component configuration now exposes customizable accessibility labels for
  alerts, breadcrumbs, chips, floating actions, progress indicators, sliders,
  and toast regions, plus the default validation error message.
- Datepicker translations now cover the open button, month and year selectors,
  calendar navigation, and time fields, with English fallbacks for omitted labels.

### Changed
- Configure table loading, column-reset, and pagination labels through the
  `c.table` settings in `AureliaHeadlessConfiguration.customize()`; the corresponding
  per-table text bindables have been removed.
- Component configuration objects retain their identity while allowing their
  individual settings to be customized; datepicker translation members should
  be updated individually instead of replacing the translation object.

## [1.4.0]

### Added
- `ui-datepicker` now supports a `default-time` value in 24-hour `HH:mm`
  format for empty date-time fields, with a global configuration fallback.
  Existing values keep their time, date-only pickers ignore the option, and
  omitted or invalid defaults retain the current-time behavior.

## [1.3.11]

### Fixed
- Selecting a valueless or null `ui-select` option now clears the selected item
  and restores the placeholder instead of displaying the empty option as a
  selection.
- `ui-select` now keeps labels from keyed item collections after selection and
  floats inset labels when a label converter supplies text for an empty value.

## [1.3.10]

### Fixed
- `ui-select` now treats a static `<ui-list-item>` without a value (or bound to
  `undefined`) as its empty option, keeps its selection and displayed label in
  sync as the option renders or changes, and floats inset labels correctly.

## [1.3.9]

### Fixed
- Inset `ui-input` labels now follow the native input value after user edits,
  programmatic value writes, and `ui-inputmask` updates, so labels float and
  settle correctly even when no native input or change event is emitted.

## [1.3.8]

### Fixed
- `ui-combobox` now ignores superseded value-lookup continuations, so a pending
  asynchronous lookup cannot restore cleared text or overwrite newer filtering.
- Anchor elements enhanced with `ui-button` or `ui-icon-button` now reflect URLs
  assigned by Aurelia router attributes onto the host `href`, preserving normal
  link behavior such as copying or opening in a new tab.
- `ui-table` now applies bound initial sort directions and multi-sort order to
  column headers, and correctly reconciles table-managed sort state when cached
  columns detach and reattach without overwriting authored directions.

## [1.3.7]

### Added
- Added a comprehensive Vitest and jsdom component test suite, with `npm test`
  scripts, contributor guidance, and a required CI test step.

### Fixed
- Alert action slots now stay mounted while empty, allowing actions projected
  after initial render to be detected and displayed.
- `ui-combobox` now treats `null` as no selection and invalidates stale option
  lookups when its value is reset, preventing an old label from reappearing.
- `ui-tabs` now discovers projected tab view-models reliably and defers initial
  selection until their controllers have mounted.

## [1.3.6]

### Fixed
- `ui-select` now synchronizes its displayed selection for static
  `<ui-list-item>` options when the bound value is reset or changed externally,
  preventing a stale option from remaining visible.

## [1.3.5]

### Fixed
- Disabled interactive components now expose `aria-disabled="true"` instead of
  an empty ARIA value, ensuring assistive technologies receive a valid disabled
  state for buttons, selection controls, tabs, lists, and trees.

## [1.3.4]

### Fixed
- Alert and prompt dialog message text now uses the stronger `ink-700` colour,
  improving readability and contrast against the modal surface.

## [1.3.3]

### Fixed
- Declarative `ui-splitter` sizes are now coerced to numbers, so pointer and
  keyboard resizing starts from the configured pixel value instead of applying
  string arithmetic.

## [1.3.2]

### Fixed
- List-item and table-column drag ghosts now render in the browser top layer,
  keeping them visible above modal dialogs while preserving their authored
  styling.

## [1.3.1]

### Fixed
- Center the checkbox tick with grid alignment and a scalable SVG mask in normal
  and compact density. Preserve its 2px stroke to match the indeterminate bar.

## [1.3.0]

### Added
- `--color-accent` and `--color-accent-raised`: the brand colour used as a foreground
  rather than a fill - an outline and its label on the page background, and brand text on
  a card or tinted surface. The outlined button, outlined badge, primary chip, selected
  tab and segment, primary badge, sorted table column, breadcrumb hover and the
  datepicker's today marker read them instead of `--color-primary-600`/`700` directly.
  Both default to the matching ramp step, so a theme that only overrides the ramp renders
  exactly as before; set them when the brand fill and the brand foreground have to differ,
  which dark modes usually need.

## [1.2.6]

### Fixed
- `ui-checkbox` now renders a label that is projected as plain text. `@slotted`'s
  default query collects elements only, so `<ui-checkbox>Some label</ui-checkbox>`
  counted as unlabelled and the label element stayed hidden - it appeared only when
  the projection happened to contain an element as well.

## [1.2.5]

### Fixed
- The theme package's runtime tokens (`:root`, `:root[data-density="compact"]` and
  `:root[data-theme="dark"]`) now sit in Tailwind's `theme` cascade layer instead of
  being unlayered. An app's own unlayered `:root` overrides used to win only when the
  bundler happened to emit the app's CSS after the theme's; they now win by cascade
  layer, whatever the order. Note that a `:root` override now also applies in dark
  mode - override `:root[data-theme="dark"]` too for a mode-specific value.

## [1.2.4]

### Changed
- Updated build and lint dependencies, including Vite 8.3, Babel 8.0.6,
  TypeScript ESLint 8.70.1, and ESLint 10.11; removed the unused Sass
  dependency.
- Updated the demo app's Vite config to use `import.meta.dirname`, making it
  compatible with Vite's native config loader.

### Fixed
- `ui-select` and `ui-combobox` keyboard navigation now keeps the active option
  stationary while it remains visible, scrolling only when it crosses the top
  or bottom of the menu viewport.

## [1.2.3]

### Added
- **Optional datepicker time completion** — `ui-datepicker` can opt into
  `complete-time-on-blur`, which fills an omitted time with midnight when the
  date portion is valid.

## [1.2.2]

### Fixed
- Updated `ui-datepicker`'s default and demo Inputmask datetime formats for
  Inputmask 5.0.10's Unicode-style tokens (`M` for month and `m` for minute).

## [1.2.1]

### Added
- **Global table-column defaults** — `UiTableConfiguration` now provides
  `defaultSortable`, `defaultResizable`, `defaultMovable`, and
  `defaultHideable`, allowing apps to enable column behavior globally while
  individual columns can opt out with an explicit `="false"` attribute.

### Changed
- Updated the Aurelia peer baseline from `2.0.0-rc.1` to `2.0.0-rc.2` and
  refreshed runtime dependencies, including `date-fns` 4.4 and Inputmask
  5.0.10.

### Fixed
- Column resizing now persists the exact tracked width on pointer release,
  avoiding a final size shift caused by re-measuring table-layout geometry.

## [1.2.0]

### Added
- **`ui-table-column` `movable`** — dragging a movable header reorders the column.
  The table owns the permutation (cells have no backing array): it moves the DOM
  cells of every matching row and re-applies the order to rows the repeater
  renders later (paging, sorting). Only movable headers are drop anchors, so
  immovable edge columns (selection, actions) keep their place; rows with a
  different cell count (colspan summaries) keep their authored order. The order
  persists under `storage-key` alongside column widths, and the table emits a
  bubbling `column-reorder` CustomEvent (`IColumnReorderDetail`: `from`, `to`,
  resulting `order` keys).
- **`ui-table-column` `hideable`** — the header context menu lists hideable
  columns with visibility toggles. Hidden columns get `data-col-hidden` on every
  matching row's cell (`display: none` via the table's injected style, so the
  cells leave layout and the accessibility tree; bindings stay alive). The last
  visible column cannot be hidden. Emits a bubbling `column-visibility`
  CustomEvent (`IColumnVisibilityDetail`: `column`, `visible`, resulting
  `hidden` keys). A column authored with `default-hidden` starts hidden — stored
  user state overrides the default, and reset restores the authored defaults
  (the `hidden` section persists whenever it differs from them, including as an
  explicit empty array).

### Changed
- **`.ui-table` shrink-wraps its table** (`width: fit-content; max-width: 100%`):
  the card — and with it the pagination bar — follows the table's width as
  columns resize, instead of always filling the parent. Consumers wanting the
  old behavior can set `ui-table { width: 100%; }`.
- **Column state storage combined** (breaking for stored state): widths, order,
  and hidden columns persist as one `ui-table:<storage-key>` entry
  (`{ widths, order, hidden }`) instead of `ui-table:<storage-key>:columns`.
  Previously stored widths are ignored; there is no legacy migration.
- The table header context menu's reset action now restores column order and
  visibility as well as widths; the default `resetColumnsText` label changed
  from "Reset column widths" to "Reset columns".

## [1.1.9]

### Added
- **`ui-combobox` `open-on-focus`** (opt-in, default off) — opens the popup when
  the input gains focus; the default still waits for typing, ArrowDown/Up,
  Ctrl+Space, or the chevron.
- **`ui-combobox` `select-on-blur`** (opt-in) — leaving the field with a partly
  typed filter commits the first matching option (mdc-lookup parity).

### Fixed
- `ui-input` refreshes its inset-label float state when the value is set through
  the element API — a programmatic value write fires no input/change event, so
  the float previously went stale (e.g. a lookup setting its filter text).
- `ui-form` buttons in a form row now match the height of field controls
  (which are taller and reserve a subscript line), so they align.

## [1.1.8]

### Added
- **`as-element` list items** — a host such as
  `<a as-element="ui-list-item" load="...">` is now recognised by the list for
  hover, keyboard navigation and selection, and its resolved router `href` is
  reflected onto the host element (previously the router only assigned it to the
  view model, so anchor-based list items had no DOM `href` and were invisible to
  the list).

## [1.1.7]

### Added
- **Toast action button** — `UiToastOptions.action` (`{ label, handler }`)
  renders a button in the toast; activating it removes the toast and then runs
  the handler (via a `toast-action` event). Toast option types are now exported.
- **Table row hover** — table body rows highlight on hover.

### Fixed
- `ui-datepicker` accepts full ISO datetime values (e.g. `2023-01-01T00:00:00Z`)
  when `time` is off, using the calendar-date portion with no local-timezone
  shift, instead of rendering empty.
- `ui-input` refreshes its inset-label float state (`data-has-value`) on
  `ui-inputmask-change` — a masked programmatic value write fires no
  input/change event, so the label state no longer goes stale.
- `ui-inputmask` uses an options-only constructor when no mask is set.
- Textarea text no longer overflows the inset label.

## [1.1.6]

### Added
- **Motion tokens** — `--ui-duration-fast/base/slow` and
  `--ui-ease-standard/out/emphasized`; components reference them instead of
  hardcoded durations.
- **Elevation tokens** — `--ui-shadow-sm/md/lg/xl/2xl` with deeper dark-mode
  values; components consume them via `box-shadow: var(--ui-shadow-*)`.
- **Target-size guards** — a `::before` hit area keeps the checkbox and tree
  toggle ≥24px (WCAG 2.5.8) even at compact density.
- **Live WCAG contrast badges** in the demo theme builder (ink-on-card,
  ink-on-canvas, button-label), with AA/AAA pass/fail.
- `sideEffects: false` on the components package so consumers can tree-shake
  unused components.
- Generated API reference (typedoc) and this changelog.

### Changed
- **RTL** — non-field components now use logical properties
  (`margin-inline-*`, `padding-inline-*`, `text-start/end`, `ps-/pe-/ms-/me-`).
- Tightened public types (replaced `any`): `ui-list` `items` is now `unknown[]`,
  and the alert-service dialog generics default to `unknown` / `object`.

### Fixed
- Honor `prefers-reduced-motion` (transitions/animations reduced globally).
- Honor `prefers-reduced-transparency` (more-solid modal backdrops).
- Forced-colors / Windows High Contrast: focus rings and selected/checked
  states now expose a system-colour outline.
- Focus rings are keyboard-only (`:focus-visible` / `:has()`), no longer shown
  on mouse focus for non-text controls; the inset-label float still responds to
  any focus.

## [1.1.5]

### Added
- Theme builder in the demo app: single-seed brand ramp, Light/Dark/Custom
  mode, and a copyable `:root` export.

### Fixed
- `ui-chip` now respects density and radius tokens (`--ui-chip-*`).

---

Earlier history is available in the git log.
