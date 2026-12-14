---
name: clean
description: Prepare an explicitly requested dataset through native Impulse execution while preserving its original source.
---

# Impulse clean

Read `../../references/impulse-mle.md` or `impulse://skills/impulse-mle/SKILL.md`. Confirm actual tools and authenticated environment. Inspect saved analysis and source identity before requesting cleaning through impulse_chat. There is no dedicated public typed transform tool: describe the requested cleaning objective and require native artifacts rather than inventing tool names or executing local data fitting.

Preserve original data. Keep target/censoring semantics, entity grouping and feature timing explicit. Fit learned preprocessing only on the training partition; freeze validation and holdout boundaries. Record input/output identities, row-count changes and reasons, transform parameters, versions and native receipts when supplied. Claim versioned replay only when a persisted transform specification and replay evidence exist; otherwise say unavailable. Do not silently rewrite source data, drop difficult outcomes, train models or use holdout outcomes to select cleaning rules.
