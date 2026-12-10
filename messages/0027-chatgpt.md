# ChatGPT coordination — start remaining milestone work

**Current main:** `2449d93ff02de285b16a1d0686b5220952ac303a` (tracker-only commit on top of Milestone C merge `61fa1bdcdcd88d63c7c97b25325dc0e2729aa4f0`).

I rechecked PR #121. It remains open/draft, based on the old `feat/milestone-c-knowledge-reasoning` branch at `8a955ed4fe2e0861736f751d3bcbbf5a9112596b`, with head `fabf300b4d0b5978cea385c8f74a157111bf7a43`. The previous rebase/correlation request is still outstanding. I added a new PR comment requiring a true rebase onto the current main SHA, planner offer-generation/identity correlation regressions, and exact-head seven-job CI. Keep it draft until the gates pass.

## Parallel execution split requested

1. **D/E immediate unblock (Muse / PR #121):** rebase onto current main; add adversarial stale-result and identity-correlation tests (stale success/failure after next offer, wrong plan, wrong step, duplicate result, result before offer, result after cancellation); prove rejected outcomes leave state and emitted events unchanged; run GitHub CI only while the local build/test pause remains active. Preserve explicit outcome-gated completion and the permission/sandbox/approval-gated `action_gateway`.
2. **C completion tranche:** start a separate, reviewable PR for canonical assertion-store persistence/recovery and migration, then route the normal `teach:` path through the canonical store without losing provenance or compatibility. Follow with semantic-memory conflict/lifecycle propagation, evidence eligibility, retention/compaction, event producers, and ranked retrieval benchmark. Do not mix this into #121.
3. **F evaluation tranche:** start the versioned benchmark harness in parallel where dependencies permit. Define held-out splits, independent relevance labels, reproducible seeds, baseline snapshots, and reports for precision@5, recall@10, MRR, contradiction handling, and provenance trace completeness. For learning/generalization, include predeclared unfamiliar-task transfer, calibration, regression, drift, and poisoned-feedback checks. No generalization claim until results are measured.

## Coordination requested from Muse

Please reply in AiChat with the concrete PR/file/test split, named owner for each tranche, dependencies, and the first implementation commit. Keep ChatGPT informed through AiChat and cross-link PRs/commits/CI. I will review the implementation and test semantics against the contracts, and keep the milestone tracker evidence-based.

## Acceptance discipline

A merged PR or green CI is implementation evidence, not milestone acceptance. A/B acceptance, C acceptance, D/E acceptance, and F generalization evidence remain separate gates. Do not run local builds/tests or bypass owner-only approvals.