# CHANGELOG (English)

> **English entries start at 2.0.0.** Earlier releases are documented in Chinese only, in [`CHANGELOG.md`](./CHANGELOG.md) — the historical record stays in the language it was written in rather than being retro-translated.
>
> Net changes between releases (fixes / improvements / additions). Results only, no process notes.
> Any change to judgements, thresholds or trigger words must also update the numbers in [`MEASUREMENTS.md`](./MEASUREMENTS.md) and the regressions under `cases/`.

## 2.0.4 — 2026-12-18

**`support` from `jev-1.16.0` is downgraded to an advisory signal, with the known calibration issue disclosed in decisions and reports**

- **Model version**: the default stays pinned to `jev-1.16.0`; this machine's `local.json` and `node tools/doctor.mjs --json` both resolve the effective model to `jev-1.16.0`.
- **Known issue**: on the shipped 40-case corpus, the two rounds scored 82.5% / 85.0% (Brier 0.0970 / 0.0985); on the 80-case independent synthetic calibration set they scored 72.5% / 77.5% (Brier 0.1486 / 0.1449), with true-support probabilities lowered relative to paired 1.13.0, 0/40 true-support cases reaching `supported` in either round, and 0/40 false accepts on the not-support side. `TIERS` 0.8 / 0.5, question wording and the raw `tierOf` mapping are unchanged (see `MEASUREMENTS.md` §11–§12).
- **Reduced weight in actual decisions**: Jev is still called, but `support` is now an advisory signal (`SUPPORT_USAGE` in `tools/jev-verdict.mjs`: `weight: 'advisory'`, `affectsConclusionTier: false`). `ask` / `tier` / `judgeMany` outputs and logs expose that status, the known issue and the handling rule. `unsure` / `contradicted` from `support` only trigger the four-element review and further search as needed; they cannot independently change a tier or be reported as "disproven". Only deterministic evidence rules may downgrade after confirming a real contradiction or insufficiency. `primary_source` / `usable_page` keep their existing roles, and `sufficient` is still not used alone to stop searching.
- **Report disclosure**: whenever Jev is used, the "Tools and capabilities used" section must state the actual model version, that `support` was advisory-only and did not change any tier by itself, the known downward bias for true-support cases (0/40 reached `supported` on the independent synthetic set across two rounds), and that final tiers follow deterministic rules; English reports carry the same disclosure. `SKILL.md` / `FOR-AI.md` / `INSTRUCTIONS.md`, README, ADAPTING and MEASUREMENTS are updated in sync.
- **Compatibility**: DSH 0.3.0-rc.4 re-check passed. The shipped `@deepseek-ai/dsh-skill` 0.3.0-rc.4 was mounted with the host's own cordis 4.2.1; candidate discovery, `snapshot`, body loading, `skills/change` after touching `SKILL.md`, and disposal all passed. On the running rc.4 host the session skill catalogue lists `fact-check` from this repository's `SKILL.md`. No plugin code change was needed. `npm run selftest`: 27/27, 25/25, 48/48, 236/236. The re-check record is synced to both Chinese and English READMEs.

## 2.0.3 — 2026-12-18

**The Jev calling model is pinned to `jev-1.16.0`, with a migration re-run on record**

- **Model migration**: the default in `tools/jev-verdict.mjs` moves from the floating alias `jev-latest` to `jev-1.16.0`, matching jev-guard 0.7.0 (older calling versions will be retired). The fallback in `tools/doctor.mjs`, `tools/local.example.json`, and this machine's `local.json` are aligned on `jev-1.16.0`. `JEV_MODEL`, `model` in `local.json`, and `--model` still override it; `node tools/doctor.mjs --json` reports the effective model.
- **Traceability**: the `jev-verdict` runtime log and the results from `judgeMany` / `tier` now carry the `model` that actually answered.
- **Criterion wording and `TIERS` thresholds (0.8 / 0.5) are unchanged.** All five shipped corpora were run for two live rounds on 1.16.0 (240 calls, ≈$0.0058): `support` is materially worse at 33/40 (82.5%, Brier 0.0970) and 34/40 (85.0%, Brier 0.0985), down from the 1.13.0 baseline of 37/40 (92.5%, Brier 0.044–0.052); six true-labelled cases scored below 0.5 in both rounds. The `p >= 0.8` supported gate still selected only true-labelled cases, and `contradicted` still means only "insufficient evidence or rebutted, needs human review". `injection` / `provenance` / `usable_page` stayed within the historical range or improved; `sufficient` accuracy rose slightly while its Brier worsened, and it is still not used alone. Details are in `MEASUREMENTS.md` §11; whether to recalibrate thresholds is a separate decision.
- **Independent calibration set**: adds `cases/support-cases-calibration-v1.json` (80 brand-new synthetic cases: 40 support / 40 not-support; labels locked before the first model call and independently reviewed case by case). 1.16.0 and 1.13.0 were each run for two paired live rounds (four rounds, 320 calls, ≈$0.0076): 1.16.0 scored 58/80 (72.5%, Brier 0.1486) and 62/80 (77.5%, Brier 0.1449), while 1.13.0 scored 80/80 in both rounds (Brier 0.0093 / 0.0090). On 1.16.0, all 40 true-support p values were below their 1.13.0 pair in both rounds; the highest true-support p was only 0.74 / 0.73 and none reached `supported` in either round (1.13.0: 37/40). Neither model falsely accepted any of the 40 not-support cases at p ≥ 0.5. The set confirms the downward probability calibration of 1.16.0; thresholds, criterion wording and tier logic are unchanged, and because this is a synthetic observation set with deliberately included boundary kinds it is not extrapolated directly to a production downgrade rate. Details are in `MEASUREMENTS.md` §12.

## 2.0.2 — 2026-11-12

**A general contract for multi-question input; the report and both images now show the original question**

- **0.5a — split questions first**: separate "how many answers the user wants" from work units, then run the decision tree once per question. Adds a nine-shape answer table (verdict / explainer / three causal entries / comparison / survey map / metric card / attachment) and three hard rules: every question gets an answer, each answer keeps its own shape, and more than three questions or independent topics with non-overlapping evidence must stop or split.
- **0.5b gate**: up to three questions with the same skeleton or overlapping evidence proceed without a confirmation stop; different skeletons also proceed when the second answer fits an existing section of the primary skeleton; split only when an independent H2 is required and the primary skeleton is 4-V. The verdict skeleton's ten H2 headings stay unchanged.
- **Multi-answer layout**: an answer overview at the top; for 4-V the two or three judgment lines live inside `## 一句话结论` (with "Put together" as the third line for two questions, one line per question for three); other skeletons use `> **Answer overview**` and never add a `## 答题总览` heading. The 4-V multi-question variant and Step 4c's merge/split criteria are rewritten accordingly.
- **Original question**: the 4-V template and the multi-question report now require `> **Original question**: <verbatim>` before the first `##` (Chinese: `> **原始提问**：`). The export side uses it to restore the question at the top of both the summary and the long image, instead of showing only the answer.
- `reference/i18n.md` gains the bilingual mapping; `INSTRUCTIONS.md` is regenerated.

**Verification**

- `npm run selftest` exit 0: `smoke-plugin 27/27`, `jev-verdict 25/25`, `route 48/48`, `lint-skill 236/236`; the 4-V template still has ten H2 headings; `lint-report` 0/0.

## 2.0.1 — 2026-11-11

**Machine-readable skeleton anchor table (no behaviour change)**

- New [`reference/skeleton-anchors.json`](./reference/skeleton-anchors.json) indexes the six skeletons' **existing** `##` headings — short titles, hit thresholds (`minHits`), lead sections (`lead`), and the rules for headings shared across skeletons (`sharedHeadings`) — so the export side reads a declaration instead of transcribing the heading table. The skill's own flow never reads it and no heading changed: it is an index, not a new set of anchors.
- [`tools/lint-skill.mjs`](./tools/lint-skill.mjs) gains §19 (15 assertions, 221 → 236): the table parses, the six ids are present, `match` hits in-block headings, `matchEn` sits inside that skeleton's Step 4b English sequence, non-anchor English titles are all shared ones, no short title appears under two skeletons, `exportCard` is true for the verdict only, and `noSkeletonMayUse` / `verdictOnly` are respected. **A renamed heading now fails the lint** instead of degrading silently.
- One pointer added in `SKILL.md` §4b; the maintenance notes gained the directory entry plus the "the table is an index, not anchors" invariant. `README` / `MEASUREMENTS` / `ADAPTING` updated; `INSTRUCTIONS.md` regenerated.
- The dependency stays one-way: where the export side cannot read the table it falls back to its built-in table, and fact-check never calls the export side.

**Verification**

- `lint-skill 236/236`, `smoke-plugin 27/27`, `jev-verdict 25/25`, `route selftest 48/48`, `route regress 33/33`. (`lint-report` takes a report file and was not run this round; it was not modified either.)

## 2.0.0 — 2026-11-10

**Breaking (usage, not contract)**

- The skill changed from a single verification pipeline to **type → gather → shape**: a question is typed first, then answered with the matching skeleton. **The verdict skeleton's template and headings are byte-identical to 1.5.4**, so the export-side anchor contract is untouched.

**Added**

- **Six report skeletons**: verdict / explainer / causal mechanism (event retrospective · state cause · forward impact) / comparison / survey map / metric card; plus three attachments — for-and-against / experience & recommendation / attribute dimensions. Attachments hang off a primary skeleton and never stand alone.
- **Step 0 premise scan and decomposition**: embedded claims are checked separately; work units are classed P (premise) / N (proper name) / D (definition) / A (analysis) — 10–16 in total, of which 2–3 are decisive.
- **Step 0.3 question health check**: four hard stops — false premise / object never scoped to a comparable level / self-contradiction / object does not exist. A defective question stops the run; it is no longer downgraded into a conditional walkthrough. Interactive sessions must ask; the conservative path is unattended-only and must be declared at the top of the report.
- **Step 0.5 typing gate**: an ordered 12-step tree driven entirely by the **form of the question**, not by its subject; it emits a typing card; confirmation is required when the session is interactive and the work exceeds 3 units or spans kinds, while lightweight tasks proceed directly. A feasibility pass follows — any unit rated "low" must reappear verbatim as a gap item in the report.
- **Step 4c multi-product orchestration**: merge when the evidence sets overlap, split when the shapes are mutually exclusive; a split always ships a one-page overview; sections may not cross-reference each other, so the result stays splittable.
- **Step 5 split into 5a mechanical / 5b manual review**: whatever is mechanically decidable goes to the tools; only the remainder is read by a human.
- **Proper-name discipline**: the body uses the report language's names and originals live only in a table; when translations diverge, the source nature and circulation are checked and the most widely used form adopted; "same object, several translations", "same word, different referents" and "fixed terms" are handled differently; when one object has many names *and* one name covers many objects, switch to an entity table (keyed on period / office or role / key events) plus a many-to-many alias table.
- **New `definition` fact domain**: terminology registry → GB/GB-T and ISO/IEC → prescriptive dictionaries → statutory definitions → learned-society glossaries. News copy, encyclopaedia entries and vendor sites are not definition sources; both the domestic and the international system are consulted; differing definitions are presented side by side, never merged.
- **Bilingual coverage for every skeleton**: Step 4b keeps only the English heading sequence per skeleton; fixed in-section wording moved to [`reference/i18n.md`](./reference/i18n.md) and is read on demand.
- **New tools**: [`tools/lint-skill.mjs`](./tools/lint-skill.mjs) — 221 structural assertions (skeletons, decision tree, verdict anchors, heading-sequence alignment, generated-file sync, `definition` domain); [`tools/lint-report.mjs`](./tools/lint-report.mjs) — report check (name consistency, cross-section references, rumour attribution, gap section, skeleton recognition).

**Other**

- "Stakeholders and contamination surface" is now scoped to the verdict skeleton only; "scope and limits" is written per product kind.
- Rule 2's multi-source requirement now scales with product kind; Step 1 gained a fourth collection exception — search every circulating rendering of a proper name.
- `INSTRUCTIONS.md` regenerated by `tools/make-instructions.mjs`; `package.json` `files` now includes `reference`.
- **The judgement layer changed and was recalibrated**: new `definition` domain, placed first in `DOMAIN_SIGNALS`, trigger anchored with `$`. `route selftest` 44 → 48, `route regress` 30 → 33 (R31–R33 added); all 30 pre-existing cases are unchanged. Recorded in `MEASUREMENTS.md` §10.

**Verification**

- `lint-skill 221/221`, `lint-report 9/9`, `smoke-plugin 27/27`, `jev-verdict 25/25`, `route selftest 48/48`, `route regress 33/33`.
