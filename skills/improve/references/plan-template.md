# Handoff Plan Template

**First, does this need a plan?** A small fix with nothing to decide needs one line in the working list (contract below), not a file. Write a plan when another agent will do the work, when it spans sessions, or when decisions come first.

Every plan is written for an executor model that has **zero context**: it has not seen the advisor session, the audit, the other plans, or any prior conversation. It may be a smaller/cheaper model. Assume it is competent at following explicit instructions and weak at filling gaps, recovering from ambiguity, or knowing when to stop.

Three properties make a plan executable by a weaker model:

1. **Self-contained context** — everything needed is in the file: paths, code excerpts, conventions, commands.
2. **Verification gates** — every step ends with a command and its expected result. The executor never has to *judge* whether it succeeded.
3. **Hard boundaries and escape hatches** — explicit out-of-scope list, and "STOP and report" conditions instead of letting the model improvise when reality doesn't match the plan.

File naming: `plans/NNN-short-slug.md`, numbered in recommended execution order.

Ad-hoc plans written outside `/improve` (by a reviewer, or by hand) must still include `## Status` (with Depends on), `## STOP conditions` and `## Outcome` — the executor instructions live in those sections, and a plan without them never passes them on.

---

## Template

```markdown
# Plan NNN: <Imperative title — what will be true after this plan>

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, write a dated `## Outcome` section at
> the end of this plan file: commits, verification results, deviations, and
> anything seen but not done. Do not widen the work to fix those. Then, unless
> a reviewer told you they maintain the list, delete this plan's line from
> `plans/README.md` and add its row to `plans/history/closed-plans.md` with
> ``DONE YYYY-MM-DD `sha` ``; if you stopped, move the line to Paused with what
> is left and why. Outcome text and counts never go in the list.
>
> **Drift check (run first)**: `git diff --stat <planned-at SHA>..HEAD -- <in-scope paths>`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P1 | P2 | P3
- **Effort**: S | M | L
- **Risk**: LOW | MED | HIGH
- **Depends on**: plans/NNN-*.md (or "none")
- **Category**: bug | security | perf | tests | tech-debt | migration | dx | docs | direction
- **Planned at**: commit `<short SHA>`, <YYYY-MM-DD>
- **Issue**: <GitHub issue URL — only when published via `--issues`; omit otherwise>

## Why this matters

2–5 sentences. The problem, its concrete cost, and what improves when this
lands. Written so the executor (and a human reviewer) understands the intent —
intent is what lets a correct judgment call happen when a detail is off.

## Current state

The facts the executor needs, inlined — never "as discussed" or "see audit":

- The relevant files, each with one line on its role:
  - `src/orders/api.ts` — order-list endpoint; contains the N+1 (lines 130–160)
- Excerpts of the code as it exists today (short, with `file:line` markers),
  enough that the executor can confirm it's looking at the right thing.
- The repo conventions that apply here, with a pointer to one exemplar file:
  "Error handling follows the Result pattern — see `src/lib/result.ts` and its
  use in `src/users/api.ts:40-60`. Match it."
- Any documented vocabulary or design constraints the plan must honor, inlined
  from the intent/design docs found in recon: the relevant `CONTEXT.md` terms
  the executor should use in names and comments, the `DESIGN.md` tokens/components
  to reuse, or the ADR whose decision this work must stay consistent with. Quote
  the specific lines — the executor has not read those docs.

## Commands you will need

| Purpose   | Command                  | Expected on success |
|-----------|--------------------------|---------------------|
| Install   | `pnpm install`           | exit 0              |
| Typecheck | `pnpm typecheck`         | exit 0, no errors   |
| Tests     | `pnpm test -- <filter>`  | all pass            |
| Lint      | `pnpm lint`              | exit 0              |

(Exact commands from this repo — verified during recon, not guessed.)

## Suggested executor toolkit

(Optional — include only when relevant skills/tools plausibly exist in the
executor's environment. Skip the section otherwise.)

- Skills the executor should invoke if available, and for what:
  "use `vercel-react-best-practices` when writing the memoization in step 3".
- Reference docs worth reading before starting, by path or URL.

## Scope

**In scope** (the only files you should modify):
- `src/orders/api.ts`
- `src/orders/api.test.ts` (create)

**Out of scope** (do NOT touch, even though they look related):
- `src/orders/legacy-api.ts` — deprecated path, scheduled for deletion;
  changing it wastes effort and risks the v1 clients still pinned to it.
- Any change to the public response shape — clients depend on it.

## Git workflow

(Filled from recon — match the repo's observed conventions.)

- Branch: `advisor/NNN-<slug>` (or the repo's branch-naming convention if one is evident)
- Commit per step or per logical unit; message style: <match repo, e.g. conventional commits — include an example from `git log`>
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: <imperative title>

What to do, precisely. Reference exact files/symbols. Include the target code
shape when it's load-bearing (the pattern to produce, not necessarily every
line).

**Verify**: `<command>` → <expected output>

### Step 2: ...

(Each step small enough to verify independently. Order steps so the codebase
is never broken between steps when possible — e.g. add new path, switch
callers, then remove old path.)

## Test plan

- New tests to write, in which file, covering which cases (list them:
  happy path, the specific bug/regression this plan fixes, named edge cases).
- Which existing test to use as the structural pattern:
  "model after `src/users/api.test.ts`".
- Verification: `<test command>` → all pass, including N new tests.
- Tiers: name the targeted command for each step and review follow-up, and
  the full gate (whole suite, lint, build, e2e) for close. If the repo's
  `DECISIONS.md` records a verification or pace policy, follow it and cite
  it here, instead of re-requiring the full gate on every round.
- Shared state: if the plan writes shared state (a live database, a shared
  server, fixtures), say which steps touch it and follow the repo's own
  procedure for them (a copy first, a backup, a lock).

## Done criteria

Machine-checkable. ALL must hold:

- [ ] `pnpm typecheck` exits 0
- [ ] `pnpm test` exits 0; new tests for <X> exist and pass
- [ ] `grep -rn "<old pattern>" src/` returns no matches
- [ ] No files outside the in-scope list are modified (`git status`)
- [ ] `## Outcome` written in this plan file; its line gone from `plans/README.md`, its row in `plans/history/closed-plans.md`

## STOP conditions

Stop and report back (do not improvise) if:

- The code at the locations in "Current state" doesn't match the excerpts
  (the codebase has drifted since this plan was written).
- A step's verification fails twice after a reasonable fix attempt.
- The fix appears to require touching an out-of-scope file.
- You discover the assumption "<key assumption>" is false.

## Maintenance notes

For the human/agent who owns this code after the change lands:

- What future changes will interact with this (e.g. "if pagination is added
  to this endpoint, the batching in step 2 must be revisited").
- What a reviewer should scrutinize in the PR.
- Any follow-up explicitly deferred out of this plan (and why).

## Outcome

Filled when the plan closes; one dated `## Review follow-up N` per later round.
This, not `plans/README.md`, is the record.
```

---

## The working list: `plans/README.md`

One short page that says what is being done, what comes next, and what has been noticed. It is read whole at the start of a session, so it stays short. (Paths say `plans/`; substitute `advisor-plans/` when that is the directory in use.)

**Sections, fixed, in this order:**

| Section | Holds | A line leaves when |
|---|---|---|
| Active | what is being done now, three at most | it is finished (deleted) or stopped (to Paused) |
| Next | agreed, in order | it starts |
| Inbox | noticed along the way, dated, not judged | someone chooses what's next and sorts it |
| Paused | started, then stopped: what is left and why | the blocker or decision is settled |
| Later | worth doing some day, no promise | it is picked, or nobody would miss it |
| Tabled | waits for a named trigger | the trigger fires |

**Rules:**

- One line per item, at most 400 characters: what is wrong, in the words of someone who uses the product, and where. A plan's line links its file.
- **Noticing something is not a reason to do it now.** It gets an Inbox line and the current work carries on, unless that work would be wrong without it.
- A small fix needs no plan. Its line is deleted in the commit that fixes it, and the commit is the record.
- The section is the status. No status column, no counts, no outcomes.
- When the page gets long, delete or merge lines. Never file a plan to make room.

**Where the rest goes:**

| Kind | Goes to |
|---|---|
| Outcomes, verification results, deviations, review rounds | the plan file's `## Outcome` or `## Review follow-up N` |
| Finished plans | `plans/history/closed-plans.md`: the row ``NNN, title, DONE YYYY-MM-DD `sha` `` (or `REJECTED — why`, `DROPPED — why`) |
| Rejections; decisions that bind other work | `plans/DECISIONS.md` |
| Decisions inside one plan | that plan's file |
| Audit write-ups, findings tables, long candidate lists | `plans/history/YYYY-MM-DD-<topic>.md` |

### README skeleton

```markdown
# Working list

What we are doing, what comes next, and what we have noticed along the way. One line per item.

- **Noticed something while doing something else?** Add an Inbox line (date, what you saw, where) and carry on. Widen the current work only when it would be wrong without it.
- **Choosing what's next?** Sort the Inbox: each line goes to Next, Later or Tabled, or is deleted. Would a user notice? If not, delete it.
- **Small fix:** its line is enough. Delete the line in the commit that fixes it.
- **Bigger work** (more than one session, or decisions needed first) gets a plan file, `NNN-<slug>.md`, linked from its line.
- Nothing under Later is a promise. Check an old line against the code before acting on it.

Decisions, and ideas already turned down: [`DECISIONS.md`](DECISIONS.md). Finished plans: [`history/closed-plans.md`](history/closed-plans.md). `check-index.sh` checks this page's shape.

## Active

- Export drops the last row of every file (`src/export/csv.ts`).

## Next

1. Slow order list, [002](002-order-list-query.md).

## Inbox

- 2026-01-15: the settings page shows "undefined" for a new user (seen while doing 002).

## Paused

- Sign-in with a passkey, [001](001-passkeys.md): waits for the choice of library.

## Later

- Dark mode on the print view.

## Tabled

- A second language: the first customer who asks for one.
```

### `plans/DECISIONS.md` skeleton

```markdown
# Maintainer decisions and rejection memory

Decisions that still constrain future plans, and findings considered and **not**
planned, so nobody re-proposes them without new evidence. One line each. Every
audit and `reconcile` reads this file; treat each "Not planned" line as
rejection memory.

## Decisions

- YYYY-MM-DD **topic**: decision and why. Revisit if: trigger. (src: plan NNN / audit date)

## Not planned

- YYYY-MM-DD **finding**: not worth doing because <reason>. Revisit if: trigger. (src: …)

## Removed as obsolete

- <entry>: why it no longer applies (date).
```

### `plans/check-index.sh`

Create it when first writing the list, if missing (`chmod +x`), and replace an older copy that checks other sections. It checks the sections and their order, the Active limit, line length and the page's size.

```sh
#!/bin/sh
# Checks the working list, README.md next to this script: its sections and
# their order, at most three Active items, one line per item (at most 400
# characters), and 12 KB in all. Prints each problem as "line: reason", then
# the item counts; exits 1 when there is a problem.
cd "$(dirname "$0")" || exit 1
LC_ALL=C awk '
  function chars(s) { gsub(/[\200-\277]/, "", s); return length(s) }
  function bad(why) { print why; problems++ }
  BEGIN { want = "Active Next Inbox Paused Later Tabled" }
  { bytes += length($0) + 1 }
  /^## / { section = substr($0, 4); got = got (got ? " " : "") section; next }
  section && /^(- |[0-9]+\. )/ {
    items[section]++
    if (chars($0) > 400) bad(NR ": " chars($0) " characters (max 400); a plan file holds the rest")
  }
  END {
    if (got != want) bad("sections: \"" got "\" (want \"" want "\")")
    if (items["Active"] > 3) bad("Active: " items["Active"] " items (max 3); move one to Next or Paused")
    if (bytes > 12288) bad("size: " bytes " bytes (max 12288); delete or merge lines nobody would miss")
    n = split(want, s, " ")
    for (i = 1; i <= n; i++) printf "%s %d%s", s[i], items[s[i]], (i < n ? ", " : "\n")
    exit problems > 0
  }
' README.md
```

## Quality bar — check before finishing each plan

- Could a model that has never seen this repo execute this with only the plan file and the repo? If any step requires knowledge from the advisor session, inline that knowledge.
- Is every verification a command with an expected result, not a judgment ("make sure it works")?
- Does every step name exact files and symbols, not "the relevant module"?
- Are the STOP conditions specific to this plan's actual risks, not boilerplate?
- Would a reviewer reading only "Why this matters" + "Done criteria" understand what they're approving?
- No secret values anywhere in the file — locations and credential types only.
- "Planned at" SHA is filled in and the in-scope paths in the drift check match the Scope section.
- The plan has `## Status` (with Depends on), `## STOP conditions` and an empty `## Outcome`.
