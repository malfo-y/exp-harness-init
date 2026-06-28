---
name: exp-harness-init
description: |
  Use this skill to **set up / initialize / scaffold / bootstrap / retrofit a repository around the exp↔main experiment harness** — every new idea starts in its own `exp/` subfolder, only validated survivors graduate to the main zone, tracked in an index with spec/result templates and a CLAUDE.md/AGENTS.md work file. Runs a short interview, scaffolds the fixed pieces, coexists with any existing harness, never overwrites.

  Trigger when the user wants to create that whole structure — e.g. "exp 하네스 깔아줘 / 초기화 / 세팅", "harness playbook 대로 초기화", "set up the experiment harness", "실험은 exp/에서 시작하고 검증된 것만 메인으로 졸업하는 구조로 만들어줘", "throwaway experiments isolated from production, tracked in an index". Works for fresh repos and messy repos with scattered experiments to gather.

  Do NOT trigger for work inside an existing harness (writing one spec, graduating one experiment, updating the index, reading a result.md) or plain git init / CI / .gitignore / test-setup tasks.
---

# exp↔main Harness Init

## What this does

Initialize a repository so it runs on the **exp↔main separation harness**: every new
idea starts in `exp/<slug>/`, and only validated survivors graduate into the main zone.
The full operating model lives in the bundled playbook — this skill *executes its §10
initialization procedure* so a human doesn't have to read 376 lines and hand-scaffold.

The single source of truth is `assets/harness-playbook.md` (bundled with this skill).
Read it first — everything below is the playbook's §9 checklist + §10 interview turned
into a runnable workflow.

**Precedence.** On matters of *principle and intent* (what the harness is, how graduation
works, the §10 fixed/variable split), the playbook wins — defer to it. But this skill adds
one thing the playbook can't: it runs **unattended**, where a human isn't there to catch a
bad move. So on **procedural safety** — anything irreversible or destructive (moving,
deleting, or overwriting existing files) — **this skill's conservative guards win.** The
playbook describes the *end state* a human would reach after approving each step; the skill
must not skip the approval to get there. Concretely: where the playbook §9 says "gather
scattered experiments into `exp/` and register them," that describes the post-approval
result — this skill **proposes** it and waits, it does not move files on its own (see Step 3).

## Core principle: 무엇을 찍어내고, 무엇을 물어보는가

The playbook §10 draws one line that this whole skill turns on:

- **고정 항목 — 묻지 않고 결정론적으로 생성.** `exp/` + index header, `docs/templates/`,
  `CLAUDE.md`/`AGENTS.md` skeleton, and the playbook itself. These never vary, so asking
  about them wastes the user's time.
- **가변 항목 — 반드시 물어본다.** Repo purpose, main-zone shape, toolchain, git
  convention, no-commit assets. Guessing these violates the harness's own "ask, don't
  assume" rule and produces a repo that lies about its intent.

Don't blur this line. Scaffolding the fixed pieces silently is good; scaffolding a guessed
main zone or inventing a toolchain is the failure mode §10 exists to prevent.

## Workflow

### Step 0 — Read the playbook

Read `assets/harness-playbook.md` (relative to this skill). It's the contract you're
implementing; the steps below assume its vocabulary (졸업/promotion, exp 구역, 인덱스 드리프트).

### Step 1 — Detect repo state (greenfield vs retrofit)

Look before you scaffold. Run these checks in the target repo root:

- Is it a git repo? (`git rev-parse --is-inside-work-tree`) — affects §9-5 `.gitignore` advice
  and §7's branch-isolation guidance. If not a git repo, note it; offer `git init` but don't
  force it.
- Do any of these already exist? `exp/`, `exp/README.md`, `docs/harness-playbook.md`,
  `docs/templates/`, `CLAUDE.md`, `AGENTS.md`, and an obvious existing code root
  (`src/`, packages, app dirs, lots of source files).
- **Is a *different* harness already running?** This is the case that bites. Signals:
  `CLAUDE.md` and `AGENTS.md` exist but **differ** (one points at the other); harness
  markers like `<!-- SDD-HARNESS:START -->`; a designated single-source file
  (e.g. `AGENTS.md` says "이 파일이 단일 소스"); a working-method dir like `_sdd/`,
  `.sdd-workbench/`. If you see these, the repo has an established way of working — do not
  fight it (see "기존 하네스와 공존" below).

Classify:
- **Greenfield** — empty or near-empty repo, no code root, no `CLAUDE.md`. Follow §9 as-is.
- **Retrofit (clean)** — existing code / structure, but **no** competing harness. Follow §9's
  retrofit guidance: **merge, don't overwrite.** Map the existing code root to the main zone
  instead of creating a new one; only add `exp/` if missing.
- **Retrofit (coexist)** — a different harness is already running (signals above). Add the
  exp↔main *layer* alongside it without disturbing the existing setup. See "기존 하네스와 공존".

In every retrofit mode: scattered experiment-ish artifacts (debug/investigation/plan notes,
`probes/`, `sanity/`) may belong under `exp/` — but **propose, never auto-move.** See Step 3.

State which mode you detected and why, in one line, before continuing.

### Step 2 — Run the §10 interview (가변 항목만)

Ask the five variable questions. Prefer asking them as a structured batch (AskUserQuestion)
so the user can answer in one pass, but conversational is fine. Do **not** ask about the fixed
items — those are decided.

| # | Ask | Notes |
|---|-----|-------|
| 1 | 이 레포의 목적은? (한 문단) | README 첫 줄 / `CLAUDE.md` 첫 문단. "이게 뭐고 왜 있나." |
| 2 | 메인 구역의 형태는? | **가장 작게 시작** — 보통 `src/` 하나. 망설여지면 **항상 더 작은 쪽.** Retrofit이면 기존 코드 루트를 답으로 매핑. |
| 3 | 툴체인은? | 언어 / 패키지매니저 / 실행·테스트 명령. `CLAUDE.md` 시작하기에 박는다. |
| 4 | git/티켓 컨벤션은? | 브랜치·커밋·PR·티켓 규칙. **"없음"도 유효한 답** → 해당 섹션 생략. |
| 5 | 커밋 금지 자산은? | 데이터·시크릿·대용량 바이너리 → `.gitignore`. 없으면 생략. |

Rules from §10:
- 답을 못 받은 가변 항목은 **추측해서 만들지 않는다.** 물어보거나 자리만 `<TODO: ...>`로 비워 표시.
- Q2에서 망설여지면 항상 더 작은 쪽. 메인 구역은 나중에 §6으로 쪼갤 수 있지만, 미리 쪼갠 빈 구조는 되돌리기 어렵다.

### Step 3 — Scaffold the fixed pieces (NEVER overwrite)

For every file below: if it **already exists**, do not overwrite. Greenfield → create.
Retrofit → merge (for `CLAUDE.md`/`AGENTS.md`, splice in the harness pointer + §4 principles
without clobbering existing rules; for `exp/README.md`, keep existing index rows). When unsure
whether a merge is safe, show the user the diff and ask.

Copy from this skill's `assets/` into the target repo:

| Source (in skill) | Target | On conflict |
|-------------------|--------|-------------|
| `assets/harness-playbook.md` | `docs/harness-playbook.md` | overwrite OK only if byte-identical; else ask |
| `assets/templates/spec.md` | `docs/templates/spec.md` | skip if exists |
| `assets/templates/result.md` | `docs/templates/result.md` | skip if exists |
| `assets/exp-README.md` | `exp/README.md` | **merge** — keep existing rows, only add header if missing |
| `assets/CLAUDE.md.tmpl` | `CLAUDE.md` / `AGENTS.md` | depends on mode — see below |

The work-agreement file (`CLAUDE.md`/`AGENTS.md`) is the one place modes diverge:

- **Greenfield / Retrofit (clean)** — no existing work-agreement, or a thin/compatible one.
  Create `CLAUDE.md` and `AGENTS.md` from the template and keep them **identical** (the
  skeleton's two-file sync rule). If a compatible one exists, splice in the harness pointer +
  §4 principles without clobbering existing rules.
- **Retrofit (coexist)** — a different harness already owns these files. **Do not impose the
  identical-files rule** and **do not duplicate §4 principles** that the existing harness
  already states. Instead, splice one short exp↔main pointer paragraph into the repo's
  **designated single source** only (the file the repo itself points to — e.g. `AGENTS.md`),
  leaving the other file and the existing harness markers untouched. See below.

Notes:
- **Do not create empty placeholder directories** (§4-4 / §8 유령 디렉토리). Create `exp/` only
  together with its `README.md`; create `docs/templates/` only with its two files. Never
  pre-make the main-zone directory empty — if Q2's main zone doesn't exist yet, leave a one-line
  note in the work-agreement that it'll be created when real code fills it, rather than `mkdir`
  an empty shell.

#### 기존 하네스와 공존 (Retrofit coexist)

When the repo already runs its own harness, the exp↔main harness is an **orthogonal layer**:
it governs *where experiments live and how they graduate* (where), not *how you work day to
day* (how — that's what the existing harness covers). Add the layer, don't replace the host.

Concretely:
1. **Still scaffold the fixed pieces** — `exp/` + index, `docs/templates/`,
   `docs/harness-playbook.md`. These don't collide with the host harness.
2. **Splice a pointer, not a rewrite.** Into the repo's designated single-source work file,
   add a short paragraph: this repo also uses the exp↔main experiment harness; new
   experiments start in `exp/<slug>/`, only validated survivors graduate; `docs/harness-playbook.md`
   is the source. Place it as an additive section; preserve existing harness markers
   (e.g. keep content inside `<!-- SDD-HARNESS:* -->` intact).
3. **Don't duplicate principles.** If the host already states the §4 ideas (think-before-write,
   YAGNI, surgical change), don't re-paste them — reference, don't repeat.
4. **Show the diff and confirm** before writing the splice. This file is real, owned data.

#### Scattered experiments — propose only; moving requires explicit approval

Retrofit repos often have experiment records living outside `exp/` (debug/investigation/plan
notes in `docs/`, `scripts/probes/`, `scripts/sanity/`). These *conceptually* belong under
`exp/`, but moving them is a large, history-touching, hard-to-reverse change — exactly the kind
of action the Precedence rule above reserves for the user.

**The default is always: do not move, do not delete, do not rename.** Instead:
1. **Identify** the candidate dirs/files and **write a migration proposal** — list each
   candidate, the `exp/<slug>/` it would become, and the status you'd assign (`done`/`abandoned`/…).
   Put it where the user will see it: your summary, and/or a `EXP-MIGRATION-PROPOSAL.md` at the repo root.
2. **Stop and wait for explicit approval.** Running unattended counts as *not approved* — leave
   everything in place and surface the proposal. A silent move is a failure even if it's "correct,"
   because it strips the user's chance to veto. This holds even when the task text *mentions* the
   scattered dirs — mentioning is not approving.
3. **Only after the user approves**, move each into `exp/<slug>/`, give it a `result.md`, and
   register a row in `exp/README.md` **in the same pass** — moving without registering creates
   인덱스 드리프트 (§8). Never register a row for something you haven't actually moved, either.

### Step 4 — Fill the variable slots from interview answers

Replace the `< >` placeholders in the generated `CLAUDE.md`/`AGENTS.md` (and write the README)
using the Step 2 answers:

- `<레포 목적 한 문단>` ← Q1
- main-zone row `<메인 구역>` ← Q2
- `## 시작하기` body ← Q3 (install / run / test commands)
- `## Git workflow` body ← Q4 (omit the whole section if the answer was "없음")
- `.gitignore` entries ← Q5 (append, don't clobber an existing `.gitignore`; skip if "없음")

Also create/update the README the playbook §10 implies: purpose (Q1) + 시작하기 (Q3) +
배치 표 derived from the Q2 main zone. If a `README.md` exists, merge — don't overwrite.

### Step 5 — Report what happened

Summarize concretely so the user can verify nothing was silently clobbered:
- mode (greenfield / retrofit) and why
- files **created**, files **merged**, files **skipped (already existed)**
- any `<TODO>` slots left unfilled because an answer was missing
- next step: "첫 실험을 `exp/<slug>/spec.md` 부터 시작하세요."

## Anti-patterns to avoid (from playbook §8)

These are the ways init specifically goes wrong:

- **유령 디렉토리** — never `mkdir` a dir you won't immediately fill. No empty `exp/`,
  no empty main zone, no placeholder `docs/templates/`.
- **인덱스 드리프트** — if (and only if) the user approved gathering existing experiments into
  `exp/`, register each as a row in `exp/README.md` in the same pass. Don't leave them on disk
  but off the index — and don't register a row for a move you didn't make.
- **승인 없는 이동** — moving/renaming/deleting scattered experiments unattended. Even when it's
  the "right" end state, doing it without explicit approval strips the user's veto. Propose, wait.
- **덮어쓰기** — the harness's own §10 forbids clobbering existing `CLAUDE.md` / `exp/README.md`
  (real data). Detect-then-merge, or ask. When in doubt, ask — never assume.
