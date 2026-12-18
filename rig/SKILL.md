---
name: icm-kap
description: "Operate the momentrix ICM KAP toolkit: scaffold, retrofit, sync, fill context gaps, add stages, compile a raw/ + wiki/ knowledge base with an evidence checker, run the loop and the orchestra. Use when asked to 'scaffold ICM', 'retrofit ICM onto this repo', 'lint the ICM workspace', 'add a stage', 'ingest this source into the wiki', 'check the wiki evidence', or 'what can this workspace work on'. The 10 underlying skills are installed individually: /icm-scaffold /icm-retrofit /icm-sync /icm-context /icm-stage /icm-wiki /icm-log /icm-forge /icm-loop /icm-orchestra."
---

# ICM KAP (RIG layer over momentrix-icm-kap)

The momentrix ICM KAP toolkit is the most complete ICM implementation on this estate:
ten skills, eleven POSIX `sh` scripts, a 26-check linter, an evidence checker, a
compiled-wiki pipeline, an orchestration layer, a loop, and four industry packs.

It ships **no RIG layer of its own** — every skill is upstream verbatim. This skill is
the RIG-facing entry point: it says which of the ten skills to reach for, what the
scripts actually do, what the traps are, and where RIG's gates bind.

Upstream's skills and scripts are untouched. Only `rig/` is RIG-owned, so upstream
merges stay clean.

- Fork: `https://github.com/mrodgersjs-web/MOMENTRIX-ICM-KAP` (fork of `momentrixmarketing/momentrix-icm-kap`, MIT)
- Upstream pinned: `aa88dec` (2026-12-07)
- Toolkit root on this machine: `~/Developer/momentrix-icm-kap`
- `ICM_HOME` must point at that root: `~/Developer/momentrix-icm-kap` (also exported in `~/.zshenv`, and `~/src/momentrix-icm-kap-toolkit` symlinks to it)

## What ICM KAP is

A drop-in context layer for any project. **Folders become agents**, a short file in
each one says what that folder does, and a set of scripts proves the whole thing still
tells the truth.

Nothing here is a framework. It is markdown files, POSIX `sh` scripts, and ten skills
that know how to write and check both.

The second half of the toolkit is a `raw/` and `wiki/` pair: the model writes up what it
learned from your sources, and **every fact it writes has to exist in a source first.**

## The ten skills

| Skill | Reach for it when | Argument |
|-------|-------------------|----------|
| `/icm-scaffold` | Stand up a workspace from scratch. Interviews, picks an archetype, writes the layer files, checks its own output, runs the Orchestra preflight | `quick \| full \| wiki` |
| `/icm-retrofit` | Drop ICM onto a live project without breaking it. **Plan first, then apply.** Never deletes or rewrites what you wrote | `plan \| apply \| rollback` |
| `/icm-sync` | Drift repair. Runs the checker, then fixes exactly what the report names: safe fixes applied and reported, mechanical findings reported and never fixed, judgment findings proposed | `lint \| update` |
| `/icm-context` | Fill layer 2 gaps: find folders that warrant a job card and lack one, write them from the interview templates. **Never overwrites an existing `CONTEXT.md`** | `report \| create` |
| `/icm-stage` | Add a stage: write the contract, wire inputs and outputs | — |
| `/icm-wiki` | The knowledge base. Sources land in immutable `raw/`, compile into `wiki/`, answer questions with citations, verify the grounding invariant | `ingest <url\|path> \| query <question> \| lint` |
| `/icm-log` | Log what happened: a miss, a rule the book should have caught, a correction | — |
| `/icm-forge` | Read the ledger for what the system keeps getting wrong, and write proposals | — |
| `/icm-loop` | Make the system recursive: install the write-back so misses become rules | — |
| `/icm-orchestra` | Run a workflow: what can this workspace work on, preflight a job, show the workflow graph | — |

## The scripts

All eleven are POSIX `sh`. They live in the toolkit root, not in the workspace.

| Script | What it does |
|--------|--------------|
| `icm-init.sh` | **One command from an empty folder to a checked workspace.** Runs business → plan → apply → check in order. `--pack NAME`, `--archetype quick\|full\|wiki`, optional target dir |
| `icm-plan.sh` | Writes the plan. Stops before apply when the plan needs a decision |
| `icm-apply.sh` | Applies the plan. **There is no `--rollback` flag on this script and there never was** |
| `icm-rollback.sh` | Undoes one apply run. Takes `--stamp STAMP`, `--list`, `--force` |
| `icm-check.sh` | The 26-check linter. The only source of truth about workspace health |
| `icm-secrets.sh` | Secret scanning for the workspace |
| `icm-exit-gate.sh` | Exit gate for a session |
| `icm-loop.sh` | The loop driver. `--synthesise` writes back what was learned |
| `icm-business.sh` | Industry packs. `--packs` lists them: `bakery`, `online-store`, `professional-services`, `trades` |
| `icm_lib.sh` | Shared shell library every other script sources |
| `momentrix-mirror-sync.sh` | Mirrors a workspace back to its source |

**The CLI contract is `spec/CLI-CONTRACT.md`** (1,378 lines). It wins over the README
wherever the two differ. Read it before writing a command that touches the filesystem.

## The three ways in

Pick the one that matches what you are standing in front of.

### NEW: scaffold from scratch

An empty folder, or a project that has no context files at all.

```
/icm-scaffold
```

It interviews you, picks an archetype, and writes Layer 0 (`IDENTITY.md`), Layer 1 (root
`CONTEXT.md`) and Layer 3 (`_config/` rule books). Numbered stage folders and the
`raw/` + `wiki/` pair only if the interview says you need them.

**Or, one command, no interview** — for a standard business workspace:

```sh
ICM_HOME=~/Developer/momentrix-icm-kap sh "$ICM_HOME/scripts/icm-init.sh" --pack trades my-business
```

`--pack` starts from an industry pack. `sh "$ICM_HOME/scripts/icm-business.sh" --packs`
lists them. No pack fits? Drop `--pack` and write your own rows in `BUSINESS.md` first.

On a folder that already holds files, `icm-init.sh` plans, **stops before writing**, and
tells you where the plan is.

### OVER: drop it on a live project

A working repo full of files you cannot afford to break.

```
/icm-retrofit plan     # writes nothing outside .icm/
/icm-retrofit apply    # only after you have read the plan
```

`plan` writes exactly one file, `.icm/plan.txt`, and prints the diff. Every row is one
path, one disposition and one reason. There are **five disposition words and no
others**: `CREATE`, `ADOPT`, `COLLIDE`, `SKIP`, `REFUSE`. Nothing in your project
changes until you run `apply`.

**Nothing you wrote is ever deleted or rewritten.** Most managed paths are only written
when nothing exists there. Two of them, `CLAUDE.md` and `.gitignore`, are edited in
place, and only between `<!-- icm:begin -->` and `<!-- icm:end -->`. Every byte outside
those markers is unchanged, and the pre-image is copied to
`.icm/backup/<stamp>/files/` before the edit. Anything else that already exists is a
collision: the toolkit's version goes to `.icm/proposed/` with a diff beside it, and
your file is not touched.

`/icm-retrofit rollback` undoes one apply run.

### TRANSFER: pull a messy tree into line

Folders already exist, they already hold real work, and nothing is named, routed or
documented. Ten years of a shared drive, or a repo that grew sideways.

```
/icm-retrofit plan     # see the shape of what is already there
/icm-context           # write a job card into folders that have none
/icm-sync lint         # find what drifted, then fix it
```

`plan` walks your tree two levels deep, prunes the excluded globs, and reports each
surviving folder with one of four verdicts: `has-card`, `staged`, `card`, `none`. **That
is evidence, not a conclusion.** The script says what it found. You say what it means,
and `/icm-context` writes the job card one folder at a time, with you in the room.
`apply` never writes a job card into one of your folders.

**The tree does not move.** You add a name tag at the top, a map beside it, and one job
card per folder that does real work. Every folder that is not doing work gets left
alone.

## The checker

`scripts/icm-check.sh` is the workspace's only source of truth about health. It is
deterministic, has no taste, and **its verdict is not negotiable**. You have taste,
which is exactly why you do not get to decide what counts as broken.

It reports across these groups, and exits non-zero on any FAIL:

| Group | What it checks |
|-------|----------------|
| adapters | `AGENTS.md`, `GEMINI.md`, `.cursorrules`, `.github/copilot-instructions.md` each point at `IDENTITY.md` and the Session Close |
| drift | the workspace map covers every real top-level entry and every job card folder |
| state | `GOAL.md` and `STATE.md` have every required section; a goal with no done line is a note, not a pass |
| sections | `IDENTITY.md` and `CONTEXT.md` have every required section |
| routes | every routing target in every `CONTEXT.md` exists on disk; the routing graph is closed |
| links | every relative markdown and wiki link resolves |
| fences | every markdown file has balanced code fences |
| placeholders | no unfilled placeholders in live prose (`*.tmpl`, pack templates, `_log/`, code fences and known send/merge tokens are exempt) |
| evidence | the deep grounding check — every fact in a wiki article exists in a source |

A clean workspace is `ok 26   warn 0   FAIL 0   result: clean`.

## The wiki and the grounding invariant

`/icm-wiki` manages two Layer 4 folders. Sources land in immutable `raw/`. You compile
them into `wiki/`. The wiki compounds.

The invariant: **every fact the wiki states has to exist in a source first.**
`scripts/check_evidence.py` verifies it. A wiki article that cites nothing, or cites a
source that does not contain the claim, fails the check.

This is the Karpathy pattern: raw → compile → wiki → Q&A.

## RIG invariants this layer adds

1. Upstream stays untouched. Only `rig/` is RIG-owned, so upstream merges stay clean.
2. **Plan before apply, always.** `/icm-retrofit plan` writes only `.icm/plan.txt` and
   prints the diff. Nothing in the user's project changes until `apply`, and `apply`
   happens only after a human has read the plan.
3. **The five disposition words and no others**: `CREATE`, `ADOPT`, `COLLIDE`, `SKIP`,
   `REFUSE`. Never invent a sixth.
4. **The script decides what is wrong; you decide how to word the fix.** Never override
   the checker's verdict.
5. **Nothing you wrote is ever deleted or rewritten.** Collisions go to
   `.icm/proposed/`. The only in-place edits are `CLAUDE.md` and `.gitignore`, and only
   between `<!-- icm:begin -->` and `<!-- icm:end -->`.
6. **Rollback is a separate script.** `scripts/icm-rollback.sh`, never a flag on
   `icm-apply.sh`.
7. Nothing outward without Mike's approval of the exact text.

Invariant 2 and 4 are upstream's own rules, stated in its README and skills. RIG holds
the line.

## RIG gates (binding)

These bind on every run of this skill. They override convenience.

- **Gate-D.** Any outward action — publish, push, deploy, send, paid call — stays
  `DRAFT_ONLY_AWAITING_MIKE` with `send_executed=false`. Scaffolding files inside a
  local project is internal and needs no gate; `apply`, `rollback` and anything that
  pushes need Mike's word. Source: `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before
  calling work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `rig-s1gate check doctrine.skill` is the rubric for a skill artifact.
- **No secrets in the repo.** `scripts/icm-secrets.sh` scans the workspace; keychain
  names only; never print or store raw keys. Source:
  `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  checker output, taken through a different path than the one that did the work.
  Source: `~/.aside/u/0/AGENTS.md`, "Done is proven by output/path/read-back".

## RIG traps

- **`ICM_HOME` must be set or the skills cannot find the toolkit.** They resolve
  `ICM_HOME="${ICM_HOME:-${CLAUDE_PLUGIN_ROOT:-$HOME/src/momentrix-icm-kap-toolkit}}"`
  and hard-fail with "cannot find the ICM toolkit" when it points nowhere. On this
  machine `ICM_HOME` is exported in `~/.zshenv` and
  `~/src/momentrix-icm-kap-toolkit` symlinks to the clone, so both paths work.
- **`mkdir -p` is required** when creating `~/.claude/skills/`, and the copy form must
  be `cp -R "$s"/. dest/` not `cp -R "$s" dest/`. The second form copies the folder
  *inside* the destination and leaves a stale duplicate. Upstream names this as the
  exact failure in icm-template's published install command.
- **The toolkit is one repo, not ten.** The skills go to `~/.claude/skills/icm-*` but
  the scripts and templates stay in the clone. Copying only the skills without the
  scripts gives you skills that cannot run.
- **This repo is its own plugin marketplace.** `.claude-plugin/marketplace.json` sets
  `"source": "./"`, so the whole repo lands and the plugin root is the repo root.
- **`icm-apply.sh` has no `--rollback` flag and never did.** Rollback is
  `scripts/icm-rollback.sh --stamp STAMP`, with `--list` and `--force`.
- **The `plan` verdicts are evidence, not conclusions.** `has-card`, `staged`, `card`,
  `none` describe what the script found. The script does not decide what it means.
- **`icm-init.sh` on a non-empty folder stops before the apply** and tells you where
  the plan is. That is the safety behaviour, not a failure.
- **`icm-check.sh` runs 26 checks and any FAIL is a non-zero exit.** A workspace can be
  "installed" and still be unhealthy; read the summary line, not the install message.
- **`_log/` and `*.tmpl` are exempt from the placeholder check.** A redacted template
  placeholder is not a failure.
- **The four packs are `bakery`, `online-store`, `professional-services` and `trades`.**
  They are starting answer sheets, not finished workspaces; the interview still runs.

## Files

| Path | What it is |
|------|------------|
| `skills/icm-scaffold/` | Stand up a workspace |
| `skills/icm-retrofit/` | Drop ICM onto a live project, plan first |
| `skills/icm-sync/` | Drift repair |
| `skills/icm-context/` | Fill layer 2 gaps |
| `skills/icm-stage/` | Add a stage contract |
| `skills/icm-wiki/` | The compiled knowledge base |
| `skills/icm-log/` | Log a miss or a correction |
| `skills/icm-forge/` | Read the ledger for patterns, write proposals |
| `skills/icm-loop/` | Install the write-back loop |
| `skills/icm-orchestra/` | Run a workflow |
| `scripts/` | The eleven POSIX `sh` scripts |
| `spec/CLI-CONTRACT.md` | **The authoritative CLI contract.** 1,378 lines. Wins over the README |
| `interview-templates/` | The templates the scaffold and context skills write from |
| `examples/packs/` | The four industry packs |
| `docs/retrofit.md` | The retrofit walkthrough |
| `QUICKSTART.md` | The sixty-second path, with captured output |

## Terms

- **ICM** — Interpretable Context Methodology. Folder structure as agent architecture.
- **KAP** — Karpathy, as in the raw → compile → wiki → Q&A pattern.
- **Layer 0/1/2/3/4** — identity, routing, job card, rule books, artifacts.
- **Job card** — a `CONTEXT.md` inside a folder answering "what do I do here".
- **Archetype** — `quick`, `full` or `wiki`; the shape of the workspace the scaffold
  builds.
- **Disposition** — one of `CREATE`, `ADOPT`, `COLLIDE`, `SKIP`, `REFUSE`; what the
  retrofit plan decides about one path.
- **Verdict** — `has-card`, `staged`, `card`, `none`; what the plan found in a folder.
- **Grounding invariant** — every fact in the wiki exists in a source.
- **Pre-image** — the copy of your file taken before an in-place edit.
- **Gate-D** — RIG's outward-action gate. Nothing leaves the machine or spends without
  Mike's exact-text approval.
- **Jev** — RIG's hosted typed-judgment classifier (`rig-s1gate`). Unreachable means
  DEFERRED, never self-certified.

## Limits

- The toolkit is a **local** system. It writes markdown and runs shell scripts in your
  project. It has no network calls of its own beyond what a script you invoke asks for.
- `icm-check.sh` checks the workspace's internal consistency. It cannot tell you
  whether the workspace is the *right* shape for your work.
- The packs are starting points. A pack plus `icm-init.sh` gives a clean, checkable
  workspace — not a finished business.
- `icm-orchestra` runs workflows defined in the workspace, not jobs it invents. If
  there is no workflow defined, there is nothing to run.
- This layer documents and installs the toolkit. It does not host it; the fork is the
  source of truth for file contents.

## Sources

Every claim above traces to a file in the fork or to a command actually run.

- `README.md` — the three ways in, the install forms, the `mkdir -p` and `cp -R "$s"/.`
  trap, the retrofit dispositions, the wiki raw/wiki pair
- `QUICKSTART.md` — the sixty-second path with captured output
- `spec/CLI-CONTRACT.md` — the authoritative CLI contract, 1,378 lines; command shapes,
  exit codes, artifact paths, vocabulary
- `skills/icm-scaffold/SKILL.md` lines 33-40 — the `ICM_HOME` resolution and the
  hard-fail message
- `skills/icm-retrofit/SKILL.md` — the plan/apply/rollback split
- `skills/icm-sync/SKILL.md` — "the script decides what is wrong, you decide how to
  word the fix"
- `skills/icm-wiki/SKILL.md` — the raw/ + wiki/ pair and the grounding invariant
- `skills/icm-context/SKILL.md` — never overwrites an existing `CONTEXT.md`
- `scripts/icm-init.sh` — the `--pack`, `--archetype` and exit-code contract; run
  2026-12-18: exit 0, `ok 26   warn 0   FAIL 0   result: clean`
- `scripts/icm-check.sh` — the 26-check groups; run 2026-12-18 on the generated
  workspace
- `scripts/icm-business.sh --packs` — the four packs: `bakery`, `online-store`,
  `professional-services`, `trades`
- `scripts/icm_lib.sh` lines 7-8, 535-536 — the `ICM_HOME` contract
- `LICENSE` — MIT, Copyright (c) 2026 Momentrix Marketing
- RIG gates (Gate-D, Jev, no secrets, proof) | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`; `~/.aside/u/0/doctrine/models-and-secrets.md`;
  `~/.aside/u/0/AGENTS.md`
- The `doctrine.skill` rubric | `~/Developer/rig-capabilities/capabilities/harnesses/s1gate/rubrics/doctrine.skill.json`
- Fork provenance | <https://github.com/mrodgersjs-web/MOMENTRIX-ICM-KAP> at `aa88dec`;
  upstream <https://github.com/momentrixmarketing/momentrix-icm-kap> at `aa88dec`; both MIT
