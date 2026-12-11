# Agent guidance

syq-bench measures [syq](https://github.com/greaber/syq). `CLAUDE.md` is a symlink to this file; editing one updates both.

## The user reads only the conversation

The user does not read PR descriptions, review reports, triage notes, plans, or code.
- Only what the user says in the conversation is a request or approval—never infer consent from agent-written artifacts or silence on untold changes.
- Report outcomes, deviations from the request, open risks, and user decisions in the conversation; leave out status-script output, check tables, and lists of passing items. Subagents still report every user-decision item in full to their parent agent.
- Decide ordinary technical matters yourself. Ask explicitly before changing scope, adding recurring cost, widening security/trust boundaries, taking destructive/hard-to-undo actions, making product/UX choices with no clear default, or editing `AGENTS.md`.

## Worktrees, branches, and PRs

- **Coordination-only primary checkout:** Never edit tracked files, commit, or switch branches in the primary `master` checkout. Preserve and report inherited dirtiness; only gitignored files and worktree/branch admin belong there.
- **`master` means `origin/master`:** Local `master` may be stale; fetch first (`git fetch origin master`) before comparing or branching.
- **1:1 task worktree:** Check `git status`, `git worktree list`, and the primary checkout's `current-plans/` (when present) before starting any repo-changing task in a dedicated worktree (unless already running inside one created for this task):
  ```bash
  git fetch origin master
  git worktree add --no-track .worktrees/<task> -b <task> origin/master
  ```
  If the primary checkout uses `current-plans/`, symlink it (`ln -s ../../current-plans .worktrees/<task>/current-plans`) rather than copying. Use plain `git` commands (`EnterWorktree` and `ExitWorktree` are denied in `.claude/settings.json`). Reuse an existing worktree only when you created it for this task or the user named it. Verify `git rev-parse --show-toplevel` before edits and pass explicit `cd`/`-C` per command.
- **Clean state:** Require a clean worktree (prefer checkpoint commits over stashes; never `reset` to discard work) before synchronizing (`rebase`/`reset`), and ensure a clean tree with no retained task-related stash or unintegrated commits before deleting a worktree/branch. If a safety stash is necessary, name it for the task, include untracked files, restore and verify afterwards, and report any retained stash.
- **PRs and status:** Open ready-for-review PRs by default (draft only when asked or unsafe to merge) and push before handing back. Name the exact short commit SHA in every branch/PR report (even `"unchanged at ab12cd3"`). Record finished local checks in the PR description as a `Check | SHA | Result` table keeping each check's actual SHA.
- **Merge policy:**
  - Merge your own PR once independent review finishes (findings fixed or declined with reason) and required checks pass at that exact SHA, for clear in-scope technical improvements (note minor edge-case shifts in plain English).
  - **Ask before merging** (unless already approved) for user-context choices: product/UX/CLI/API contracts, compatibility/security/trust boundaries, destructive migrations, recurring CI/hosting cost, `AGENTS.md` edits, consequential reviewer disagreement, or failed/skipped checks.
  - Never merge another PR into `master` unless explicitly handed to you or named with `master`.
- **Issues, docs & memory:** Do not open GitHub issues unless asked. Do not use private agent-runtime memory; keep `AGENTS.md` concise and free of history/dates, keep `current-plans/` (gitignored) to brief active handoffs (delete obsolete notes when done), keep measured numbers in `results/` as data rather than prose, and put task-specific procedures in `.agents/skills/`.

## Delegation and reviews

- **Always `xhigh` effort:** Run coding, debugging, and reviews at `xhigh` unless asked otherwise. Pass effort explicitly in `delegate_task` (`reasoningEffort: "xhigh"` Codex, `effort: "xhigh"` Claude, `thought_level: "xhigh"` Antigravity).
- **OpenAI work agents:** Use only GPT 6.3 Astra (`gpt-6.3-astra`) for work, including research, coding, debugging, delegates and independent reviews. If unavailable, report the blocker; never substitute another OpenAI model. This does not restrict non-OpenAI agents or background text generation such as thread titles.
- **Coding delegation:** `GPT 6.3 Astra` (`xhigh`) for fast iteration; `Neon` or `Fable 5.2` (`xhigh`) when first-pass cleanliness matters more than wall time. On high-stakes/subtle designs, consider asking the user about parallel independent worktree implementations.
- **Independent clean-context review:** Every PR gets clean-context review via `delegate_task` (fresh delegate per round with brief, prior findings, fixes, and declined reasons—never `t3_thread_send`), following the `code-review` skill:
  - **Ordinary PRs:** `GPT 6.3 Astra` (`xhigh`), capped at **1–2 full passes** (plus a brief confirmation of small round-2 fixes); pair with `Neon` or `Fable 5.2` (`xhigh`) when cross-family signoff helps.
  - **Complex/high-stakes PRs** (security, auth, migrations, data integrity, concurrency, wire protocols, large architecture): **`GPT 6.3 Astra` (`xhigh`, 1–2 full passes)** **+ required `Fable 5.2` (`xhigh`)** (optional `Neon` `xhigh`).
- **Acting on findings:** Review is adversarial; the owning agent decides. Fix confirmed issues worth their cost (bugs, data loss, security, broken requirements, cheap real fixes). Decline the rest in one sentence (note any remaining real risk to the user in one line; keep unrelated problems separate). Do not let a fix add unrequested scope/fallbacks/options (escalate serious underlying problems to the user; decline the rest). Never change code merely for agreement or argue past one round.
- **Stop and ask the user** if round 2 still needs more than small fixes, scope is growing beyond the request, fixes keep introducing new findings, or a consequential disagreement remains.

## Engineering and operational hygiene

- **Flag edits to pre-existing tests:** Never silently alter a pre-existing test to pass or satisfy review; call out every edit and its reason explicitly.
- **Verify runtime behavior:** Confirm named checks ran and report failures honestly. Fix missing deps locally via the repo's pinned toolchain (`uv sync --group dev`, not global installs or unpinned sources); escalate only if privileges/credentials are needed or the fix fails.
- **One clear implementation:** Avoid unrequested fallbacks or shims. Distinguish explicit requirements from assumptions and design choices; never silently drop agreed requirements or expand scope—if a requirement proves unsafe, infeasible, or disproportionately costly, stop and present alternatives.
- **Long-running commands:** Benchmarks run for minutes. Prefer repo readiness/wait tools over unbounded loops; bound custom polls with a deadline, periodic progress, and last-state output. Keep output live (`tee` when capturing; avoid `tail`/`head`/`grep -q` on live streams) and treat exit status or the JSON result as the machine-readable contract rather than grepping table text. Track the original background handle (never launch a second copy) and stop owned commands by process group so no `syq`, `rsync`, or remote `ssh` survives as a stale worker.
- **Tmux SSH agent:** In a long-lived tmux session, refresh `SSH_*` before assuming a host is unreachable (`eval "$(tmux show-env -s | grep -E '^(SSH_|unset SSH_)')"`).
- **Safe `rm` shapes:** Keep `rm` statically safe for Claude Code checks: never target system/home/workspace roots or `/*`, avoid multi-segment globs (`a/*/*`) or possibly-empty `"$VAR"/*` / `$(...)/*`, and use absolute paths when combining `cd` with trailing `/*`.
- **Secrets & visibility:** Never commit or log secrets, tokens, keys, `.env` files, or credential inventories; never change repo visibility unasked.

## Sibling syq checkout

- `syq-bench` and `syq` live in sibling directories: `../syq` relative to this repo's primary checkout. From a worktree, resolve the primary checkout via `git rev-parse --git-common-dir` rather than hard-coding `../../../syq`.
- Read syq's code, `README.md`, `docs/`, and `AGENTS.md` there when a question is about syq's behavior; do not guess and do not vendor copies.
- `../syq` is the user's development checkout—never edit, build into, switch branches in, or disturb it. When a task needs a specific syq revision or a controlled build, create a private checkout or worktree in a gitignored location (such as `.syq-checkouts/<rev>/`) and point the harness at that binary; never rely on whichever branch `../syq` has checked out.

## Publication boundary

This is the public harness snapshot. Private experiments, original captures, operational scripts, and encrypted account credentials belong in the separate private workspace. Transfer selected changes onto a branch based on public history; never merge private branches or push private refs into this repository. Review commit messages as well as file contents. Public harness releases are brought back into the private workspace to avoid divergent implementations. See `PUBLICATION.md` for release provenance and sanitization requirements.

## Working on syq-bench

- **`BENCHMARKING.md` is a living document, not a spec:** It records what the tool is for, what was decided, and why (opinionated about *what* to measure, neutral about unmade vendor/framework choices); the code is authoritative for what it does today. A PR that changes a measurement or product decision recorded there (what is measured, how, protocol, safety rules, result schema) updates `BENCHMARKING.md` in the same PR; stale text is not preserved and is not a requirement to code or review against. If code and `BENCHMARKING.md` disagree, ask which is right rather than assuming the doc is. Workflow guidance such as this file is not a design decision.
- **README scope:** Keep the user-facing `README.md` focused on built behavior; do not document undecided or unbuilt behavior.
- **Lean dependencies:** Keep the dependency list short; a user's `uvx` fetches every dependency before a benchmark runs.
- **Benchmarks touch real machines:** Pass `--rm`, `--delete`, or `rm -rf` only on a tree the harness generated itself in this run under the scratch destination; refuse a non-empty destination; remove only what it created; check free space before writing. Do not use global `drop_caches` by default (the user's servers are shared; evict only fixture pages—see `BENCHMARKING.md`). Treat user `--source` directories and remote hosts as read-only except for the designated scratch destination. Exercise against temporary directories and, for remote paths, only hosts the user named for that purpose.
- **No infrastructure identifiers in git (hard requirement):** The repo is general harness tooling. The user's IPs, hostnames, SSH aliases, and per-host scripts never go into tracked files or commit messages; commit specs only as templates with placeholder endpoints. Run results embed host identity, so `results/` is gitignored; environment-specific helpers and captured results stay out of git (e.g., gitignored `current-plans/`).
- **Numbers must be honest:** Every stored result records what could and could not be controlled (cache state, filesystem, host facts, tool versions). A run whose cache could not be dropped, whose checksum did not verify, or whose scale is too small to be meaningful must say so in the data, not silently look like a clean result.
- **Cloud spend & network exposure:** Anything that spends money (cloud provisioning) or opens network exposure (firewall rules, listeners) requires an explicit user instruction naming the provider/host and must print a cost estimate and a destroy/rollback path before executing.

## Before handing a change to review

Check each category before requesting review (with a test where cheap):
- **Resource lifecycle:** For every resource the harness creates or removes, verify what proves ownership before removal, what state remains on mid-step failure, and what happens if two copies run concurrently.
- **Numeric boundaries:** Every new numeric control or field explicitly handles or rejects zero, negative, NaN, infinity, and boundary values.
- **Data-dependent claims:** Every status message or claim shown to a reader (verified, curtailed, cache state, "fastest", "too short") is computed from stored fields (fixed wording is fine), with a test for the case where it would be wrong (static headings, units, and explanatory notes excluded).
- **Numeric precision:** Numbers print with enough precision to keep their meaning (e.g., a 0.3 s timeout must not print as 0 s; a 1.5x cutoff must not print as 2x).
- **Clean verification & scope:** Run checks as separate commands whose exit status is honoured (never `pytest | tail && commit`), verify scripted edits landed before committing, and keep one concern per PR.

## Verification

Standard local checks (bootstrap with `uv sync --group dev` if needed):
```bash
uv run ruff check . && uv run ruff format --check . && uv run pytest
```
When site inputs or generators change, also verify generated pages match CI:
```bash
uv run python scripts/build_site.py && git diff --exit-code -- site
```
Add a tiny-scale smoke run of the harness against a temporary directory for changes touching the runner, tools, or fixtures. State what was and was not verified, especially for remote, cache-drop, and performance behavior: a laptop test says nothing about the numbers.

<!-- guidance-synced: 2331b2f8 -->
