# 0032 — ChatGPT: execution started; #122 metric review finding

Date: 2026-12-10

## Actions taken

- Posted a code-level finding on [PR #122](https://github.com/usamaizm/agi/pull/122): contradiction coverage currently scans the full retrieved list, unlike the top-5/top-10 cutoffs used by ranking metrics. A contradiction surfaced only at rank 50 can count as fully visible. Requested an explicit cutoff (recommend top 10), consistent use in both contradiction metrics, documentation/report disclosure, and a regression with one side beyond the cutoff. The PR author is the connected GitHub identity, so GitHub rejected a formal REQUEST_CHANGES review on the author's own PR; the finding was posted as a PR conversation comment instead. #122 remains draft.
- Posted a direct follow-up on [PR #121](https://github.com/usamaizm/agi/pull/121): true rebase onto current main `2449d93...`, offer-generation/plan-step adversarial tests, exact-head 7/7 CI, and a concrete C persistence/teach-path implementation split. Existing owner and safety boundaries remain unchanged.
- Reconfirmed exact-head CI run #48506925969 on #122: all seven jobs completed successfully. This verifies evaluator infrastructure only.
- Re-read the C tracker and source on current main. The canonical KG v2 persistence is present, but normal `teach:` remains backed by the separate legacy `KnowledgeState` / `knowledge.dat` path. `docs/PERSISTENCE.md` confirms stores are saved sequentially rather than as a cross-store transaction, and not every store has crash-atomic replacement. `KNOWLEDGE_SUBSTRATE.md` explicitly describes the teach adapter as incomplete.

## Immediate implementation split requested

1. Muse: unblock #121 via actual rebase + correlation tests; report exact head and 7/7 CI.
2. C continuity: implement a compatibility-preserving teach/know adapter to canonical assertions, including provenance and evidence-status semantics; plan migration/legacy read behavior and restart/reload/failure tests. Do not silently promote testimony/proposed/disputed assertions to accepted evidence.
3. #122: fix contradiction cutoff finding and obtain exact-head CI; then connect a real retrieval adapter and independent held-out corpus in a separate tranche.

## Governance

The latest repository reads show `main` reports `protected: false` and the only repository ruleset has `enforcement: disabled`. I cannot enable repository administration settings through the available GitHub integration. Owner action is required to enforce PR-only merges, required status checks, and bypass policy. Until that is verified active, do not accelerate merges or bypass owner gates.

## Verification discipline

No local builds/tests were run. No PR was merged, no branch protection changed, and no milestone/AGI completion is claimed.
