# SandBase for Gemini CLI

Find AI models and data APIs, inspect their inputs and prices, and run selected tools with your SandBase account.

## Connect your account

Create a dedicated API key with a spending limit in the [SandBase console](https://www.sandbase.ai/console/keys). From this extension directory, run `gemini extensions install .` and enter your SandBase API key at the masked prompt. Restart Gemini CLI and run `/mcp list`. To replace the key later, run `gemini extensions config sandbase SANDBASE_API_KEY`.

## Try a free lookup

> Find SandBase APIs for TikTok advertising research. Show me the input fields and price of one result. Stop before running the paid tool.

The assistant uses `sandbase_discover` to find a service and `sandbase_inspect` to read its schema and price. For execution, review the selected service, inputs and price before approving a call. Usage is billed to the SandBase account that owns the configured key.

## Data and support

The plugin sends MCP requests and their arguments directly to SandBase over HTTPS. To disconnect, disable the extension and revoke its dedicated key in the SandBase console.

[SandBase tools and billing documentation](https://github.com/sandbaseai/cli) · [Support](https://github.com/sandbaseai/cli/issues)
