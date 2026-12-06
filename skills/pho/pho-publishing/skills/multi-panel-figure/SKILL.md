---
name: multi-panel-figure
description: Build one multi-panel figure that makes a single claim from the user's data, panel by panel, then critique the rendered figure and fix it before handing it over. Use when the user wants a main figure for a paper, thesis or report with panels a, b, c, or brings an existing multi-panel figure to improve. For one standalone chart, use publication-figures.
license: MIT
---

# Multi-panel figure

A good multi-panel figure argues one point: each panel is a piece of evidence
for it, in the order a reader needs. Build it from the claim outward, then
look at what you drew with a reviewer's eyes.

## 1. Write the claim (checkpoint)

Write the figure's claim in one sentence, as it would appear in the results
("Drug X lowers tumour volume in a dose-dependent way without weight loss").
Then list the evidence that claim needs, one line each. Each line becomes a
panel. Show the claim and the panel list to the user and wait for agreement.

Panels that support no part of the claim go to a supplementary figure.

## 2. Plan each panel

For each panel, note:

| Panel | Evidence it carries | Data source (file, columns) | Chart type | Shared axis with |
|---|---|---|---|---|

- Choose the chart type from what the panel must show (see the table in
  `publication-figures`). Show individual points whenever n is small; a bar
  of means hides the distribution.
- Statistics are computed before drawing, with code, and the test is named in
  the legend.
- The same group has the same colour, marker and order in every panel.
- Panels that compare the same quantity share the same axis range, or say
  clearly why not.

## 3. Lay it out

- Reading order follows the argument: left to right, top to bottom. Panel a is
  the setup or the main result, the last panel the control or the mechanism.
- Size the whole figure to the venue's column or page width first, then divide
  it. Fonts are set in points at that final size; the smallest text stays at
  or above the venue's minimum (often 5 to 7 pt).
- Panel letters sit in the same corner of every panel, in the same style.
- One legend for the whole figure when the groups repeat, not one per panel.
- Use `pho_style` in Python where it is available (`pho_style.use(...)`,
  `pho_style.panel_label(...)`, `pho_style.save(...)`).

## 4. Critique the render, then fix

Render the figure and look at the image itself, not the code. Check:

- Can a reader state the claim from the figure and its title alone?
- Is any text cut, overlapping, or smaller than the minimum?
- Do colours stay distinguishable in greyscale and for colour-blind readers?
- Does every axis have a label with units? Is every error bar defined?
- Is any panel empty-looking, crowded, or carrying a number not in the data?

Fix what you find and render again. Do at most two rounds, then report what
was changed and anything left for the user to decide.

## 5. Hand over

Deliver the figure files (vector PDF or SVG, plus the raster the venue wants),
the code that drew it, a legend draft (what each panel shows, n, what error
bars are, tests and results taken from the analysis) and alt text in one or
two sentences.

## Anti-patterns

- Starting from the available plots and looking for a story afterwards.
- A different colour for the same group in two panels.
- Re-computing statistics inside the plotting code without showing them.
- Declaring the figure done without looking at the rendered image.
