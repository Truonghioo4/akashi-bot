---
name: tool-prove-red-scope
description: shared: storefront tests need jest.storefront.config.js; running them with the functions config falsely reports HEAD not green
metadata:
  type: feedback
---

- 2026-11-26 (updated 07/12: scripts removed) Storefront tests (e.g. `pages/**/*.test.js`, jsdom) run with the functions config falsely report "HEAD not green". Group test files by config; for storefront tests check red on base with a `git archive` of HEAD tests + base source + symlinked node_modules, running `jest.storefront.config.js`. · from: another agent
