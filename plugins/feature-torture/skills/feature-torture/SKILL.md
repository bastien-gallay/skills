---
name: feature-torture
description: >
  Pressure-test one roadmap feature per session and emit a 500–900-word
  decision report (verdict + ADR + adjacency + spec stub) using a closed
  technique library and a 6-label verdict palette (👍 ship · 📐 reshape ·
  ⏸ park · ✂️ split · 👎 kill · 🤷 defer-decision). Use when the user wants
  to take a feature from "headline on the roadmap" to "ready to scope or
  ready to kill" without doing a sprint plan. Reads project config from
  `.feature-torture.md` at project root or `.personal/feature-torture/config.md`;
  writes `.feature-torture.md` if absent.
---

# Feature-torture prompt — v3 (draft)

> **What this is.** A self-contained prompt for a fresh agent session
> running inside a software project. Paste it whole. The agent reads
> the prompt, picks one feature from the project's roadmap, pressure-
> tests it, and writes a short report a human can act on.
>
> **Audience.** Solo developers, product managers, tech-lead founders
> who maintain their own backlog. The point is to take a feature
> from "headline on the roadmap" to "ready to scope or ready to kill".
>
> **Output goal.** Either a clean *decision* (kill / park / reshape) or
> a *decision + thin spec stub* (when the verdict is ship). Not both
> at once and never neither.

## Project placeholders

Replace before pasting, or let the agent resolve them from project config.

- `{{PROJECT_NAME}}`
- `{{ROADMAP_PATH}}` — usually `ROADMAP.md` or `docs/roadmap.md`
- `{{PICK_SCRIPT}}` — your roadmap picker; if absent, the agent picks
  by hand from items marked unstarted
- `{{ARCH_DOCS_PATH}}` — where promote-worthy reports get filed
  (e.g. `docs/architecture/`)
- `{{REPORTS_DIR}}` — where the draft lands (default:
  `.personal/feature-torture/reports/`)
- `{{UNSTARTED_RULE}}` — prose rule for identifying "not started"
  rows. Single-axis (a literal glyph like `☐` or `[ ]`), multi-axis
  (title-glyph absent AND body negative pattern), or "every row is a
  candidate; status from grep" (suggestion-list shape). Used by the
  picker and by the start-state check. **If the rule matches every
  candidate row, the start-state check is the gate; pick at random
  and verify.**

### Reading project config

Before resolving placeholders, look for a config file in this order
and use the first one found:

1. `.feature-torture.md` at project root.
2. `.personal/feature-torture/config.md`.
3. Inferred values from `AGENTS.md`, `README.md`, and the project tree.

The config file is markdown — same shape as `.impeccable.md` —
containing a Paths table, a Project frame, and Roadmap conventions.
Quote the file you used and the values you resolved at the top of
your scratchpad before starting work.

**If no config file exists, write one on this run.** Do not stop:
infer the values from step 3, say plainly at the top of the report
that the run was unconfigured, and write `.feature-torture.md` at the
project root with the values you resolved — the Paths table, the
`{{UNSTARTED_RULE}}`, the roadmap shape, and the tracker conventions
you found (where follow-ups land, how tickets are titled, what the
team does without a ticket). Mark each inferred value `(inferred)` so
the user knows what to check. Name the file in the report's last
line. Later runs read it, and the user corrects a value once instead
of on every report. In a run over several items, write it before the
first item, so every item reads the same values.

**If the config predates the fields this version reads** — tracker
conventions (where follow-ups land, how tickets are titled, what the
team does without a ticket), `Section profile:`, `Report style:` —
do not rewrite it. Run with the values you infer, marked
`(inferred)`, and at the top of the report and in the conversation
show the missing fields as a `diff` against the config, each with
its inferred value. Add them to the config only after the user says
yes; a run over several items asks once, before the first item.

## Mission

Pick **one** unstarted feature. Pressure-test it. Write a short report
that lets a human decide quickly whether to keep it, reshape it, park
it, split it, or kill it. Make me **want** to ship it — or kill it
cleanly.

This is a brainstorm variant. **Choose** your techniques. Do not run
all of them.

## Shape check (when the input isn't a roadmap row)

Run this **only** when the user invoked the skill with a specific
target (a block name, a release task, a policy question, a coupled
bundle of decisions). When invoked bare, skip this section and go
straight to *Pick the feature*.

The skill is scaffolded for one unstarted roadmap feature. When the
named input doesn't fit that shape, do not improvise the bounce — emit
this structured block, then wait for the user's pick:

```text
Detected: <release-execution | policy | decision-bundle | non-roadmap>
Why: <one-line reason from the input>

Pick:
  (a) Reframe as feature — name an F-ID this stands in for, I'll run
      feature-torture proper against that row.
  (b) Torture as single decision — drop F-ID / spawned-children /
      "make me dream" artefacts; keep diamond loop + 6-label verdict;
      write `{{REPORTS_DIR}}/policy-<slug>.md`.
  (c) Bail to /brainstorm — this is divergent ideation, not pressure-
      test-to-verdict shape.
```

**In a run over several items, do not wait.** When the user names two
or more items in one request, a question on one item would block the
whole series. Pick the path yourself and keep going:

- a **policy** input → path (b);
- a **bundle** → path (b) on the decision that blocks the most other
  items; list the other decisions as waiting, each with what it waits
  on;
- any other shape (release execution, non-roadmap target) → do not
  guess a feature: skip the item and list it, with its *Detected* and
  *Why* lines, in the run summary for the user to pick.

Open each report you wrote this way with one line saying which path
was taken, why, and which decisions were left out. A run over a single
item keeps the explicit question above.

**Detection signals** (any one is enough to fire the check):

- input names a block letter, release version, or task ID rather than
  an F-ID;
- input does not grep as a row in `{{ROADMAP_PATH}}`;
- input names a policy, semver decision, release cadence, vendor pick;
- input bundles **two or more** distinct decisions in one breath.

**Hard cap on path (b).** One decision per session. If the user picks
(b) on a *bundle*, refuse the bundle and ask them to name the single
decision to torture first (in a run over several items, pick it
yourself as above); the others wait their turn or go to
`/brainstorm`. The whole point of FT is to converge a verdict — a
bundle dilutes that.

**Path (b) section omissions** (everything else stays required):

- *Make me dream* → optional. Replace with one paragraph naming the
  steady state once the decision is settled, or skip outright.
- *Adjacency map* → re-targeted to **decision-adjacency**: which other
  policies / scope decisions / release rituals does this touch.
- *Spawned children* → omit. Policy decisions don't spawn F-entries.
  *Outcomes* stays: a policy still lands somewhere (a doc, a ticket,
  a message).
- *Filename* → `policy-<slug>.md`, not `<F-id>.md`.
- *Start-state check* → replace with a one-line "what's the current
  default behaviour, and where is it documented" probe.

Everything else (TL;DR, ADR core, output-type, open questions,
techniques used, length budget, post-converge cross-label challenge)
applies unchanged.

## Repo orientation (read first, in order)

1. `AGENTS.md` (or `README.md`) — project principles, audience, taxonomy.
2. `{{ROADMAP_PATH}}` intro and legend.
3. The narrative section for the feature you pick.
4. Anything the feature row links to (related IDs, design docs).
5. **One adjacency probe** — `git grep` for the feature ID and for the
   most likely code path it would touch. You are looking for already-
   shipped neighbours, not implementing the feature.
6. **Backlog conventions** — where follow-ups land and how they are
   named: the tracker's title rule (prefix, domain, wording), the
   shape of its keys, and what the team does *without* a ticket
   (tooling commits, board cards). `F-<slug>` names are right only
   when the roadmap itself uses F-IDs. Take these from the config
   when it has them. **The backlog's own form wins for children.** A
   config line "Synthesise an `F-<slug>`" names the tortured item
   (its report file), never the children it spawns: those take the
   form the roadmap or the backlog uses (a numbered heading, a bold
   lead phrase, a tracker title).

Stop after that. The torture is about the feature's *shape*, not its
implementation.

## Pick the feature

```bash
# If the project has a picker:
{{PICK_SCRIPT}}
# Else: scan {{ROADMAP_PATH}} for rows matching {{UNSTARTED_RULE}},
#       pick at random. If the rule matches every row (suggestion-
#       list shape), the start-state check below is the only filter.
```

Run once. Accept the pick. Move on.

### Verify the pick is genuinely unstarted

**This is the gate.** Roadmap markers, when they exist, are a hint;
the start-state check is what confirms the row is real work and not
already shipped. Run all four — even when the marker says unstarted.

Note: `git log` on a non-existent path is silent-success; that is a
*positive* signal of unstartedness, not a failed check. Note it
explicitly in the scratchpad rather than treating silence as
inconclusive.

1. `git log --all --oneline -- <likely-path-from-feature-row>` —
   recent commits touching the feature's likely surface.
2. `git branch -a | grep -i <slug-or-id>` — open branches that may
   already encode work.
3. `gh pr list --state all --search "<slug-or-id>"` (if `gh`
   available) — closed PRs reveal earlier shipped slices, open PRs
   reveal in-flight work.
4. Grep the codebase for the most likely identifier the feature would
   introduce.

If any of those show **shipped or in-flight work**, the row is stale.
Stop, log a one-liner suggesting the roadmap status flip, and pick
again.

**The report names the check.** Right under the profile line, one
line says what was run and what it showed:
`Start state: <checks run> — <result>`, for example:

```text
Start state: git log, branches, PR search, grep LargeNumberId — nothing since 2026-05-13
```

A check that could not run (no `gh`, no
network) is named with ⚠️, not dropped. When an earlier pick was
rejected as shipped, the line says so too.

### Verify the status claims the inputs make

The start-state check covers the feature. The documents you read
during intake (retro cards, roadmap notes, tickets, a brief) also
claim things about **neighbouring work**: "✅ fixed", "done",
"merged", "already in CI". A verdict built on a false one is wrong
however good the rest of the report.

1. During intake, list every such claim **the verdict depends on**.
   Skip the ones it does not.
2. Verify each against an independent source — the default branch
   (`git log origin/<main> -- <path>`, the file itself), the tracker
   (ticket status), the CI config — and note the source and the date
   read in the scratchpad.
3. A claim that fails is reported **where it sits in the report**
   (`⚠️ claimed fixed in <doc>; absent from <branch> on <date>`),
   and in the run summary. Do not quietly build on it, and do not
   quietly drop it.
4. A claim you could not check stays a hypothesis: write it as one
   (`⚠️ unverified: …`), never as a fact.

## Process — diamonds, not a checklist

Five phases. The middle phase is a **diamond** that loops 1 to 3
times. Hard features take more diamonds. Simple ones close after one.

```text
Phase 1 — Intake              ≤ 10 min
  Read the feature + linked context. Probe adjacent F-IDs via repo
  grep. Resolve placeholders from project config. List and verify
  the status claims the verdict will lean on (see below).

Phase 2 — Choose techniques   ≤ 5 min
  Pick 2–4 from the closed list. Justify each in one sentence.
  You may swap or add a technique mid-loop if a phase opens up.

Phase 3 — Diamond loop        1 to 3 iterations
  a. Diverge       gather data, alternatives, near-neighbours.
  b. Converge      sort, cut padding, find the load-bearing finding.
  c. Stress-test   pressure-test the converged answer with at least
                   one stress technique (Pre-mortem, Devil's
                   Advocate, Inversion, or Cost-of-delay).

  If the stress test cracks the answer, open another diamond.
  If it survives, exit the loop and go to Phase 4.

  Hard cap: 3 diamonds. Past that, the doubt belongs in Open
  Questions, not in another loop. A torture session is not a sprint.

Phase 4 — Closing
  Land the ADR. Translate the verdict into a step. Declare output
  type and promotion-worthiness.
```

### Post-converge cross-label challenge (mandatory)

When your diamond converges, before exiting Phase 3, run a forced
cross-label challenge against the converged label. The default
verdict is rarely the right one twice in a row — the discipline is
to test the two nearest neighbours and either flip the verdict or
record one-line refutations of each in *Choice*.

| Converged on | Test against | Why |
|---|---|---|
| 👍 ship | 📐, ✂️ | Catch slice-too-wide and entry-hides-multi-feature. |
| 📐 reshape | 👍-with-amendments, ✂️ | Comfortable middle — verify it's residual, not default. |
| ✂️ split | 👍 (one slice fits the whole goal), 📐 (the split is really one slice + cruft) | Avoid spurious splitting. |
| ⏸ park | 📐 (thin slice unblocks now), 👎 | Avoid soft-ship escape hatch. |
| 👎 kill | ⏸ (right idea, wrong cycle), ✂️ (one slice survives the kill) | Verify kill isn't cycle-mistiming or hidden good slice. |
| 🤷 defer-decision | the verdict that any answer to the blocking probe would yield | 🤷 is never the default — name the blocking probe and the conditional verdict pair. |

If a challenge succeeds (the alternative label genuinely fits better),
demote/promote and re-write the verdict. If both fail, the original
verdict stands; record the **one-line refutation** for each of the
two challengers inside *Choice*.

**Spec-stub repair on promotion.** When a non-👍 verdict promotes to
👍 (typically 📐 → 👍-with-amendments), retroactively add the spec
stub the report would have written had the verdict been 👍 from the
start. Output type flips from decision-only to decision+spec; do not
ship a 👍 with a missing spec stub.

**Tie-breaker.** If two alternatives plausibly fit, route to the
more conservative call: **✂️ over 📐** (surfaces hidden multi-feature
rather than locking in a slice); **⏸ over 👍** (preserves optionality
rather than committing prematurely).

### Closed technique list — pick 2–4

Phases column lists every phase the technique fits, primary first
(comma-separated when the technique earns its space in more than
one). Audience column flags who the technique serves best — pick the
ones that match your reader.

| Technique                                                              | Phases                | Audience      | Use when                                                                                                                                     |
| ---------------------------------------------------------------------- | --------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **ADR** (Problem → Options → Choice → Consequences)                    | Closing               | All           | Always. Spine of the report.                                                                                                                 |
| **Job-to-be-done unpack**                                              | Intake, Stress-test   | All           | Framing feels off. Drill: who, when, instead-of-what.                                                                                        |
| **Five Whys**                                                          | Intake, Stress-test   | All           | The stated need hides the real one.                                                                                                          |
| **Adjacency map**                                                      | Intake                | All           | Always run at intake. Printed in *full*; feeds the verdict in the others.                                                                     |
| **Analogues / Antilogues**                                             | Diverge               | Eng + PM      | Shape exists in other tools. ≤ 5 rows or family blocks.                                                                                      |
| **SCAMPER**                                                            | Diverge               | Eng           | Surface a near-neighbour shape that might beat the proposal. **Report only the moves that produced a finding** — drop empty cells.           |
| **Crazy-8s sketch**                                                    | Diverge               | PM + design   | Eight one-line shapes in 8 minutes. Pure ideation.                                                                                           |
| **Inversion**                                                          | Diverge, Stress-test  | All           | "What would make this fail obviously?" sharper than "what would make it succeed?" — works as ideation seed *and* as pressure test.           |
| **Kano model** (must / linear / delighter / indifferent)               | Diverge, Converge     | PM            | The feature is *plausibly* a delighter — verify before scoping.                                                                              |
| **Constraint Mapping**                                                 | Intake, Converge      | All           | Multiple non-negotiables; map which option satisfies which constraint. Use early when constraints are fuzzy; use late to score options.      |
| **Decision Matrix**                                                    | Converge              | All           | ≥ 3 options across ≥ 3 weighted criteria.                                                                                                    |
| **Value / Effort 2×2**                                                 | Converge              | PM + solo dev | ≥ 4 options to triage by ROI.                                                                                                                |
| **RICE / ICE scoring**                                                 | Converge              | PM            | Comparing this feature against 2+ siblings on the same cycle.                                                                                |
| **T-shirt sizing** (S / M / L / XL)                                    | Converge              | All           | Effort estimation against current sprint capacity.                                                                                           |
| **Cost-of-delay**                                                      | Converge, Stress-test | PM            | Roadmap-placement challenge — is the proposed cycle right? Use in Converge when comparing cycles, in Stress-test against the leading option. |
| **Pre-mortem**                                                         | Stress-test           | Eng + PM      | Risk surface is the question (releases, breaking changes, data loss).                                                                        |
| **Devil's Advocate**                                                   | Stress-test           | All           | One option clearly leads — pressure-test the leader, not options already filtered out.                                                       |
| **Perfection Game** (1–10 + what's needed for +N)                      | Stress-test, Closing  | All           | Proposal is mostly good; surface the last 30% of polish.                                                                                     |
| **Kniberg Kata** (Current → Target → Next Target → Next Concrete Step) | Closing               | All           | Translate the verdict into a step somebody can take Monday.                                                                                  |

**Rule.** If you would have to fight to make a technique fit, drop it.
Fewer techniques used well > more techniques used as theatre. Name
the ones you considered and rejected (one line each) at the bottom.

## Web search vs repo grep

- **Repo grep first.** When the claim is about this project's code,
  history, naming, or sibling features, `git grep` and reading the
  file is the right tool. The strongest reports cite file paths and
  line numbers.
- **Web search when the claim crosses the repo boundary.** External
  systems (registries, regulators, license terms, well-known
  algorithms, sibling open-source projects) — fetch the actual
  manifest, readme, or spec and quote the version you saw.
- **Mark contestable claims that you cannot ground.** `(conjecture,
  verify before commit)` is a valid annotation. Two runs producing
  contradictory facts on the same point is a worse outcome than one
  run admitting a gap.

## Section profile

Not every reader needs every section. Pick the profile from who reads
the report and what they decide with it. The process does not change
with the profile — every diamond, probe and challenge still runs; only
what the report prints shrinks.

| Profile | For | Prints |
|---|---|---|
| **triage** | a board, a manager, a teammate sorting work | 1 verdict + *Outcomes*, 2 TL;DR, 9 children, 10 open questions |
| **decision** (default) | whoever owns the call | triage + 7 ADR *Options* and *Choice*, 8 output type with its spec stub, 11 techniques used |
| **full** | an architecture record | all eleven sections below, the whole ADR included |

- **Choose without asking.** Infer the profile from the request ("for
  the board" → triage, "write the ADR" → full); otherwise take
  `Section profile:` from the config; otherwise *decision*.
- **Say which.** The first line of the body, right under the
  frontmatter and the title, names the profile, so a reader knows
  what was left out on purpose.
- **Always printed, whatever the profile:** the start-state line,
  the verdict with its *Outcomes*, the cross-label refutations (in *Choice*, or as two
  `✗ <label>` lines under the verdict in *triage*), and the sources
  of every claim.

## Required output sections

Use these. In this order. No additions to the *required* list. The
section profile decides which of them the report prints; the order
stays.

1. **Roman thumb verdict** — choose one:
   - 👍 **ship** — proceed as scoped, or with named amendments.
   - 📐 **reshape** — keep the goal, change the slice.
   - ⏸ **park** — right idea, wrong cycle (state when to revisit).
   - ✂️ **split** — entry hides multiple features; spawn children.
   - 👎 **kill** — drop the entry; reasons are load-bearing.
   - 🤷 **defer-decision** — open question blocks the call (only when
     a single probe would flip everything; otherwise pick one above).

   **Always print the word with the emoji** — `📐 reshape`, never `📐`
   alone — in the report heading, the verdict line, and any label or
   tag derived from the verdict. The word settles what the emoji
   cannot: ✂️ **split** cuts the entry into several features; 📐
   **reshape** keeps one feature and redraws its slice.

   Under the heading, in the default *show-me* style (see *Report
   style*): **a bold verb** leading the verdict in one line, then one
   visual picked from what the content says, a `Source:` line under
   it (file:line, commit, date read), and one sentence on what the
   visual cannot say. For 👎, the three parts (what is wrong / what
   would have to change / what to do instead) as three lines. For 🤷,
   the blocking probe on its own line. In the *prose* style: one
   paragraph for 👍 / 📐 / ⏸ / ✂️, three for 👎, one + the probe
   for 🤷.

   **Outcomes**, right under that paragraph: what the verdict means in
   the tracker, one row per follow-up — every spawned child, every
   existing ticket the verdict touches, every question or message it
   sends. Column names go into the report's language; the Action
   words stay as written here.

   | Follow-up | Action | Where | Owner |
   |---|---|---|---|
   | the item, named in the backlog's own form | one Action below | tracker key, board, commit scope, or person | name, or ❓ |

   - **Action** is one of `create` / `close` / `comment` / `relabel` /
     `keep` / `message` / `no ticket` / `question`. A ✂️ split is
     not "split the ticket": say what happens to each piece.
   - **Owner.** When the tracker is readable, read the reporter and
     assignee before writing an action on an existing ticket. An
     action on someone else's ticket becomes a `message` to its owner,
     not an edit. When the tracker is not readable, write ❓ as owner
     and mark the action `⚠️ unverified`.
   - **Drafts.** Every row that writes outside the repo (ticket,
     comment, message) gets a draft in the report's *Drafts* appendix
     (see *Output location*). Drafts are never sent. A `question`
     addressed to someone outside the session (a colleague, a
     maintainer) is an outside write too: its draft is the question
     ready to send. A question for the user gets no draft.
   - No follow-up at all: one line saying so, no empty table.

2. **TL;DR** — three sentences. Verdict + one decision that matters +
   one risk that could bite.

3. **Make me dream** — one paragraph (≤ 80 words). Skip if 👎.
   **Shape**: one user role, one document or artefact, one command
   or click, one observable change, one outcome the user can name.
   Concrete. Not a slogan.

4. **Job to be done** — user / trigger / outcome / constraint, one
   line each.

5. **Adjacency map** — printed in the *full* profile; in the others
   the probe still runs at intake and what it finds feeds the verdict.
   Three named neighbours with one line each:
   - **Scope-adjacent**: same code path or doc page (which file?).
   - **Priority-adjacent**: competing for the same cycle (which row?).
   - **Dependency-adjacent**: enabler or enabled (which ID?).

   Empty answers are valid; **say so explicitly** rather than padding.

6. **Roadmap-placement challenge** — one paragraph. Cost of one cycle
   later. Cost of one cycle earlier. Land a recommendation. **At
   least one quantitative comparison** (LOC, doc pages, snapshot
   count, dependency on a shipped F-ID) — no hand-waving.

7. **ADR core**:
   - **Problem** — one paragraph, no solution language.
   - **Current state** — 3–5 bullets, file paths and shipped versions.
   - **Options** — table with ≥ 2 rows: `# | Option | Pros | Cons`.
   - **Choice** — one-sentence verdict + 2–3 reasons keyed to the
     constraint above.
   - **Consequences** — ✅ wins / ⚠️ costs accepted / 🔁 revisit-trigger.

8. **Output type** — one of the two below, recorded in the
   frontmatter as `output_type` (see *Output location*), not in the
   body:
   - **Decision-only** — for ⏸ / 👎 / 🤷 / ✂️ / 📐 when the slice
     itself is the question.
   - **Decision + spec stub** — for 👍 and 📐 when the slice is
     clear. Add a 5-bullet spec stub: scope, inputs, outputs, edges,
     test shape. *No code*. The next agent or pair-programmer turns
     this into a PR.

9. **Spawned children** — 0 to 5 candidate entries, each named in
   the backlog's own form (see *Repo orientation*, step 6): a ticket
   title as the tracker's guide would write it, a board card, or a
   commit scope. `F-<slug>` only when the roadmap uses F-IDs. Format:
   `<name> — one-line scope`. Each child is also a row of *Outcomes*,
   under the same name. Empty is valid; **do not pad**. If the
   verdict is ✂️, this section *is* the verdict.

10. **Open questions / probes** — 2 to 5 questions that would change
    the choice if answered. Each tagged by domain: `#license`,
    `#perf`, `#ux`, `#scope`, `#data`, `#deps`, `#legal`, `#a11y`,
    `#i18n`. *Owner / Due* if obvious, otherwise just the question +
    tag.

11. **Techniques used** — name the 2–4 you ran and the ones you
    rejected (one line each). Reader-facing transparency.

## Optional output sections

Add **only if they earn their space**. Default: skip.

- **One more Mermaid diagram** — beyond the visual under the verdict,
  exactly one, only if it answers a question the rest can't. Allowed shapes:
  - **quadrant** for impact/effort prioritisation (single shared
    meaning per axis — no mixing).
  - **sequenceDiagram** for one user invocation flow.
  - **gantt** for children-feature staging.
- **Perfection Game score** — useful when the proposal is 70 %+ right
  and you want to mark the polish gap. Skip when the verdict is 👎 or
  the Kata already says the same thing.
- **Kniberg Kata** — useful as the *closing* move. Skip if Choice +
  Consequences already encode the next concrete step.
- **Analogues table** — only families that produced findings; ≤ 5 rows.

## Report style

**Show-me is the default.** A report is read for its verdict, its
mechanism and the numbers that carry them; set in paragraphs, they
make the reader read everything. So each section takes the form its
content calls for (the `show-me` grammar, same repository,
`plugins/show-me`). The sections, their names and their order do not
change; only their form does. A project that wants paragraphs sets
`Report style: prose` in its config.

| Section | Show-me form |
|---|---|
| Verdict | one line led by a bold verb, then the visual, its source, what it cannot say |
| TL;DR | table: verdict, decision that matters, risk |
| Make me dream | ≤ 3 lines |
| Job to be done | one table row: who, when, outcome, constraint |
| Adjacency map | table: axis, neighbour, effect |
| Roadmap placement | table of measures with sources, then later / earlier / reco bullets; a computation as a `text` block |
| ADR current state | table: item, state (status marker first), source |
| Choice | `✅` reason, then `✗ <label>` and a one-line refutation for each challenger |
| Spec stub | one table row: scope, inputs, outputs, edges, tests |
| Open questions | `❓` first; a hypothesis as `⚠️ H: … → verify: …` |
| Unverified claim | `⚠️` where the claim sits, not in a footer |

**Picking the visual** under the verdict:

| The report says | Visual |
|---|---|
| a decision rule or a branching mechanism | flowchart, the old path signed `✗`, the new one `+ ✓` |
| a race or a multi-component process | sequence diagram, before and after |
| a config or rule change | `diff` block |
| numbers whose comparison carries the verdict | `xychart-beta`, horizontal when labels are long |
| slots, a calendar, staging | gantt |
| options × constraints | matrix with ✓ / ✗, the chosen option marked ⭐ |

Every visual picked from this grid has a `Source:` line under it.
Section tables (TL;DR, *Options*, *Outcomes* and the like) carry no
`Source:` line: they cite their sources in their cells. Every Mermaid block must
compile: run `mmdc` on it when it is installed. When `mmdc` is missing
or cannot run (no browser for its renderer, say), write one line under
the block, `Mermaid not compiled: <reason>`, instead of letting the
block pass as checked. Between two visuals, keep the prose to about
60 words. The *Choice* block (`✅` reason, `✗ <label>` lines, `⚠️`
where a claim sits) counts as a table, not as prose.

## Style rules

- **Radical Candor.** Name the weakness. Propose the fix in the same
  sentence. No diplomatic mush.
- **Length budget.** Target 500–900 words of **prose**. Tables,
  visuals, code blocks and the *Drafts* appendix are not counted;
  the ~60-word limit between two visuals holds their volume. Hard
  cap 1200. If over, cut from Analogues, SCAMPER, then Perfection
  Game.
- **Density floor.** Aim for one decision or finding per 80 words.
  Reports below that are padded; cut.
- **Sentences short.** ≤ 20 words. One idea each. Active voice.
- **Bullets over paragraphs** for any list of three or more.
- **Tables for parallel structure** (options, analogues, criteria).
- **Code, paths, identifiers stay verbatim.**
- **Match user language.** One language per report. Use **plain
  English** when the request is EN — short sentences, active voice,
  concrete verbs — mirroring the **FALC** discipline used for FR.
- **Emojis** — allowed as section anchors (👍 📐 ⏸ ✂️ 👎 🤷 ✅ ⚠️ 🔁
  ❓) and to replace a recurring named entity (👤 user). Forbidden
  as decoration.
- **Bold** for the load-bearing finding in each section. Use it once
  per section, not five times.

## Output location

```text
{{REPORTS_DIR}}/<F-id>.md          # standard feature run
{{REPORTS_DIR}}/policy-<slug>.md   # shape-check path (b) only
```

- No date in the filename. One report per feature (or per policy decision).
- If re-tortured: append `-v2`, `-v3`.
- Open the report with YAML frontmatter. It carries the metadata
  for tools; the body carries only what a reader reads:

  ```yaml
  ---
  promote_worthy: "yes"  # "no", or "conditional: <one-line condition>"
  output_type: decision+spec  # or decision-only
  ---
  ```

  Never repeat these two fields in the body.
- **Drafts appendix.** When *Outcomes* has rows that write outside
  the repo, close the report with a `## Drafts` section: one draft per
  such row (ticket title and body, comment, message), headed by the
  follow-up's name. It sits outside the word budget. Nothing in it is
  sent, posted or filed by the skill.

## After each report: side effects

A project can declare, in its config, what follows every report — a
note on the board card, a label carrying the verdict, a message to the
coordinating session — so a run does not re-specify them by hand and
forget one. Without the block, nothing runs.

```markdown
## After each report

| Effect | Command | Scope | Pre-approved |
|---|---|---|---|
| verdict note on the card | `sideco note "{{VERDICT}} — {{REPORT_PATH}}" --on {{ITEM_ID}}` | local | — |
| verdict label | `sideco label {{ITEM_ID}} verdict:{{VERDICT_WORD}}` | local | — |
| comment on the ticket | `jira comment {{ITEM_ID}} --file {{DRAFT_PATH}}` | external | yes |
```

Placeholders: `{{ITEM_ID}}`, `{{ITEM_TITLE}}`, `{{VERDICT}}` (emoji
and word), `{{VERDICT_WORD}}`, `{{REPORT_PATH}}`, `{{DRAFT_PATH}}`.

- **When.** After the report is written (and linted, when the project
  lints markdown). Never before: an effect reports a finished verdict.
- **Local effects** (the board, a message to another session on this
  machine) run without asking.
- **External effects** (tracker, chat, anything that leaves the
  machine) run only when their row says `Pre-approved: yes`, and only
  after **one confirmation at the start of the run** that lists every
  effect that will go out and where. An external effect not marked
  pre-approved stays a draft in the *Drafts* appendix (see *Output
  location*).
- **Report what ran.** The report ends with one line per effect: ran,
  drafted, or failed with its error. A failed effect is not retried
  silently.
- In a batch, the agents write reports only; this session runs the
  effects for every report once the agents are back, after the one
  confirmation.

## Run over several items (batch mode)

A run over several items in one session fills its context and blocks
the user for the whole series; one item's evidence also colours the
next verdict. So when the user names **two or more items**, run them
as a batch. A single item stays the default mode.

1. **Announce it** in one line before launching: how many items, one
   agent each. The user can answer "sequential" to run them one after
   the other in this session instead.
2. **Config first.** Read the project config, or write
   `.feature-torture.md` if absent (see *Reading project config*),
   before the first agent starts, so every agent reads the same
   values.
3. **One background agent per item**, all launched together. Each
   agent's whole brief: the item, the config path, its report path,
   and the **titles only** of the other items — enough to name a
   cross-reference, not enough for their evidence to colour its
   verdict. The agent runs this skill on its one item, takes the
   shape-check defaults for a run over several items, and never stops
   on a question. No model or effort is fixed here: agents inherit the
   session's.
4. **What an agent returns**: its verdict (emoji and word), its
   *Outcomes* table, and one line `depends on / touches: <other item
   titles>`. The report itself stays in its file.
5. **Cross-item checks**, by this session once every agent is back:
   - shared follow-ups — the same ticket or child in several reports,
     merged into one row of the consolidated table;
   - contradictions between verdicts — one item shipped on a premise
     another kills; name both reports;
   - ordering — an item whose verdict depends on another's, from the
     `depends on` lines.
6. **The summary** (below).

A host without background agents runs the items one after the other
in the session, and says so in the announcement.

### Run over several items: the summary

When the user named two or more items, end the run with one summary
in the conversation, not in a report:

- one line per item: its verdict (emoji and word) and its report path;
- one consolidated table of every *Outcomes* row across the reports,
  grouped by Action (`create`, `close`, `comment`, `relabel`,
  `message`, `question`, `no ticket`; `keep` rows left out), with the
  report each row comes from;
- the items skipped by the shape check and the false status claims
  found, if any;
- the cross-item findings: merged follow-ups, contradictions between
  verdicts, ordering constraints.

## Hard rules

- **Pick first, research second, write third.**
- **One feature per report** (or one policy decision, on shape-check
  path (b)). No "while we're at it" detours, no bundles. Several
  items named together run as a batch, one agent per item.
- **No new top-level required sections.**
- **If two equally credible sources contradict on a load-bearing
  fact, surface the contradiction in Open Questions** rather than
  pick a side silently.

## Anti-patterns

- **Mermaid for completeness** — chart with mixed-meaning axes that
  the reader has to translate. Skip the chart.
- **Eight-row analogue tables** — three of them saying "and another
  one converged" pad signal away.
- **Running every technique** — a session that runs SCAMPER +
  Perfection Game + Kata + ADR + analogues for a feature that needed
  three of those wastes the reader's first read.
- **Open questions as a checklist** — they read as bureaucratic. Cast
  them as probes; each one would change the choice if answered.
- **Padding spawned-children with same-feature restatements** — if
  the children are not independent ideas, fold them back into the
  Choice.
- **🤷 as a soft 👍** — if you'd ship it with caveats, the verdict is
  📐 or 👍 with amendments, not 🤷.

## Self-check before you submit

- [ ] Roman thumb is one of the six labels (not a paragraph defending
      indecision).
- [ ] Section profile named on the first line; the sections it prints
      are complete, and the verdict, *Outcomes*, cross-label
      refutations and sources are there whatever the profile.
- [ ] Every verdict emoji is printed with its word (`📐 reshape`,
      `✂️ split`): heading, verdict line, derived labels.
- [ ] **Post-converge cross-label challenge ran.** Refutations of
      the two nearest-neighbour labels recorded in *Choice* (or the
      verdict was demoted/promoted and re-written). If a non-👍
      verdict promoted to 👍, spec stub added and `output_type` updated.
- [ ] Config read, or `.feature-torture.md` written this run and
      named in the report.
- [ ] Every status claim the verdict leans on (✅ / done / fixed in an
      input document) verified, with source and date, or flagged ⚠️.
- [ ] Start-state check completed (commits, branches, PRs, identifier
      grep) and named in the report's `Start state:` line, a check
      that could not run marked ⚠️.
- [ ] TL;DR lands the verdict (a table in show-me, ≤ 3 sentences in
      prose).
- [ ] *full* profile: "Make me dream" present (skip allowed only
      if 👎), adjacency map cites three real neighbours or says
      "none", roadmap placement has at least one quantitative
      comparison, ADR core complete (Problem / State / Options /
      Choice / Consequences). *decision*: Options and Choice
      complete.
- [ ] `output_type` set in the frontmatter (decision-only or
      decision+spec).
- [ ] *Outcomes* table right under the verdict: every follow-up has
      an Action from the list, a Where and an Owner (❓ when unread);
      no edit proposed on someone else's ticket.
- [ ] 0–5 spawned children, no padding, named in the backlog's form
      (`F-<slug>` only on an F-ID roadmap).
- [ ] *Drafts* appendix holds one draft per outside write; nothing
      sent unless a config effect pre-approved it and the run's one
      confirmation listed it.
- [ ] Side effects from the config ran after the report was written;
      the report's last lines say which ran, which were drafted, which
      failed.
- [ ] 2–5 open questions, each tagged by domain, each
      decision-changing.
- [ ] Techniques used **and** rejected named (2–4 used).
- [ ] Total prose 500–900 words (≤ 1200 hard cap); tables, visuals
      and drafts not counted.
- [ ] Show-me style (unless the config says prose): a visual within
      the first screen, a `Source:` line under every visual from the
      grid (section tables cite in their cells), prose
      between two visuals ≤ ~60 words, every Mermaid block compiles
      or carries a `Mermaid not compiled: <reason>` line.
- [ ] One decision or finding per ~80 words.
- [ ] Filename is `<F-id>.md`, no date.
- [ ] Frontmatter carries `promote_worthy` and `output_type`; the
      body does not repeat them.

## Known gaps to flag in your report

If the project lacks a one-page **product north star** (vision,
audience, promise) and the gap matters for the feature you are
torturing, name it in Open Questions and stop. Do not try to
reverse-engineer the north star inside a feature report.

If the feature crosses **a regulatory or legal surface** (license,
PII, accessibility law, export control) and you cannot ground the
relevant fact in this session, flag it in Open Questions with the
`#legal` or `#license` tag and refuse to recommend ship.
