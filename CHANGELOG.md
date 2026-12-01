# Changelog — Bullet Chart Pro

All notable changes to this project are documented here.  
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).  
Versioning follows `MAJOR.MINOR.PATCH.BUILD`.

---

## [1.6.1.0] — 2026-12-01

### Fixed
- **Buying Pro did not turn Pro on.** The visual checked for the plan `bullet-chart-pro-tcviz` while the offer sold
  the plan `bullet-chart-pro`, so a buyer stayed on the free tier. Both plans now unlock Pro.

### Added
- **Reference line width.** *Reference lines → Line 1 / Line 2 — Width* (0.5–6, default 1.5); it was fixed at 1.5.
  The dashes grow with the line so a thick line still reads as dashed.
- **Bold value.** *Labels → Bold value* (on by default, as before): the actual value no longer has to be bold.
- **Reference line labels in the legend.** *Reference lines → Label position*: *On the line* (the default, as before) or
  *In the legend*, which adds each line to the legend with its dashed colour and its label (or its value) and frees
  the strip above the rows; in small multiples the label is no longer repeated in every panel.
- **Small multiples title font.** *Small multiples → Title font*; until you choose one, titles use the label font
  (and the style's font), as before.

### Fixed (also)
- **Small multiples: the reference line label covered the first bar** of every panel. Each panel now keeps a thin
  strip under its title for the labels, as the single chart does.

- **Space between the bars and the values.** The horizontal scale ended 10 % past the largest value, so there was a
  wide gap before the values; it now leaves 3 %, just room for the target and forecast markers (vertical keeps 10 %,
  the values sit above the bars). The values column is sized from the real text width instead of an estimate per
  letter, so there is no spare room after the variance.
- **The forecast marker follows the text size**, the same size as the ▲▼ of the variance (it was a fixed 10 px and
  looked twice as big with small text); also in the legend and the vertical diamond.
- **Two reference line labels close together overlapped.** The left one now goes to the left of its line.

### Changed
- **Report theme takes the colours of your report theme.** The bar is the theme's first data colour, the target
  the text colour, the forecast its second colour, the variance its good and bad colours, and the bands go from the
  background towards the secondary text. Before, Report theme kept a fixed blue bar and black target. Colours you set
  yourself still win.
- **One floor for text: *Minimum text size*.** Axis numbers no longer stop at a fixed 9 px and a vertical value that
  does not fit no longer stops at 8 px: lower *Minimum text size* (6–24 pt) and they can go down to it.
- **Text shrinks with the visual.** Below about 760 × 440 every text (labels, values, legend, small multiple titles)
  scales down with the visual, to 60 % at most and never below *Minimum text size*. Above that size nothing changes.
- **Text sizes are in points, like the native visuals.** Labels, legend, small multiple titles and *Minimum text size*
  are read in pt (they were px), so the same number gives the same size as in any other visual of the report.
  Defaults: 9 pt for labels and legend, 10 pt for small multiple titles, 7 pt minimum. A size you set by hand looks a
  third larger than before. Reports saved with the 1.5 *Compact* template keep their small labels and legend.
- The default font is the one Power BI uses (Segoe UI, with its web font in the service and on Mac).

## [1.6.0.0] — 2026-11

### Added
- **Collection styles.** Format → Style template → *Template*: *Report theme* (the default:
  colours and text follow the report theme) plus Boardroom, Ledger, Editorial, Signal, Aurora and
  Terrace — the same seven styles as the other TCViz visuals (Box & Whisker, Radar, Treemap, Line
  Chart). All free. A style only fills what you have not set yourself; picking a style replaces
  the colours any style defines (bar, target, second target, forecast, variance colours, bands,
  legend text, small-multiple panel colours, focus colour; Ledger and Editorial also set a serif
  font). The dark styles (Boardroom, Aurora) paint the background of the visual. Step 3 of the
  setup guide shows the seven styles with thumbnails.
- **Conditional formatting (fx) on the Target marker** (Format → Colors), as on the Actual bar.
  The rule is evaluated per category.
- **Accessibility card.** *High contrast*: Automatic (follows the Windows contrast theme) or On
  (black on white, also without the Windows theme); *Focus color* and *Focus width* of the
  keyboard focus; *Minimum text size* [6] — no text of the visual is drawn smaller (labels,
  legend, axis, reference-line labels, panel titles).
- **Sort card (free).** *Sort bars by*: Data order (default; the Power BI *Sort axis* menu still
  works), Actual, Target, Variance, Variance %, Category name; *Descending*. Rows without a value
  go last. In small multiples each panel is sorted the same way.
- **Layout and axis** (the former *Layout* card): *Row height* — *Fit to visual* (default) or
  *Fixed* with *Fixed row height (px)* (16–200, default 40; if the rows do not fit, the visual
  scrolls); *Bar thickness % of row (10-90)* [44, the previous look; in vertical orientation it
  sets the column width]; *Gridlines* [On]; *Axis title* [Off] and *Axis title text* (empty = the
  measure name).
- **Small multiples [Pro]: the nine common options of the TCViz collection** — Columns
  (0 = automatic), Space between panels, Title size, Panel title color, Bold title, Title
  alignment (Left, Center; default Center as in 1.5), Panel background color, Panel border
  (on/off) and Panel border color — next to Enable small multiples, Sync scale across panels and
  Show panel titles. The defaults keep the 1.5 look.
- **On-object:** the axis offers *Show scale axis*, *Gridlines* and *Axis title* toggles; the
  small-multiple titles offer *Panel border*.

### Changed
- **The 1.5 style templates are replaced by the collection styles.** Reports saved with a 1.5
  template open with the closest style: Clean, Minimal, Soft and Compact → Report theme (Minimal
  keeps the scale axis off, Compact keeps its 9 px labels and 8 px legend); Contrast → Boardroom;
  IBCS style → Signal.
- **The *IBCS Mode* switch is removed** from Format → General, which now only has *Orientation*.
  A report saved with that switch on and no template chosen opens in the Signal style.
- **Rows fill the visual.** With *Fit to visual* the rows share the whole height of the visual;
  before 1.6 they were capped at 72 px and left empty space below.
- **Reference line labels** sit in their own strip above the rows instead of being pressed
  against the top edge; near the right edge the label goes to the left of the line; their size
  follows the axis text. In small multiples they stay inside each panel.
- **A fixed colour chosen next to *fx*** (Actual bar, Target marker) is stored once for the
  whole visual. The per-category colours of the bar are still below.
- **Pro preview watermark** is the common TCViz watermark: *Pro preview* plus the names of the
  Pro features the report is using, centred, never covering the data.
- New texts translated into the 12 languages.
- Free/Pro unchanged: Pro is small multiples, forecast, vertical orientation, bands from measures
  and the second target. Styles, sort, accessibility, axis title and row height are free.

---

## [1.5.0.0] — 2026-10

### Added
- **Second target [Pro].** New *Second target [Pro]* field well: a hollow marker next to the
  main target, for a stretch goal, last year or a forecast commitment. It appears in the legend
  and in the tooltip with its own variance (*Variance vs* followed by the measure name, absolute and %).
  Colour in Format → Colors → *Second target marker (Pro)*.
- **Bands from measures [Pro].** New *Band 1 limit [Pro]*, *Band 2 limit [Pro]* and
  *Band maximum [Pro]* wells: each row draws its own qualitative bands from thresholds you
  calculate in DAX (e.g. `SUM(T[Target]) * 0.9`). The limits are listed in the tooltip. Without
  these fields the bands are percentages of the data maximum, exactly as in Free.
- **Setup guide inside the visual** (edit mode only; not shown in tiles smaller than 360×220 px).
  Step 1 checks the fields, step 2 lets you try Pro on your own data (a *Try* button for vertical
  bars; for the rest it names the well to use and ticks it once filled), step 3 picks a style.
  Close it with ✕ or *Finish*; reopen it in Format → Style template → *Setup guide*.
- **Style templates.** Format → Style template → *Template*: Clean (the usual look), Minimal,
  Contrast, Soft, Compact and IBCS style. Picking one replaces the settings that template
  defines; everything else stays as you set it. *IBCS style* is a monochrome style inspired by
  IBCS notation, not a claim of compliance with the standard.
- **New start screen** in three sizes, with links to the guide, the product page on tcviz.com
  and the video. Links open only when clicked, through Power BI (`host.launchUrl`).
- **On-object formatting.** Bar, target, second target, forecast, bands, labels, variance,
  legend, axis, reference lines and panel titles can be selected on the canvas and formatted
  from the on-object menu, with shortcuts to their card. In Desktop the first click selects the
  visual and the second selects the element.
- **Legend font, size and colour** of its own (Format → Legend).
- **12 languages:** English, Spanish, Portuguese (Brazil), Portuguese (Portugal), French,
  German, Italian, Dutch, Polish, Japanese, Chinese (Simplified) and Korean — format pane and
  the visual's own texts. Previously English only.

### Changed
- **Number formats** come from the model, including **dynamic format strings**, and are
  rendered in the report language (decimal and thousands separators). The variance % follows
  the report language too.
- **Selection:** clicking a bar dims the others, also when the selection is restored by a
  bookmark. Ctrl+click adds or removes bars.
- **Format pane migrated to `getFormattingModel`**, with the same objects and properties: saved
  reports keep their settings.
- Free/Pro: Pro is small multiples, forecast, vertical orientation, second target and bands
  from measures. Everything else is free. The watermarked Pro preview (edit mode only) works as
  in 1.4.

### Fixed
- **Vertical:** the font size was capped at 10/11 px and the value axis was drawn outside the
  canvas.
- ***Values panel width %* was ignored.** It is now applied when you set it; otherwise the
  width is still calculated from the text. In vertical orientation the two width settings are
  not offered.
- **Small multiples overflowed the visual.** Rows shrink down to 16 px so the panels fit, and
  the legend stays visible.
- **Small tiles:** the values column decides once for the whole column what fits (value,
  variance %, full variance, target), long category names end in “…”, axis labels no longer
  overlap and the legend fits. Whatever is dropped is still in the tooltip.
- **Interactions turned off by Power BI are respected**: clicks and keys no longer select or
  filter when the host disallows them (`allowInteractions` is now read from `hostCapabilities`;
  the old `host.allowInteractions` was almost always undefined).
- **Rendering events 1:1:** exactly one `renderingStarted` and one `renderingFinished` /
  `renderingFailed` per `update()`; internal repaints raise none.
- The 1.4 package did not include the stylesheet.
- **Screen readers** read each row in full: category, actual, target, variance and second
  target, with their formats.

---

## [1.4.0.0] — 2026-09-20

### Added
- **Conditional formatting on the bar colour.** Format pane → Colors → *Actual bar* now has
  the *fx* button: the bar colour can be driven by a rule over the Actual measure instead of
  picking a colour per category. The rule is defined once for the whole series (one *fx*, not
  one per category) and applies to every bar; a colour set by hand on a category overrides the
  rule for that category, so the general rule and the exceptions coexist. The per-category
  pickers keep working exactly as before. Free tier.
- **Panel title colour** for Small Multiples. The title is drawn on top of the panel border
  colour, which the user can already change, while the title text was hard-coded to `#333`:
  a dark border made the title unreadable with no way to fix it. In high contrast the title
  now follows the theme foreground.

## [1.3.2.0] — 2026-09-20

### Added
- **Pro preview while editing.** Without a licence, in edit mode, the Pro features
  (Small Multiples, the Forecast marker and vertical orientation) now render working under a
  "Pro preview" watermark, as Microsoft's publishing guidelines allow for paid features.
  In reading view, before the licence resolves, or where Power BI cannot check licences
  (Publish to Web, embedding, export), the free result is shown with no watermark.
- `build-test.js --free` already existed; it is the only mode that shows the preview,
  the watermark and the purchase notices.

### Certification
- `npm audit`: **0 vulnerabilities** (was 9 high + 10 moderate). Fixed with `npm audit fix`
  plus an `overrides` entry pinning `uuid` to ^11.1.1 — `npm audit fix --force` would have
  downgraded `powerbi-visuals-tools` to 1.7.2.
- **ESLint wired up as certification requires**: `eslint-plugin-powerbi-visuals` installed,
  `eslint.config.mjs` added, and the `"eslint": "npx eslint . --ext .js,.jsx,.ts,.tsx"`
  script. Returns no errors.
- **Localization now actually works.** `stringResources` was declared as `{}` and no entry
  carried a `displayNameKey`, so the 57 strings already written in `resources.resjson` were
  dead weight. All 55 entries (6 data roles, 9 objects, 40 properties) now carry their key,
  the resource file is declared, and the visual calls `createLocalizationManager()` for its
  runtime notice text.
- `pbiviz package --certification-audit` reports no unsafe `fetch`, `XMLHttpRequest` or
  `eval` calls.

### Fixed
- **Only one purchase notice reached the user.** `notifyLicenseRequired` and
  `notifyFeatureBlocked` were called back to back, and Power BI shows a single notification
  at a time, so the second replaced the first. The previous notice is now cleared first, the
  banner names only the newly activated features, and the persistent Upgrade bar follows once
  the banner ends (~10.5 s). Pattern verified in Risk Matrix Pro in the Power BI service.
- Turning a Pro feature off no longer re-triggers a banner.

---

## [1.3.1.0] — 2026-09-14

### Fixed
- **A paying customer could stay on Free.** `getAvailableServicePlans()` returns each plan's
  `spIdentifier` as the full Partner Center **Service ID** (`publisher.offer.plan`), as the licensing API
  documentation states. The visual compared it with the bare plan ID `bullet-chart-pro-tcviz`, which never
  matches the full Service ID. It now accepts a Service ID ending in `.bullet-chart-pro-tcviz`, and the bare
  plan ID as well.

---

## [1.3.0.0] — 2026-09-14

### Changed
- **Forecast marker is a Pro feature**, as the Terms of Use already stated. In 1.2.0.0 the marker was drawn
  for every user; it is now drawn — and included in tooltips, legend and scale — only with an active licence.
- **Vertical orientation is a Pro feature**, as the Terms of Use already stated. Without a licence the chart
  renders horizontally; the format pane keeps the chosen value and Power BI shows its licence notice.
- **Free users can see what Pro offers.** The *Small Multiples [Pro]* card is visible in the format pane for
  everyone. Previously it was hidden without a licence, so the only Pro feature could not be discovered.
- **Small Multiples split as soon as a field is added** to *Small Multiples By*. "Enable small multiples"
  now defaults to on; before, a licensed user had to find and switch it on or nothing happened.

### Added
- **Power BI's own purchase notifications.** When a Free user adds a field to *Small Multiples By* or
  *Forecast*, or switches small multiples on, the visual calls `notifyFeatureBlocked` and
  `notifyLicenseRequired`, which carry the purchase path. They fire only once the licence is resolved, and
  are cleared as soon as it resolves to Pro or the Pro fields are removed.
- `build-test.js` to produce test builds (`_test` Pro, `_testfree` Free) without editing the source by hand.

### Fixed
- **A licence in the `Warning` state was treated as Free.** Warning is the grace period of a failed payment;
  the customer has paid and now keeps Pro through it.
- **Publish to Web, embedding and export no longer ask anyone to buy.** `isLicenseUnsupportedEnv` and
  `isLicenseInfoAvailable` are honoured: where the licence cannot be read, the free experience renders
  without purchase prompts.
- **Bars disappeared when the visual was narrow.** The values column is sized in pixels from the longest
  label, so on a narrow visual the category and values columns took the whole width. The bar now keeps at
  least 40% of the width: the values column shrinks first, then hides, then the category column shrinks.
- **Small Multiples panels overlapped each other and the legend** when the visual was short. Panel height
  came only from dividing the viewport, while rows never go below 28 px. Each panel is now at least as tall
  as its rows (the visual scrolls instead), and panels narrower than 220 px reduce the column count.
- **Removed `supportsOnObjectFormatting`** from capabilities: it was declared but not implemented.

### Documentation
- Corrected the 1.2.0.0 entry below: per-category bar colour is a colour picker per category, not
  rule-based (fx) conditional formatting, and `supportsConditionalFormatting` / `supportsBookmarkActions`
  were never declared in `capabilities.json` (neither is a valid capability flag).

---

## [1.2.0.0] — 2026-07-27

### Added
- **Small Multiples / Trellis** (Pro): split any field into side-by-side panels with independent or synchronized scales
- **Reference Lines**: up to 2 configurable vertical reference lines with custom labels and colors
- **Negative value support**: bipolar scale with automatic zero-baseline when data contains negative values
- **Keyboard navigation**: Arrow keys cycle through bars; Enter selects; Escape clears — full `supportsKeyboardFocus` compliance
- **High Contrast mode**: all colors derived from `host.colorPalette` when HC is active (axis, legend, labels, bands)
- **Trellis panel colors**: configurable panel background and border colors
- **Conditional Formatting**: per-category `actualColor` override via the format pane "fx" button
- **Dynamic Format Strings**: actual, target and forecast values respect the measure's format string (supports Calculation Groups)
- **Bookmark support**: selection state is persisted and restored via `supportsBookmarkActions`
- **Report Tooltips**: canvas tooltip support declared in capabilities (`tooltips.supportedTypes.canvas: true`)
- **`supportsConditionalFormatting: true`** and **`supportsBookmarkActions: true`** declared in capabilities

### Improved
- Band thresholds now relative to data max (not padded domain) — bands align correctly with actual values
- Trellis panel title height increased for better readability
- Values column width auto-calculated from the longest formatted number — no manual tuning needed
- Legend correctly offsets trellis panels so it never overlaps content
- Reference lines propagate to all trellis panels in absolute SVG coordinates

### Fixed
- `checkLicense()` async no longer overrides `isPro` in test builds
- `drillLabel` only shown when user has actively drilled into a hierarchy (not on initial load)
- Trellis CF colors now propagate to all panels via canonical row index
- `actualColor` from "Recent colors" picker no longer renders as white (empty string guard)

---

## [1.1.0.0] — 2026-06-15

### Added
- **Tooltips**: standard Power BI tooltip service with actual, target, forecast and variance fields
- **Drilldown**: category role supports hierarchy drill-navigation (`drilldown.roles: ["category"]`)
- **Legend**: shows Actual, Target, Forecast and Bands items; positions top or bottom
- **Axis / Scale**: auto-scaled horizontal tick marks with formatted labels
- **Scroll**: vertical scroll indicator when categories overflow the viewport
- **Sorting**: `sorting.default` declared so Power BI's sort controls work natively
- **Target value label**: optional display of target value in the right panel
- **Font family**: exposed in format pane (was hardcoded previously)

### Fixed
- `showTargetValue` setting was dead code — wired to actual rendering
- `fontFamily` missing from format pane enumeration

---

## [1.0.0.0] — 2026-05-01

### Initial release
- Horizontal and vertical bullet chart orientations
- Actual vs Target comparison with automatic variance (no DAX required)
- Variance label: absolute value + percentage, color-coded green/red
- Qualitative performance bands (3 zones: poor / satisfactory / good)
- IBCS mode, a monochrome style inspired by IBCS notation
- Conditional formatting per category for bar color
- `supportsHighlight`, `supportsSynchronizingFilterState`, `supportsLandingPage`, `supportsKeyboardFocus`, `supportsMultiVisualSelection` declared
- Rendering events: `renderingStarted / renderingFinished / renderingFailed`
- Free / Pro tier via `IVisualLicenseManager`
