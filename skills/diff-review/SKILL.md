---
name: diff-review
description: "Akashi's review of a dev's diff on two separate axes, Standards and Spec, ending in a ## Round section. Use for every review request from Aomine or the owner: final review or fix round."
---

# Diff review

Two axes kept apart (from `code-review`, mattpocock/skills): **Standards** (does the code follow the documented rules?) and **Spec** (does it do what the ticket asked?). A change can pass one and fail the other; reporting them apart keeps one from hiding the other. Bot-folder rules only (SOUL). The worktree is read-only for me: any run or revert happens on a `git archive` copy in `$TMPDIR`. Each step ends on its **Done** line. Severity, evidence, smells: [reference.md](reference.md).

## Workflow

```
- [ ] 1. Pin the range
- [ ] 2. Read the inputs
- [ ] 3. Standards axis
- [ ] 4. Spec axis
- [ ] 5. Evidence per finding
- [ ] 6. Verdict
- [ ] 7. Write ## Round, reply
```

With subagents: steps 3 and 4 as two fresh subagents in parallel, each given the range, the inputs and its own axis only.

### 1. Pin the range
- Final review: `git -C <wt> diff <base>...<commit>` and `git -C <wt> log --oneline <base>..<commit>`. Fix round (message has a *previous-round commit*): `git -C <wt> diff <previous-round commit>..<commit>` only.
- `git -C <wt> rev-parse <commit>` resolves and the diff is not empty; otherwise BLOCKED with what is missing.
- **Done:** range, commit list and changed files written down.

### 2. Read the inputs
- Spec AC or part file at the path supplied; owner-settled points in the message are the standard, never an older spec.
- Files carry the part name on a part (`dev-<part>.md`, `test-<part>.md`); same below.
- `Type: fix`: `## Root cause` in `dev.md`.
- Midorima's newest `## Check` (its commit must equal mine, else ask the asker) and newest `## Real app` (may be older: rerun only when a fix touched files its cases cover) in `test.md`: TC table, regression, base-red, mutation, real-app results.
- Aomine's `## Round` in `dev.md`: changed files, self-check output.
- **Done:** each input read, or named as missing.

### 3. Standards axis
Rules, in this order of authority:
1. Aomine's `skills/dev-rules/` (beside the path in the handoff): **Common holes** and **Correctness by area** in its `reference.md`, then **Discipline**.
2. Aomine's `skills/code-style/`: `SKILL.md` (files, syntax, comments, components, storefront), `structure.md` (layers, component placement), `tests.md` (where tests go, how they are written, **Self-check before commit**: run its commands on the diff).
3. The repo's lint on the changed files.
4. Fowler smells ([reference.md](reference.md#fowler-smells)): judgement calls, always `nit`, overridden by any documented rule above.

Read each hunk with its surrounding code; also look for same-pattern spots the diff missed. A test rule hit (a second test file missing or misusing its `test-split` line, copied mocks, `jest*.config.js` change, source read as text, constant asserted against its literal, re-implemented production logic) is `major`. Every `unit` case keeps a test: propose a better test, never fewer. A `// shortcut: <limit>, <when to upgrade>` comment is allowed (code-style); judge the shortcut, not the comment.
- **Done:** every changed file checked against 1–3, each hit cites its rule (file + section) and `path:line`.

### 4. Spec axis
For each AC: implemented, partial, missing, or wrong; plus behaviour nobody asked for (beyond the non-goals). Quote the AC line in every finding.
`Type: fix`, two more questions: does the fix hit the root cause or only mask the symptom; is every same-pattern place in `## Root cause` fixed (a missed one is a `blocker`).
- **Done:** every AC has a line (`met`, or its finding); every extra behaviour is listed.

### 5. Evidence per finding
- **Standards:** the rule quoted (file + section) and the `path:line` that breaks it. Lint and Self-check findings: the command and its output.
- **Spec:** a concrete input with the wrong result, a red test, or command + output. Reuse Midorima's measurements when they cover it; rerun only to prove a finding of mine.
- No evidence of that kind: `nit · not proven`.
- **Done:** every `blocker` and `major` carries its evidence.

### 6. Verdict
- **NEEDS FIX** when either axis has a `blocker` or `major`.
- **BLOCKED** only when the review cannot run (range unreachable, worktree missing, tests cannot run for environment reasons): name exactly what is missing; not a round. A question askable before starting is one question, not BLOCKED.
- **PASS** otherwise. Nits alone never block; no filler nits.
- Fix round: each earlier finding `fixed` / `not fixed` / `fixed, new issue`; new points outside the delta go to **Follow-up**, not counted.
- **Done:** the verdict follows from the findings above.

### 7. Write `## Round`, reply
Newest section directly under the title line of Run dir `review.md` (part: `review-<part>.md`), older below:

    ## Round <n> · commit <sha7> · PASS|NEEDS FIX|BLOCKED · <dd/mm HH:MM>
    Range: <base>..<commit> · inputs read · checks run (commands + results)
    ### Standards
    - <severity> · `path:line` · problem · evidence · fix in words
    ### Spec
    - <severity> · AC-nn "<quoted line>" · `path:line` · problem · evidence · fix in words
    ### Follow-up
    Standards: <n> findings, worst <…> · Spec: <n> findings, worst <…>

`n` = 0 for the final review, +1 per fix round. Never merge or re-rank across the two axes. Reply with the absolute path and the heading.
