---
name: scopus-query-builder
description: Turn a research question into search strings for Scopus, Web of Science and PubMed that each database accepts as pasted, with year, document type and language limits, plus the steps to export the results for Biblioshiny or VOSviewer. Use when someone asks for a Scopus or Web of Science query, a Boolean search string, or a search for a systematic review or bibliometric study.
license: MIT
---

# Scopus, Web of Science and PubMed search strings

A bad search string fails quietly: the database returns results, just not the
right ones. This skill writes the string from the question's concepts, in each
database's own syntax, and tells the user exactly how to run and export it.

Use when: the user needs a query for Scopus, Web of Science Core Collection or
PubMed, for a systematic review, a scoping review or a bibliometric analysis.
Not for: running the search. Phở cannot query Scopus or Web of Science; the user
runs the string in their own subscription.

## 1. Pull the concepts out of the question

- Split the question into 2 to 4 concepts that must all be present
  (population or field, intervention or topic, outcome or context). Concepts
  are joined with AND.
- For each concept, list synonyms, spelling variants (US and UK), acronyms
  spelled out and abbreviated, and truncated stems (`digitali*`). Synonyms are
  joined with OR.
- Ask the user only for what changes the result: the year range, document
  types (article, review, conference paper), languages, and whether to search
  title only or title, abstract and keywords. Use defaults for the rest.
- Note anything to exclude (a concept joined with AND NOT). Use it sparingly:
  every exclusion can drop a relevant paper.

## 2. Build the strings

With the Research Tools MCP server (`https://mcp.pho.chat/mcp`), call
`build_search_strings` with the concepts, exclusions, field, years, document
types, languages and databases. It returns one query per database, the notes
that apply to it, and the export steps. Show each query verbatim in its own code
block. Do not retype or "tidy" it.

Without the MCP server, point the user to the free page
https://pho.chat/tools/scopus-search-builder (runs in the browser, nothing is
sent anywhere), or write the strings by hand with the rules below.

| | Scopus | Web of Science | PubMed |
|---|---|---|---|
| Topic field | `TITLE-ABS-KEY(...)` | `TS=(...)` | `term[tiab]` |
| Title only | `TITLE(...)` | `TI=(...)` | `term[ti]` |
| Phrase | `"digital transformation"` | `"digital transformation"` | `"digital transformation"[tiab]` |
| Truncation | `digitali*` | `digitali*` | `digitali*[tiab]` (stem of 4+ letters) |
| Years 2015 to 2025 | `PUBYEAR AFT 2014 AND PUBYEAR BEF 2026` | `PY=(2015-2025)` | `("2015"[dp] : "2025"[dp])` |
| Articles | `DOCTYPE(ar)` | `DT=(Article)` | `"journal article"[pt]` |
| Reviews | `DOCTYPE(re)` | `DT=(Review)` | `review[pt]` |
| Conference papers | `DOCTYPE(cp)` | `DT=("Proceedings Paper")` | `congress[pt]` |
| English | `LANGUAGE(english)` | `LA=(English)` | `english[la]` |

Rules that keep a string valid:

- Put the wildcard only at the end of a stem. Wildcards inside a word or inside
  a quoted phrase behave differently in each database: write the variants out.
- Wrap each OR group in parentheses before joining with AND.
- Web of Science `PY=` must be joined with AND to another field tag, never used alone.
- Scopus `PUBYEAR AFT` and `BEF` are exclusive: 2015 to 2025 is `AFT 2014`
  and `BEF 2026`.
- PubMed: add a MeSH term (`"Diabetes Mellitus, Type 2"[Mesh]`) beside the
  free-text synonyms when one exists, never instead of them, so recent
  unindexed papers are still found.

## 3. Tell the user how to run and export it

- Scopus: Advanced document search, paste, Search. Export as CSV with all
  fields ticked, including "Include references". Up to 20,000 records per
  export.
- Web of Science Core Collection: Advanced Search, paste into the query
  builder, Search. Export as Plain text file, record content "Full Record and
  Cited References", 1,000 records per file; export in batches of 1 to 1000,
  1001 to 2000, and so on.
- PubMed: paste into the search box. Save as PubMed format or CSV.

For a study that uses both Scopus and Web of Science, finish with the
`merge-scopus-wos` skill.

## 4. What never to say

- Never state how many results a Scopus or Web of Science search returns. Phở
  cannot see those databases; the count is whatever the user's screen shows.
- Never say a journal is indexed in Scopus or Web of Science, or give a
  CiteScore or quartile. Point to Scopus Sources and the Master Journal List.
- Never present a string as tested. It is syntactically valid; whether it is
  complete is checked by the user against a few papers they already know
  should appear. Ask them to try that and add the missing synonyms.
