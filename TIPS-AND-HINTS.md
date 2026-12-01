# Bullet Chart Pro — Tips & Hints (v1.6.1.0)

## New in 1.6.1.0

- **Buying Pro** — now turns Pro on with either plan of the offer.
- **Report theme follows your theme** — the bar takes the theme's first colour, the target its text colour, the forecast its second colour, the variance its good and bad colours; bands go from the background towards the secondary text.
- **Text in points** — Font size, legend size, panel title size and Minimum text size work like in the native visuals (9 / 9 / 10 / 7 pt by default). Below about 760 × 440 all text shrinks with the visual, never below Minimum text size.
- **Reference lines** — Line width (0.5–6), and Label position: on the line or in the legend (one entry per line, no strip above the rows).
- **Bold value and title font** — Labels → Bold value (on by default); Small multiples → Title font (default: the label font).
- **Tidier layout** — less space between bars and values, a forecast marker the size of the variance arrows, close reference labels that move apart.

**Updating from 1.6.0:** sizes are now points — a size you set by hand looks a third larger; lower it (e.g. 12 → 9). With Report theme the bar takes your theme's first colour.

## New in 1.6.0.0

- **Seven collection styles** — *Format → Style template → Template*: Report theme (default: colours and text follow the report theme), Boardroom, Ledger, Editorial, Signal, Aurora and Terrace, the same styles as the other TCViz visuals. All free. A style only fills what you have not set yourself; picking one replaces the colours any style defines. Boardroom and Aurora paint the background. Reports saved with a 1.5 template open with the closest style.
- **Sort** — *Format → Sort*: Data order (default), Actual, Target, Variance, Variance %, Category name; Descending. Free.
- **Accessibility card** — High contrast Automatic or On (black on white, also without the Windows theme), focus colour and width, minimum text size.
- **Conditional formatting (fx) on the Target marker**, as on the Actual bar. The rule is evaluated per category.
- **Layout and axis** — rows that fit the visual or a fixed row height, bar thickness, gridlines on/off, axis title.
- **Reference line labels** in their own strip above the rows; near the right edge the label goes to the left of the line.
- **Small multiples [Pro]** — automatic columns (0), space between panels, title size, colour, bold and alignment, panel background, border on/off and border colour.
- **Pro preview watermark** names the Pro features in use, centred, never covering the data.
- **IBCS Mode switch removed** from *General*; reports saved with it on open in the Signal style.

## Getting started

1. Drag a category (region, product, KPI name) into **Category**.
2. Drag your measure into **Actual (Real)**. The bullets render straight away.
3. Drag the goal into **Target**. Variance — absolute and % — is calculated by the visual. No DAX.
4. Qualitative bands (poor / OK / good) are on by default. Set their thresholds in **Format → Qualitative Bands**.
5. Pick a look in **Format → Style template** (or step 3 of the setup guide), and an order in **Format → Sort**.

## Field wells

| Well | Type | What it does |
|---|---|---|
| Category | Grouping | One bullet per value. Supports hierarchies and drilldown. |
| Actual (Real) | Measure | The bar. Respects the measure's format string. |
| Target | Measure | Vertical marker; drives the variance label and colour. |
| Forecast [Pro] | Measure | Marker for the expected end-of-period value (triangle; diamond in vertical). |
| Small Multiples By [Pro] | Grouping | One panel per value of this field. |
| Second target [Pro] | Measure | Hollow marker; legend and tooltip with its own variance. |
| Band 1 limit / Band 2 limit / Band maximum [Pro] | Measure | Per-row band thresholds from DAX. Band 3 runs to the data maximum if *Band maximum* is empty. |
| Tooltips | Measure | Up to 10 extra measures in the tooltip. |

## Free vs Pro

| | Free | Pro |
|---|---|---|
| Actual vs target, automatic variance (absolute + %) | ✓ | ✓ |
| Qualitative bands as % of the data maximum | ✓ | ✓ |
| Seven collection styles, sort | ✓ | ✓ |
| Colour per category and conditional formatting (fx) on the bar and the target | ✓ | ✓ |
| Reference lines, legend, axis title, gridlines, row height, tooltips, drilldown | ✓ | ✓ |
| Cross-filtering, bookmarks, keyboard, screen reader, Accessibility card | ✓ | ✓ |
| On-object formatting, setup guide, 12 languages | ✓ | ✓ |
| Small Multiples | — | ✓ |
| Forecast marker | — | ✓ |
| Vertical orientation | — | ✓ |
| Second target | — | ✓ |
| Bands from measures | — | ✓ |

- **Without a licence, while you are editing the report**, a Pro feature renders working under a
  *Pro preview* watermark that names it, and Power BI shows its own notice with the option to buy. In
  reading view, and wherever Power BI cannot check licences (Publish to Web, embedding, export), the
  free result is shown with no watermark — so a published report never uses a Pro feature you have not paid for.

## Format pane — quick reference

| Card | Settings |
|---|---|
| Style template | Template (Report theme, Boardroom, Ledger, Editorial, Signal, Aurora, Terrace), Setup guide |
| General | Orientation (Vertical is Pro) |
| Colors | Actual (**fx**), target (**fx**), second target (Pro), forecast, positive / negative variance, three band colours, one colour per category |
| Qualitative Bands | Show, band 1 and band 2 thresholds (% of the data maximum; rows with band measures use those) |
| Variance | Show label, show %, green / red threshold |
| Labels | Category, actual value, target value, bold value, font size and family |
| Sort | Sort bars by (Data order, Actual, Target, Variance, Variance %, Category name), Descending |
| Layout and axis | Row height (Fit to visual / Fixed), fixed row height, bar thickness % of row, category column width %, values panel width % (horizontal only), scale axis, gridlines, axis title and its text |
| Legend | Show, top or bottom, font size, font family, text colour |
| Reference Lines | Two lines: show, value, label, colour, width (0.5–6); label position (on the line / in the legend) |
| Small Multiples [Pro] | Enable, columns (0 = automatic), space between panels, synced scale, panel titles, title size, title font, title colour, bold title, title alignment, panel background, panel border, border colour |
| Accessibility | High contrast (Automatic / On), focus colour, focus width, minimum text size |

## Tips & best practices

- **Styles:** pick one in *Style template* for a page that matches your other TCViz visuals. A style only fills the colours you have not set; any colour you pick afterwards wins. *Report theme* goes back to the report's own colours.
- **Worst misses first:** *Sort → Variance %* with *Descending* off puts the biggest relative misses at the top; *Variance* sorts by the amount instead. In small multiples every panel is sorted the same way.
- **Row height:** *Fit to visual* (default) spreads the rows over the whole visual — great for a few rows in a dedicated tile. *Fixed* keeps every row at the same height (16–200 px) so several bullet charts on a page line up; if the rows do not fit, the visual scrolls.
- **Bar thickness:** *Bar thickness % of row* (default 44) — raise it for bolder bars, lower it to let the bands show around the bar. In vertical orientation it sets the column width.
- **Axis title:** *Layout and axis → Axis title* = On; leave the text empty to use the measure name, or write the unit ("€ thousands"). Turn *Gridlines* off for a cleaner look.
- **Colour by rule:** *Colors → Actual bar → fx* drives the bar colour from a measure — red below target,
  green above, for instance. The rule is evaluated per category; a colour you set by hand on a single
  category overrides the rule just for that one.
- **Rule on the target:** *Colors → Target marker → fx* colours each target by a rule — for example a different colour for targets that were revised.
- **Minimum text size:** *Accessibility → Minimum text size* (default 7 pt) — raise it for projected or printed reports; no text of the visual is drawn smaller.
- **High contrast On:** *Accessibility → High contrast = On* draws black on white even without the Windows contrast theme — handy for printing or a projector.
- **Variance threshold:** set it to 0 for a plain above/below target colour, or to a tolerance (e.g. -5) to only flag real misses.
- **Bands** are a percentage of the largest value in the data, not of the target. Use them for "how good is this", and the target marker for "did we hit it".
- **Reference lines** work well for a company-wide benchmark or last year's average; their labels sit above the rows, and in Small Multiples they appear in every panel — or set Label position = In the legend to list each line once and free the strip.
- **Small Multiples:** use **Sync scale** on to compare magnitudes across panels, off to compare shapes within each panel. *Columns* = 0 lets the visual choose.
- **Negative values** switch the scale to bipolar automatically, with a zero baseline.
- **Thresholds that differ per row** (one KPI tolerates 5%, another 20%): use bands from measures (Pro) instead of the percentage bands.
- **Target and stretch:** put the stretch goal or last year in *Second target*; the tooltip gives the variance against both.
- **Small tiles:** the values column keeps what fits for the whole column (value, then variance %, then the full variance, then the target). What does not fit is still in the tooltip.
- **Keyboard:** click the visual, then arrow keys move between bars, Enter selects, Escape clears.

## Troubleshooting

- **Rows look too thick / too thin** — with *Row height = Fit to visual* the rows share the whole height of the visual. Choose *Fixed* and set *Fixed row height (px)*, and adjust *Bar thickness % of row* (default 44).
- **My colours changed when I picked a style** — picking a style replaces the colours any style defines. Set your colours again by hand (they win over the style), or pick *Report theme* to follow the report theme.
- **The background turned dark** — Boardroom and Aurora paint the background. Pick a light style.
- **The IBCS switch is gone** — it was removed in 1.6. Reports saved with it on open in the Signal style; pick Signal for the closest look.
- **My 1.5 template is not in the list** — the six 1.5 templates were replaced by the collection styles; your report opens with the closest one (Contrast → Boardroom, IBCS style → Signal, the rest → Report theme).
- **The Power BI "Sort axis" menu does nothing** — it only works with *Sort bars by = Data order*.
- **The variance is missing in a small tile** — there is no room in the values column; hover over the bar, the tooltip has it. Widen the visual or set *Values panel width %*.
- **The setup guide is gone** — *Format → Style template → Setup guide* = On. It shows only while editing and in tiles of at least 360×220 px.
- **Band measures do nothing** — they are Pro; without a licence the bands stay as percentages (with a watermarked preview while editing).
- **The values on the right disappeared** — the visual is too narrow. The bar always keeps at least 40% of the width, so the values column hides first. Widen the visual or reduce *Category column width %*.
- **Small Multiples By does nothing** — Small Multiples is a Pro feature; without a licence Power BI shows its notice. With a licence, check *Enable small multiples* is on.
- **No forecast marker** — Forecast is Pro. With a licence, check the Forecast field is not blank for that category.
- **Vertical orientation shows horizontal bars** — vertical is Pro.
- **Second target not drawn** — it is Pro; with a licence, check the measure is not blank for that row.
- **Only part of the categories** — the visual receives up to 2,000 categories. Filter or aggregate larger lists.
- **The panel titles are unreadable** — the title sits on the panel border colour. Set *Small Multiples → Panel title colour* to something that contrasts with the border you chose. In high contrast mode it follows the theme automatically.
- **Panels scroll instead of fitting** — each panel needs room for its rows; on a short visual the chart scrolls rather than overlapping. Make the visual taller or use fewer categories per panel.
