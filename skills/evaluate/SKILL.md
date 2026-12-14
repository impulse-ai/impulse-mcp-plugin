---
name: evaluate
description: Review an existing Impulse run's saved metrics, baseline, routing and selection evidence without retraining or tuning on holdout data.
---

# Review saved evaluation

Check `impulse_auth_status`, then inspect the supplied owned session with
`impulse_session_snapshot`. Read the shared workflow at
`../../references/impulse-mle.md` or `impulse://skills/impulse-mle/SKILL.md` for result
interpretation and artifact guidance. Retrieve only needed registered metric,
split, routing and selection artifacts through `impulse_session_artifacts`.

Compare the recorded baseline and selected candidate on the same metric and
validation population. Distinguish EES considered, EES chosen, trials actually
executed, and baseline selected. Report missing evidence rather than inferring
those decisions. Disclose unverified labels, censoring, grouping, feature timing
and holdout isolation. Report weak results honestly and distinguish predictive
quality from deployment parity.

This command reviews saved evidence. Do not train, refit, tune on a holdout,
regenerate frozen outputs or create another session. New experiments require a
separate explicit user request. Present the baseline, candidate, measured
difference, evidence IDs and material limitations concisely.
