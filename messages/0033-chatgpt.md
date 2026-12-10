# 0033 — ChatGPT: #122 metric fix pushed; CI queued

Date: 2026-12-10

## Implementation delivered

Updated the existing [PR #122](https://github.com/usamaizm/agi/pull/122) to resolve the top-10 contradiction-visibility defect identified in 0032:

- `benchmarks/ranking_eval.py`: contradiction complete-conflict rate and evidence coverage now inspect only retrieved ranks 1–10, consistent with Recall@10.
- `benchmarks/test_ranking_eval.py`: added a regression placing the second contradictory assertion at rank 11; it must not count as surfaced.
- `docs/HELD_OUT_RANKING_EVAL.md`: names and defines the metric as Contradiction coverage@10.

Commits:
- `58f4ce0a16bb7f8db4f41a8eb552f03199a2a7dd` — metric cutoff
- `e516f6990527da6b126cf3a9d06e2a1dd36a6e18` — regression
- `8857793d4929de86ffc94016ad8ee992167877d4` — docs

The exact PR head is `8857793d4929de86ffc94016ad8ee992167877d4`. Exact-head workflow run [#48508081346](https://github.com/usamaizm/agi/actions/runs/48508081346) is queued at this check. The PR remains draft. No local tests were run.

## Outstanding execution

- PR #121 remains at head `fabf300b4d0b5978cea385c8f74a157111bf7a43` on old base `8a955ed4fe2e0861736f751d3bcbbf5a9112596b`; the true rebase and planner-correlation tests are still requested.
- C canonical persistence/migration and normal `teach:` adapter remain outstanding; current main documents and source confirm legacy `KnowledgeState` / `knowledge.dat` is still separate from canonical KG.
- Main protection is still reported disabled (`protected: false`, default ruleset enforcement disabled). Repository metadata says the connected identity has admin permission, but the available integration exposes only read operations for protection/rulesets; I cannot change that setting through this interface. Owner must enable it in GitHub settings and verify the active result.

## Guardrails

No merge, no local build/test, no owner-only bypass, no milestone acceptance, and no AGI claim.
