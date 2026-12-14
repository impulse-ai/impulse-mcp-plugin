---
name: verify
description: Verify an existing Impulse deployment against frozen inputs and expected predictions without retraining or replacing reference artifacts.
---

# Verify frozen predictions

Check `impulse_auth_status` and the exact owned deployment with
`impulse_model_deploy_status`. Read `../../references/impulse-mle.md` or
`impulse://skills/impulse-mle/SKILL.md` for shared verification safeguards.
Inspect the input contract with `impulse_model_deployment_features` and retain
the model, frozen-input and expected-output identities, hashes and row order.

Use the user's authorized prediction inputs. Fix the comparison method,
tolerances and class/column alignment before examining live outputs. Call
`impulse_model_predict` with the explicit deployment_id so an offline saved-model
prediction cannot stand in for a deployed prediction. Compare every agreed row
against the frozen outputs, including failures, and report case count,
mismatches, maximum discrepancy, tolerances and evidence IDs. Missing or
incompatible reference data is a blocker, not permission to generate answers.

Do not train, refit, tune on the holdout, overwrite frozen files or claim parity
from endpoint health or a single smoke row. Do not deploy or delete endpoints
as part of this command unless separately requested. Serving parity does not
establish model quality or generalization.
