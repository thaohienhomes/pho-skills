---
name: merge-scopus-wos
description: Merge a Scopus export and a Web of Science export of the same search into one deduplicated Web of Science plain-text file that Biblioshiny and VOSviewer both read, with cited references kept so co-citation works across both databases, plus a log of every duplicate decision and PRISMA counts. Use when someone has exported from both Scopus and Web of Science and needs one file for a bibliometric analysis.
license: MIT
---

# Merge Scopus and Web of Science exports

Bibliometric studies often search both databases, then lose a day merging. The
usual shortcuts fail in quiet ways: bibliometrix's `mergeDbSources()` empties
the cited references when the databases are mixed (so co-citation and
coupling stop working), and a hand merge in Excel drops columns and keeps
near-duplicates. This skill merges the exports with rules that are written
down, logged and repeatable.

Use when: the user has a Scopus CSV and one or more Web of Science files from
the same search.
Not for: running the searches (use `scopus-query-builder`), or exports from
other databases (Dimensions, Lens, PubMed), which this merge does not read.

## 1. Check the exports first

- **Scopus:** CSV, all fields, with "Include references" ticked. Without
  references, the merged file has none for the Scopus records.
- **Web of Science:** Plain text file (preferred) or Tab delimited, record
  content "Full Record and Cited References". Several files of 1,000 records
  each are fine; give them all.
- Same search, same years, in both. If the queries differ, say that the merged
  set mixes two searches, and report them separately in the Methods.

## 2. Merge

Pick the route by where the files are:

- **The free page** https://pho.chat/tools/merge-scopus-web-of-science runs in
  the browser; the files never leave the user's computer. Best for any size and
  for unpublished or licensed data.
- **The Research Tools MCP server** (`https://mcp.pho.chat/mcp`): call
  `merge_database_exports` with each file's name and full text. It accepts up
  to 900,000 characters in total; above that, send the user to the page.

Both run the same rules:

| Step | Rule |
|---|---|
| Inside one database | Same DOI, or same normalised title and year, is one record |
| Across databases | Same DOI; else same normalised title and year; else same title, first-author surname and a year one apart (early access vs print year) |
| On a duplicate | Keep the Web of Science record, fill its empty fields from Scopus, keep the larger Times Cited |
| Cited references | Rewritten to one Web of Science style string per cited work, so a paper cited in both databases is one node |
| Same title, different year or DOI | Kept as two records and listed for a human to check |

## 3. Report what happened

From the merge result, give the user:

- Records read per database, duplicates removed (within each database and
  across), unique records, how many are in both, Web of Science only, Scopus
  only.
- The "check by hand" list with each pair's titles. Ask the user to decide
  these; never merge them by guess.
- The three files: `merged_wos_scopus.txt` (the data), `merge_log.csv` (one
  line per decision with the rule that made it), `merge_counts.csv` (the
  numbers above).

For PRISMA: records identified = Scopus + Web of Science records read;
duplicates removed = the merge's duplicate count. Use these exact numbers in
the flow diagram (`prisma_flow_diagram` on the MCP server draws it).

## 4. Open the merged file

- **Biblioshiny:** Data, Import raw file(s), database Web of Science, format
  Plain text, load `merged_wos_scopus.txt`. In R:
  `bibliometrix::convert2df("merged_wos_scopus.txt", dbsource = "wos", format = "plaintext")`.
- **VOSviewer:** Create, Create a map based on bibliographic data, Read data
  from bibliographic database files, Web of Science tab, select the file.

Do not run `mergeDbSources()` on the merged file again; it is already one
database format.

## 5. What not to claim

- The merge is deterministic text matching. It can miss a duplicate whose
  title was changed between databases, or keep one whose DOI is wrong in a
  source. Say this in the limitations, with the check-by-hand count.
- Never state a total from memory or estimate it: every number comes from the
  merge result.
- The merged file is built from the user's licensed exports. It is for their
  analysis; sharing the raw records may break their institution's licence.
