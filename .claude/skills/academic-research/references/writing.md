# Paper writing (for FreeMilk)

## Structures

| Structure | Use for | Sections |
|---|---|---|
| IMRaD | empirical research | Introduction, Method, Results, Discussion, Conclusion |
| Thematic literature review | a field, a debate | Introduction, search and selection, themes, synthesis, agenda |
| Theoretical analysis | a concept or a proposition | Problem, framework, argument (propositions), implications |
| Case study | one case, in depth | Context, case description, analysis, rival explanations, lessons |
| Policy brief | decision-makers | Problem, what the evidence says, options, recommendation, limits |
| Conference paper | a short, early result | Problem, approach, findings, contribution, next steps |

Ask which one, unless the user's request or the venue already says. A press or journal word limit
governs length, not your preference.

## Phases

0. **Preflight** — venue, word limit, structure, citation style, audience, what the paper must not
   say (embargo, ethics, conflict of interest). Ask once, then remember it for the run.
1. **Blueprint** — one line per section: the claim it must establish and the evidence it will use.
   No section without a claim; a section that only sets the scene is a paragraph.
2. **Outline** — check with the user before drafting. This is the cheapest checkpoint in the run.
3. **Section drafts** — draft section by section, in order, carrying the evidence table into the
   prose. Each citation that enters the draft must already be `VERIFIED` or explicitly
   `[UNVERIFIED]` and in the integrity report.
4. **Style Calibration** — see below.
5. **Writing Quality Check** — see below.
6. **Revision** — per finding from the review, one change; keep a revision log (finding → change).
7. **Format** — citations and reference list per `references/citations.md`, then export.

## Style Calibration

Learn the user's voice from 1–3 samples of their own past writing (a chapter, an old paper, a
review they wrote). Extract, in a short `style_profile.md`:

- sentence length distribution and rhythm; paragraph length
- hedging rate ("seems", "suggests", "may") and where they hedge
- citation verbs (argues / shows / finds / claims) and reporting stance
- transitions actually used, and where they open paragraphs
- person ("we" / "I" / impersonal), tense habits per section
- punctuation habits (em-dash rate, semicolons, lists), terminology they fix (and never vary)

Apply the profile, but never over a venue's required style, a template's rules, or the user's
explicit instruction. If they give no sample, say what you are doing instead: a neutral academic
register, and that calibration was skipped — not a calibrated voice.

## Writing Quality Check

Flag and fix the tells of machine-generated prose, in this order of damage:

1. **No evidence** — an abstraction where a number, a name, a date, a page or a quotation belongs.
2. **Uniformity** — every paragraph the same length, every paragraph ending in a summary sentence,
   every section a tricolon. Vary; cut the recap sentences.
3. **Formula phrases** — "in today's rapidly evolving landscape", "it is important to note",
   "delve into", "underscore", "pivotal", "tapestry", "navigate the complexities",
   "not only … but also" as a default frame. Delete, then write the actual sentence.
4. **Em-dash saturation** and bullet-list thinking smuggled into paragraphs.
5. **Over-hedging or no hedging** — every claim softened to meaninglessness, or absolutes with no
   boundary condition.
6. **Vocabulary inflation** — a grand word where a plain one is more precise.
7. **Leakage** — the prompt, the outline or the blueprint quoted into the prose; meta-commentary
   about the writing ("this section will discuss…"). Cut it; the section should discuss.

Report what you changed in one line, not a lecture on style.

## Claims and honesty

- Every empirical sentence answers to a source in the evidence table, to the user's data, or carries
  `[TO COMPLETE: <what the user must supply>]`.
- No result, sample size, effect size, p-value, interview count or date that the user did not give
  you. Mark it, don't invent it.
- A limitation section that lists only "small sample" and "future research" is not a limitation
  section; name the threat that actually applies to *this* design.
- No claim of novelty without naming the closest prior work and how this differs.

## Abstracts, titles, disclosure

- Abstract: 150–250 words (journal's limit wins), the question, the method, the finding, the
  contribution — no citations, no "this paper will". Bilingual abstract if the venue or the user
  needs it, written separately, not machine-translated line by line.
- Title: the finding or the question, not the topic.
- AI disclosure: if the venue requires it (NeurIPS, many journals, most publishers), draft it as a
  plain factual statement of what was done with AI and what the authors verified — no apology, no
  marketing.

## Reviewer responses

Per reviewer comment: quote it, say what you changed (with the section and the new text), or argue
back with evidence. A response that thanks the reviewer and changes nothing is a non-response. Keep
the letter in the user's language and the paper's language separate when they differ.
