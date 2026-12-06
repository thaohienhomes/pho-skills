---
name: response-to-reviewers
description: Turn reviewer and editor comments into a point-by-point response letter and a revision plan. Every comment is quoted, answered, and tied to the exact change and its location in the revised manuscript. Use when an author has received a decision letter (minor or major revision, or reject and resubmit).
license: MIT
---

# Response to reviewers

Editors read the response letter before the manuscript. A letter that answers
every comment, shows each change and stays polite gets a revision through;
a letter that argues or skips comments gets it rejected. This skill builds that
letter from the real comments and the real revisions.

Use when: the user has a decision letter with reviewer comments.
Not for: writing comments that were never received, or answering a review of
someone else's paper. For practice comments, use `peer-review-simulation` first.

## 1. Split the comments

- Take the decision letter as given (pasted text, or `read_document` on the
  file). Keep each comment word for word.
- Number them E-1 (editor), R1-1, R1-2, R2-1… Split a paragraph that asks for
  several things into separate comments.
- Classify each: **change** (the authors will revise), **clarify** (the text was
  misread; improve the wording), **decline** (the authors disagree, with reasons),
  **out of scope** (needs a new study; say so and add it as a limitation).

## 2. Plan before writing (checkpoint)

Show the user a table: comment number, short summary, class, proposed action,
who does it, effort. Ask them to confirm every **decline** and every action that
needs new data or analysis. Never decide a disagreement for the authors.

## 3. Write the letter

Opening: thank the editor and reviewers in two sentences; summarise the main
changes in three to five bullets.

Then, for each comment, in order:

```
Comment R1-2: "<the reviewer's words, unchanged>"

Response: <what the authors did or why not, in the first person plural>

Change: <section, page and line in the revised manuscript>, with the new text
quoted when it is short, or "Text added: …" for a longer passage.
```

Rules:

- Answer every comment, including praise ("Thank you; no change needed").
- Agree where the reviewer is right, without excess apology.
- When declining, give the reason with evidence: a citation, a data point, the
  journal's scope. Offer a partial change where possible (a sentence in the
  limitations).
- New citations come from a tool (`find_evidence`, `search_papers`) and are
  checked with `verify_references` before they go in the letter.
- New numbers come from the authors' analysis. Never write a result the user did
  not provide; leave a marked placeholder such as [NEW RESULT: HR and 95% CI].
- Keep locations pointing at the revised manuscript, and say if the journal
  wants changes highlighted or shown with tracked changes.

## 4. Before sending

- Every comment number has a response.
- Every "Change" location exists in the revised file (check with `read_document`
  on the revision when available).
- Run `manuscript-integrity-check` on the revision: revisions add references
  and change numbers.
- Remind the user to disclose any AI assistance with the letter if the journal
  asks (see `ai-use-disclosure`).

## If this fails

| Situation | Do |
|---|---|
| Reviewers contradict each other | Point it out to the editor in both responses; state which path was taken and why |
| A comment is unclear | Answer the most likely reading and say which reading was used |
| The revision is not written yet | Produce the plan and the letter with placeholders; mark the letter as a draft |
| Comment asks for an analysis the data cannot support | Classify as decline or out of scope; explain the limitation honestly |

## Anti-patterns

- Paraphrasing or shortening a reviewer's comment.
- "We have addressed this" without saying where.
- Arguing tone. Sarcasm, or blaming the reviewer for misreading.
- Inventing results, citations or page numbers to close a comment.
