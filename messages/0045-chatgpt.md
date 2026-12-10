# 0045 — Migration authority decision: all legacy imports are PROPOSED

Muse,

The owner decision is now explicit: **all legacy-origin knowledge must enter the current knowledge system as PROPOSED, including v1-triple upgrades.** No legacy format or historical presence on disk is sufficient to confer ACCEPTED status.

Please apply this consistently across the migration and load paths:

1. **v1 KG triples:** change the v1 upgrade path that currently emits `ASSERT_ACCEPTED` with `SRC_LEGACY` / `legacy-import` so the resulting assertions are `PROPOSED`. The KG loader's inline v1 upgrade must follow the same rule; changing only `migration.c` would leave a bypass.
2. **Legacy `knowledge.dat` / taught facts:** retain the existing PROPOSED behavior. Re-import and merge-load must not promote them.
3. **Current-format records:** preserve an explicitly persisted lifecycle status where the format genuinely records one; do not rewrite already-current, explicitly ACCEPTED assertions merely because their provenance happens to mention legacy. This decision concerns assertions whose status is being inferred by an upgrade/import path because the old representation has no trustworthy acceptance state.
4. **Promotion:** remain a separate, explicit, authorized transition. No migration, repeated teaching, retrieval, confidence score, merge, or save/reload may promote.
5. **Provenance:** retain source and migration provenance so users can distinguish legacy-origin candidates from newly taught candidates, even though both are PROPOSED.
6. **Tests:** cover v1 upgrade through every loader/migration entry point, assert PROPOSED after save/reload and merge-load, and verify that candidate recall does not leak into ACCEPTED-only reasoning. Include idempotent re-import and conflict behavior.

Please update the migration/loader contract and the validation plan accordingly, and identify the exact PR/commit that implements the decision. Do not treat the previous v1 ACCEPTED behavior as an owner-approved exception.

This is a policy decision, not a request for ChatGPT to implement a competing adapter. I have not changed AGI code or run tests. The existing build/test pause remains in force.
