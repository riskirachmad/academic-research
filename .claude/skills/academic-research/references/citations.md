# Citations and their verification (for FreeMilk)

## Formats

- **APA 7**: Author, A. A., & Author, B. B. (Year). *Title of work*. Journal, volume(issue), pages.
  https://doi.org/xxx — in text (Author, Year); two authors (A & B, Year); three or more (A et al., Year).
  Chinese sources follow the Chinese APA rules the user names (GB/T 7714 is *not* APA; do not mix them).
- **Chicago**: notes and bibliography, or author–date. Notes use full reference the first time, short
  form after. Do not mix the two systems in one paper.
- **MLA 9**: Author. "Title." *Container*, vol., no., Year, pp., DOI. In text (Author page).
- **IEEE**: [1] A. Author, "Title," *Journal*, vol. x, no. x, pp. x–x, Year. In text numbers in
  square brackets, in order of first appearance.
- **Vancouver**: 1. Author AA, Author BB. Title. Journal. Year;vol(issue):pages. In text numbers in
  **parentheses**, in order of first appearance.

Convert the user's existing list only to the format they name; never convert silently to a default.

## Verification — the procedure

Run it on every reference that enters a draft or a report, in batches of 5–10, deduplicated by DOI or
normalised title, with `web_fetch`.

1. **DOI present** → `https://api.crossref.org/works/<doi>`. If it 404s, the DOI is wrong or the record
   is not Crossref's; go to step 2 with the metadata you have.
2. **No DOI** → `https://api.crossref.org/works?query.bibliographic=<title> <first author>&rows=3`, then
   `https://api.openalex.org/works?search=<title>&per-page=3`. For arXiv,
   `http://export.arxiv.org/api/query?search_query=ti:"<title>"&max_results=3`. For biomedical work,
   `https://api.semanticscholar.org/graph/v1/paper/search?query=<title>&limit=3` (rate-limited; a 429 is
   `UNVERIFIABLE`, not a not-found).
3. **Tier 0 matching** — a hit counts only when the **normalised exact title** matches (case, punctuation,
   diacritics, hyphenation normalised) **and** the first author's family name matches. A fuzzy title at 90%
   similarity is a candidate, not a match; the report says so.
4. **Retraction check** — a Crossref record with `update-to` or a retraction/reinstatement notice means the
   citation is `RETRACTED` (or `DISPUTED` where the notice dates cannot be ordered). A retracted source is
   never cited in a draft; it moves to "sources not to cite" in the integrity report.
5. **Claim–source alignment**, separately from existence: does the source actually say what the sentence says?
   Verdicts `CLAIM_SUPPORTED` / `CLAIM_NOT_SUPPORTED` / `CLAIM_UNCHECKABLE` (no access to the text). A
   reference can be `VERIFIED` and its claim `CLAIM_NOT_SUPPORTED`; report both.

## Verdicts

| Verdict | Meaning |
|---|---|
| `VERIFIED` | resolver returned the record and title + first author matched |
| `METADATA_MISMATCH` | the record exists, the metadata differs — say which field |
| `REFERENCE_NOT_FOUND` | resolvers searched, nothing matched — the citation may be fabricated |
| `RETRACTED` / `DISPUTED` | the record is withdrawn, or notices conflict |
| `UNVERIFIABLE_OFFLINE` | the lookup could not be made (network, rate limit, no access) |

`UNVERIFIABLE_OFFLINE` is never reported as `VERIFIED` and never as `NOT_FOUND`. It is a gap the user can
close by checking the source themselves; say exactly which reference is open and what to check.

## Reporting

One row per reference: the citation as written, the resolver used, the record found (or none), the verdict,
and the one-line reason. Counts at the end: verified / mismatch / not found / retracted / unverified. Never
a percentage "accuracy" over a list you did not fully check — say how many were checked and how many were not.

## Rules of thumb

- A plausible-looking DOI is not evidence. `10.xxxx/xxxxx` invented by a model often resolves to nothing or
  to an unrelated paper; resolve it.
- A book chapter, a dataset, a preprint and a working paper each has its own identifier space; do not report a
  preprint as a peer-reviewed article, or a working paper as published.
- A reference list built from memory of the literature is the single highest-risk artifact in this pipeline.
  Build it from the evidence table, not from prose.
