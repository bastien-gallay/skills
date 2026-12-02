# Changelog

## Unreleased

### Fixed

- **`Source:` lines go under the visuals, not under every table.** Only a visual picked from the *Picking the visual* grid carries a `Source:` line; section tables (TL;DR, Options, Outcomes) cite their sources in their cells. The *Choice* block counts as a table, outside the 60 words of prose allowed between two visuals. Both dogfood reports failed this test on wording the skill could not satisfy.

- **A question for someone else comes with its draft.** An Outcomes row `question` addressed to someone outside the session (a colleague, a maintainer) gets a draft in the *Drafts* appendix, ready to send; a question for the user gets none. The skill did not say, and the dogfood left such a row without one.

- **Children are named the backlog's way even when the config synthesises F-IDs.** A config line "Synthesise an `F-<slug>`" now names only the tortured item, for its report file; the children it spawns take the form the roadmap or the backlog uses. The daily-ops and rhetorix example configs say so. The dogfood found the config and the 0.3.0 naming rule pulling in opposite directions.

- **An older config is completed with the user, not silently.** When the config lacks the fields this version reads (tracker conventions, `Section profile:`, `Report style:`), the run uses inferred values, marked, shows the missing fields as a `diff` with those values, and adds them to the config only after a yes. The lucid-lint config, written before 0.3.0, had none of them and nothing proposed to add them.

## v0.3.1 — 2026-12-02

### Fixed

- **The profile line has one place.** It is the first line of the body, right under the frontmatter and the title; the skill said "first line under the title" while the frontmatter opens the file, and the tests said "the first line".

- **The report names its start-state check.** A `Start state:` line under the profile line says which checks ran (commits, branches, PRs, identifier grep) and what they showed, a check that could not run marked ⚠️. The skill used to keep it in the scratchpad, so both dogfood reports failed the test that asks the report to name it.

- **A Mermaid block that could not be compiled says so.** When `mmdc` is missing or cannot run (no browser for its renderer), the report writes `Mermaid not compiled: <reason>` under the block instead of passing it as checked. The dogfood hit an `mmdc` installed without the browser it needs.

- **The adjacency map is always probed, printed in *full* only.** The technique table said "Always. Required output" while the default *decision* profile does not print it. The probe still runs at intake in every profile and feeds the verdict; the map itself is printed in *full*.

## v0.3.0 — 2026-12-02

### Changed

- **Split is now ✂️, reshape is now 📐.** Readers took the scissors on a reshape verdict as "split the ticket". The scissors now mean split. Reshape gets the set square ("redraw the outline"), and 🧬 leaves the palette (#33).
- **A verdict emoji never appears without its word.** The report heading, the verdict line and any label derived from the verdict print `📐 reshape` and `✂️ split` in full, so the word settles what the emoji leaves open (#33).
- **Report metadata moves to YAML frontmatter.** `promote_worthy` and `output_type` open the report as frontmatter instead of closing it as a fenced block that readers skipped or asked about. The body carries only what a reader reads (#42).
- **The first run writes `.feature-torture.md` when none exists.** The values the run inferred (paths, unstarted rule, roadmap shape, tracker conventions) land in the project config, each inferred one marked, so later runs read them instead of inferring them again on every item (#43).
- **Status claims in the input documents are verified, not only the feature's start state.** Every ✅ / done / fixed claim the verdict depends on is checked against the repo or the tracker, with its source and the date read. A false claim is flagged in the report where it sits, and in the run summary (#39).
- **The shape check no longer stops a run over several items.** When the user names two or more items, a policy input takes path (b), a bundle takes path (b) on the decision that blocks the most others, and any other shape is listed in the run summary for the user to pick. Each such report opens with the path taken and why. A single-item run still asks (#41).
- **An Outcomes table sits right under the verdict.** One row per follow-up (`Follow-up | Action | Where | Owner`) says what the verdict means in the tracker: `create`, `close`, `comment`, `relabel`, `keep`, `message`, `no ticket` or `question`. The owner of an existing ticket is read before any action on it, and an action on someone else's ticket becomes a message to them. Every outside write gets a draft in a *Drafts* appendix, outside the word budget, never sent. A run over several items ends with one table of every outcome, grouped by action (#36, #40).
- **Follow-ups are named the way the project's backlog names them.** The intake reads the tracker's title rule, its keys and what the team does without a ticket. `F-<slug>` names are kept only for a roadmap that uses F-IDs (#34).
- **Reports are written in the show-me style by default.** The verdict is one line led by a bold verb, then a visual picked from what the content says (flowchart, sequence, diff, chart, gantt or matrix) with its source under it; the other sections move from paragraphs to the tables they carry. The word budget now counts prose only. `Report style: prose` in the config brings paragraphs back (#32).
- **A report prints the sections its reader needs.** Three section profiles: *triage* (verdict, Outcomes, TL;DR, children, open questions), *decision* (triage plus options, choice, spec stub, techniques; the default) and *full* (every section, the whole ADR included). The profile is inferred from the request or read from the config, never asked, and named on the report's first line. The verdict, its Outcomes, the cross-label refutations and the sources are printed in every profile (#35).
- **Several items named together run as a batch, one background agent per item.** The run is announced in one line (the user can ask for sequential instead), the config is read or written first, and each agent gets its item, the config, its report path and only the titles of the other items. Agents return their verdict, their Outcomes and what they depend on; this session then merges shared follow-ups, flags contradictions between verdicts and orders dependent items in the run summary (#37).
- **Side effects after each report are declared once, in the config.** An `After each report` table lists each effect with its command template, its scope (local or external) and whether it is pre-approved. Local effects (board note, verdict label, session message) run after the report is written; external ones run only when pre-approved and after one confirmation at the start of the run, otherwise they stay drafts. The report ends by saying which effects ran, which were drafted and which failed (#38).

## v0.2.0 — 2026-05-06

### Added

- **Shape check before picking.** When the user names a specific target that isn't a roadmap row (a release-cut block, a policy question, a coupled bundle of decisions), the skill now emits a structured *Detected / Why / Pick* block with three paths: (a) reframe as a feature, (b) torture as a single decision and write `policy-<slug>.md` with the feature-only artefacts dropped, (c) bail to `/brainstorm`. Replaces ad-hoc, in-session improvisation of the bounce.
- Path (b) keeps the diamond loop, the 6-label verdict palette, the post-converge cross-label challenge, and the length budget; drops F-ID, spawned children, and "make me dream"; re-targets the adjacency map to decision-adjacency.
- Hard cap on path (b): one decision per session. Bundles are refused and routed to `/brainstorm` or split across sessions.
- Three regression cases added to `tests.md` (Block A release ritual, v0.2.5 scope question, 3-decision bundle).

### Notes

- No new flags or invocation surface — detection is automatic from input shape.
- Standard feature-row runs are unchanged; the shape check only fires when invoked with a non-feature target.

## v0.1.0 — 2026-05-05

Initial promotion from `~/.claude/skills/feature-torture/` to a standalone repo with full distribution scaffolding (mirrors `bfw`).

### Added

- v3 prompt with 6-label verdict palette (👍 ship · ✂️ reshape · ⏸ park · 🧬 split · 👎 kill · 🤷 defer-decision).
- **Post-converge cross-label challenge** (mandatory; tests the two nearest neighbours and either flips the verdict or records refutations in *Choice*).
- **Start-state check as primary gate** — `git log` / branch grep / `gh pr list` / codebase grep run before committing to a torture, even when the marker says unstarted.
- `{{UNSTARTED_RULE}}` placeholder (prose rule, supersedes the single-axis `{{UNSTARTED_PATTERN}}`).
- Closed technique list (18 techniques across 4 phases) with audience-fit column.
- 5 example configs covering 5 roadmap shapes: lucid-lint (markdown table with `☐`/`🚧`/`✅`), secondary-corpus (`- [ ]` task list), daily-ops (`- [ ]` + `- [/]` in-progress), jira_analytics (FR-prose, multi-axis status), rhetorix (suggestion-list, no status).
- `tests.md` corpus criteria (per-report, aggregate, verdict-correctness gates).
- `improvements-queue.md` (10 items, 1 closed, triage table).

### Pre-promotion validation (8 reports across 4 repos)

Verdict distribution: 👍 25 % · ✂️ 12.5 % · ⏸ 25 % · 🧬 25 % · 👎 12.5 % · 🤷 0 %. All six labels populated except 🤷 (rare-by-design). Start-state check caught 2 stale roadmap rows. secondary-corpus ✂️ ship-rate 7/8 (88 %) within one week confirmed bucket-naming was correct.
