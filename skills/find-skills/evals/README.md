# Evals for `find-skills`

The skill shares its requests with `sa-find-ingredient`, a skill some agentic-system repositories
ship: it searches a registry of ready-made agent components that also indexes skills.sh. The
boundary since 2026-12-07: where the session has `sa-find-ingredient`, searching starts there, and
`find-skills` audits and installs the skill it picks, or searches the open catalog when the
registry has nothing. Without `sa-find-ingredient` nothing changes. The description says this, and
Step 0 of the workflow enforces it.

- `trigger-eval.json` — 20 queries, 10 positive and 10 negative, for a session **without**
  `sa-find-ingredient`: searching, auditing and installing still belong here.
- `trigger-eval-with-registry.json` — 10 queries for a session **with** `sa-find-ingredient`.
  Positive: auditing or installing a skill the registry picked or the user named, and searching
  after the registry came back empty. Negative: plain search requests, which should go to
  `sa-find-ingredient` first.

## Triggering

Measured 2026-12-07 on `claude-opus-5`, 3 runs per query, Claude Code 2.1.292 on macOS.

| Set | Description | Accuracy | Cost |
|---|---|---|---|
| `trigger-eval.json` | shipped with this change | **20/20 = 100%** | $8.97 |
| `trigger-eval-with-registry.json` | shipped with this change | **10/10 = 100%** | $4.13 |

Without `sa-find-ingredient`, all ten positives trigger in every run, the Polish ones and the
registry-came-back-empty one included. Of the negatives, two go to the skill that owns them
(`skill-creator` for writing a new skill, `update-config` for a hook) and *"popraw opis w tym
SKILL.md, żeby skill lepiej się wyzwalał"* touches the skill once in three runs (0.33), under the
0.5 line.

With `sa-find-ingredient` present, the first skill invoked is `sa-find-ingredient` in every run of
four of the five search requests; the fifth (*"is there a skill or agent that reviews pull
requests?"*) invokes no skill at all, so it passes here without showing the registry wins it. All
five audit, install and empty-registry requests go to `find-skills` first in every run.

The previous description was not measured on either set, so these numbers show that the new
description holds the boundary, not how often the old one crossed it.

## How it was measured

`tools/skill-trigger-eval.py` is the runner. The numbers above came from a local variant of it with
the same mechanism (a throwaway command carrying the description, a neutral scratch project,
`claude -p --max-turns 2`) and three changes:

1. **The installed `ss` plugin is switched off in the nested run**
   (`--settings '{"enabledPlugins":{"ss@shared-skills":false}}'`). Otherwise the published
   `ss:find-skills`, with the old description, competes with the description under test, and a
   query it wins reads as a miss.
2. **Tools that act are denied in the nested run** (`--disallowedTools Bash Write Edit NotebookEdit
   WebFetch WebSearch Agent`). Once triggered, the skill tells the model to run `npx skills find`,
   so without this every positive run downloads and runs the `skills` package.
3. **For the second set, `sa-find-ingredient`'s description is written into the scratch project
   as a second command, and a trigger is the first skill invoked**, not any mention in a tool call:
   the question is which skill the search starts from.

The first set counts a trigger the way the tool does (the command's name in any tool call's
input). About $0.15 per run.
