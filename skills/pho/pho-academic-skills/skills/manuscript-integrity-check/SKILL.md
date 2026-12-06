---
name: manuscript-integrity-check
description: Check a manuscript before submission or resubmission. Do its references exist and match, is any cited paper retracted, do numbers agree between abstract, text and tables, and are the required declarations there? Ends with one PASS or FAIL table. Use before sending a paper to a journal, supervisor or co-authors.
license: MIT
---

# Manuscript integrity check

Journals reject, and later retract, papers for problems an author can find in an
hour: a reference that does not exist, a citation to a retracted paper, a
sample size that differs between abstract and table. This skill finds them
before an editor does. It does not judge the science; `peer-review-simulation`
does that.

Use when: a draft is complete, a revision is ready to resubmit, or a co-author
sends a version to sign off.
Not for: an outline or half-written draft (check references only), or judging
novelty and methods.

## 1. Get the whole manuscript

- With the Research Tools MCP server, call `read_document` on the file or link,
  with `question` set to "references, abstract, tables, declarations". Note any
  pages it reports as not read.
- Otherwise ask the user to paste the abstract, the results tables and the
  reference list. Say that the rest was not checked.

## 2. Run the checks

| # | Check | How |
|---|---|---|
| A | References exist and match | `audit_bib` for a .bib file, else `verify_references` with the list as written. Keep each status as returned. |
| B | No retracted or corrected sources | Already in the step A result (`retracted`, plus any correction notice). Call `check_retractions` only for DOIs that did not go through step A, such as those added in a revision. |
| C | Every in-text citation has a reference, and every reference is cited | Compare citation keys or numbers in the text with the list. |
| D | Numbers agree | List each key number (N per group, effect sizes, confidence intervals, p values, percentages) where it appears in abstract, text and tables. Flag any that differ. Recompute percentages from counts when both are given. |
| E | Figures and tables | Each is cited in the text, numbered in order, and its caption matches what it shows. |
| F | Declarations | Ethics approval and consent, trial or protocol registration, funding, conflicts of interest, data availability, author contributions, AI-use disclosure. Use `reporting-checklists` for the design-specific checklist. |

## 3. Label every item

Use only these labels. Do not write "probably fine" or "hard to verify".

| Label | Meaning |
|---|---|
| PASS | Checked and correct |
| FIX | Checked, wrong, and the correction is known (say it) |
| FAIL | Checked, and it cannot stand: fabricated or not-found reference, retracted source used as support, numbers that contradict each other |
| NOT CHECKED | The check could not run; give the reason (tool missing, page unread, no DOI) |

A reference that `verify_references` returns as `likely_fabricated` or
`not_found` is FAIL until the user supplies a source that resolves. `ambiguous`
is NOT CHECKED with the candidates listed. A retracted paper is FAIL when it is
cited as support, PASS when the text discusses the retraction itself.

## 4. Report

1. One line: PASS (no FAIL items), or FAIL with the count.
2. The table: check, item, label, evidence (tool result, page or table number),
   fix.
3. What was not checked, and what would let it be checked.

Do not edit the manuscript. Offer to apply the FIX items once the user agrees.

## If this fails

| Situation | Do |
|---|---|
| No reference list found | Ask for it; run C to F only |
| More than 200 references | Check in batches; report progress per batch |
| A tool returns an error or quota message | Mark those items NOT CHECKED with the message; continue the rest |
| Scanned PDF with unread pages | List the pages; ask for a text version or retry with `retry_unread` |

## Example

> **FAIL: 2 items.** A-14 "Nguyen 2021, Lancet" `not_found` (no match by title or
> DOI); D: abstract N=412, Table 1 N=421. FIX: A-3 year 2019→2020 (Crossref).
> NOT CHECKED: F (pages 18–19 unread).

## Anti-patterns

- Passing a reference because it "looks real" or the authors are known.
- Correcting a reference by retyping it instead of taking the record the tool found.
- Saying the manuscript "complies" with a journal; say what was checked against what.
