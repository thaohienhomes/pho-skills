---
name: reporting-checklists
description: Pick and complete the reporting guideline a study needs (CONSORT, PRISMA, STROBE, STARD, TRIPOD, ARRIVE, CARE, SPIRIT, CHEERS, SRQR or COREQ) and map each item to where the manuscript reports it. Use before submitting a health or life-science manuscript, when a journal asks for a completed checklist, or to find what a draft is missing.
license: MIT
---

# Reporting checklists

Most health and life-science journals ask for a completed reporting checklist
with the manuscript. The checklist does not judge the study's quality; it
checks that the manuscript reports what a reader needs to judge it.

## 1. Match the guideline to the study design

| Study design | Guideline |
|---|---|
| Randomised trial | CONSORT (2025 update; check which version the journal asks for), plus the extension for the design (cluster, non-inferiority, pilot) or intervention |
| Trial protocol | SPIRIT |
| Systematic review or meta-analysis | PRISMA 2020 (PRISMA-P for the protocol; extensions for scoping reviews and network meta-analysis) |
| Observational study (cohort, case-control, cross-sectional) | STROBE |
| Diagnostic accuracy study | STARD 2015 |
| Prediction model development or validation | TRIPOD+AI (2024), which covers regression and machine-learning models |
| Animal research | ARRIVE 2.0 |
| Case report | CARE |
| Economic evaluation | CHEERS 2022 |
| Qualitative research | SRQR or COREQ |
| Quality improvement | SQUIRE 2.0 |

If the design is unclear, ask, or list the two candidates and why. The EQUATOR
Network (equator-network.org) indexes the guidelines and their extensions; send
the user there for the official checklist file the journal expects.

## 2. Map the draft to the checklist

For each item of the chosen checklist:

- Find where the draft reports it and give the location (section and paragraph,
  or page and line once the draft is paginated).
- Mark it **reported**, **partly reported** (say what is missing), or **not
  reported**.
- Do not mark an item reported because the study probably did it; only what the
  text says counts.

Items most often missing:

- how the sample size was decided;
- how missing data were handled;
- the flow of participants or records with numbers at each stage (a CONSORT or
  PRISMA flow diagram);
- the primary outcome stated before the results, and any change to it;
- the registration number and where the protocol can be read;
- effect sizes with confidence intervals, not only p-values;
- funding and the funder's role.

## 3. Fix what is missing

- Draft the missing sentences from information the user gives; never fill in a
  fact (a registration number, a sample size calculation, a number of excluded
  records) that the user has not provided. Leave a clearly marked placeholder
  and list what you need.
- For PRISMA, build the flow diagram from the counts in the screening record.
  With the Research Tools MCP, `screening_log` turns screening decisions into
  counts and `prisma_flow_diagram` draws it.
- Deliver the completed checklist as a table (item, location, status) the user
  can paste into the journal's template.
