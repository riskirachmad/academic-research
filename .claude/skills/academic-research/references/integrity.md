# Integrity gates (stages 2.5 and 4.5)

The gate is the reason this skill is human-in-the-loop. A fully autonomous pipeline produces exactly
the failure modes below; each gate exists to make one of them visible before it reaches a reviewer.

## The seven failure modes

| Mode | What it looks like | What catches it |
|---|---|---|
| Implementation bugs | a result that the described code could not produce | reproduce the arithmetic from the stated design |
| Hallucinated results | numbers with no run behind them, or no `[TO COMPLETE]` mark | every number traced to the user's data or flagged |
| Shortcut reliance | a proxy task claimed as the scientific task ("we measure X so we infer Y") | the claim restated as the proxy and the inference separately |
| Bug-as-insight | a failure reframed as a finding ("the model learns the shortcut, which is meaningful") | the alternative explanation named and the test that rules it out |
| Methodology fabrication | a method described that the paper's own results contradict | the method read back and compared against tables and figures |
| Frame-lock | the question assumed, never defended, and the discussion never leaves it | the Devil's Advocate asks whether another frame would change it |
| Citation hallucination | a reference that reads right and does not exist, or exists and says otherwise | `references/citations.md`, run on every reference |

## Stage 2.5 checklist

1. Every reference resolved; verdict for each; every non-`VERIFIED` reference listed with its reason.
2. Every number (sample, effect, percentage, count, year, date) traced to the user's data, a source, or
   `[TO COMPLETE]`. Recompute the arithmetic you can.
3. The method section read back in your own words, then compared against what the results show was done.
4. The central claim split into premises; each premise marked supported / unsupported by the evidence table.
5. Frame question asked once: if the question were different, would the evidence still support it?
6. Experiment provenance declared (below); every experiment-backed claim checked against the declaration.
7. Figures and tables: each one present in the text, referred to, and consistent with the numbers.

## Experiment provenance

Ask the user explicitly, once, after stage 1: *did you run the experiments or analyses this paper
reports?* Record the answer in their words. Never infer it from the manuscript.

- If yes: one entry per experiment — id, what was run and where, planned vs executed differences,
  negative results, known limitations. A claim backed by an experiment whose entry is missing is
  `NOT_SUPPORTED_BY_PROVENANCE`.
- If no: record `no_experiments_declared`. A claim that reports experiments under this declaration is a
  blocking flag, not a suggestion.
- Verdicts per experiment-backed claim: `ALIGNED`, `OVERSTATED` (the result is weaker than the claim),
  `NOT_SUPPORTED_BY_PROVENANCE`, `PROVENANCE_INSUFFICIENT` (the entry cannot be checked).

The gate checks *what the manuscript says it did* against *what the user says was done*. It does not
establish that the procedure was performed correctly, that raw data are authentic, or that the result
reproduces. Say that boundary in the report: a consistently reported fabrication can pass it.

## Stage 4.5 — regression

- Every stage-2.5 flag: closed with evidence, or carried forward with the user's recorded reasoning.
- Nothing new broke: citations added in revision resolved, numbers changed in revision traced, sections
  moved still referenced.
- Every override recorded: what the user chose to keep, why, and what the final paper must disclose as a
  limitation.

## Report

Write `06_integrity_report.md` (and the final regression report) with: counts per verdict, one row per
flagged item, the experiment declaration, and a clear statement of what was not checked. No gate is
reported as passed on fewer checks than it ran, and no override is reported as a pass.
