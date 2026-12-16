---
name: tool-merge-check
description: shared: prove a merge lost nothing with git show --cc plus cross-diffing both parents
metadata:
  type: reference
---

- 2026-11-24 merge check: `git show --cc <merge>` only shows hunks that differ from both parents; then compare the +/- lines of `diff base..parent1` with `diff parent2..merge` (and vice versa) to prove neither side lost changes. · from: another agent
