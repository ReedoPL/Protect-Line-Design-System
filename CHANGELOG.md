# Changelog — app layer

Changes to the app layer (`DESIGN.md` §10): the tokens, `components/app-components.css`,
the generated files and the checks. The marketing kit (sections 1–9) is not versioned here.

A release is a tag, `app-layer-vMAJOR.MINOR.PATCH`. A renamed or removed token or class, or
a colour that changes what people see, is a major version; a new token, class or component
is a minor one. See `DESIGN.md` §10.14.

## 1.0.0 — unreleased

The first release: the app layer as it runs in production in gui2, the Protect Line AI
platform's admin app, with what a few months of use there showed was missing or wrong.

### The layer

- Semantic colour tokens for light and dark, status colours, a compact type scale, JetBrains
  Mono for figures, and a colour-blind-checked chart palette (§10.2–10.7). Tokens are W3C
  Design Tokens JSON, generated into CSS, a Tailwind v4 theme and a resolved JSON file.
- Components: buttons, fields, choices, data table, tabs, pills and badges, alerts, toasts,
  progress, skeleton, empty state, dialog, chat (§10.8).
- Three dependency-free checks: generated files current, WCAG contrast in both modes,
  colour-blind separation of the chart palette (§10.11).

### Added after use in gui2

- **Page layout** (§10.12): `.pl-page`, `.pl-page-bleed`, `.pl-page-header`, `.pl-page-tabs`,
  `.pl-page-body`, `.pl-two-col`,
  with tokens for the two breakpoints, the content, side-column and dialog widths, and four
  stacking layers. `preview/app-layout.html`.
- **`.pl-segmented`**: a segmented control. gui2 had built two that had drifted apart.
- **`.pl-link`**: a button that reads as a link.
- **`.pl-avatar`**: a person's circle, the same in the menu and in chat.
- **`.pl-text-page-title`** (28/36): a page's own name. `.pl-text-title` (20/28) is now for a
  page titled with a record's name, which is how gui2 had come to use the two sizes.
- **`.pl-dialog--lg`** (720px) and **`--xl`** (880px).
- **`tokens/shadcn.css`**: shadcn/ui's variable names mapped onto the app layer.
- **Icons** (§10.13): Lucide, and the sizes to use it at.
- **Ownership and versions** (§10.14), this changelog, and a workflow that runs the checks
  on every pull request.
- `build-tokens.js --check` now fails when the component CSS reads a custom property that
  is not a token.
- **`.pl-table td.is-wrap`**: a cell that wraps, between 8rem and 22rem wide. From iLearn3.
- **`--app-switch-off`**: the off track of `.pl-switch`, the strong border in light mode and
  one step lighter in dark. From iLearn3.
- **`.pl-tabs--scroll`**: a tab row that stays on one line and scrolls sideways (see Changed).
- **`.pl-sr-only`**: text a screen reader reads and the page does not show. All three apps had
  their own (`app-sr-only`, `visually-hidden`, Tailwind's `sr-only`). For the shared React parts.
- **`.pl-label-row`**: a field's label with something beside it, such as an information button.
  From iLearn3.
- **`.pl-field__live`**: the polite live region a field's error is written into, always in the
  page so the error is announced when it arrives; empty, it takes no room. From iLearn3.
- **`.pl-choice-group`**: checkboxes or radios under one question, a fieldset with its legend.
  From iLearn3.
- **A pill with an icon**: an inline `<svg>` first in a `.pl-pill` takes the place of the dot,
  so a state is a shape as well as a word. From Access.
- **`.pl-alert__actions`**: buttons that act on an alert, such as "Try again", under its body.
  From Access's error alert.
- **`body[data-scroll-locked]`**: the page does not scroll while a modal dialog is open. The rule
  Radix injects as a `<style>`, written out, so it holds under a Content-Security-Policy that
  forbids inline styles (Access's). Without Radix's scrollbar padding, the page may shift by a
  scrollbar's width while the dialog is open. For the shared React parts' Dialog.
- **`.pl-toasts`** and **`.pl-toasts__list`**: where toasts appear, bottom right, under a modal
  dialog's scrim; an assertive list for danger and a polite one for the rest. From iLearn3.
- **`.pl-dialog__footer .pl-hint`**: why a dialog's confirm cannot be pressed yet, at the start of
  its footer. From gui2.
- **`.pl-loading`**: a loading status's placeholder shapes, stacked a little apart. From Access.
- **`.pl-empty__icon`**: an icon in a disc of the info tint, in place of an empty state's art.
  From Access.
- **`.pl-segmented > button[aria-selected="true"]`**: the segmented row also draws a second level
  of tabs, `role="tab"` buttons in a `role="tablist"`, the chosen one as for `aria-pressed`. In
  place of iLearn3's local `pl-segtab`.
- **`.pl-table-scroll-wrap`** and **`.pl-table-scroll__hint`**: while a table is wider than its
  frame, an edge fades in on each side with more columns (the text colour at 16% opacity) and a
  hint under it says so in words; the scroller's focus ring is drawn inside it. `.pl-table-scroll`
  is now positioned, so a visually hidden label in a scrolled table cannot widen the page. From
  Access.
- **`.pl-table tbody th`**: a row header names its row to a screen reader and looks like any
  other cell.
- **`.pl-pager`**: Previous and Next in a table's foot. From gui2 and iLearn3.

### Fixed

- In a scrolling tab row (`.pl-tabs--scroll`) the focus ring lost its top, bottom and outer side,
  and the selected tab's bar lost a pixel, because the row clips what sticks out of it. In that
  row the ring is now drawn inside the tab, each tab has `--spacing-xsm` at each side, and the
  bar sits inside the row. Found by a browser check of the shared React Tabs (STD-13).
- A dialog taller than the window was cut off top and bottom. It now keeps its title and
  buttons in view and scrolls its body.
- A table in a chat reply had a 1.2:1 grid that could not be seen. It now has a full grid in
  the strong border, 3:1 or better in both modes.
- The user's chat avatar was info blue, a status colour. It is now the same fair-pink circle
  as `.pl-avatar`.
- A wide table in a chat reply set the width of the whole message, which ran off the side
  of a phone. The table now scrolls inside the message, as its comment always said it did.
- `.pl-scrim` now sets its own layer (`--app-layer-overlay`).
- Under reduced motion `.pl-spinner` still turned, only slower (2.4s a turn), which is motion that
  repeats. It now stops and shows a still ring; the control or page carries the busy state in words
  (TECH-83). From iLearn3.
- An alert with no icon kept an empty first column; its title and body now span the alert.
  From iLearn3.
- A bare link inside an alert was 4.45:1 on the danger and 4.49:1 on the warning background in
  dark mode. Links in an alert now take the alert's text colour, underlined: 11:1 or better on
  every tone in both modes. From iLearn3.
- A switch that was off on a selected row in dark mode was 2.68:1 against the row, under the 3:1
  a control needs. It is now 5.26:1 (`--app-switch-off`). Light mode is unchanged. From iLearn3.

### Changed — check when moving up from a commit before this release

- **Tabs wrap instead of scrolling.** A `.pl-tabs` row too long for its width now wraps onto a
  second line, so no tab is hidden behind a scroll with no scrollbar. An app that wants the
  old single scrolling line adds `.pl-tabs--scroll` and keeps the selected tab in view. From
  iLearn3; the scroll option is for gui2.
- **Fonts are a separate file.** `app-tokens.css` no longer imports Google Fonts. Link
  `app-fonts.css` as well, or host the fonts in the app. An app that stripped the import
  when copying the file (gui2 did) can stop doing so.
- A reply table's header cells keep the sunken tone. gui2's local fix used the selected tone,
  where the grid line is 2.68:1 in dark mode.
