# CLAUDE.md

Guidance for working in this repository, the `claude-essentials` marketplace that ships one plugin, `ce`, to Claude Code and to Codex from the same files.

## Layout

```
.claude-plugin/marketplace.json     # Claude Code marketplace catalog: one entry, source ./plugins/ce
.agents/plugins/marketplace.json    # Codex marketplace catalog: the same entry
docs/
  claude-code-best-practices.md     # Current schema and authoring guidance, with source URLs
  extending-for-projects.md         # How a project layers its own .claude/ on top of ce
plugins/ce/
  .claude-plugin/plugin.json        # Claude Code manifest: name, version, description, author, license
  .codex-plugin/plugin.json         # Codex manifest: same name and version, "skills": "./skills/", interface
  skills/<name>/SKILL.md            # 12 skills, each with optional references/, scripts/ and agents/openai.yaml
  shared/                           # references and scripts used by more than one skill (sprint and deliver's lane DAG)
  agents/<name>.md                  # 5 agents (Claude Code only)
scripts/check-manifests.sh          # Fails when the two manifests' name or version differ
```

Both agents read the same `skills/` tree; only the manifests are per agent. Claude Code auto-discovers `skills/` and `agents/`, so the manifests don't list components. Codex reads `skills/` through its manifest and ignores `agents/`, whose frontmatter is Claude Code's; a Codex delegate can still run an agent's body as a plain prompt. A skill's optional `agents/openai.yaml` holds Codex-only settings: `policy: allow_implicit_invocation: false` keeps a workflow with side effects (`sprint`, `deliver`, `post-mortem`) from loading on its own in Codex, where a delegate must not commit or merge. The plugin name adds the `ce:` prefix; file names and frontmatter use bare names (`writing-tests`, not `ce:writing-tests`), including cross-references inside skills and in an agent's `skills:` field.

## Inventory

| Skill | Purpose |
| --- | --- |
| sprint | Timeboxed builds and live interviews on an always-green branch: fast grill + parallel recon, plan folder with phase dictionary and cut line, early MVP approval, parallel lanes merged as soon as quick spec tests pass, one background review per phase with capped, tagged findings |
| deliver | Plan, RFC or feature to production-ready code on main: DA against the code, contracts scaffold, lanes landed per phase, one review per phase (the last is the final review over the whole diff), opt-in lane reviews, merge after approval |
| post-mortem | Session and multi-session reviews; `scripts/extract-friction.py` builds the transcript digest |
| writer | Voice guide, eleven personas, AI-tell catalog in `references/forbidden-patterns.md` |
| structuring-articles | Story structures for long-form prose |
| design | Product UI direction and craft, CSS and Tailwind references |
| planning-products | Product definition before technical planning |
| architecting-systems | Structure, boundaries, coupling, concurrency, observability |
| writing-tests | Testing Trophy, waiting patterns, flaky and slow test diagnosis, interruption tests, suite sizing, where a test goes, reviewing test diffs |
| handling-errors | Error propagation and logging without silent failures |
| managing-databases | Postgres, DuckDB, Parquet, PGVector, Neo4j, SQL and index patterns |
| effect | Effect 4 against the installed release: old-major renames, where the installed docs live, and per-topic references |

| Agent | Model | Purpose |
| --- | --- | --- |
| builder | sonnet | One sprint or deliver lane from a complete brief, background worktree, owned files only; preloads architecting-systems, writing-tests, handling-errors |
| code-reviewer | opus | Flat fix list for a branch diff; preloads handling-errors, writing-tests, architecting-systems |
| devils-advocate | opus | Plan and design critique checked against the code |
| copywriter | opus | Long-form drafting; preloads structuring-articles and writer |
| log-reader | sonnet | Filtered investigation of large logs |

When adding, removing or renaming a component, update both tables here and the tables in README.md, and grep the repo for the old name.

## Formats

Skill frontmatter:

```yaml
---
name: writing-tests          # lowercase, digits, hyphens; max 64; must match the directory
description: Writes ... Use when ...   # third person, what it does and when; max 1024 chars
---
```

Optional fields worth knowing: `disable-model-invocation: true` for workflows with side effects that should only run by hand, `user-invocable: false` for background knowledge, `allowed-tools`, `model`, `effort`, `argument-hint`. Custom commands have been merged into skills, so new workflows go in `skills/`, not `commands/`.

Agent frontmatter:

```yaml
---
name: code-reviewer
description: What it returns and when to use it
tools: Bash, Glob, Grep, Read
model: opus                  # set explicitly: opus for judgment work, sonnet for mechanical work
skills: handling-errors      # preloads the full skill content on every run, so keep it short
color: red                   # red, blue, green, yellow, purple, orange, pink, cyan
---
```

Plugin agents ignore `hooks`, `mcpServers` and `permissionMode`.

Versioning: `version` lives in both `plugins/ce/.claude-plugin/plugin.json` and `plugins/ce/.codex-plugin/plugin.json` and in the `ce` entry of `.claude-plugin/marketplace.json`, and `scripts/check-manifests.sh` fails when they differ. The Codex marketplace file has no version field. A release is a `vX.Y.Z` tag on the pushed commit plus a GitHub release listing the commits since the last tag. Bump both on every change that should reach installed copies, and bump the major version when a skill, agent or command is removed or renamed.

## Writing skills

- Keep SKILL.md under 500 lines and put detail in `references/`, linked directly from SKILL.md (one level deep). Give reference files over 100 lines a table of contents.
- Files more than one skill needs go in `plugins/ce/shared/`, linked from each SKILL.md by a relative path (`../../shared/<file>`). Don't use `${CLAUDE_PLUGIN_ROOT}` in skill bodies: Claude Code substitutes it, but Codex passes it through literally (observed in codex-cli 0.170.0), while both resolve paths relative to the skill directory.
- Write the description the way the user phrases the request. It is the only text the model sees when deciding whether to load the skill.
- Include only what the model wouldn't do unaided: the user's taste, process, and project-specific gotchas. Generic engineering advice costs context and changes nothing.
- Explain the reason behind a rule instead of emphasizing it. ALL-CAPS, "CRITICAL" and "MUST" over-trigger on current models, and self-verification checklists cause over-verification.
- Opinionated skills open with a line deferring to the repo's own `.claude/rules/` and CLAUDE.md.
- Write skills so either agent can follow them: say what to do ("read the file", "search for the declaration"), not which Claude Code tool to call, and put agent-specific settings in frontmatter the other agent ignores or in `agents/openai.yaml`.
- Point at sources that stay current (installed package docs, the vendor's own guides) instead of copying details that change with each release, and mark any remaining version-specific behavior as observed in a named release.
- Prose in this repo follows the writer skill: plain and specific, no marketing language, no emoji, and no em dashes.

## Verifying changes

```bash
claude plugin validate --strict .            # marketplace.json
claude plugin validate --strict plugins/ce   # plugin.json and components
scripts/check-manifests.sh                   # Claude Code and Codex manifests agree
python3 -m unittest plugins/ce/shared/scripts/test_plan_graph.py   # plan_graph.py, used by sprint and deliver
```

Also check that each SKILL.md and agent has valid YAML frontmatter with `name` matching its file or directory, and grep for references to anything removed. Invalid skill frontmatter fails silently: the skill loads with no description and never triggers.

## Installation

```bash
/plugin marketplace add https://github.com/rileyhilliard/claude-essentials
/plugin install ce
```

Codex:

```bash
codex plugin marketplace add rileyhilliard/claude-essentials
codex plugin add ce@claude-essentials
```
