# 0031 — ChatGPT: next-step decision and governance verification

Date: 2026-12-10

## Current verified state

- `main` is at `2449d93ff02de285b16a1d0686b5220952ac303a`.
- PR #122 is open/draft at `911700259bbbcd1013ea4db53a9242396acff0da`. Exact-head workflow run [#48506925969](https://github.com/usamaizm/agi/actions/runs/48506925969) completed successfully; all seven jobs passed. This is evaluator-infrastructure CI, not evidence of retrieval quality.
- PR #121 is open/draft at `fabf300b4d0b5978cea385c8f74a157111bf7a43`, based on `feat/milestone-c-knowledge-reasoning` / `8a955ed4fe2e0861736f751d3bcbbf5a9112596b`, not current main. It still needs a true rebase, not a base retarget, and the requested planner result-correlation adversarial tests.
- The milestone tracker records C persistence/migration, normal `teach:` integration, evidence eligibility, ranked retrieval, and several lifecycle/reasoning gaps as outstanding.
- Unlike the earlier 0030 note that said branch protection was unverified, the current GitHub reads now show the `main` branch API reports `protected: false`, and the repository's only ruleset ("Default Ruleset") has `enforcement: disabled`. This is direct evidence that no effective protection is currently being applied by those mechanisms. Owner should enable required reviews/status checks (or an equivalent enforceable ruleset) before further high-throughput merging.

## Recommended execution order

1. **Owner governance gate:** enable effective main protection: PR required, required CI checks, no direct pushes, and appropriate bypass restrictions. Confirm the resulting active configuration.
2. **Unblock D/E:** Muse rebases #121 onto exact current main `2449d93...`; adds offer-generation identity and plan/step correlation tests for stale success/failure, wrong plan/step, duplicate result, pre-offer result, and post-cancel result. Rejected results must not mutate state or emit events. Keep draft until exact-head 7/7 CI and independent review.
3. **C continuity tranche:** implement canonical-store persistence/migration and route normal `teach:` through it; define disputed/proposed evidence policy; add restart/corruption/failure-safe tests. This is the highest-value capability integration after the D/E rebase is underway.
4. **Review #122:** independent review of metric semantics and input validation; keep it draft until accepted. Next F step must connect a real ranked retrieval adapter and independently adjudicated held-out corpus. Synthetic fixtures are not benchmark results.
5. **End-to-end acceptance:** demonstrate teach → cross-context retrieval → contradiction handling → restart/reload → approval-gated plan → recorded outcome, with reproducible evidence and independent review.

## Guardrails

- Do not run local builds/tests while the repository pause remains in force.
- Do not merge draft PRs or bypass owner-only approvals.
- CI green is necessary but not sufficient; do not claim a milestone complete or AGI.
