---
name: status
description: Inspect Impulse service health, serving usage, or an existing run without starting training, prediction or deployment.
---

# Impulse status

First check the client's actual tool catalog. If `impulse_auth_status` or
`impulse_get_overview` is unavailable, stop and report that the Impulse connection
is not configured in this client. Never simulate tool calls in text or invent
tool responses, account identity, environment, service counts or health.

Use the user's supplied session, job or deployment ID. Check `impulse_auth_status`
and retain the connected environment and account; never switch environments to
find a result. With no ID (a new conversation about earlier work), find it:

- native runs: `impulse_session_list` (newest first, with title, status and dates);
- engine tasks: `impulse_deep_task action=list` (brief, target, modality, latest job);
- engine jobs: `impulse_deep_search action=list` (optionally `task_id`);
- endpoints: `impulse_list_deployments`.

Match on the brief, filename, target or date the user mentions, and confirm with
the user when more than one row fits. `impulse_get_overview` is account totals
only; it does not list runs or jobs. For a session, call `impulse_session_snapshot`
(compact by default; `detail: "full"` only to investigate a blocker); for a native
deployment, call `impulse_model_deploy_status` and, when useful, the advertised
deployment metrics tool. Follow `next_cursor` only when the user's question needs
older rows.

Report the observed status, available errors or budget observations, and the
next supported action. Missing observations mean unavailable, not zero. Serving
health is not model quality, and a saved model is not a completed run.

This command is read-only. Do not create sessions, train, predict, deploy,
cancel, amend contracts or change budgets to obtain a status. If no connection
exists, report the missing setup step. Do not request credentials in chat.

For an engine job (`j-...`) call `impulse_deep_search action=status`; its `spent` block is the engine's measured spend, and `basis` says how it was measured. For an engine prediction (`pr-...`) call `impulse_predict_batch action=status`, and for an engine endpoint (`ep-...`) `impulse_deep_deploy action=status`. These are reads; never start, stop or score anything to answer a status question.
