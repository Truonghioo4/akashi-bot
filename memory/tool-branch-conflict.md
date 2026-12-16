---
name: tool-branch-conflict
description: shared: check two parallel branches for conflicts via patches on a git archive copy, without touching the repo
metadata:
  type: reference
---

- 2026-11-23: check whether two parallel branches conflict without touching the repo: `git diff base..A > a.patch`, `git diff base..B > b.patch`, `git apply` both onto a `git archive` copy of base in the scratchpad, then run jest. · from: another agent
