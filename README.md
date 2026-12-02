# Sandscale for Gemini CLI

Sandscale gives every coding agent its own machine. This extension connects Gemini CLI to the Sandscale remote MCP server, so Gemini can start, run, and stop isolated Firecracker microVM sandboxes and manage workspaces while signed in as you.

## Install

```bash
gemini extensions install https://github.com/sandscale/gemini-cli-sandscale
```

Gemini CLI will prompt you to sign in to Sandscale and approve the connection. After that, tool calls run as you, follow your plan limits, and appear in your organization's audit log.

## Connects to

- Remote MCP: `https://mcp.sandscale.dev/mcp`
- Docs: https://sandscale.dev/docs/guides/connect-claude-chatgpt
- Product: https://sandscale.dev/sandboxes/mcp
- Privacy: https://sandscale.dev/legal/privacy
- Support: https://sandscale.dev/support
- Signup: https://cloud.sandscale.dev/auth/signup

The connector currently answers for the United States region.

## License

This extension manifest is released under the MIT License. Sandscale the product is a service of Sandscale, Inc.; using it is covered by the [Sandscale terms](https://sandscale.dev/legal/terms).
