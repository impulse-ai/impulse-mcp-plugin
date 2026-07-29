# Impulse MCP Plugin

Train, deploy, and predict with [Impulse](https://impulselabs.ai) ML models
directly from Claude Code and Cowork.

This plugin connects Claude to Impulse's hosted MCP gateway
(`https://api.impulselabs.ai`) - it doesn't bundle its own server, so tool
updates on Impulse's side are available immediately with no plugin update
needed.

## Install

```
/plugin marketplace add anthropics/claude-plugins-community
/plugin install impulse-mcp-plugin@claude-community
```

When prompted, you can leave the Impulse Gateway URL at its default. You'll
also be asked for an Impulse API key - see [Setup](#setup) below if you
don't have one yet.

## Setup

Impulse requires an API key for every tool call - there's no guest/browse
mode. After installing:

1. Sign up or log in at <https://app.impulselabs.ai>.
2. Create an API key at <https://app.impulselabs.ai/api-keys>.
3. Run `/plugin configure impulse-mcp-plugin` and paste the key in.
4. Ask Claude to call `impulse_auth_status` to confirm - it should show
   `mode=authenticated`.

The bundled setup skill walks through this automatically if Claude sees an
auth-required error from an Impulse tool.

## What you can do

- `impulse_chat` - describe what you want to build; Impulse trains through
  its own pipeline rather than local scripts.
- `impulse_dataset_upload_file` - upload a local dataset by path.
- `impulse_session_snapshot` / `impulse_session_wait` - check on a running
  session without resending your prompt.
- `impulse_session_artifacts` - list and download trained models,
  predictions, and reports.
- `impulse_model_deploy` / `impulse_model_predict` - deploy a trained model
  and run predictions against it.
- `impulse_usage_summary` / `impulse_billing_status` - check usage and plan
  status.

## Support

- Documentation: <https://impulselabs.ai>
- Issues with this plugin: [open a GitHub issue](https://github.com/impulse-ai/impulse-mcp-plugin/issues)

## License

MIT - see [LICENSE](LICENSE).
