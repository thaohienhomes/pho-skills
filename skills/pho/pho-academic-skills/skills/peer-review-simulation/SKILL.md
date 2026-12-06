---
name: peer-review-simulation
description: Review a manuscript the way a journal would, before submitting it. An editor, a methods reviewer, a subject reviewer and a skeptic each write a report, and the editor ends with a decision and a numbered revision plan. Use when an author wants to know what reviewers will say, or a student wants practice in reviewing.
license: MIT
---

# Peer review simulation

Most rejections come from a few predictable objections: the question is not
new, the design cannot answer it, the conclusions go beyond the data. A
simulated review names them while they can still be fixed. It is practice, not
a prediction of acceptance.

Use when: a draft is complete (ideally after `manuscript-integrity-check`), an
author is choosing a journal, or a student is learning to review.
Not for: real reviewing of someone else's submitted manuscript. Journal
confidentiality rules (COPE, ICMJE) usually forbid uploading it to an AI tool.
Ask, and stop if it is a manuscript they were sent to review.

## 1. Choose the mode

- **Quick:** one combined report, top five issues, about 400 words.
- **Full (default):** four reports and an editorial decision, below.
- **Guided:** for learners. Ask the user what they think of each section first,
  then compare with the reviewers' view.

Ask for the target journal or field. Without one, review against a general
journal in the field.

## 2. Read and check first

- Read the manuscript with `read_document` when available, otherwise from what
  the user pasted. Note pages not read.
- If the integrity check has not been run, run check A of
  `manuscript-integrity-check` (references exist and none is retracted;
  `verify_references` reports both). A reviewer
  who misses a fabricated reference is not credible.
- For the two or three central claims, call `find_evidence` to see what the
  literature says, so the subject reviewer can point to real conflicting or
  missing work, cited with DOI.

## 3. Write four reports

| Reviewer | Looks at |
|---|---|
| Methods | Design against the question, sample size and power, bias and confounding, statistics, the reporting checklist for the design (`reporting-checklists`) |
| Subject | Novelty against the evidence found in step 2, missing key work, whether conclusions follow from results, relevance to the journal's readers |
| Skeptic | The strongest case against the main claim: alternative explanations, overreach, selective reporting, what result would have changed the conclusion |
| Editor | Fit for the journal, clarity, length, whether the paper is worth reviewers' time |

Each report has: a two-line summary of the paper, **major** issues (would block
acceptance), **minor** issues, and for every issue where it is (section, page or
line) and what would fix it. Number issues R1-1, R1-2, R2-1… so the response
letter can use them.

Rules for reviewers:

- Criticise the work, never the authors.
- Every objection names its location and a fix. "Needs more work" is not an issue.
- A missing-literature point cites a real paper from a tool, or says what kind of
  study is missing without naming one.
- Do not invent data problems. If something cannot be judged from the text, say
  what information is needed.

## 4. Editorial decision (checkpoint)

Stop before the decision and show the four reports. Then give one of: accept,
minor revision, major revision, reject and resubmit, reject. Explain it in three
lines, tied to the major issues. End with the revision plan: the major issues in
the order to fix them, each with its issue numbers and an effort estimate
(hours, days, new data).

## If this fails

| Situation | Do |
|---|---|
| Manuscript is only an abstract or outline | Review the question and design only; say the rest needs a draft |
| Field outside your competence (e.g. a niche legal system) | Say so; review structure, logic and reporting only |
| No tool access | Write the reports, mark literature points "not checked against the literature" |

## Anti-patterns

- Four reports that say the same thing in different words.
- Praise padding. Keep strengths to one short paragraph per report.
- Telling the author the paper "will be accepted".
- Rewriting the manuscript instead of reviewing it.
