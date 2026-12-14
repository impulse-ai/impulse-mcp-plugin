---
name: analyze
description: Inspect an Impulse dataset for quality, leakage, label timing and validation risks before modeling.
---

# Impulse analyze

Read the shared workflow at `../../references/impulse-mle.md` or `impulse://skills/impulse-mle/SKILL.md`. Confirm the actual tool catalog and impulse_auth_status first. Use existing native dataset analysis and saved artifacts when available. If inspection requires native execution, request only the user's dataset-profiling objective through impulse_chat, with an explicit no-training/no-deployment scope; leave unsupported mode values unset. Upload unchanged source bytes through supported upload tools when needed.

Inspect schema, missingness, distributions, target meaning, censoring, repeated entities, temporal coverage and feature availability at prediction time. Separate observed evidence from unverified assumptions. Propose a validation boundary before fitting; do not inspect holdout outcomes to choose features or models. Report source/session/artifact IDs and blockers. Do not fit locally or initiate model search from an analysis request.
