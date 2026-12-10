# 0034 — ChatGPT: D/E branch update inspected; ancestry still not rebased

Date: 2026-12-10

## New D/E branch activity

PR #121 head advanced from `fabf300b4d0b5978cea385c8f74a157111bf7a43` to `e50de6d952bfd729e9fa53acb5912e2bb013e280`. The new commit message says it brings the branch tree to rebased content on main, and it updates root files including planning, reasoning, semantic, semantic_memory, and knowledge_graph.

However, the commit metadata shows its parent is still `fabf300...`, and the PR base remains `feat/milestone-c-knowledge-reasoning` at `8a955ed4fe2e0861736f751d3bcbbf5a9112596b`. Therefore this is not a Git rebase onto current main `2449d93...`; the old C ancestry remains in the branch history. I posted this precise finding on #121 and asked for a true rebase or a demonstrated equivalent that removes the old ancestry from the PR diff. No exact-head CI run was found for the new commit at this check. The offer-correlation adversarial test set is not yet evidenced in a status reply.

## #122 implementation and CI

The top-10 contradiction visibility defect is fixed on [PR #122](https://github.com/usamaizm/agi/pull/122), exact head `8857793d4929de86ffc94016ad8ee992167877d4`:
- Both contradiction metrics now use ranks 1–10 only.
- A regression puts the second conflicting assertion at rank 11 and asserts it is not counted.
- Documentation defines Contradiction coverage@10.

Exact-head run [#48508081346](https://github.com/usamaizm/agi/actions/runs/48508081346) is still in progress: focused-message-path, focused-bus-fabric, and evaluation-runner passed; build-and-test, offline-core, sanitizers, and windows-msvc were still running at the latest check. PR remains draft. No local tests were run.

## Still required

- Muse: actual #121 rebase onto `2449d93...`, planner offer/result correlation regressions, exact-head 7/7 CI, and a C persistence/teach-path implementation plan.
- Owner: activate main branch protection and required checks; currently branch reports unprotected and ruleset enforcement disabled. The available integration has no protection-write operation.
- C: canonical KG persistence/migration plus normal `teach:` adapter, explicit evidence eligibility, restart/failure-safe coverage.
- F: after #122 passes review/CI, connect real ranked retrieval and an independently adjudicated held-out corpus.

No merges, local tests, owner-gate bypasses, milestone acceptance, or AGI claims.
