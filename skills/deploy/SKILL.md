---
name: deploy
description: Deploy an explicitly requested existing Impulse model through native deployment tools, preserving its fitted bytes and frozen outputs.
---

# Deploy a saved model

Use the user's requested environment, owned session ID, model filename and
deployment scope. If the target is ambiguous, inspect saved records first and
resolve the ambiguity before mutation. Calling this skill does not grant
permission beyond the user's request. Read `../../references/impulse-mle.md` or
`impulse://skills/impulse-mle/SKILL.md` for shared delivery safeguards.

Check `impulse_auth_status`, inspect the existing session and model artifacts,
and retain their reported identities and hashes. Deploy only those saved bytes
with `impulse_model_deploy`. Use a stable deployment ID and operation_key for
the logical request; inspect status before retrying an uncertain response.
Set temporary_qa only for explicitly requested temporary QA. Do not force
replacement, reclaim other endpoints or widen permissions to obtain capacity.

Poll `impulse_model_deploy_status` with bounded waits. Active means serving is
ready, not independently verified. Verify predictions only when authorized and
using the user's agreed inputs and frozen reference. Remove only an owned QA
endpoint when cleanup is part of the request; preserve sources, fitted models,
frozen outputs and audit evidence.

Do not train, refit or create a replacement session to repair deployment.
Report exact session/deployment IDs, model hash, deployment state, verification
state and any blocker without claiming success from health alone.

## Engine jobs

A model from `impulse_deep_search` (a `j-...` job id) is deployed with `impulse_deep_deploy`, not `impulse_model_deploy`. Real-time endpoints exist only for modalities whose `realtime_endpoint` is `available` in the live list (`productionModalities` from MCP initialize, the end of the `impulse_deep_deploy` description, or `GET /api/mcp-http/capabilities`); any other modality answers `realtime_unsupported` or `modality_unsupported`, so use `impulse_predict_batch action=submit` (job_id, a `dataset_id` or `upload_id` with the training columns, or up to 1,000 inline rows, and an `idempotency_key`) and poll `status` for `predictions_url` and `predictions_sha256`. For an endpoint, send an `idempotency_key` and repeat `deploy` with that same key and `wait_seconds` until it returns an `endpoint_id`, then poll `status`; it is production-ready only when `probe.passed` is true. Real-time instances are shared, first come first served: `gpu_capacity_busy` or `endpoint_capacity_busy` (from `deploy` or `status`, `retryable: true` with `retry_after_seconds`) means every instance of that type is in use and nothing was left behind; tell the user, offer `impulse_predict_batch` meanwhile, and use a fresh deploy key for a new attempt after `retry_after_seconds`. `code_review_required` means show the user the `review` output and call `approve_code` only with their explicit approval. `retire` needs `confirm: true` and the user's request. `endpoint_cap_reached` means the workspace already holds its live endpoints (`extra.live`): ask the user which one to retire; an endpoint still `Retiring` frees its slot within minutes (`retry_after_seconds`). Report `certified: false` predictions as coming from an unscored job. Input refusals from `predict` or `submit` name what to fix: `input_schema_mismatch` (missing, extra or mistyped columns against the training columns), `input_format_mismatch` (values of a shape the model never saw; the error carries the expected pattern and an example), `final_rows_unscored` (the task's held-out final rows cannot be predicted before the job is scored), and `unit_is_directory` (a file column names a folder; each unit must be one file). Ids are opaque keys: new ids of any format, or ids that were training rows, are predicted and answered under the caller's ids; only a model that reads the id value itself refuses them (`input_id_format_mismatch`, `input_id_training_row`). Before refusing, `submit` fits the new rows to the model's training schema and says what it changed in `input_notes`: columns the model does not have (and the target) are ignored, an id column under another name is used when it is the one unknown column and its values are unique, rows without an id column get ids `n000000..` in file order, numeric text in a number column is read as a number (blank, `NA`, `null`, `N/A`, `?`, `-` and `NaN` as missing), and numbers in a text column are read as their text. Tell the user every `input_notes` line. What is still refused (`input_schema_mismatch` for a missing column or text that is no number in a number column) names the column and the expected type: show the user the expected shape and send corrected data; never coerce values yourself. To call an engine endpoint from the user's own app (no MCP client), give them the REST call: `POST https://api.impulselabs.ai/api/v1/endpoints/<endpoint_id>/predict` with `Authorization: Bearer <api key>` (or `x-api-key`) and body `{"rows": [...]}`; it answers the same predictions and the same typed errors as `impulse_deep_deploy action=predict` (`realtime_unavailable` is HTTP 503 with `Retry-After` while the endpoint comes up). Batch: `POST /api/v1/batch-predictions` (`job_id`, `rows` or `source`, an optional `budget.usd` (omit for Balanced within plan limits), `idempotency_key`), then `GET /api/v1/batch-predictions/<request_id>`. Recommend an `inference`-scope key for an app.
