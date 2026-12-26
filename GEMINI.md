# Sandscale

Sandscale gives you isolated cloud computers (microVM boxes) through its MCP server `sandscale`. Move work there when it is heavy or risky for this machine: full builds, whole test suites, dependency installs, Docker, untrusted or downloaded code, long jobs, browser automation, many experiments in parallel. Quick reads and edits stay here.

How: `sandscale_capabilities` once (plan, sizes, templates, network, regions), then `sandbox_create`, `sandbox_upload_folder`, `sandbox_run`, and `sandbox_stop` for every box you started. Find any other operation with `sandscale_search` and run it with `sandscale_read` or `sandscale_call`.

Boxes have no network unless you ask: `allowlist` (the organization's hosts and package registries, every plan) or `full` (open web on ports 80 and 443, Pro and up, where offered). For hours left and what ran, read `sandscale_usage_get` and `sandbox_compute_activity_get`. Secrets never go through the chat: Vault gives a box its values by reference. This server runs boxes in `us1` only; `eu1` (Europe) is reached with the `sandscale` CLI (`--region eu1`), an SDK or the API, and has limits: boxes up to 4 vCPU, no object storage, no preview links, no desktop.

The server decides every limit and permission. A refusal says why and what to do next: pass it on to the person; never work around it.

Skills and commands:

- sandscale-batch-runs: Run many commands or many sandboxes at once on Sandscale, such as test shards, a parameter sweep or a script against many inputs, and collect every result. Use when the user wants work split across shards, a matrix of versions, or the same job run many times in parallel.
- sandscale-browser: Use for browser automation, end-to-end tests, scraping or screenshots of a web app with Playwright or Puppeteer. Runs headless Chromium in a Sandscale box instead of on this machine.
- sandscale-build-hosts: Use for a build that needs a governed build host instead of a throwaway box: a large or long build, a cache that must survive, or hardware a pool offers. Leases a host, runs commands in it in the background and reads the output.
- sandscale-builds: Use before a full build or a dependency install (npm, pip, cargo, go, apt, brew, Maven, Gradle, make -j) that is heavy for this machine or would change it. Runs the build in a Sandscale box instead.
- sandscale-compute-usage: Answer questions about Sandscale usage: how much has been used, how many hours are left, what is running and what was done this week, from the usage and activity reads. Use before starting heavy work, when a start is refused for hours or a spend cap, or when the person asks about cost.
- sandscale-desktop: Use when a task needs a real desktop with a screen, mouse and keyboard (computer use, GUI apps, manual browser flows, desktop testing) across sessions. Uses a Sandscale workstation.
- sandscale-fork-and-try: Try several approaches at once by forking a prepared Sandscale sandbox into copies and running one change in each. Use when the user wants to compare fixes, dependency versions, flags or configurations side by side, or to experiment without losing a working state.
- sandscale-install-deps-safely: Install dependencies in a Sandscale sandbox with the narrowest network that works, using the organization's package registry presets. Use when a build or test needs npm, pip, Go modules, crates, Maven, RubyGems, Composer, NuGet or apt packages, or an install fails for lack of network.
- sandscale-keep-secrets-in-vault: Give a Sandscale sandbox an API key, token or password without the value passing through the conversation, using Sandscale Vault. Use when a script, test or install needs a credential, when the user offers to paste a secret, or when a command fails for a missing key.
- sandscale-live-preview-port: Run a web app or API server in a Sandscale sandbox and reach it through an exposed port, then optionally share a preview link. Use when the user wants to see or test a running server, check a page renders, call an API the sandbox serves, or share a preview with their team.
- sandscale-long-runs: Use for jobs that run longer than a few minutes or must keep running: long builds, training, servers, crawlers, watch processes. Runs them in the background in a Sandscale box and follows them.
- sandscale-network-access: Choose a Sandscale box's network (none, allowlist or open web), check whether a host is reachable, add a host to a running box, and handle network refusals. Use when an install, download, API call or clone fails for lack of network, or before starting a box that needs the internet.
- sandscale-object-storage: Use when files must outlive a sandbox or be shared between sandboxes, such as build outputs, datasets or backups, and the person has Sandscale object storage (S3-compatible buckets).
- sandscale-private-networks: Let several Sandscale boxes reach each other by name on a private network (a database box and an app box, an API and its tests): start them together, join or leave, offer services, read the network. Use when one box must call a server running in another.
- sandscale-regions: Use when the person names a region, wants their work kept in Europe or the United States, or a start is refused for the region. Covers us1 (the default) and eu1, what this MCP server can and cannot do for eu1 and what eu1 does not offer yet.
- sandscale-run-tests-in-sandbox: Run a project's tests, build or linter in a fresh Sandscale sandbox and report the failures. Use when the user asks to run tests, check that a build passes, reproduce a CI failure, or run code they do not want executed on their own computer.
- sandscale-sandbox-basics: Use for the everyday mechanics of a Sandscale box: start it with the right template, run commands, upload and read files, read output, grow the disk, extend the time, check the inbox and stop it. Start here when no other Sandscale skill fits.
- sandscale-snapshots: Use to keep a prepared box (dependencies installed, data loaded) and start from it again, or to copy a running box into several for parallel experiments. Uses Sandscale snapshots and fork.
- sandscale-ui-review: Build a UI change in a Sandscale box, serve it, and give the team a preview link plus screenshots (desktop and phone, light and dark) for review. Use when the user or a task wants a UI change seen, reviewed or shared, or asks for screenshots or a preview link of a web page or app.
- sandscale-ui-screenshots: Take full-page screenshots of a web page served in a Sandscale box at desktop 1440 and phone 390 widths in light and dark, and report horizontal overflow and console errors. Use inside ui-review, or when only screenshots or a layout check of a running page are wanted.
- sandscale-untrusted-code: Use before running code you did not write or cannot vouch for: downloaded scripts (curl | sh), install scripts, generated code, packages from unknown sources, reproductions from issues. Runs it in an isolated Sandscale box.
- sandscale-use-git-connection: Clone a repository into a Sandscale sandbox and push a branch or open a pull request through the organization's GitHub connection, without putting a git token in the sandbox. Use when work done in a sandbox should come back as a branch or pull request, or a sandbox must fetch a private repository.
- sandscale-when-refused: What to do when a Sandscale call is refused or fails with a code such as all_hosts_busy, image_updating, plan_hours_exhausted, spend_cap_reached, snapshot_quota_exceeded or fork_size_fixed. Use whenever a Sandscale answer is an error with a code.
- sandscale-workspaces: Use when work needs a persistent cloud computer that keeps its disk between sessions (a long project, a dev environment the person also opens). Uses Sandscale workspaces instead of short-lived boxes.
- /sandscale:batch: Run test shards or a sweep as a Sandscale batch and collect every result
- /sandscale:cleanup: Stop the Sandscale sandboxes started in this conversation
- /sandscale:login: Sign in to Sandscale from your coding agent (the steps for Antigravity, Cursor, Gemini CLI, Codex and Claude Code)
- /sandscale:preview: Start this project's server in a Sandscale sandbox and check it through an exposed port
- /sandscale:run: Run a command or a script in a fresh Sandscale box and report the result
- /sandscale:shell: Open a shell in a Sandscale box that keeps its state between commands
- /sandscale:status: Show the Sandscale plan, hours left and the boxes running now
- /sandscale:stop-all: Stop every Sandscale sandbox that is running now, after listing them
- /sandscale:test: Run this project's tests in a new Sandscale sandbox and report what fails
- /sandscale:try: Fork a Sandscale sandbox and try several approaches at once
- /sandscale:ui-review: Serve a UI change from a Sandscale box and share a team preview link with desktop and phone screenshots
