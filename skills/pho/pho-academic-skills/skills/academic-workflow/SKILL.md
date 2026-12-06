---
name: academic-workflow
description: Pick the right academic skill for where a manuscript is (question, literature, analysis, draft, submission, reviews) and hand the output of one step to the next. Use when a researcher asks for help with a paper and the step is unclear, or wants to go from a draft to a submission-ready manuscript.
license: MIT
---

# Academic workflow

A paper moves through steps, and each step has a skill. This skill chooses the
step, says what the next step needs, and holds the three rules every academic
skill in this set follows.

## Three rules for every step

1. **No invented sources.** Cite only papers a tool returned or the user gave
   you, and only after `verify_references` or `audit_bib` has checked them. A
   reference you could not check is listed as "not checked", never kept quietly.
2. **No hidden gaps.** Every check ends with what was checked and what was not
   (a tool missing, full text closed, pages unread). "Hard to verify" is not a
   result: give each item one label from the skill's verdict table.
3. **AI use is disclosed.** Any output that will go into a manuscript ends with a
   reminder to disclose AI assistance (see `ai-use-disclosure`).

## Choose the step

| The user has… | and wants… | Use |
|---|---|---|
| A topic, no clear question | a question worth studying | ask them to state population, exposure or intervention, comparison and outcome; then `literature_review` |
| A question | what is already known | `literature_review` (Research Tools prompt) |
| Data | numbers and a methods section | `pho-data-analysis` or `pho-survey-analysis` |
| Many papers, records or open-ended answers | the same fields read from each, with quotes | `structured-extraction` |
| A finished analysis | a results section or a bundle someone can rerun | `analysis-report` |
| Data and one point to make | a main figure with panels | `multi-panel-figure` |
| A draft with its figures | to know if the figures carry the story | `figure-set-review` |
| A draft | to know if it is ready to submit | `manuscript-integrity-check`, then `reporting-checklists` |
| A draft that passed the check | to hear what reviewers will say | `peer-review-simulation` |
| Real reviewer comments | to answer them | `response-to-reviewers` |
| Any manuscript where AI helped | the disclosure text | `ai-use-disclosure` |
| A target journal | its format and declarations | `journal-formatting` |

Not for: writing a paper from nothing in one go, ghost-writing a thesis, or
producing results without data. Say so and offer the step that fits.

## Hand-offs

Pass these forward, so the next step does not start from zero:

- extraction → analysis: the CSV with its quotes; counts and statistics are
  computed from it with code.
- analysis → draft: the outputs and code the report cites, so every number in
  the text can be traced.
- literature review → draft: the verified reference list (BibTeX or RIS) and the
  claims each source supports, with its quoted conclusion.
- integrity check → peer review: the check table, so reviewers do not repeat it
  and the draft they read is the corrected one.
- peer review → response: the numbered comments and the revision plan.
- response → integrity check: run the check again on the revised draft before
  resubmission; revisions add new references and new numbers.

## Checkpoints

Stop and ask the user before: rewriting text in their manuscript, giving an
editorial decision (accept, revise, reject), and declaring a manuscript ready to
submit. Show what you found first; let them decide.

## If a tool is missing

Without the Research Tools MCP server, say which checks need it (reference
existence, retractions, reading a cited paper) and do the rest as guidance. Do
not replace a tool check with your memory of the literature.
