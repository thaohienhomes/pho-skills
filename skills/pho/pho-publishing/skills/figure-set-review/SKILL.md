---
name: figure-set-review
description: Review all the figures of a manuscript against its text the way a handling editor would - does each claim have a figure, does each figure support a claim, is Figure 1 the right opener, what to move, merge or cut. Use when the user has a draft with its figures, asks whether their figures tell the story, or wants to know what a reviewer will say about them.
license: MIT
---

# Figure set review

Editors and reviewers often read the abstract and then the figures before the
text. This skill checks whether the figures alone carry the paper's argument,
and proposes a better set when they do not. It does not redraw anything until
the user agrees.

## 1. Map claims to figures

From the abstract and results, list the paper's claims (usually three to six).
Then build the map:

| Claim (quoted or paraphrased with location) | Figure and panel that shows it | Strength |
|---|---|---|

Strength is one of: **shown** (the panel shows it directly), **partial** (it
shows something related, or only part), **missing** (no figure shows it), or
**text only by design** (fine for a minor point).

Then list the reverse: panels that support no claim in the text.

## 2. Judge the sequence

- Figure 1 should let a reader grasp the question and the main finding. A
  methods schematic is a fair Figure 1 only when the method is the paper's
  contribution.
- The order of figures should follow the order of claims in the results.
- The main claim from the abstract should appear in a main figure, not only
  in the supplement.

## 3. Check each figure

For every figure, note issues from this list, with the panel:

- Continuous data shown as bars of means only; show the individual points
  or the distribution when n is small.
- Missing n, undefined error bars, or a test named in the text but not in the
  legend.
- Axis without units, truncated axes that exaggerate an effect, or panels
  comparing the same quantity on different scales without saying so.
- Colours that fail in greyscale or for colour-blind readers; the same group
  in different colours across figures.
- Text smaller than the venue's minimum at printed size; crowded panels.
- Images (blots, micrographs) without scale bars or with signs of
  inappropriate editing (spliced lanes without a dividing line); flag these
  for the authors to check, never accuse.
- Numbers in the figure that disagree with the text or tables (check with
  `manuscript-integrity-check` when it is available).

## 4. Propose the set

Give a short proposal: the new order, panels to merge, panels to move to the
supplement, and the figure that is missing for a claim marked **missing**,
with what it should show. Rank changes by how much they help the argument.

## 5. Report (checkpoint)

Report the claim map, the per-figure issues and the proposal. Ask the user
which changes to make before rebuilding any figure. To rebuild, use
`multi-panel-figure` for a main figure and `publication-figures` for a single
chart.

Say what was not checked: figures given only as captions, images too small to
read, or supplementary files not provided.

## Anti-patterns

- Rewriting the paper's claims to fit the figures they have.
- Style comments on every panel while missing that the main claim has no figure.
- Judging image integrity as misconduct; it is a flag for the authors.
