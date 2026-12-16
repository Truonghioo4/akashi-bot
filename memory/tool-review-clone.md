---
name: tool-review-clone
description: shared: review in a --shared no-checkout clone so the dev worktree refs stay untouched
metadata:
  type: reference
---

- 2026-12-01 review without changing the dev worktree's refs: `git clone -q --no-checkout --shared <worktree> /tmp/<clone> && git -C /tmp/<clone> checkout -q --detach <head>` then symlink node_modules; run jest, eslint, probes and /code-review (args state to use only `git -C /tmp/<clone>`) in the clone, then check `git reflog -2` of the dev worktree. · from: another agent
