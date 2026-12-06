---
name: publication-figures
description: Make a figure for a paper, thesis, poster or report that meets a journal's size, font, resolution and colour rules. Use when the user asks for a publication figure, a forest plot, Kaplan-Meier curve, ROC curve, funnel plot or Bland-Altman plot, or wants a chart resized or re-exported for a journal.
license: MIT
---

# Publication figures

A publication figure is judged on four things a chat chart ignores: its printed
size in millimetres, the printed size of its smallest text in points, the file
format and resolution the journal accepts, and whether every number on it can
be traced to its source. Work through these steps in order.

## 1. Pin down the data before drawing anything

- Draw only numbers the user gave, numbers computed earlier in this
  conversation (with the code shown), or values quoted from a cited paper.
- Never invent data. If the user wants an example, say so in the figure title
  ("illustrative data") and in your reply.
- Statistics are computed first and drawn second. Survival steps, ROC points,
  pooled estimates, confidence intervals, quartiles and limits of agreement come
  from an analysis (R or Python run in the sandbox, or the paper's own table),
  never from the drawing step.
- If a number is missing (for example a confidence interval for one study in a
  forest plot), ask for it or leave that element out and say what was left out.

## 2. Choose the chart from the question, not from habit

| The figure has to show | Use |
|---|---|
| Effect sizes with intervals across studies, plus a pooled estimate | forest plot |
| Time to an event in two or more groups | Kaplan-Meier curve, with the number at risk under it |
| How well a score separates two classes | ROC curve, with the AUC and its interval in the legend |
| Small-study effects or publication bias in a meta-analysis | funnel plot |
| Agreement between two measurement methods | Bland-Altman plot (not a correlation) |
| A distribution in a few groups | box plot, or points over a box when n is small |
| A few group means or counts | bar chart with error bars, and say what the bars are (SD, SE or 95% CI) |
| A trend over an ordered variable | line chart |
| A relationship between two continuous variables | scatter plot, with the fitted line and its equation only if it was fitted |
| A matrix (correlations, expression) | heatmap with a labelled colour bar; diverging scale only when 0 is meaningful |

Several related charts belong in one figure as panels a, b, c, not as separate
figures.

## 3. Size it for the venue

- Ask which journal or publisher the figure is for, unless it is already clear.
- One journal column is about 85 to 90 mm wide; a full page width is about 170
  to 183 mm. Use the venue's exact numbers when you have them.
- Text that prints smaller than about 5 to 6 pt is rejected by most journals.
  Set the font in points at the final printed size, not by eye on screen.
- Line art (graphs, plots) is best delivered as vector PDF or SVG. When a raster
  file is required, use the venue's stated resolution for the artwork type:
  usually 300 dpi for photos, 500 to 600 dpi for charts that mix images and
  text, and 1000 dpi or more for pure black-and-white line art.
- Use a colour-blind-safe palette (Okabe-Ito or Paul Tol), and make the figure
  readable in greyscale: vary line style or marker shape as well as colour.

## 4. Draw it with the best tool available

Pick the first that applies:

1. **Phở chat, figure artifact available:** create an artifact of type
   `figure` with one FigureSpec JSON object. The user can then change labels,
   size, font, palette and data in the form, pick a journal to resize and check
   the figure, and download SVG, PNG, PDF or TIFF.
2. **Research Tools MCP (`make_figure`):** pass the same FigureSpec plus the
   venue. It returns a preview, alt text and download links, and checks the
   result against the venue's stated rules.
3. **Custom figure in Python (`runPython`):** use `pho_style`:

   ```python
   import matplotlib.pyplot as plt
   import pho_style
   pho_style.use("nature", columns="single")   # size, font, palette
   fig, ax = plt.subplots()
   # ... plot with values computed above ...
   pho_style.panel_label(ax, "a")
   pho_style.save(fig, "figure1", artwork="combination")  # out/figure1.png, .pdf, .svg
   ```

   Pass `formats=("tif",)` when the journal wants TIFF.
4. **None of these:** write matplotlib or ggplot2 code that sets the figure size
   in inches from the millimetre width (mm / 25.4), sets every font size in
   points, embeds fonts (`pdf.fonttype: 42` in matplotlib), and saves without a
   tight bounding box so the size stays exact.

## 5. Check before handing it over

- Axis labels carry units in brackets; abbreviations match the text.
- Error bars, intervals and shaded bands are explained in the legend or caption.
- Panel letters match the order they are mentioned in the text.
- The alt text says what the figure shows and its main finding, in one or two
  sentences.
- Offer a caption draft: what is shown, the sample (n), what the error bars
  are, and the statistical test with its result, all taken from the analysis.
- Say which rules were checked and against which source, and that the user
  should re-read the journal's author guide before submission.
