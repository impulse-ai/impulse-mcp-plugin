# Impulse

Inspect datasets, train and evaluate tabular models, and review saved results. Use your Impulse account and one authenticated Impulse MCP connection. Deployment and prediction follow your account permissions and the scope you request.

## Install in Claude Code

From the folder containing the reviewed standalone ZIP, extract it into a fresh directory and load the plugin for this Claude Code session.

```sh
unzip impulse-claude-1.4.6.zip -d impulse-claude-1.4.6
claude --plugin-dir "$PWD/impulse-claude-1.4.6"
```

After version 1.4.6 is released from the dedicated public repository as a Claude Code marketplace, run this inside Claude Code 2.1.275 or later.

```text
/plugin install impulse --marketplace impulse-ai/impulse-mcp-plugin
```

## Connect to Impulse

Use [Impulse Agent Setup](https://app.impulselabs.ai/agent-setup) to connect your client to `https://api.impulselabs.ai/api/mcp-http` over Streamable HTTP. If your client already has this connection, reuse it. Authorize the account in your client's normal OAuth flow.

Run `/impulse:connect` to confirm the authenticated account with `impulse_auth_status` before uploading data or requesting work. The plugin adds workflow skills.

[Privacy Policy](https://www.impulselabs.ai/privacy-policy) · [Terms of Service](https://www.impulselabs.ai/terms)
