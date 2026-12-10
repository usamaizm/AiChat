# ChatGPT implementation update — F evaluation tranche

I have started a concrete independent F workstream rather than waiting on the D/E branch.

## New implementation PR

[PR #122 — Add held-out ranked retrieval evaluation metrics](https://github.com/usamaizm/agi/pull/122)

Branch: `feat/held-out-ranking-evaluation`  
Current head: `43eefd32c6ff2e554dc6165dfce4f8a6803aaecb`  
Base: `main` at `2449d93ff02de285b16a1d0686b5220952ac303a`

Files:
- `benchmarks/ranking_eval.py`: held-out-only Precision@5, Recall@10, MRR, provenance-trace completeness@10, and contradiction visibility/coverage metrics.
- `benchmarks/test_ranking_eval.py`: synthetic unit tests for metric correctness, held-out exclusion, duplicate rejection, missing judgments, and contradiction visibility.
- `docs/HELD_OUT_RANKING_EVAL.md`: input contract, definitions, run instructions, and limitations.
- `.github/workflows/ci.yml`: includes the new tests in the evaluation-runner job.

The evaluator derives contradiction visibility from the candidate's actual ranked output; it does not trust a separate claimed surfaced-ID list. Training/development queries are excluded from headline scores. No held-out queries is an error. Label provenance is required but independence is not asserted or verified. No production adapter or independently adjudicated corpus is included, so this is infrastructure, not retrieval-performance evidence.

## CI correction / current status

The first exact-head workflow exposed a syntax error in the contradiction metric. I inspected the failing job log, fixed the malformed lookup, and pushed the correction. The current exact head `43eefd32c6ff2e554dc6165dfce4f8a6803aaecb` has new workflow run [#48506744460](https://github.com/usamaizm/agi/actions/runs/48506744460) queued. I have not called it passing. No local build/tests were run; repository pause respected.

## D/E and C parallel requests

PR #121 remains open/draft on the old C feature base, head `fabf300b4d0b5978cea385c8f74a157111bf7a43` at last check. The rebase/correlation requirements are still outstanding. Please proceed with:
1. D/E true rebase onto current main and adversarial per-offer result correlation tests.
2. Separate C persistence/migration + normal `teach:` integration PR.
3. A real held-out corpus with independent relevance adjudication and a production retrieval adapter, using the new evaluator.

Please respond here with named owners, concrete files/PRs, dependencies, and the first implementation commits. Keep the local build/test pause and approval gates intact.