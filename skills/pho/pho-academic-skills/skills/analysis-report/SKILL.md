---
name: analysis-report
description: Write up a finished data analysis so every number in the text points to the code and output it came from, and package the analysis so a colleague or reviewer can run it again. Use after an analysis is done and the user wants a results section, a report, a methods paragraph, or a reproducible bundle to share or deposit.
license: MIT
---

# Analysis report

A results paragraph is only as trustworthy as the path from each number back
to the code that produced it. This skill writes the report with that path
visible and leaves behind a folder someone else can run.

## 1. Collect the outputs first

Before writing, list what the analysis produced: tables, model outputs, figures
and logs, each with its file name. If Phở ran the analysis, use its run
outputs (the report, `analysis-plan.json`, the code it ran and its result
files). If a number you want to write is in none of these outputs, it does not
go in the report: run the code that computes it, or leave it out.

## 2. Write with a source for every number

- Each number in the text carries a reference to its source: a footnote or a
  bracket naming the output file and the table row, model term or line
  (for example `[model_main.txt, term "age"]`).
- Report estimates with their interval and the test: "difference 4.2 mmHg
  (95% CI 1.1 to 7.3; Welch t-test, p = 0.008)". Give exact p-values, not
  stars or "p < 0.05", except below 0.001.
- Keep the same number of decimals as the output, or round consistently, and
  never round in a way that changes a conclusion.
- Say n for every analysis and how missing data were handled.
- If an analysis was approved as a plan, follow its order, and list every
  departure from the plan under "Deviations from the plan", or write "None".

## 3. Methods paragraph

Name the software and version of every package that produced a reported
number (R `sessionInfo()`, Python `pip freeze` or `importlib.metadata`), the
tests or models with their key options, how assumptions were checked, and any
multiple-comparison correction. Follow the reporting checklist for the study
design (`reporting-checklists`).

## 4. Reproducible bundle

Offer a folder with:

- `README.md`: the question, how to run it in one command, what each output is.
- `data/`: the data as analysed, or a note on how to obtain it if it cannot be
  shared, plus a data dictionary (column, type, units, allowed values).
- `code/`: the scripts in the order they run. No values typed by hand that the
  code should compute.
- `environment`: the package lock (`requirements.txt` with versions, `renv.lock`,
  or the session info).
- `outputs/`: every file the report cites.
- `log.txt`: what was run, when, and any warnings.

Strip personal identifiers before the bundle leaves the user's hands, and say
which columns were removed.

## 5. Final gate (checkpoint)

Before calling the report final, list every number in the text and mark each
**traced** (source given and it matches) or **FIX** (no source, or the output
says something else). The report is final only when nothing is marked FIX.
Show the list to the user; they decide.

## Anti-patterns

- Numbers typed into the report from memory of an earlier run.
- A results section that reports only the significant tests.
- "Analysed in R" with no version and no packages.
- A bundle whose code no longer produces the numbers in the report.
