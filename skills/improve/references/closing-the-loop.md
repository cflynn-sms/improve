# Closing the Loop — execute, reconcile, issues

The advisor's job doesn't end at the plan. This file covers the follow-through: choosing what's next (`triage`), dispatching an executor and reviewing its work (`execute`), keeping the working list honest (`reconcile`), and publishing plans where work gets picked up (`--issues`).

The founding rule survives unchanged: **the advisor never edits source code.** In `execute`, a *separate executor subagent* edits code in an isolated git worktree; the advisor dispatches, reviews, and renders a verdict — like a tech lead who doesn't push commits to your branch.

---

## `execute <plan>` — dispatch and review

### Preconditions (check all before dispatching)

- The repo is a git repository (worktree isolation requires it). If not: stop and say so.
- The plan file exists, and each plan it depends on has a `DONE` row in `plans/history/closed-plans.md`. If not: stop, name the missing dependency.
- Active in `plans/README.md` has room (three items at most). Move the plan's line there.
- Run the plan's drift check yourself. If in-scope files changed since `Planned at`, reconcile the plan first (see below) — don't hand a stale plan to an executor.

### Dispatch

Spawn **one** `general-purpose` subagent with `isolation: "worktree"`. Executor model: default `sonnet`; use what the user named if they named one (`execute 003 haiku`).

The subagent prompt must contain:

1. **The full plan file text, inlined.** The worktree contains only committed files — if `plans/` is uncommitted, the executor can't read it. Never assume; always inline.
2. The executor preamble:

> You are the executor for the implementation plan below. Follow it step by
> step. Run every verification command and confirm the expected result before
> moving on. Touch only the files listed as in scope. If any STOP condition
> occurs, stop immediately and report. Do not improvise around obstacles.
> Commit your work in the worktree following the plan's git workflow section.
> One override: SKIP the plan's instructions to update `plans/README.md` and
> to write its `## Outcome` — your reviewer maintains both. Before reporting, audit every claim in
> your report against an actual tool result from this session — only report
> what you can point to evidence for; if a verification failed or was
> skipped, say so plainly. When finished, reply with exactly the report
> format below.

3. The report format:

```
STATUS: COMPLETE | STOPPED
STEPS: per step — done/skipped + verification command result
STOPPED BECAUSE: (only if STOPPED) which STOP condition, what was observed
FILES CHANGED: list
NOTES: anything the reviewer should know (deviations, surprises, judgment calls)
```

### Review (the advisor's real job here)

Note on fresh worktrees: they share git history but not `node_modules` or build artifacts — the executor must install dependencies first, and check tooling that resolves from `dist/` may need one build even though the plan's command table (recon'd in the main tree) didn't mention it. Expect this; it isn't a deviation.

Review like a tech lead reviewing a PR against the spec — never fix anything yourself. **One full review per plan.** It looks for faults in this change; anything else it turns up (older bugs, neighboring gaps, nicer shapes) gets an Inbox line and is not a reason to revise:

1. **Re-run every done criterion** in the worktree. Don't trust the executor's report — verify.
2. **Scope compliance**: `git -C <worktree> diff --stat` against the plan's in-scope list. Any file outside scope fails review, full stop.
3. **Read the full diff.** Judge it against "Why this matters" (does it solve the actual problem?) and the repo conventions named in the plan (does it look like the rest of the codebase?).
4. **Audit the new tests.** Executors game criteria — a test that asserts nothing meaningful passes `pnpm test` and proves nothing. Read what the tests assert.

### Verdict

**Documented deviations are judged on merit, not reflex-blocked.** "Do not improvise" exists to stop silent drift; an executor that hits a real obstacle (e.g. the plan's approach breaks existing test mocks), adapts minimally, and explains it in NOTES has done the right thing. Approve it if the adaptation serves the plan's intent and stays in scope; treat *undocumented* deviations as review failures.

| Verdict | When | Action |
|---|---|---|
| **APPROVE** | Criteria pass, scope clean, quality holds | Delete the plan's line from `plans/README.md` and add its row to `plans/history/closed-plans.md` with ``DONE YYYY-MM-DD `sha` ``; write criteria results, deviations and NOTES into the plan file's `## Outcome`. Anything seen but not done gets an Inbox line, if a user of the product would notice it. Present to the user: diff summary, worktree path and branch, anything from NOTES. **Merging is the user's decision — never merge, push, or commit to their branch.** |
| **REVISE** | Fixable gaps | SendMessage to the same executor with specific, actionable feedback ("criterion 3 fails: X; the error handling in `api.ts:90` swallows the error — use the Result pattern per the plan"). Re-read only the new commit. **Max 2 revision rounds**, then BLOCK. |
| **BLOCK** | STOP condition hit, scope violated unrecoverably, or revisions exhausted | Move the plan's line to Paused with what is left and why (what blocks it, or the decision it waits for); the full report goes in the plan file's `## Outcome`. Refine or rewrite the plan with what was learned. Tell the user what happened and what changed in the plan. |

Running verification commands inside the executor's worktree is fine — it's isolated and disposable. The no-mutating-commands rule protects the user's working tree, not the worktree.

### Running several plans

One at a time is the default. When the user asks for several:

- Plans whose code doesn't overlap may build side by side, each in its own worktree. Worktrees lack gitignored files (env, dependencies, caches); tell the executor to link them from the main checkout.
- Anything that writes shared state (a live database, a shared server, fixtures) runs one at a time, on a copy first where the repo has a way to make one. Follow the repo's own procedure for it; don't build a new one around the plans.
- Targeted tests per step, the full suite once at the end.
- Finish and merge what is built before starting more. If checking the work takes longer than the work, stop and tell the user: the answer is a smaller scope or fewer checks, not more tooling.


---

## `triage` — sort the Inbox and pick

1. Read `plans/README.md`. Check each Inbox line against the code: is it still true, and would anyone who uses the product notice it?
2. Suggest a place for each: Next (and where in the order), Later, Tabled (with its trigger), or delete. Merge lines about the same thing.
3. Name what you would do next and why, in a few sentences. The user decides.
4. Move the lines. What was picked goes to Active, three at most; what was Active and isn't finished goes to Paused with what is left.

A line that says "seen in an old plan" may have been fixed since: check it against the code or the running product before it moves up.

---

## `reconcile` — keep `plans/` honest

Process what happened since the last session. Read `plans/README.md` and `plans/DECISIONS.md`; read a plan file only when you act on it.

**The list first.** Run `plans/check-index.sh` (create or replace it from [plan-template.md](plan-template.md) if it is missing or older). If the page has other sections than the contract's, migrate it:

1. Finished plans' rows go to `plans/history/closed-plans.md`.
2. Every open plan gets one line under Active, Next, Paused or Tabled.
3. A long list of candidates goes word for word to `plans/history/<date>-<topic>.md`, sorted under the new sections, and the page keeps a few lines that point there. Check the ones users would notice against the code, and suggest those for Next. Don't check the rest one by one.
4. Narrative goes to `plans/history/`; rejections and decisions that bind other work go to `plans/DECISIONS.md`, one line each with a revisit trigger.

Then, section by section:

- **Active**: is somebody on it? If not (an executor probably died), check its worktree if one exists, and tell the user. Unfinished work goes to Paused with what is left.
- **Next**: run the drift check of each plan near the top. Drift matters only where it touches the code the plan cites. If the problem is gone, close it as `REJECTED — fixed independently`; if drifted, refresh the excerpts and the `Planned at` SHA.
- **Inbox**: leave the sorting to `triage`, but delete lines that are already fixed.
- **Paused**: has the blocker gone, or the decision been made? If the user is there, put the open questions to them one at a time, each with your recommended answer. If the approach is dead, close the plan as `REJECTED — why`.
- **Later**: delete what nobody would miss. Don't refresh it.
- **Tabled**: has a trigger fired? Tell the user; don't un-table it yourself.
- **Recently closed plans**: spot-check 2–3 on the current HEAD with cheap commands only.

**Dangling references.** Run `grep -rn 'plans/README' --exclude-dir={node_modules,.git,.venv,venv,dist,plans} .` and list every referrer that names a section or text no longer there, with where it lives now. They are outside `plans/`, so the maintainer repoints them.

Finish by re-running the check, then a short report: what is finished, what was refreshed or deleted, what waits for the user, and what you would do next.


---

## `--issues` — publish plans as GitHub issues

Modifier on any planning invocation (`/improve --issues`, `/improve security --issues`). The flag is the user's authorization to create issues — never create them without it.

1. Preflight: `gh auth status` succeeds and the repo has a GitHub remote. If either fails, write the plan files as normal and say why issues were skipped.
2. Visibility check: `gh repo view --json visibility`. If the repo is **public**, warn the user that issues are publicly visible and get explicit confirmation before publishing any plan that describes a security vulnerability, credential location, or other sensitive finding.
3. Show the list of titles about to become issues; confirm once if interactive.
4. Per plan: `gh issue create --title "<plan title>" --body-file <plan file>`. Labels: `improve` plus the category — apply only if the labels exist or can be created without erroring; skip labels rather than fail.
5. Record each issue URL in the plan's Status block (`- **Issue**: <url>`) and, as a link, on the plan's line in `plans/README.md`.

The plan file remains the source of truth; the issue is distribution. The self-containment rule pays off here — the issue body needs no edits to make sense to whoever (or whatever) picks it up.
