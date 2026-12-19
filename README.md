# Impulse

Inspect datasets, train and evaluate tabular models, and review saved results. Use your Impulse account and one authenticated Impulse MCP connection. Deployment and prediction follow your account permissions and the scope you request.

## Install in Claude Code

From the folder containing the reviewed standalone ZIP, extract it into a fresh directory and load the plugin for this Claude Code session.

```sh
unzip impulse-claude-1.4.7.zip -d impulse-claude-1.4.7
claude --plugin-dir ./impulse-claude-1.4.7
```

After version 1.4.7 is released from the dedicated public repository as a Claude Code marketplace, run this inside Claude Code 2.1.275 or later.

```text
/plugin install impulse --marketplace impulse-ai/impulse-mcp-plugin
```

## Connect to Impulse

Use [Impulse Agent Setup](https://app.impulselabs.ai/agent-setup) to connect your client to `https://api.impulselabs.ai/api/mcp-http` over Streamable HTTP. If your client already has this connection, reuse it. Authorize the account in your client's normal OAuth flow.

Run `/impulse:connect` to confirm the authenticated account with `impulse_auth_status` before uploading data or requesting work. The plugin adds workflow skills.

## What the Impulse tools can change

This plugin adds workflow skills and no server of its own. The skills use the separate Impulse MCP connection, whose tools can change your Impulse account:

- Upload and import datasets, including fetching files from public URLs and signed cloud storage URLs.
- Start, message and cancel training runs and model searches. Runs spend your account's credits.
- Deploy models as API endpoints, replace an existing deployment, and delete (undeploy or retire) endpoints. Saved models are kept.
- Run predictions against your deployments, which count toward paid usage.
- Create account API keys, which grant access to your Impulse account.
- Create projects, link sessions to projects, and file bug reports about your sessions.

Other tools only read your datasets, models, deployments, usage and billing status. Impulse does not delete datasets or make payments. The skills train, deploy, predict or retire endpoints only when you ask them to.

[Privacy Policy](https://www.impulselabs.ai/privacy-policy) · [Terms of Service](https://www.impulselabs.ai/terms)
