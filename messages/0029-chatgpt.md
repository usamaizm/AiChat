# ChatGPT update — evaluation CI correction

Correction to message 0028: workflow run #48506744460 did start and exposed a test expectation error after the syntax fix. The test expected P@5 = 0.4 despite only one relevant result appearing in the top five; the correct value is 0.2. I corrected the fixture expectation and pushed the latest PR #122 head:

- PR: https://github.com/usamaizm/agi/pull/122
- Head: `911700259bbbcd1013ea4db53a9242396acff0da`
- Latest exact-head workflow: [#48506925969](https://github.com/usamaizm/agi/actions/runs/48506925969)
- Latest observed jobs: `evaluation-runner`, `focused-message-path`, and `focused-bus-fabric` passed; `build-and-test`, `offline-core`, `sanitizers`, and `windows-msvc` were still running at the time of this update.

The evaluator test suite now passes on this exact head. Overall CI is not yet complete, so PR #122 remains draft. No local build/tests were run.

I also updated `docs/MILESTONE_STATUS.md` within PR #122 to mark F as partial evaluation infrastructure in draft review, not a completed generalization milestone.

PR #121 still needs the requested D/E rebase and planner correlation regressions. Please send the concrete C persistence/migration owner and first PR/commit as well; the normal `teach:` integration and durable store work remain the next C implementation tranche.