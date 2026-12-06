---
name: ai-use-disclosure
description: Write the statement that discloses how AI tools were used in a manuscript, placed where the journal asks for it. For systematic reviews it also checks the methods and results against PRISMA-trAIce. Use when AI helped with searching, screening, extraction, analysis, figures, writing or editing of a paper or thesis.
license: MIT
---

# AI-use disclosure

Journals and universities now expect authors to say how AI tools were used.
Under ICMJE and COPE guidance an AI tool cannot be an author, the human authors
are responsible for everything the tool produced, and the use is disclosed in
the manuscript. A vague line ("ChatGPT was used for language editing") is often
not enough when AI did more than edit. This skill asks what was actually done
and writes a statement that matches it.

Use when: AI touched any part of the work, including in Phở.
Not for: hiding AI use or making text "undetectable". Decline that, and explain
that disclosure is what protects the authors.

## 1. Ask what was done

Ask these, one short list, and do not guess the answers:

1. Which tools, with version or model and the date range of use (for example
   "Phở with Claude Opus 5.5, March 2026").
2. For which tasks: literature search, screening, data extraction, statistical
   analysis or code, figures, drafting text, language editing, translation,
   reference formatting.
3. How the authors checked the output: who checked, how much was checked, what
   was changed.
4. Whether any confidential or personal data was entered into the tool.
5. The target journal or university, if known.

## 2. Find the rules of the venue

- With a journal name, read its guide for authors (ask for the link, or search)
  and quote the AI policy with the date read. `journal_requirements` gives the
  publisher profile when the Research Tools server lists it.
- If the policy cannot be read, follow ICMJE (manuscript and cover letter) and
  say that the venue's own policy was not checked.

## 3. Write the statement

Place each part where it belongs:

| Use | Where |
|---|---|
| Language editing, drafting help | Acknowledgments, or the venue's AI declaration section |
| Search, screening, extraction, analysis, code, figures | Methods, with enough detail to reproduce it |
| Any use | The cover letter, when the venue asks |

Template, filled from the user's answers only:

> During the preparation of this work the authors used [tool, version] for
> [tasks]. [How outputs were checked, by whom.] The authors reviewed and edited
> all output and take full responsibility for the content of the publication.

Do not list an AI tool as an author or in the author contributions. Do not cite
a chatbot conversation as a source for a fact.

## 4. Systematic reviews: PRISMA-trAIce

When AI was used in any step of a systematic or scoping review, check the
manuscript against PRISMA-trAIce (Holst et al., *JMIR AI* 2025;4:e80247,
doi:10.2196/80247; checklist at github.com/cqh4046/PRISMA-trAIce, MIT). It
extends PRISMA 2020 with 17 items. The ones marked mandatory concern Methods and
Results:

- Methods: whether AI use was planned in the protocol and any deviations; each
  tool's name, version and developer; the review stage and exact task; what data
  went in; what came out and any automatic post-processing; for language models,
  the prompts and key settings; human oversight (reviewers, checking,
  disagreements); how the tool's performance was evaluated.
- Results: records handled by AI shown apart from those handled by people (in
  the flow diagram or text), and the measured performance (for example recall
  and agreement with human screeners).

The other items (title, abstract, rationale, data handling, limitations,
benefits) are recommended or optional. Report each item as present, missing or
not applicable, with the page. If Phở's `screening_log` or
`prisma_flow_diagram` was used, take counts from it rather than retyping them.

## If this fails

| Situation | Do |
|---|---|
| The user does not remember the tasks or dates | Write only what they confirm; mark the rest [TO CONFIRM] |
| Venue forbids AI for a task already done | Say so plainly and suggest asking the editor before submission |
| Personal or patient data went into a public tool | Flag it; the authors may need to tell their ethics board |

## Anti-patterns

- A one-line disclosure when AI screened records or wrote code.
- Claiming no AI use when the user said otherwise.
- Inventing a journal's policy from memory.
