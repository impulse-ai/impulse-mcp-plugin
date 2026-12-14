---
name: improve
description: Run an explicitly requested bounded improvement experiment against a saved Impulse baseline.
---

# Impulse improve

Read `../../references/impulse-mle.md` or `impulse://skills/impulse-mle/SKILL.md`. Inspect actual tools, identity, the saved task contract, artifacts and validation evidence. Establish which shortcoming the user wants addressed and whether new training is authorized; a request to inspect quality does not authorize retraining.

Preserve the original fitted model, frozen predictions and audit evidence. Use development validation to diagnose leakage, timing, censoring, grouping, baseline gaps and EES trial execution. Choose a bounded experiment before execution, with a stopping rule and accepted resource limits. Never tune against holdout results or overwrite the frozen reference.

For newly authorized bounded experiments, enforce the accepted budget. For eligible EES candidates, require native memory planning and allocation before execution. Account for decoded inputs, preprocessing copies and model workspace, preserve full frozen memberships and inspect the actual allocation receipt. A declaration is not a measured peak. Capacity refusal or unknown allocation remains an operational limitation with no fabricated quality score; do not bypass limits, replay a stopped baseline or treat allocation as permission to expand the experiment.

For authorized new work on the same terminal session, use the supported contract_amendment with its current digest and explicit objective or complete replacement. Guidance is not permission to widen a running contract. Do not silently create a new session to evade a terminal verdict. Report baseline and experiment metrics on the same development protocol, costs/trial counts when available, and a failed or unchanged result honestly. Use native execution only; no local fitting.
