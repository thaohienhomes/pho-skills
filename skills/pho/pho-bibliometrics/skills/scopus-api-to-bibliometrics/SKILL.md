---
name: scopus-api-to-bibliometrics
description: Help a researcher pull their own Scopus search results through the Elsevier API with pybliometrics, on their own computer and with their own API key, into a CSV and a first descriptive bibliometric table (papers per year, top sources, authors, countries, keywords, citations). Use when someone has a Scopus API key or institutional Scopus access and wants records in Python or Colab instead of clicking export.
license: MIT
---

# Your own Scopus API into a bibliometric table

Elsevier gives researchers at subscribing institutions an API key for their own
research. With it, pybliometrics (MIT licence, pybliometrics.readthedocs.io)
fetches Scopus search results into Python. This skill writes and explains that
code. The researcher runs it, on their machine, with their key.

Use when: the user has, or can get, a key from https://dev.elsevier.com and is
on their institution's network or VPN (most keys only return full results from
there).
Not for: running the query for them. Phở and this assistant never call the
Scopus API on the user's behalf and never ask for their key. For a study that
also uses Web of Science, the export route in `merge-scopus-wos` is simpler.

## 1. Before any code: three checks

- **Key and network.** Ask if they have a key and institutional access. If
  not: create one at https://dev.elsevier.com (My API Key), signed in with the
  institutional account, then connect to campus or VPN.
- **The terms.** Elsevier's API terms allow a researcher to use results for
  their own research. They do not allow sharing the raw records, publishing
  them, or feeding them into another product. Say so once, plainly.
- **The query.** Write the Scopus string first with `scopus-query-builder`.
  Field codes in pybliometrics are the same as in Scopus Advanced search, except
  `INDEXTERMS()` and `LIMIT-TO()`, which the API does not accept.

## 2. The code

```python
# pip install pybliometrics pandas
import pybliometrics
from pybliometrics.scopus import ScopusSearch
import pandas as pd

pybliometrics.scopus.init()  # first run asks for the API key and saves it locally

QUERY = 'TITLE-ABS-KEY(("digital transformation" OR digitali*) AND (SME* OR "small business*")) AND PUBYEAR AFT 2014 AND PUBYEAR BEF 2026 AND DOCTYPE(ar)'

check = ScopusSearch(QUERY, download=False)
print("Results:", check.get_results_size())   # look before you download

s = ScopusSearch(QUERY, verbose=True)          # COMPLETE view for subscribers
df = pd.DataFrame(s.results)
df.to_csv("scopus_results.csv", index=False)
print(df.shape)
```

- `get_results_size()` with `download=False` shows the count without using
  much quota. Have them read it before the real download.
- Without a subscription (`subscriber=False`), the API stops at 5,000 results
  and returns the STANDARD view (no abstracts, no keywords).
- Results are cached on disk; `refresh=True` fetches again.
- Never put the key in the notebook, a shared file or a chat. `init()` stores it
  in the user's local config.

## 3. First descriptive table

Work only from the columns pybliometrics returns (`coverDate`,
`publicationName`, `author_names`, `affiliation_country`, `authkeywords`,
`citedby_count`, `subtypeDescription`). Fields are `;`-separated lists.

```python
df["year"] = df["coverDate"].str[:4].astype(int)
per_year = df.groupby("year").size()
top_sources = df["publicationName"].value_counts().head(10)
authors = df["author_names"].dropna().str.split(";").explode().str.strip()
countries = df["affiliation_country"].dropna().str.split(";").explode().str.strip()
keywords = df["authkeywords"].dropna().str.split("|").explode().str.strip().str.lower()
top_cited = df.nlargest(10, "citedby_count")[["title", "publicationName", "year", "citedby_count"]]
```

Check the separators on the first rows before trusting a count; print
`df["authkeywords"].head()` and adjust if the field uses another separator.
Report each table with the date it was pulled: citation counts change weekly.
Country counts here are per affiliation listed, not per paper; say which.

## 4. What the API data cannot do

- **Co-citation and bibliographic coupling** need each paper's reference list.
  ScopusSearch does not return references; fetching them is one
  `AbstractRetrieval(eid, view="REF")` call per paper and quickly uses quota.
  For a network analysis, export CSV from scopus.com with "Include references"
  and use Biblioshiny or VOSviewer instead, or `merge-scopus-wos` when Web of
  Science is in the study too.
- **Biblioshiny** reads Scopus export files (CSV, BibTeX), not this API
  table. Do not tell the user the CSV saved above loads in Biblioshiny.
- **Quota.** Elsevier sets weekly limits per key and per API; the response
  headers report what is left. If the download stops, wait for the reset
  rather than making a second key.

## 5. Reporting

Write the Methods line from what actually ran: database (Scopus, via the
Scopus Search API with pybliometrics version X), the exact query, the date of
retrieval, the number of records. Never round or estimate the count.
