<img src="https://raw.githubusercontent.com/sandscale/plugins/main/assets/icon.svg" width="64" alt="Sandscale">

# Sandscale for Gemini CLI

Sandscale gives every coding agent its own machine. This extension connects Gemini CLI to the Sandscale remote MCP server, so Gemini can start, run, and stop isolated Firecracker microVM sandboxes and manage workspaces while signed in as you. It also adds a short context file (`GEMINI.md`), skills that show Gemini when and how to use Sandscale, and commands.

## Install

```bash
gemini extensions install https://github.com/sandscale/gemini-cli-sandscale
```

Gemini CLI will prompt you to sign in to Sandscale and approve the connection (or run `/mcp auth sandscale`). After that, tool calls run as you, follow your plan limits, and appear in your organization's audit log.

## What it costs

Sandscale counts awake vCPU-hours: a sandbox's vCPUs times the hours it runs. A 2 vCPU sandbox that runs for 15 minutes uses 0.5 vCPU-hours. The Free plan needs no card: 100 a month (up to 15 a day), 3 sandboxes at once, up to 2 vCPU each and sessions of up to 4 hours. Pro includes 1,500 a month, Max 5,000, Team 2,000 per member and Business 3,000 per member. Free also includes build hosts: one lease at a time, up to 2 vCPU and 1 hour, with the package registries only. Paused time is free and stopping a sandbox ends the count.

## Commands

| Command | What it does |
| - | - |
| `/sandscale:batch` | Runs shards or a sweep as a batch and collects every result. |
| `/sandscale:cleanup` | Stops every sandbox started in this conversation. |
| `/sandscale:login` | Tells you exactly how to sign in to the Sandscale MCP server in your agent. |
| `/sandscale:preview` | Starts the project's server in a sandbox and checks it through an exposed port. |
| `/sandscale:run` | Runs a command or a script in a fresh sandbox and reports the result. |
| `/sandscale:shell` | Opens a shell in a sandbox that keeps its state between commands. |
| `/sandscale:status` | Shows your plan, hours left and the sandboxes running now. |
| `/sandscale:stop-all` | Lists every running sandbox and stops them all once you agree. |
| `/sandscale:test` | Runs the current project's tests in a new sandbox. |
| `/sandscale:try` | Forks a sandbox to try several approaches at once. |
| `/sandscale:ui-review` | Serves a UI change from a box, shares a team preview link and takes screenshots in light and dark, desktop and phone. |

## Skills

| Skill | What it does |
| - | - |
| `sandscale-batch-runs` | Runs up to 64 commands in one sandbox or up to 500 sandboxes, and collects the results. |
| `sandscale-browser` | Drives a headless browser in a sandbox with Playwright. |
| `sandscale-build-hosts` | Leases a build host, runs commands in it in the background and reads the output. |
| `sandscale-builds` | Runs full builds, installs and Docker in a sandbox sized for them. |
| `sandscale-compute-usage` | Reads plan hours left, running boxes and per-day activity. |
| `sandscale-desktop` | Uses a Sandscale workstation, a full desktop the agent clicks and types in. |
| `sandscale-fork-and-try` | Forks a prepared sandbox into children and compares one change per child. |
| `sandscale-install-deps-safely` | Chooses the network mode, checks the registry presets, and asks before changing the organization's policy. |
| `sandscale-keep-secrets-in-vault` | Asks you for a secret on a Sandscale page and gives it to a sandbox by reference. |
| `sandscale-live-preview-port` | Runs a server in a sandbox, exposes its port to you only and checks what it serves. |
| `sandscale-long-runs` | Runs long jobs in the background and follows their output. |
| `sandscale-network-access` | Picks none, allowlist or open web, checks hosts, adds hosts to a box and says what only a person can change. |
| `sandscale-object-storage` | Lists and creates object storage buckets and gets a box its keys without the keys passing through the chat. |
| `sandscale-private-networks` | Boxes reach each other by name on a private network with no internet path between them. |
| `sandscale-regions` | Chooses the region (us1 by default, eu1 in Europe), says how to reach eu1 and what eu1 does not offer. |
| `sandscale-run-tests-in-sandbox` | Uploads the project, installs, runs the tests (as shards for a slow suite), reads the failures, stops the sandbox. |
| `sandscale-sandbox-basics` | The everyday mechanics of a sandbox: templates, files, output views, disk, time and the inbox. |
| `sandscale-snapshots` | Saves a prepared sandbox as a snapshot to start from again, or forks it into copies. |
| `sandscale-ui-review` | Serves a UI change from a box, shares a team preview link and takes desktop and phone screenshots in light and dark. |
| `sandscale-ui-screenshots` | Takes desktop and phone screenshots in light and dark and reports overflow and console errors. |
| `sandscale-untrusted-code` | Runs downloaded or generated code in a sandbox with no network unless it needs one. |
| `sandscale-use-git-connection` | Grants a sandbox one repository through your GitHub connection and opens a pull request. |
| `sandscale-when-refused` | Maps each refusal code to the next step: retry, queue, free something, use another way or ask the person. |
| `sandscale-workspaces` | Works in a workspace or workstation, which keeps its disk between sessions. |

The `sandscale-runner` skill owns one sandbox for one task (a build, a test run, an install, untrusted code), does the work in it and stops it at the end.

## Data

This extension contains Markdown, JSON and TOML only. It runs no code on your computer and adds no hooks. When Gemini calls a Sandscale tool, the request goes to `mcp.sandscale.dev` and runs as you, with your plan and permissions. Secret values are typed by you on a Sandscale page and are never returned to Gemini.

## Connects to

- Remote MCP: `https://mcp.sandscale.dev/mcp`
- Docs: https://sandscale.dev/docs/guides/connect-claude-chatgpt
- Product: https://sandscale.dev/sandboxes/mcp
- Pricing: https://sandscale.dev/pricing
- Privacy: https://sandscale.dev/privacy
- Terms: https://sandscale.dev/terms
- Support: https://sandscale.dev/support
- Signup: https://cloud.sandscale.dev/auth/signup

The connector currently answers for the United States region.

## License

This extension is released under the MIT License. It is generated from Sandscale's plugin source; changes made here directly are replaced by the next release. Sandscale the product is a service of Sandscale, Inc.; using it is covered by the [Sandscale terms](https://sandscale.dev/terms).
