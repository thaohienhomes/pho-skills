---
name: journal-formatting
description: Format a manuscript for a specific journal or publisher (Elsevier, IEEE, Springer Nature, ACM, APA 7, ICMJE/Vancouver, PLOS ONE, arXiv, or another). Use when the user asks what a journal requires, wants a draft converted to a journal's format, or needs a submission checklist for word limits, abstract, references, figures and declarations.
license: MIT
---

# Journal formatting

Formatting rules change and differ between journals of the same publisher. Treat
every rule as "stated by this source on this date", never as remembered fact.

## 1. Find the rules from a source

- Ask for the exact journal name (not only the publisher) and the article type
  (original research, review, letter, conference paper).
- With the Research Tools MCP, call `journal_requirements` for the publisher
  profile; each value comes with the page it was read from and the date.
- Otherwise ask the user for the journal's "Guide for authors" link, or search
  for it, and quote from it. If you cannot read the page, say which rules you
  could not confirm instead of filling them in.

## 2. Build the requirements list

Collect, with the source for each:

- **Article type limits:** word count (and what it excludes: abstract,
  references, tables, legends), number of figures and tables, number of
  references.
- **Title page:** title length, running title, author names and affiliations,
  ORCID, corresponding author, word count.
- **Abstract:** structured (Background, Methods, Results, Conclusions) or not,
  word limit, keywords, and whether a graphical abstract, highlights, or a
  plain-language summary is required.
- **Main text:** section order (IMRaD or the venue's own), heading levels, line
  numbering and double spacing for review, units (SI), abbreviations.
- **References:** style (Vancouver numbered, APA author-date, IEEE numbered,
  Harvard), DOI requirement, maximum number of authors before "et al.".
- **Figures and tables:** width, minimum font size, formats, resolution, one file
  per figure or embedded, caption placement. Use the publication-figures skill
  to make the figures.
- **Declarations:** ethics approval and consent statements, trial registration,
  funding, conflicts of interest (ICMJE form for medical journals), data and
  code availability, author contributions (CRediT), AI-use disclosure, and the
  reporting checklist (see reporting-checklists).
- **Submission files:** cover letter, LaTeX class or Word template, supplementary
  material format.

## 3. Apply it to the draft

- Restructure sections to the venue's order; do not change the scientific
  content. Mark every sentence you shortened so the authors can check it.
- Count words the way the venue counts them, and report the count per section.
- Convert references to the venue style from the reference data (DOI, PubMed
  ID), not by retyping them. Verify each reference exists before formatting it;
  flag any you cannot verify instead of keeping them silently.
- For LaTeX venues, use the publisher's own class (`elsarticle`, `IEEEtran`,
  `acmart`, `sn-jnl`), which is available on TeX Live and Overleaf.

## 4. Hand over a checklist, not a promise

End with a table: requirement, what the draft has now, status (meets, needs
work, not checked), and the source link. Never say the manuscript "will be
accepted" or "fully complies"; say what was checked and against what.
