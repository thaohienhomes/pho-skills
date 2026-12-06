---
name: structured-extraction
description: Read many research texts one at a time and fill the same table for each (data extraction for a review, coding open-ended survey answers, labelling abstracts or reports), with a verbatim quote behind every value. Use when there are about 20 or more items to read and judge one by one, given as files, a spreadsheet column, or a list of DOIs or PMIDs.
license: MIT
---

# Structured extraction

Reading 200 abstracts or 500 survey answers by hand takes days. Letting a model
skim them all at once gives a table nobody can audit. This skill does the
middle path: one fixed set of fields, one item at a time, a quote for every
value, and a log of what could not be read.

## 1. Agree the fields before reading anything (checkpoint)

Write the extraction form with the user and stop until they confirm it:

| Field | Type | Allowed values or format | Rule for "not reported" |
|---|---|---|---|
| e.g. study design | category | RCT, cohort, case-control, cross-sectional, other | "not reported" |
| e.g. sample size | integer | randomised n, not analysed n | "not reported" |
| e.g. theme (survey) | category list | the codebook's codes, more than one allowed | "uncodable" |

- Every category field has a closed list and an "other: …" escape.
- For coding free text, write a codebook: each code has a name, a one-line
  definition, one example that fits and one that does not.
- Decide the unit: one row per paper, per arm, per outcome, or per answer.

## 2. Pilot on five items

Run the form on five items the user picks, or the first five. Show the rows
with their quotes and ask what to change. Change the form now, not after 300
rows.

## 3. Read every item on its own

For each item:

- Read only that item. Never fill a field from another item, from what is
  typical, or from memory of the paper.
- Each value carries the shortest verbatim quote that supports it, with its
  location (page, section, or answer id). No quote, no value.
- Distinguish **not reported** (the text does not say) from **unclear** (the
  text says something ambiguous; quote it) and from **not read** (the item
  could not be opened: paywall, broken link, empty file).
- Do not round, convert units or compute in this step. Copy what is written;
  calculations come later, in an analysis with code.

Where the tools exist, use them: `read_document` for long PDFs (it returns the
pages a question needs), `search_papers` or `load_dataset` to resolve a list of
identifiers, `screening_log` when the task is include/exclude screening for a
systematic review rather than extraction.

For long lists, work in batches of 20 to 50 and save the table after each
batch, so a stop halfway loses nothing.

## 4. Check the table

- Count: items given, rows written, items not read (with the reason for each).
  The three numbers must add up.
- Re-read a random 10% of rows against their quotes. Report how many values
  you corrected.
- For a publication, ask a second person to code the same sample and report
  agreement (percent agreement and Cohen's kappa for category fields).
  Without a second coder, say the table was single-coded.

## 5. Hand over

Deliver a CSV (one column per field, plus a quote and location column per
field), a log of items not read, and the final form or codebook. Summaries
and counts come from the CSV with code, not from your impression of the rows.

## Anti-patterns

- Filling a blank with the "usual" value for that kind of study.
- One quote standing behind several fields it does not mention.
- Changing the codebook halfway without re-coding the rows already done.
- Reporting frequencies of themes without the table they were counted from.
