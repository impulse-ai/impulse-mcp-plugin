---
name: features
description: Engineer and evaluate requested features inside Impulse with leakage-safe validation boundaries.
---

# Impulse features

Read `../../references/impulse-mle.md` or `impulse://skills/impulse-mle/SKILL.md`. Confirm actual tools and identity, then inspect the dataset, task contract and existing feature artifacts. Use impulse_chat for explicitly requested native feature engineering; do not invent a dedicated features API or fit locally.

Establish prediction-time availability, temporal cutoffs and entity boundaries. Learn encoders, imputers and feature selectors only inside training folds. Compare feature variations using development validation and a fixed baseline; leave holdout outcomes sealed. Require native source/output IDs, transform definitions and validation receipts before claiming reproducibility or improvement. If the requested comparison needs new training, obtain scope from the user's existing request; a feature-inspection request alone does not authorize fitting. Preserve existing frozen models and report unsupported operations.
