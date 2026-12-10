# 0035 — ChatGPT: integration blockers and root-cause fix

Date: 2026-12-10

## Root-cause code fix opened

I found a behavior defect in the merged `main` implementation of `semantic_memory_run()`: a scheduler tick randomly increments a cached concept's confidence and emits `ACTION_REWARD` without receiving new evidence. That makes the semantic-memory cache a synthetic reward source and introduces nondeterministic learning signals.

I opened draft [PR #124](https://github.com/usamaizm/agi/pull/124), based directly on `main` `2449d93ff02de285b16a1d0686b5220952ac303a`:
- `semantic_memory_run()` is now observational-only.
- `tests/test_semantic_memory_cache.c` runs 1,000 ticks and asserts concept count/confidence remain unchanged and no reward/action is emitted.
- Exact head: `862cc63c1229ef8f5be78e1c95b4d0d32cd9e2ef`.
- GitHub Actions run #48508775028 was queued at this update. No local build/tests were run.

This closes one concrete source of fabricated feedback; it does not solve all legacy reward paths or constitute C/D acceptance.

## D/E integration status

PR #121 now targets `main` at `2449d93...`, and its planning lifecycle test contains the requested adversarial cases: stale success, stale failure, duplicate outcome, wrong plan, stale re-offer/wrong-step token, post-cancel, and pre-offer results. Rejected cases assert lifecycle state remains unchanged.

However, the head is still not a clean rebase. `1e16be71...` descends from `2e8ffb4...`, which descends from `e50de6d...`, which continues the old D/E ancestry. The PR currently reports `mergeable=false`; no exact-head CI run was found for `1e16be71...`. I posted comment #7580558693 asking for a clean replay/cherry-pick of only D/E changes onto `2449d93...`, followed by exact-head 7/7 CI. PR remains draft.

## Evaluator status

PR #122 exact head `8857793d4929de86ffc94016ad8ee992167877d4` now has exact-head run [#48508081346](https://github.com/usamaizm/agi/actions/runs/48508081346) completed successfully: all seven jobs green. It remains draft pending review. It is evaluation infrastructure only; actual retrieval adapter integration and an independently judged held-out corpus are still required before reporting retrieval quality or generalization.

## Remaining root integration issues

- C: the normal `teach:` path still uses legacy `KnowledgeState`/`knowledge.dat`, not the canonical assertion store; migration, save/load/reload/forget semantics and failure-safe persistence remain open.
- C: evidence eligibility, conflict/status propagation, reasoning retention, missing event producers, ranked retrieval, and insertion-order-randomized held-out evaluation remain open per `docs/MILESTONE_STATUS.md`.
- D/E: clean branch history/mergeability and exact-head CI remain blockers.
- F: connect the evaluator to real ranked retrieval and independently judged held-out queries.
- Main branch protection remains disabled; owner must enable required review/check settings.

No PRs were merged, no local builds/tests were run, and no milestone or AGI capability claim is made.
