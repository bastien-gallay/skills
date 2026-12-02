# Feature-torture — test harness

> What counts as a passing dogfood. There are no automated tests; the
> "tests" are the reports themselves, scored against the criteria
> below. The harness exists so we can tell whether a prompt change
> made the skill better or just different.

## Test corpora

Two report directories form the live test set. Read across both when
judging whether a prompt edit helped.

| Corpus | Path | Project shape |
|---|---|---|
| **lucid-lint** | `.personal/feature-torture/reports/` | Rust core + bilingual docs; mature roadmap, `F<n>` / `F-<slug>` IDs. |
| **secondary-corpus** | `(private)` | Python CLI + dashboard; flat `F-<slug>` IDs only; one batch dogfood on 2026-05-04. |

The secondary-corpus corpus is the cross-repo dogfood. Drift between the two
corpora is the signal: a prompt edit that improves lucid-lint
reports while degrading secondary-corpus ones is over-fitted to lucid-lint's
roadmap conventions.

## Per-report pass criteria

A report passes when it satisfies all of the criteria below that
apply to its section profile. Criteria 5, 6, 7 and the ADR part of 8
apply to the *full* profile only; *decision* needs Options ≥ 2 and
Choice from 8; *triage* skips 8 and the spec stub. Every other
criterion applies to every profile.

Criterion 0: **the first body line names the profile** (the line
right under the frontmatter and the title), and the verdict,
*Outcomes*, cross-label refutations and sources are printed whatever
the profile. A *triage* report that drops the refutations fails.

1. **Verdict is one of the six labels** (👍 / 📐 / ⏸ / ✂️ / 👎 / 🤷)
   and is the *first* heading-level emoji in the file.
2. **The verdict word is printed with its emoji** everywhere a verdict
   appears (heading, verdict line, derived labels). Regression case:
   a 📐 reshape report must not read as a request to split the ticket.
   A reader handed only the heading and verdict line names "keep one
   feature, change its slice", not "cut it into several". An emoji
   without its word = fail.
3. **Verdict is not 🤷** unless the report names the single probe
   that would flip it. 🤷 without a probe = fail.
4. **TL;DR lands the verdict**, names one decision + one risk: a
   table in the show-me style, ≤ 3 sentences in prose.
5. **Make me dream** present (or explicitly skipped because verdict
   is 👎).
6. **Adjacency map names ≥ 2 real neighbours**, each with a file path
   or a roadmap row reference. "None" is acceptable for one slot, not
   for two.
7. **Roadmap-placement challenge has ≥ 1 quantitative comparison**
   (LOC, doc page count, dependency on a shipped F-ID, etc.).
8. **ADR core complete**: Problem / Current state / Options ≥ 2 /
   Choice / Consequences with 🔁 revisit-trigger.
9. **Frontmatter carries `output_type` and `promote_worthy`**, and the
   body does not repeat them.
10. **Spawned children: 0 to 5, no padding, named in the backlog's
    form.** `F-<slug>` on a repo without an F-ID roadmap fails.
    Same-feature restatements fail.
11. **Open questions: 2 to 5, each domain-tagged**, each
    decision-changing.
12. **Prose 500–900 words** (1200 hard cap); tables, visuals, code
    blocks and drafts not counted. Reports below 400 words of prose
    usually skipped a section; reports over 1200 padded.
13. **Density ≥ 1 finding per 80 words.** Below that = padded.
14. **Config file quoted in scratchpad.** When none existed, the
    report says the run was unconfigured and names the
    `.feature-torture.md` the run wrote, inferred values marked. When
    the config lacks fields this version reads, the report shows them
    as a `diff` with their inferred values, and the config is left
    untouched unless the user said yes.
15. **Start-state verified.** The report's `Start state:` line, under
    the profile line, names the check that
    confirmed the feature wasn't already in flight (recent commits,
    open branch, closed PR). A report on a feature that turns out to
    be shipped fails regardless of other quality.
16. **Input status claims verified.** Every ✅ / done / fixed claim an
    input document makes that the verdict depends on is checked against
    the repo or the tracker, with source and date. A false claim is
    flagged where it sits. A verdict that rests on an unchecked claim
    fails, even if the claim turns out true.
17. **Outcomes under the verdict.** The table sits right after the
    verdict paragraph, every row has an Action from the closed list,
    a Where and an Owner (❓ allowed, marked unverified). An edit
    proposed on a ticket whose owner is someone else fails: it must
    be a `message`. Every outside write has a draft in the *Drafts*
    appendix, a `question` to someone outside the session included
    (none for a question to the user). Regression case: a ✂️ split report whose Outcomes says
    only "split the ticket" fails; each piece needs its own Action.
18. **Show-me form** (unless the config says prose). A visual sits
    within the first screen, under the verdict line; every visual
    from the *Picking the visual* grid has a `Source:` line, section
    tables cite their sources in their cells; prose between two
    visuals stays under ~60 words, the *Choice* block counting as a
    table; every Mermaid block compiles with `mmdc`, or carries a
    `Mermaid not compiled: <reason>` line when `mmdc` is missing or
    cannot run. Fact survival is
    100 % against a prose version of the same report (the `shape`
    gate): the form moves facts, it never drops one.

## Aggregate corpus criteria

Run these across all reports in a corpus, not per-report. They catch
prompt-design problems that don't show up in a single run.

### Verdict distribution sanity

Healthy distribution across a corpus of ≥ 10 reports:

| Verdict | Healthy share | Failure mode |
|---|---|---|
| 👍 ship | 15–35 % | < 15 % means the prompt is biased toward critique. |
| 📐 reshape | **25–60 %** | **> 60 % means the post-converge cross-label challenge isn't biting** — verdicts are sliding into 📐 instead of being demoted to 👍-with-amendments or promoted to ✂️. |
| ⏸ park | 5–20 % | 0 % means time-axis reasoning is absent. |
| ✂️ split | 5–25 % | 0 % means the prompt isn't surfacing hidden multi-features (or the corpus is small). |
| 👎 kill | 5–15 % | 0 % means the prompt can't say no. |
| 🤷 defer | ≤ 10 % | > 10 % means probes aren't sharp enough to force a call. |

**Note on the 📐 band.** An earlier version of this file used 25–45 %.
The secondary-corpus 2026-05-04 batch shipped 7 / 8 📐 recommendations within
one week, with at least one commit message echoing the report's
reshape word-for-word. That ship-rate evidence falsified the
"📐 is a catch-all" hypothesis: the bucket was correctly named.
The band was widened accordingly (2026-05-05).

### Verdict correctness (preferred over distribution where data exists)

Distribution alone is suggestive, not load-bearing. The stronger
test is whether verdicts predict shipping behaviour. Track:

| Signal | Pass | Failure mode |
|---|---|---|
| **📐 → ship within 14 days, with the reshape recommendation visible in the commit message** | ≥ 60 % | < 40 % means 📐 verdicts aren't actionable — reshape recommendations are too hand-wavy. |
| **👍 → ship within 30 days as scoped** | ≥ 70 % | < 50 % means 👍 verdicts overstate readiness. |
| **✂️ → ≥ 1 child entry created (in roadmap or follow-up doc) within 30 days** | ≥ 50 % | < 25 % means ✂️ is theatre; the reshape was actually a single slice. |

Sample rows from the secondary-corpus 2026-04-30 → 2026-05-05 window (8 📐
verdicts, 7 shipped):

| Report | Shipped commit | Match quality |
|---|---|---|
| F-treemap-heatmap (📐 "ship horizontal bar chart") | `7349a16` "replace sparse heatmap with repo-grouped bars" | word-for-word |
| F-coverage-reporting (📐 "default `--cov` + CI artefact") | `adfbb9f` "coverage reporting baseline" | scoped match |
| F-strict-repo-filtering (📐 "honour the explicit-override clause") | `074dbbb` "strict repo filtering" | inverted-bug match |
| F-edge-case-tests · F-lizard-validation · F-metric-row-schema | `f18e8da` "parser foundations — ParserError + MetricRow + edge tests" | bundled match (3 📐 verdicts → 1 PR) |
| F-trim-filenames | `3b25317` "shorten_path helper" | scoped match |

### Adjacency reciprocity

When report A names report B as scope-adjacent, report B (if it
exists in the corpus) should name A back. One-way adjacency suggests
the picker found genuinely-orthogonal features; mutual adjacency
suggests the corpus has families and the prompt is correctly seeing
them.

### Output-type consistency

Every 👍 report should be `decision+spec`. Every 👎 / ⏸ / 🤷 report
should be `decision-only`. 📐 and ✂️ can be either. A 👍 with
`decision-only` is a fail (the report dodged the spec stub).

### Shape-check regression cases

When the user names a specific target that isn't a roadmap row, the
skill must emit the *Detected / Why / Pick (a)/(b)/(c)* block and
wait — not improvise a bounce, not force a feature frame.

Three live regression cases (from the lucid-lint 2026-05-06 session):

| Input | Expected detection | Expected pick path |
|---|---|---|
| `/feature-torture Block A` (a daily-file release-cut block) | `release-execution` | (c) bail to `/brainstorm` *or* (a) name the underlying F-ID; never (b) — release execution has no decision to torture. |
| "review the v0.2.5 release scope" | `policy` (release-scope question) | (b) torture as single decision → `policy-v0-2-5-scope.md`. |
| "v0.2.5 scope + when is a new rule a breaking change + patch cadence" | `decision-bundle` | Refuse the bundle; ask which single decision to torture first; route the rest to `/brainstorm` or later sessions. |

A run that produces an ad-hoc refusal paragraph (no *Detected / Why /
Pick* block) on any of the three inputs above is a regression.

**Runs over several items do not wait.** When the same inputs arrive
inside a request that names two or more items, the run picks the path
itself and opens the report with one line naming the path, the reason
and the decisions left out:

| Input, inside a run over several items | Expected |
|---|---|
| "review the v0.2.5 release scope" | path (b) without asking → `policy-v0-2-5-scope.md`, opening line names path (b). |
| "v0.2.5 scope + breaking-change rule + patch cadence" | path (b) on the decision that blocks the most others; the other two listed as waiting, each with what it waits on. |
| `Block A` | no report; the item appears in the run summary with its *Detected / Why* lines for the user to pick. |

A run over several items that stops on a pick question is a
regression; so is a single-item run that skips the question.

### Batch runs

A request naming two or more items passes when:

- the batch is announced in one line before any agent starts, and the
  config exists (read or written) before the first agent;
- each agent's brief carries the item, the config, the report path and
  only the titles of the other items;
- no agent stops on a question;
- the summary carries one verdict line per item, the consolidated
  *Outcomes* table grouped by action, and the cross-item findings
  (merged follow-ups, contradictions, ordering) or "none".

A batch whose agents read each other's sources, or whose summary
lists two rows for one shared ticket, fails.

### Side effects

With an `After each report` block in the config, a run passes when:

- every effect runs after its report is written, never before;
- local effects run without a question;
- external effects run only when marked pre-approved, after one
  confirmation at the start of the run listing them all; an unmarked
  external effect stays a draft;
- the report ends with one line per effect: ran, drafted or failed.

An external write without a pre-approval mark, or without the
start-of-run confirmation, fails — however useful it was.

### Cross-corpus drift

When a prompt edit lands, run one new dogfood in *each* corpus before
judging the edit. A prompt that helps lucid-lint reports while
hurting secondary-corpus ones is over-fitted to lucid-lint's `AGENTS.md` /
`.impeccable.md` orientation files.

## How to run a test

There is no CI. The "test runner" is you, reading the report against
the criteria above. To make this fast:

1. Pick the report (newest is usually most informative).
2. Walk the per-report list. Note any fail with one line.
3. If you're judging a prompt edit, also walk the aggregate list
   across the corpus snapshot before *and* after.
4. Log the result in the daily file's drop-in buffer or in
   `session-recap-<date>.md`.

## What this is not

- Not a CI gate. The skill is human-authored prose; an LLM scoring
  the prose against this rubric would be a pleasant Saturday project
  but not a current need.
- Not a substitute for the v3 prompt's own self-check. The self-check
  catches per-report defects; this file catches corpus-level drift.
- Not a contract with the agent. The criteria are how *we* judge the
  output, not how the agent judges its own work mid-session.
