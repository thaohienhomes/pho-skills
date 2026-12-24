# Phở Bibliometrics

Skills for a bibliometric study that starts in Scopus or Web of Science:
writing the search string each database accepts, pulling your own Scopus
results through the API with pybliometrics, and merging a Scopus export with a
Web of Science export so Biblioshiny and VOSviewer see one deduplicated set
with cited references intact. Written by Phở, MIT licence.

They work with Phở's free tools where they exist (the pages
pho.chat/tools/scopus-search-builder and
pho.chat/tools/merge-scopus-web-of-science, and the Research Tools MCP
server's `build_search_strings` and `merge_database_exports`), and fall back to
plain guidance when they do not.

Phở never queries Scopus or Web of Science for you. You search in your own
subscription; these skills write the query and read the files you export.
Field codes follow the databases' own search help (Scopus Advanced search,
Web of Science Advanced Search field tags, PubMed Help).
