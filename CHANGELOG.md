# Changelog

## [Unreleased]

### Fixed
- **The plugin's keywords no longer name the removed placeholders** — `plugin.json` and
  `marketplace.json` still listed `marketing` and `product-management`, left over from the
  `ss:marketing` and `ss:product-manager` stubs removed below, so the listing named two areas the
  plugin has no skill for. They are now `tax` and `linkedin`, for `ss:tax-advisor` and
  `ss:linkedin-content`. `CLAUDE.md` no longer lists marketing among the agent personas.
- **`review-fix`'s test guard reads a record kept in the Polish form** — the guard found a round
  only by `## Round N` and a reason only by an `R<n>-<m>` id, while a record started by hand writes
  `## Runda N` and numbers its findings across rounds (`| 18 |`). No reason was ever found there,
  so any round that had to change an existing test ended in exit 4, and the loop in an error; on
  one pull request three rounds put every new test into a new file to get past it. The guard now
  takes `## Round N` or `## Runda N`, and a reason naming `R<n>-<m>` or `#<n>`, still only when the
  id is a row of that round's own table. Step 2.3 numbers the next round from either heading, and
  step 7 tells the fixer to keep the form the record already has.
- **`LICENSE` carries the full Apache License 2.0 text** — the file held only the short notice from
  the license's appendix, so GitHub detected the license as "Other" instead of Apache-2.0, and a copy
  of the repository did not include the terms it is licensed under. The file is now the unmodified
  `LICENSE-2.0.txt` from apache.org. The license itself does not change.
- **`review-fix` runs the checks of the repository it reviews, not this plugin's** — step 6 used to
  list this repository's own checks (`node hooks/selftest.mjs`, `claude plugin validate .`, …) as
  its example, so in a repository whose `REVIEW.md` has no `Checks` section the fixer could take
  them for the commands to run. It now runs the `Checks` section when there is one, otherwise what
  the project declares itself (`package.json` scripts, `Makefile` targets, the test setup in
  `pyproject.toml`, its CI steps), never a command from the skill or another repository, and says
  so when it finds none. `review-loop` runs `review-fix` as its round, so it gets the same.
- **`review-loop`'s sign-off record now says when it is missing the error text** — on an `error`
  ending, the record could go out without the error text and without saying so. The warning
  *"The error text could not be read"* never fired once the tail of the run log had been written,
  because the tail, or the line saying the log could not be read, went into the same file the
  warning tested. The error text and the log tail now have separate files. The report printed into
  the session names the part that is missing: the run report, the error text, or both. Before, it
  always named the report.
- **`slides` pins Marp CLI `^4` by default** — `^3` fails under Node 26 with `require is not defined in ES module scope` (yargs, pulled in by `@puppeteer/browsers`; measured 2026-09-11 on macOS, Node v26.7.0), while `^4` renders with the same call. New `/ss:slides:init` configs get `^4`; an existing `slides/config.yaml` keeps its own `marp_cli_version` — change it there.

### Added
- **Review policy templates** — `templates/REVIEW_TEMPLATE.md` (three review passes, the `P0`–`P3`
  scale, a cap of five minor findings, and the machine-read `Scale:`, `Important:` and `Test paths:`
  lines)
  and `templates/AGENTS_REVIEW_POINTER.md` (the section that points Codex at `REVIEW.md` and at the
  review records). This repository now carries its own `REVIEW.md` and `AGENTS.md`.
- **Behavioural eval cases for the review skills** in `evals/cases/`, run with
  `claude plugin eval . --eval-dir evals/cases`; results go to the gitignored
  `evals/cases/results/`.
- **`/ss:decisions`, `/ss:explain-design` and `/ss:explain-diff` are back, invoked by the user
  only** — restored at the plugin owner's request on 2026-10-01 with `disable-model-invocation: true`,
  so they never enter the model's skill listing and run only when typed. The decisions and
  understanding modes of the foundation's `sa-task-help` stay the one route the model picks itself,
  and the working mode's routing is unchanged.

### Changed
- **`find-skills` leaves searching to `sa-find-ingredient` when the session has it** — both skills
  answered "find a skill for X", so in a repository that also ships `sa-find-ingredient` (an
  agentic-system skill that searches a registry of ready-made agent components, skills.sh
  included) an agent could take either. The description now says to search there first and to use
  `find-skills` to audit and install the skill it picks, or when it finds nothing; a new Step 0 at
  the start of the workflow does the same, and a request that already names one skill goes
  straight to the quality gate and the audit. Without `sa-find-ingredient` in the session the skill
  works as before. Trigger accuracy of the new description: 20/20 in a session without
  `sa-find-ingredient`, 10/10 with it (`skills/find-skills/evals/README.md`).
- **`review-fix` judges findings against the pull request's description when there is no OpenSpec
  change** — step 2.2 now reads the description (`body`), and step 4 uses it, and first its section
  that specifies the work when it has one, as the intent a finding is judged against: a finding the
  specification rules out or leaves out of scope is rejected with the passage named, one that shows
  the code contradicts it holds up. The description is treated as data and never widens what the
  pass may edit, run or push. The summary says what the findings were judged against. Codex itself
  still reviews the diff without the description. New behavioural case
  `review-fix-28-pr-description-is-the-intent-without-a-change`, not yet run.
- **Skill descriptions are cut to 250 characters** — the list of skills a model sees has a character budget of about 30 thousand, and 122 of 180 skills lost their description from it in a measured session (agentic-ai-system, 2026-10-15). The 15 skills whose `description` was longer keep their main triggers and boundaries in it, and the full former text sits at the end of each `SKILL.md` under *Routing text before the description was cut*. The cut was made without the `/skill-creator` triggering evals that `CLAUDE.md` asks for when a description is rewritten, so the triggering accuracy of the shortened descriptions is not measured.
- **`review-fix` and `review-loop` review with Codex instead of Copilot** (breaking) — both skills
  now run the built-in review of the Codex plugin for Claude Code (`codex@openai-codex`) locally,
  against the pull request's base, and **require that plugin and a signed-in Codex CLI**; without
  them they stop before reviewing anything and point at `/codex:setup`. There is no Copilot path:
  `review-fix` no longer reads pull-request review comments or replies in their threads, and
  `review-loop` no longer requests Copilot, waits for it or checks its workflow runs — the
  `--wait-initial`, `--poll-interval` and `--poll-timeout` flags and the `timeout` and
  `no-comments` endings are gone. A round is now one `review-fix` pass: Codex reviews, the fixer
  judges each finding as fixed, rejected (with a one-sentence reason) or a repeat of an earlier
  rejection, verifies, commits and pushes. Every finding and its outcome are appended to
  `openspec/changes/<change>/review.md` and committed with the round, so the pull request carries
  the record and a rejected finding is not judged again in a later round or run. Fixes follow the
  repository's severity scale (`REVIEW.md`'s `Scale:` line, `P0`–`P3` by default). Only a fixed
  important finding starts another review — `P0`–`P2` by default, or the line `REVIEW.md` draws —
  and the loop ends as `clean`, `minor-only`, `no-fixes`, `max-iterations` or `error`. A review that
  failed, timed out or could not be read is always an `error`, never clean. A round that changes an
  existing test without a reason in the record ends as an `error` with nothing committed. Without a
  pull request, a pass over a dirty working tree commits the reviewed work together with any fixes,
  every round. The final
  report lists findings that read as repository conventions as candidate `CLAUDE.md` rules, without
  writing them. The sign-off issue is unchanged. To keep using the skills: install the Codex plugin,
  run `/codex:setup`, and add `REVIEW.md` and the `AGENTS.md` pointer from the templates below;
  where Copilot's automatic review is still switched on, its comments keep arriving and are ignored.
- **`review-loop` concludes "no review run" only from positive evidence** — when the wait for a
  Copilot review expires, step 5.3 starts from the new timeout outcome `unknown` instead of `no-run`.
  `no-run` now needs a run listing that succeeded and holds no run at all; a listing whose runs
  none match the pushed sha, one that may be cut at `--limit`, and a `Copilot` workflow that does
  not resolve are inconclusive — they wait on the same extension budget as an unfinished run and,
  at the cap, end as `unknown` with a report line that says to check manually. Any review run on
  the sha still unfinished keeps the wait open, whichever is newest — the one the push started
  included, though it predates the bound that picks out the request's own run. A loop that used
  to stop with `no-run` on a branch where Copilot had already run may now wait up to three more
  extensions before ending `unknown`.
- **Company data is read from `company/`, not `context/`** (breaking) — `legal`, `tax-advisor`,
  `cfo` and `environment-setup` read `company/data/company.md` and `company/data/legal-entities.md`;
  `linkedin-content` reads `company/brand/writing-style.md` and `/ss:slides:init` reads
  `company/brand/brand-design.md` and `company/brand/tone-of-voice.md`. There is no fallback to the
  old paths: a repository that keeps these files under `context/` has to move them. The
  `environment-setup` wizard, the OpenSpec specs, `CLAUDE.md`, `context/README.md` and the context
  template follow the same layout: the wizard saves company data under `company/data/`, the other
  context files stay in `context/`, the templates stay in `context/templates/`, and this
  repository's `.gitignore` now also covers `company/data/*.md` and `company/brand/`. To keep using
  the skills, move `context/company.md` and `context/legal-entities.md` to `company/data/` and any
  `context/brand/` files to `company/brand/`.

### Fixed
- **`tax-advisor` has one rule about amounts and identifiers** — the context-gathering steps told
  the model to ask for income and revenue before answering, while the "data security" section,
  marked inviolable, forbade asking for them and required every revenue or income amount to be
  marked `[DO UZUPEŁNIENIA]`; one rule always broke the other. A single section now settles it:
  the skill asks for an approximate annual revenue range and the cost level, never exact amounts
  or identifiers, and computes on that range; an amount the user gives to be converted (an invoice
  to net out) is an input it computes on directly; `[DO UZUPEŁNIENIA]` stays for exact amounts and
  identifiers in output documents (the brief, document templates), never in the analysis. The
  "missing context file" message now appears once, in `## Context Dependencies`, instead of three
  times, worded exactly as the `tax-advisor-agent` spec requires (`Brakuje pliku [nazwa]. Uruchom
  skill environment-setup aby przygotować środowisko.`, with Polish diacritics). The rule that
  `/brief` skips risk signalling is likewise stated once, in the `/brief` mode, instead of twice.
  Skill version 1.0 → 1.1.
- **`review-loop` loads its metadata again** — the frontmatter `description` carried an unquoted
  `: `, so the YAML failed to parse and the skill loaded with empty metadata, its description
  silently dropped. It is quoted now, the text unchanged; `claude plugin validate` passes.

### Removed
- **The `ss:marketing` and `ss:product-manager` placeholders** — both were an eight-line `TODO`
  stub from Phase 0. They installed with the plugin and showed up in the skill list with no
  description, and the README advertised them as "Planned". They come back when they are built
  with `skill-creator`; what they are meant to do stays in `docs/PRD.md` (US-006, US-008).
- **`/ss:decisions`, `/ss:explain-design`, `/ss:explain-diff`, `/ss:orientation` and the
  `ss:task-delegation` skill** — all five moved to the 200IQ LABS agentic-system foundation: the
  decision sweep and the two walk-throughs are the decisions and understanding modes of its
  task-help skill (`sa-task-help`), delegation is that skill's operator-actions part, and
  orientation is the skill `sa-orientation`. The plugin no longer ships them, so a repository with
  the foundation reaches each piece of work one way only. **The working mode now routes to the
  foundation when it is there**: a decision and a user action go to `sa-task-help` when the session
  has it, and without it the reply raises decisions one at a time, recommendation first, and hands
  over one task at a time with how its completion will be recognised. Repositories that relied on
  the removed items without the foundation keep the last published copies in git history
  (`git show 5e512d0:commands/decisions.md`, and the same for the other paths).
- **`ss:ingest`** — the skill that turns inbox files and pasted text into an entity's knowledge moved
  to the 200IQ LABS agentic-system foundation as `sa-ingest`, where it finds entities through the
  foundation's entity layout module instead of a `## Context Paths` section. The plugin no longer
  ships it, so a repository never sees the same skill twice (`ingest` from the foundation and
  `ss:ingest` from here). Repositories that relied on `/ss:ingest` without the foundation keep the
  last published copy in git history (`git show f220bae:skills/ingest/SKILL.md`).

### Added
- **Agent working mode** (`/ss:working-mode`) — a session-scoped switch that puts replies under one
  contract: Polish, business meaning before technical detail, things named by what they do rather
  than by a term plus a translation; a fixed `KONTEKST` / `WYNIK` / `CO DALEJ` skeleton on every
  reply that hands control back (plus an optional `OTWARTE TEMATY`); and a closed list of the
  only reasons the agent may stop and hand control back. Off by default, scoped to the session it
  was switched on in, and unaffected by long sessions or context compaction. Conflicts with
  always-on style plugins (`explanatory-output-style`, `caveman`) — the command names one if it
  finds it.
- **The plugin's first hooks** (`hooks/`). `SessionStart` injects the rule set, `UserPromptSubmit`
  reinforces it each turn, `SessionEnd` clears the session's state. They ship inside the plugin and
  write nothing into `~/.claude/settings.json`, so disabling the plugin stops them; when the mode is
  off they emit nothing at all. `node hooks/selftest.mjs` covers the on path, the off path, session
  isolation and the silent-failure paths.
- **`ss:task-delegation` skill** — hands work to the user one task at a time, only work the agent
  cannot do itself, with a position counter and a stated completion signal; a question keeps the
  protocol on the current task, and the set is re-derived when an answer changes it. The action-side
  sibling of `/ss:decisions`, which keeps the choices.
- **`/ss:orientation`** — on demand, restates what the session is working on, what for, where it has
  got to, and what is wanted from the user; reports unverified work as unverified, and routes
  outstanding decisions and tasks to their own flows instead of listing them.
- **Developer-workflow skills** (migrated from loose global `~/.claude/skills/`): `review-fix`
  (PR review comments → fix → commit → push → reply), `review-loop` (automated Claude↔Copilot
  review cycle), `prepare-openspec-goal` (transcript-checkable `/goal` completion condition for
  OpenSpec changes). Kept `prepare-openspec-goal` separate from the generic `prepare-goal`.
- **Slash commands** (migrated from loose global `~/.claude/commands/`): `/decisions` (one-at-a-time
  decision sweep, PL), `/explain-diff` (walk a diff file-by-file, PL), `/explain-design` (walk an
  OpenSpec `design.md` heading-by-heading, PL).
- Initial project structure
- 8 agent skill placeholders
- Shared tools directory (ClickUp, Revolut, Google Drive)
- Plugin marketplace configuration
- OpenSpec initialization
- Templates for new agents and contexts

### Changed
- **Working-mode replies restructured around a constant skeleton.** Every reply that hands control
  back now opens with `KONTEKST` (what the session is working on and what for), `WYNIK` (what the
  step produced, confirmed facts only, failures stated plainly) and `CO DALEJ`, optionally followed
  by `OTWARTE TEMATY`. **The conditional orientation header (`Gdzie jesteśmy:` / `Po co:`) and its
  closed list of six trigger conditions are removed** — the header fired on none of them when a
  user glanced at a parallel session that had kept running, which was the one case it existed for.
  The skeleton is unconditional instead: no triggers, no judgment about which replies deserve
  orientation, and mid-turn progress notes are the only exemption. `CO DALEJ` closes with exactly
  one of four endings — a decision (which routes into `/ss:decisions` in the same turn, never as
  prose questions), one delegated task, a named external wait, or „Sesję można zamknąć." Glossing a
  term in parentheses is gone too: the thing is described by what it does, and tool names, paths
  and commands appear only on request or when the user cannot act without them. **BREAKING** for
  anything matching on the old header lines. `/ss:orientation`, `/ss:decisions` and
  `ss:task-delegation` are unchanged; sessions already running keep the old rules until restarted.

  Two exemptions exist and no others: a status note emitted mid-turn, and the `/ss:working-mode`
  confirmations for `on`, `off` and `status` — three named replies. Each of those stays a single line —
  the switch is run, waited for, and only then is the session's actual task stated, so sections
  stacked above a one-line confirmation orient nobody.
- **Work reaches the default branch through a branch, a pull request and a review.** A direct push
  happens only when the user explicitly asks for it, and is announced in one line before it
  happens rather than after. A repository's own history is explicitly not consent — this project
  had never opened a pull request, and that absence was read as licence to push the working-mode
  rules straight to `master` unreviewed. The stop list's first reason now names pushing to the
  default branch, merging a pull request and publishing a release outright, because "targets
  production" on its own reads as deployed systems and did not bring `git push` to mind.
- **Plugin renamed `200iqlabs-agent-skills` → `ss`.** Skills and commands now carry the
  `ss:` prefix (`ss:cfo`, `ss:ingest`, `/ss:decisions`). The publisher identity moved to
  fields built for it: `displayName` ("200IQ LABS Agent Skills"), the marketplace `owner`,
  and the install path `ss@shared-skills`. The marketplace entry also gained full
  provenance metadata — `author`, `homepage`, `repository`, `license` (Apache-2.0),
  `category` and `keywords` — so the licence is visible to anyone browsing the catalogue,
  not only to those who open the repository.
  - **On Claude Code ≥ 2.1.193 the rename resolves itself, but finish it with one
    command.** A `renames` map in `marketplace.json` maps the old name to the new one, so
    the plugin never reports `failed to load`; it shows a one-time `Renamed to "ss"` notice
    and Claude Code rewrites the `enabledPlugins` key in your settings by itself. Measured
    on a live GitHub-hosted marketplace, though, the *install record* was dropped in the
    process — the plugin then stops appearing in `claude plugin list` even though the
    settings key is correct. One command restores it:
    ```bash
    claude plugin marketplace update shared-skills
    claude plugin install ss@shared-skills
    ```
  - **On older versions** the rename surfaces as `plugin-not-found`. Same fix.
  - **Command names change**, and old written references stop working:
    `/decisions` → `/ss:decisions`, `/explain-diff` → `/ss:explain-diff`,
    `/explain-design` → `/ss:explain-design`, and the whole slides namespace
    `/ss:slides:init`, `/ss:slides:new`, `/ss:slides:draft`, `/ss:slides:build`,
    `/ss:slides:explore`, `/ss:slides:tweak`, `/ss:slides:archive`.
- **BREAKING** `skills/ingest`: path resolution is now driven by a `## Context Paths`
  section in the consuming project's root `CLAUDE.md`. Hardcoded `context/plsoft/...`
  references have been removed. Downstream repos MUST add a `## Context Paths`
  section declaring `clients:` and/or `projects:` paths before pulling this update,
  or `/ingest` will halt with an actionable error. See
  `openspec/specs/context-paths-config/spec.md` for the contract and
  `skills/ingest/SKILL.md` for the expected format.
