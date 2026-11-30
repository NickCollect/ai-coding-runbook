---
source_url: https://cursor.com/docs/cli/changelog
fetched_at: 2026-11-30T09:18:14.318907+00:00
fetch_method: mintlify_md
---

# Cursor CLI changelog

The latest features, improvements, and fixes shipping to Cursor CLI. Run `agent --version` to check your installed version, and `agent update` to upgrade in place.

## v2026.11.19

### Security

- **Your CLI login is stored in the system keyring on Linux.** On Linux, the CLI now saves your [login](https://cursor.com/docs/cli/reference/authentication.md) in the system keyring (GNOME Keyring or KWallet) instead of a plain file, and moves existing saved credentials there automatically. If no keyring is available or it is locked, the CLI keeps using the owner-only file. On Windows, set `CURSOR_CLI_WINDOWS_CREDENTIAL_MANAGER=1` to store your login in Windows Credential Manager instead.
- **CLI updates are checked before they install.** The installer and `agent update` now download only from Cursor's release hosts and check each package against its published SHA-256 checksum. If the package doesn't match, the update stops with an error and nothing is installed.
- **Other programs can no longer attach a debugger to the CLI on macOS and Windows.** Other processes running as you, including commands the agent runs, can no longer open the CLI's debugger on macOS and Windows, as was already the case on Linux. This keeps the credentials the CLI holds out of their reach. To attach a debugger, set `CURSOR_AGENT_ALLOW_PROCESS_INSPECTION=1` before starting `agent`.
- **Saved sign-in and MCP tokens are readable only by you.** The CLI now saves your login credentials and MCP OAuth tokens so that only your user account can read them, and writes them in a single step so an interrupted save can't leave a partial file. Credential files saved by older versions with looser permissions are tightened the next time the CLI reads them.

### Models

- &#x20;**Private Inference models can connect with mTLS client certificates.** With Private Inference, a model in your `private-inference.toml` can set `mtls_cert_dir` to an absolute directory holding a client certificate (`client.crt` and `client.key`, or `tls.crt` and `tls.key`), and the CLI presents it on every request to that model's gateway. The model needs its own HTTPS `base_url`, and the CLI reports a config error when the setup is invalid.

### MCP

- **Fewer failed tool calls with built-in connectors.** When the agent calls a built-in connector such as Google Drive, Sheets, Calendar, Gmail, or GitHub with a misnamed or misshaped argument, the call now corrects common mistakes automatically instead of failing. When a call still can't run, the error names the field to fix.

### Fixes

- **Hooks on self-hosted workers now get the run's details.** [Hooks](https://cursor.com/docs/hooks.md) that `agent worker` runs on your own machine, such as `preToolUse`, `postToolUse`, `beforeShellExecution`, and `beforeMCPExecution`, now receive the agent's `conversation_id`, `session_id`, `generation_id`, `model`, and `user_email`, the same values hooks get on Cursor-hosted cloud agents. Before, those fields were empty, `unknown`, or null.
- **Fixes to rules with comments in their front matter.** [Rules](https://cursor.com/docs/rules.md) whose front matter includes a YAML comment, such as a trailing comment after `globs` or `alwaysApply`, now apply as written instead of reading the comment as part of the value.

## v2026.11.17

### Agent

- &#x20;**Prompt hooks from the team dashboard now run as prompts.** Prompt hooks a team admin sets up in the [dashboard](https://cursor.com/docs/hooks.md#cloud-distribution-enterprise-only) now run in the CLI with their prompt and model, as they do in the desktop app. Before, the CLI ran each one as an empty command, so the prompt never ran. Dashboard command hooks with no script are now skipped.
- **Sandboxed commands can use `/tmp` on Linux.** Set `"privateTmp": true` in [`sandbox.json`](https://cursor.com/docs/reference/sandbox.md), with `readBoundary` set to `"workspace"`, and `/tmp` inside sandboxed commands becomes the workspace's own scratch folder, the same one `$TMPDIR` points to. Tools that write to a literal `/tmp` path stop failing, files stay there for the next command, and other workspaces can't see them. macOS ignores the setting.
- **Skip login scripts in the agent's shell.** Set `CURSOR_LOGIN_SHELL=0` and the agent starts its shell without running login scripts such as `/etc/profile`, `~/.bash_profile`, or `~/.zprofile`, so they can't reset your `PATH`. Your rc file, such as `~/.bashrc` or `~/.zshrc`, still runs. Leave it unset to keep the current behavior.

### Security

- **Other programs running as you can no longer read the CLI's memory on Linux.** The CLI now blocks other processes under your user account, including commands the agent runs, from reading its memory, environment, or open files, or attaching a debugger to it. This keeps the credentials the CLI holds out of their reach. To attach a debugger or tracer, set `CURSOR_AGENT_ALLOW_PROCESS_INSPECTION=1` before starting `agent`.
- **MCP resource downloads follow your file-write rules.** When the agent saves an [MCP](https://cursor.com/docs/mcp.md) resource to disk, the write goes through the same permission checks and approvals as any other file edit, and it must land inside your workspace. Paths that start with `~`, use a URL scheme, or contain `..` are refused, and Ask and Plan modes no longer save resources.

### Self-hosted workers

- **Self-hosted workers can use MCP servers running locally on your machine.** `agent worker` now runs URL servers from `~/.cursor/mcp.json` whose address is `localhost`, `127.0.0.1`, or `[::1]`, such as a desktop app's local MCP endpoint, so agents on the worker can call their tools. Cursor's backend can't reach those addresses. Other URL servers still run on the backend, as described in [MCP servers](https://cursor.com/docs/cloud-agent/self-hosted/my-machines.md#mcp-servers).
- **`agent worker --help` explains when self-hosted workers exit.** A new Lifecycle section says a worker exits with code 0 whenever Cursor releases it: its agent was archived, killed, or expired, its claim went stale, or it sat idle past `--idle-release-timeout`. It recommends running each pool worker under a supervisor, such as a systemd unit, a Windows scheduled task, or a Kubernetes Deployment, and restarting it with `agent worker --pool <name> start --wait`. See [session lifecycle](https://cursor.com/docs/cloud-agent/self-hosted/pool.md#session-lifecycle). Examples in `agent worker controller --help` now use the command you ran, such as `cursor agent`.

### Fixes

- **Fixes to plan mode canvas writes.** In plan mode, the agent can no longer write files outside the canvases folder through a symlinked folder, a hard-linked canvas, or a file name with backslashes on macOS and Linux. Plan mode now refuses canvas writes when a folder inside `~/.cursor/projects` is a symlink to another location. Agent mode is unchanged.
- **Fixes to edit previews.** Control characters in a file, such as escape codes, now show as visible symbols in the edit preview instead of clearing the screen, renaming the terminal window, or ringing the bell. The file on disk and the text sent to the model are unchanged.
- **Fixes to PowerShell errors on Windows.** When a PowerShell command the agent runs fails to parse, such as one using `&&` in Windows PowerShell 5.1, the error now comes back in UTF-8, so localized messages are no longer garbled. Error locations now point at the line in the agent's command instead of a temporary script. This applies to CLI and ACP sessions.
- **Fixes to saving your login in the macOS keychain.** The CLI no longer exposes your access token or API key in the process list while it saves your login. A token or API key that is too long or contains a line break now gets a clear error and leaves your saved login unchanged. Two CLI sessions saving at the same time no longer fail with a duplicate item error.
- **Fixes to clicks on computer-use workers.** On a worker started with [`--computer-use`](https://cursor.com/docs/cloud-agent/self-hosted/computer-use.md), PNG and JPEG screenshots keep the size the agent works in instead of shrinking, so clicks land where the agent aimed instead of up and to the left of the target.

## v2026.11.14

### Agent

- **Fewer lost edits when the agent rewrites a file.** If you change a file after the agent read all of it or wrote it earlier in the session, the agent's next write that replaces the whole file is refused, nothing is written, and the agent is told to read the file again and retry. Reading only part of a file turns this check off for that file until the agent reads all of it or writes it again.
- **Sandboxed commands run in the right folder.** Sandboxed shell commands now start in the directory the agent asked for instead of the workspace root. If the [sandbox](https://cursor.com/docs/reference/sandbox.md) can't enter that directory, the command fails with a message naming a folder to use, and the agent no longer asks to rerun it outside the sandbox.

### Self-hosted workers

- **Add MCP servers to self-hosted workers at launch.** Programs that start `agent worker` can pass extra stdio MCP servers in the `CURSOR_WORKER_MCP_CONFIG_JSON` environment variable, and the worker loads them when it starts, alongside the servers in `~/.cursor/mcp.json`. A `disabledServers` list in the same JSON turns off any servers you name. The worker removes the variable from its environment, so the commands it runs don't inherit any secrets in it.

## v2026.11.12

### Agent

- **Agent questions now include the context behind them.** When the agent stops to ask you a question, it now writes what it found and why in its message first. You no longer get a question that refers to reasoning hidden in collapsed thinking.
- **Fixed file-scoped rules and skills going missing after some reads.** When the agent reads a file that matches a glob-scoped [rule](https://cursor.com/docs/rules.md) or a nested [skill](https://cursor.com/docs/skills.md), it now gets that rule or skill even if the file is empty, an image, or too large to read. Before, reading a file like an empty `__init__.py` dropped the rule silently, and later reads in the same folder didn't bring it back.

### Self-hosted workers

- **`agent worker` shows whether your team allows minting source-control tokens.** When you start a self-hosted worker with `--mint-scm-token`, the status panel and startup summary now say whether the team setting is on, off, unavailable, or couldn't be checked. If it's off, the worker tells you a team admin can turn it on under Cloud Agents → Self-hosted Machines, and [any-repo pool](https://cursor.com/docs/cloud-agent/self-hosted/pool.md#any-repo-pools) workers started without `--clone-git-repos` get a note that they need it.

### Fixes

- **Fixed MCP tool calls with empty arguments.** When the agent calls an [MCP](https://cursor.com/docs/mcp.md) tool with empty arguments, the call now runs instead of failing with a parse error.
- **Fixes to agent edits that replace every match.** When the agent replaces every occurrence of a string in a file, such as stripping indentation or collapsing blank lines, it no longer deletes code outside the matched text while still reporting success.

## v2026.11.11

### Fixes

- **To-do and question updates no longer fail over a missing closing bracket.** When the agent sends its to-do items or its questions for you as a list that stops right after the last complete item, the CLI now closes the list and runs the tool call instead of failing it.

## v2026.11.10

### Cloud Agents

- **Fixed Cloud Agents starting without your unpushed commits.** When you hand a conversation to a Cloud Agent with `&` from a branch that has local commits but no uncommitted changes, the CLI now pushes those commits so the agent starts from the code you have. Before, the agent started from the remote copy of the branch without telling you. If the push fails, the [handoff](https://cursor.com/docs/cli/using.md#cloud-agent-handoff) now stops with an error.

### MCP

- **The agent can find MCP tools by what they do.** When you have many [MCP](https://cursor.com/docs/cli/mcp.md) tools, the agent's tool search now matches words in tool descriptions as well as names, ignoring case, so it can find a tool without knowing its exact name. Search results also show which MCP servers aren't ready yet.

### Self-hosted workers

- &#x20;**`--mint-scm-token` replaces `--mint-github-token` for pool workers.** `agent worker --pool` now takes `--mint-scm-token` to receive short-lived source control tokens during claimed runs, and the help, status panel, and errors now say SCM token. A team admin still has to turn on SCM token minting. The old `--mint-github-token` flag still works as a hidden alias, so existing worker scripts keep running. See the [worker options](https://cursor.com/docs/cli/reference/parameters.md).
- &#x20;**Workers using `--connect-workspace` now download the live workspace server from downloads.cursor.com.** `agent worker --connect-workspace` now fetches the live workspace server from `https://downloads.cursor.com` first and falls back to `https://cursor.blob.core.windows.net` if that fails, checking each download's signature as before. On locked-down networks, allow outbound HTTPS to downloads.cursor.com alongside the existing host. `agent worker --help` names both. See [worker networking](https://cursor.com/docs/cloud-agent/self-hosted/pool.md#networking).
- **Fixes to worker hints.** `agent worker` help text and the desktop sharing and computer use warnings now name the debug command the same way the CLI's other hints do, usually `agent worker debug`, instead of always saying `cursor-agent worker debug`.

## v2026.11.05

### Fixes

- **Fixes to Plan mode.** [Plan mode](https://cursor.com/docs/cli/using.md#plan-mode) no longer lets the agent edit a non-markdown file through a symlink with a `.md` name. Those writes are now refused with the usual Plan mode error.

## v2026.11.04

### Plan mode

- **Plan mode no longer lets the agent delete or change code files.** In [Plan mode](https://cursor.com/docs/cli/using.md#plan-mode), the agent can no longer delete non-markdown files, and it can no longer get around the markdown-only rule by writing to a `file://` path. While you plan, only markdown and canvas files can change.

### Self-hosted workers

- **`sessionStart` hooks on self-hosted workers know where the agent was launched from.** On a self-hosted worker, [`sessionStart` hooks](https://cursor.com/docs/cloud-agent/self-hosted/pool.md#hooks) now receive a `surface` field naming where the Cloud Agent was started, such as `desktop`, `web`, `mobile`, `slack`, `linear`, `cli`, `sdk`, `api`, or `automations`. Hooks can use it to set up each session by its source. The field is left out when the source is unknown.
- **`agent worker debug` accepts `--auth-token-file`.** `agent worker debug` now reads a token from `--auth-token-file` the same way `agent worker start` does, so you can check a worker with the credentials it runs with. It reports which auth method it used, and errors if you pass both `--auth-token` and `--auth-token-file`. See the [worker options](https://cursor.com/docs/cli/reference/parameters.md).

### Fixes

- **Fixes to skills and file search.** When one workspace folder sits inside another, the agent now lists [skills](https://cursor.com/docs/skills.md) defined in the inner folder up front, not only when it works on files there. When the agent searches an absolute path outside the workspace and finds nothing, it now gets a hint to search that directory directly, so it recovers instead of reporting no matches.

## v2026.10.28

### Auto-review

- **Hooks that ask for approval now prompt in Auto-review.** When a [`beforeShellExecution` hook](https://cursor.com/docs/hooks.md#beforeshellexecution-beforemcpexecution) asks for approval, the CLI now prompts you even if [Auto-review](https://cursor.com/docs/agent/security/run-modes.md) would have allowed the shell command. A skip you chose yourself still skips the prompt.

### Headless mode

- **Reasoning token counts in headless usage.** Headless runs now include `reasoningTokens` in the per-turn and total `usage` of the [result output](https://cursor.com/docs/cli/reference/output-format.md#terminal-result) when the model used reasoning tokens, so scripts can track the full token cost of a run.

### Self-hosted workers

- &#x20;**Pool workers keep their API key away from agent tools.** When `agent worker` runs as part of a [worker pool](https://cursor.com/docs/cloud-agent/self-hosted/pool.md#authenticate-workers), or the Cursor desktop app starts it, the worker removes its key from `CURSOR_API_KEY` before starting anything. Shell commands and tools that agents run can no longer read the worker's credential, and the key is redacted from tool output.
- **Self-hosted workers keep Namespace devboxes awake.** When `agent worker` runs on a [Namespace](https://cursor.com/docs/cloud-agent/self-hosted/integrations.md) devbox, the devbox no longer stops as idle while the worker is serving an agent. The worker holds a Namespace task marker for as long as it runs and removes it when it exits, even after a crash, so an idle devbox can still shut down.

### Fixes

- **Fixes to emoji and wide-character handling.** Arrow keys, Backspace, Delete, and vim motions in the prompt editor now treat an emoji, flag, or accented character as one character instead of leaving broken fragments. Wrapped and truncated text, including the queued message banner, now lines up correctly with CJK characters and emoji.
- **Fixes to agent tools.** Agent edits no longer hang on malformed patches, and searches with a match-all glob like `**/*` now run instead of failing. The agent reads workspace paths that contain repeated spaces correctly, tools the agent loads on demand show under their own name instead of as an empty MCP call, and long sessions no longer leak memory as the agent parses shell commands.
- **Better recovery from invalid tool arguments.** When the agent calls a built-in tool it loads on demand with invalid arguments, the error now includes that tool's input schema, or for a very large schema tells the agent where to read it, so the agent can correct its arguments on the next try.
- **Image generation reports missing reference images.** Image generation now stops with an error naming a missing or unreadable reference image instead of generating an image that ignores it.
- **Fixes to installing and launching the CLI.** On Windows, when an update can't replace the launcher because an agent is still running, the background helper now stops after a set time and finishes on the next update instead of lingering. On macOS and Linux, the `cursor` command no longer finds itself on your PATH through a symlink or a trailing-slash directory, so it opens the Cursor app.

## v2026.10.22

### Cloud Agent environments

- **Update an existing environment with `agent env deploy --env`.** Pass `--env <id>`, using the public ID that `agent env list` shows, to redeploy an environment file onto an existing Cloud Agent environment. The environment keeps its name and repositories, so `--repo` becomes optional. If `--name`, `--repo`, or `--scm-repo-node-id` don't match the stored environment, the command stops with an error that explains the mismatch.

### Self-hosted workers

- **Self-hosted workers run under the team you selected.** `agent worker start` and `agent worker debug` now register and check the worker under the team you picked at `agent login` or with `agent team switch`, instead of your account's default team. If that team doesn't allow you to use Cloud Agents, the worker exits with a message naming the team and suggesting `agent team switch`.
- **Fixes to self-hosted workers.** Workers sharing a machine no longer fail to start the editor server when another worker is running an older build of it, and workers answer editor connections right away while that server downloads instead of hanging. Connections a worker can't serve now fail immediately, backend connections no longer drop when the machine is busy, and the first turn of a session no longer misses the skills of the person who started it.

### Subagents

- &#x20;**Custom subagents no longer fail when their model can't run.** When a custom subagent is pinned to a model your team's admin settings block, that requires Max Mode, or isn't available, it now runs on the parent agent's model instead of erroring out. The subagent's result notes which model it ran on, so the agent knows the pinned model was skipped. See [when the configured model won't be used](https://cursor.com/docs/subagents.md#when-the-configured-model-wont-be-used).
- **Composer 2.5 subagents run and bill at the speed you picked.** Subagents set to Composer 2.5 now run and are billed at standard speed instead of the fast tier. Subagents on Composer 2.5 Fast run at fast speed without failing with an "Unknown model ID" error.
- **Fixes to subagents.** When the agent waits on a subagent that failed or was stopped, it now sees the failure instead of treating the subagent as finished.

### Rules

- **Nested `AGENTS.md` rules now apply when the agent edits a file.** When the agent edits or creates a file in a subdirectory, it now sees that directory's [`AGENTS.md`](https://cursor.com/docs/rules.md#agentsmd) and nested always-apply rules, even if it never read a file there first. Each rule is shown once per conversation, and glob-scoped and root rules behave as before.

### Fixes

- **Fixes to background summarization.** Long agent sessions now keep summaries computed in the background instead of discarding them and summarizing again.
- **Fixes to tool call display.** Edit, shell, and task tool calls now show as started while the agent is still writing them.
- **Fixes to agent image generation and web fetch.** Image generation prompts written in Chinese, Japanese, Thai, and similar scripts are no longer rejected as too short. Web fetch no longer fails on long pages when the cutoff lands inside an emoji, and video generation now explains why it couldn't read an input image.
- **Fixes to Auto-review.** Auto-review of MCP tool calls now sees the tool's input schema when the server sends it as a JSON string.
- **Fixes to MCP servers.** A single invalid tool or a tool schema without a type no longer hides the rest of an MCP server's tools, and a server that fails to list its tools now reports an error to the agent.
- **Fixes to Windows.** Shell commands the agent runs in PowerShell now use UTF-8, so non-ASCII output no longer appears garbled. Staged updates are no longer held back by leftover markers from crashed or killed processes, and the background update check no longer flashes console windows.

## v2026.10.17

### Hooks and subagents

- **Post-tool hooks now fire for subagents.** [`postToolUse`](https://cursor.com/docs/hooks.md#posttooluse) and `postToolUseFailure` hooks that match the `Task` tool now run when a subagent finishes or fails. Before, only `preToolUse` fired for subagents. Any `additional_context` a hook returns now reaches the main agent, and Claude Code `PostToolUse` matchers for `Task` work too.
- **Hooks in subagents get the right transcript.** Subagent transcripts are now saved inside the parent conversation's folder, under `agent-transcripts/<parent>/subagents/`. Hooks that run inside a subagent now receive that file as [`transcript_path`](https://cursor.com/docs/hooks.md#common-schema) and `CURSOR_TRANSCRIPT_PATH`.

### Self-hosted workers

- **Health checks track self-hosted workers through shutdown.** On a worker started with `--management-addr`, [`/readyz`](https://cursor.com/docs/cloud-agent/self-hosted/pool.md#monitoring) now keeps answering while the worker shuts down, returning 503 with `draining: true` so orchestrators stop sending it work. The worker now fails to start if it can't bind the management address after a few retries, instead of running without health checks. Pool workers also exit after dropping a stale claim, so your host can replace them.
- **Fixes to self-hosted workers.** Workers running `agent worker` no longer drop their connection when heavy local builds stall the machine for a few seconds, and no longer exit mid-session when briefly offered another agent. Closing the terminal or losing the SSH session now shuts the worker down cleanly, and a worker that is shutting down refuses new runs instead of accepting one it can't finish.

### Agent

- **Fixed unanswered approvals being reported as cancelled.** If you send a new message while a tool call is still waiting for your approval, the agent no longer tells you that you interrupted or cancelled it. Tool calls that already finished before a pause also no longer run a second time when the agent resumes.

### Rules

- **Fixes to rule matching on Windows.** Nested `AGENTS.md` files, [rules](https://cursor.com/docs/rules.md), and skills now apply on Windows even when the workspace path and rule path differ only in drive-letter case.

## v2026.10.15

### Agent tools

- **Grep and Glob search folders outside the workspace.** When the agent asks to search a folder outside your open workspace, Grep and Glob now search that folder. Before, they quietly searched the workspace instead and returned results from the wrong place. `.cursorignore` and Read deny rules still apply to files outside the workspace, and Glob now says when its results were cut off.

### Cloud Agents

- **`agent env` commands work with your personal environments and public IDs.** `agent env get <repoUrl>` now shows your saved [personal environments](https://cursor.com/docs/cloud-agent/setup.md#environment-resolution-order) for that repo, each with its `environment.json`, and `agent env list` shows each environment's public ID first, also in JSON output. `agent env delete` takes that public ID and explains what to pass if you use an old numeric ID. `agent env get` no longer takes `--ref`.

### Self-hosted workers

- **Give slow MCP servers more time on self-hosted workers.** Use the repeatable `agent worker --mcp-tool-timeout server=seconds` or `server/tool=seconds` option to raise or lower how long a stdio [MCP](https://cursor.com/docs/cloud-agent/self-hosted/my-machines.md#mcp-servers) tool call can run, instead of the fixed 60 seconds. Workers also respect a stdio MCP server's `startupTimeoutSec`, so servers that start slowly are no longer cut off after 90 seconds.
- **Windows workers explain when Git Bash is missing.** On Windows, `agent worker start` now exits with a message saying the worker requires Git for Windows, including Git Bash, and where to install it, instead of failing later. The same message is appended to `%LOCALAPPDATA%\cursor-agent\worker-startup.log`, and `agent worker --help` lists the requirement.

### Fixes

- **Fixes to agent search, read, edit, and shell tools.** Searches that time out now keep partial results, and invalid regexes or empty patterns get clear errors instead of matching everything. Reads with huge offsets no longer end the session, and edits no longer silently change only the first of several overlapping matches. Shell output no longer runs stdout and stderr lines together, and waiting on a background command tracks it instead of sleeping the full timeout.
- **Fixes to subagents.** When a subagent fails, the agent now sees the subagent's ID and the reason it failed, not a generic error. Subagents asked to use a model name with an extra `cursor-` prefix or a `-fast` suffix that doesn't exist now run the requested model instead of erroring or switching to Composer. Resuming a failed subagent keeps its original type and model.
- **Fixes to long sessions, memory, and summarization.** Long sessions use less memory: very long todo lists and turns that end during a background summary no longer bloat the agent, and turns no longer fail if summarization can't start near the context limit. Context usage after a summary is more accurate, oversized web search results and runaway tool-call streams no longer overflow the context, and stopping an agent keeps tool results that had already returned.
- **Fixes to self-hosted workers.** Workers no longer time out agent claims when the agent store is slow to open, and they keep recognizing a running Cursor server after the process that launched it exits. A worker also no longer fails when another worker on the same machine installs the same server build while it is downloading.
- **Fixes to hooks and shell commands on Windows.** Hooks that fail or point at a command that can't be found are now reported as failed instead of silently succeeding. The agent also no longer tries to use tmux for shell commands on Windows.
- **Fixes to file suggestions, archived agents, and local addresses.** Running the CLI from your home folder on macOS no longer triggers permission prompts for protected folders like Desktop, Documents, or Library when building `@` file suggestions. Messaging an archived agent now says so clearly instead of showing a generic not-found error, and unrelated errors that mention "archived" are no longer misreported. IPv6 hosts such as `[::1]` are now recognized as loopback, and the full link-local range is treated as private.

## v2026.10.08

### Auto-review

- **Auto-review is stricter about risky deletes.** Auto-review now asks for approval before recursive, force, wildcard, or mirror deletes whose target could resolve differently than written, such as an unset variable or a stray space in a path. See [Configuring Auto-review](https://cursor.com/docs/agent/security/run-modes.md#configuring-auto-review).

### Models

- **Claude Opus 5.5 and Sonnet 5.5 on Bedrock.** If you set up [AWS Bedrock](https://cursor.com/docs/customizing/aws-bedrock.md) with `agent bedrock`, you can now pick Claude Opus 5.5 and Sonnet 5.5 from the bring-your-own-key model list.

### Skills

- **`/skills` flags skills that break the Agent Skills limits.** Skills that load but exceed the spec's limits now show a yellow warning count in `/skills`, and selecting one lists what to fix under it. Warnings cover a name over 64 characters or not in lowercase-hyphen form, a frontmatter `name` that doesn't match the folder, a description over 1,024 characters, and a body over about 5,000 tokens. See the [SKILL.md format](https://cursor.com/docs/skills.md#skillmd-file-format).

### ACP

- **ACP clients now get wakeups from watched background shells.** In [ACP](https://cursor.com/docs/cli/acp.md) mode, when the agent starts a background shell that watches for output, the prompt now stays open and the agent wakes up and responds whenever the output matches. Previously the agent said it would be notified, but the wakeup never arrived. While the prompt waits, the client shows an in-progress `Watching: <reason>` tool call. Cancelling the prompt or sending a new one ends the wait without stopping the shell.
- **ACP sessions no longer keep running under your old team after you switch teams.** If you switch teams while the [ACP](https://cursor.com/docs/cli/acp.md) server is running, `session/new`, `session/load`, and `session/prompt` requests now fail with `Your team has switched to <team>. Create a new session to continue.` and the server exits. Before, it kept working under the team it started with.

### Self-hosted workers

- **Any-repo pool agents now work inside the repo they claimed.** On a worker started with [`--clone-git-repos`](https://cursor.com/docs/cloud-agent/self-hosted/pool.md#any-repo-pools), an agent's tools, shells, rules, skills, and subagents now run in the checkout cloned or reused for its claim, then go back to the worker directory when the claim ends. The worker also clones fresh instead of reusing a checkout that has untracked rules, skills, or `AGENTS.md` files an earlier agent may have left there, and the worker log lists the files that blocked reuse.
- **Self-hosted workers stop when they register too many repositories.** When Cursor refuses an `agent worker` because it registers more repositories than a worker allows, the worker now exits with a message giving the count, the limit, and how many repository folders to remove before starting it again, instead of reconnecting endlessly.
- &#x20;**Verify who a claimed run is for before you provision it.** `agent worker controller --identity-audience <aud>` asks each claim for a short-lived signed [identity token](https://cursor.com/docs/cloud-agent/self-hosted/pool.md#identity-tokens) bound to your audience and a fresh nonce. Your `--spawn` hook receives `CURSOR_IDENTITY_TOKEN`, `CURSOR_IDENTITY_TOKEN_EXPIRES_AT`, and `CURSOR_IDENTITY_NONCE`, so the hook can check the agent and its owner before it creates a machine or hands out credentials. If a claim comes back without a token, the controller releases the claim and exits. The flag works in claim mode only and can't be combined with `--warm-idle`.

### Cloud Agents

- **`agent env deploy` accepts comments and trailing commas.** Environment files passed to `agent env deploy` can now include comments and trailing commas, so you can annotate your Cloud Agent setup in place. Invalid files fail with a syntax error that points to where parsing stopped.

### Fixes

- **MCP OAuth no longer sends unfilled client ID placeholders.** When an MCP server's OAuth config still has an unresolved `${VAR}` client ID, the CLI now treats the client ID as unset. It no longer sends the literal placeholder to the authorization server, so login no longer fails with a confusing client error.
- **Fixes to agent tools.** The agent no longer hangs when the model calls an unknown tool, and sessions no longer end on out-of-range Shell or Grep arguments. Edits to large files fail safely instead of truncating them, loose one-line replacements no longer splice the wrong text, and a Read right after an edit or a file-creating shell command returns the new content. Glob now finds empty and binary files and skips `.git`, and generated images are saved with the right file extension.
- **Fixes to MCP tools.** MCP sign-in no longer fails when another Cursor app is already using the login callback port. The agent now refreshes a server's tool list when a tool seems to be missing. When a tool doesn't exist, the error now lists the tools the agent can call.
- **Fixes to self-hosted workers.** Workers no longer drop their connection while uploading large messages on slow links, report themselves ready before the server accepts them, or delete git credentials another worker pushed on the same machine. Existing checkouts are no longer refused because of system or global git config, and stopping a worker now prints the reason. Agent stores you removed stay removed after a restart, and a store that hangs while closing reopens on the next claim.
- **Fixes to long sessions and summarization.** Sessions that hit the context limit now summarize and continue instead of getting stuck, and your latest request is kept word for word after summarization. Debug mode no longer fails a turn after the conversation is summarized, and images attached to a message queued during an interrupted turn are now sent on the next turn.
- **Agent store sync keeps working after you switch teams.** Local agent stores no longer fail to sync after you change your active team, as long as you are still a member of the team that owns the store.

## v2026.09.28

### Fixes

- **Grok turns no longer end on a rejected output.** When the provider rejects a Grok model's output before any tool in the step has run, the agent now retries that step once instead of ending the turn with an error.
- **No extra turn after an empty reply.** After you resume a session or a background task finishes, an empty model reply no longer triggers an unwanted retry or continuation turn.
- **Self-hosted workers recover from a silent connection.** A worker whose connection to Cursor goes silent for 90 seconds now reconnects on its own instead of appearing connected while receiving no work. If your account uses Privacy Mode (Legacy), the worker now exits at startup with a message explaining how to switch to Privacy Mode instead of reconnecting endlessly.
- **Self-hosted workers keep an agent's state open between turns.** On shared and pool self-hosted workers, an agent's follow-up step reuses its open state instead of reopening it from scratch, and a claim from a different agent no longer fails on state the previous agent has already released.
- **Image generation errors say what to do next.** When the image provider declines a request, the agent now shows a message you can act on instead of "Request failed with status code 400." For content-policy blocks, the message suggests describing the subject without naming trademarked characters, brands, or real people. For rate limits and provider outages, it says to try again in a moment.
- **Timed-out shell commands keep their output.** When a long-running command writes its output to a file and then times out, the agent now gets the file's path, size, and line count instead of an empty result, so it can read the output and keep working.
- **The CLI runs the exact model you pick.** `--model` and `/model` now run the model you choose even when its ID starts with another model's ID. Previously the CLI could silently run the shorter base model instead.
- **macOS workers report memory the way Activity Monitor does.** A self-hosted worker on macOS no longer counts file cache as used memory, so an idle Mac no longer looks nearly out of memory.

## v2026.09.22

### Auto-review

- **Auto-review weighs block instructions against what a call does.** Under an instruction like "Send comms that include external people," it now leans toward allowing MCP calls that only draft, preview, plan, or read, and toward blocking calls that send, post, publish, apply, or delete. Add instructions to `permissions.json` as shown in [Configuring Auto-review](https://cursor.com/docs/agent/security/run-modes.md#configuring-auto-review).

### Self-hosted workers

- **Any-repo pool workers reuse checkouts you already cloned.** With [`--clone-git-repos`](https://cursor.com/docs/cloud-agent/self-hosted/pool.md#any-repo-pools), a worker reuses a clean checkout of the claimed repo in its worker directory. It fetches the requested branch, tag, or commit and keeps the checkout when the claim ends, so a large repo no longer re-clones on every claim. The worker log says why it reused or skipped each checkout. The worker also refuses to start from a directory it can't write to, and prints git's error in the terminal when a clone fails.
- **Warm pools wake hibernated workers for follow-ups.** When a follow-up arrives for an agent whose worker is hibernated, `agent worker controller --warm-idle` now runs your `--spawn` hook with `CURSOR_WAKE=1` and that worker's ID, matching claim-then-spawn mode. If the hook restores the machine, the follow-up picks up in its original workspace instead of landing on an idle spare with an empty disk. This applies to pools with a [reconnect window](https://cursor.com/docs/cloud-agent/self-hosted/pool.md#hibernation).

### Fixes

- **Fixed agents getting stuck repeating the same line of reasoning.** When the agent's reasoning keeps repeating a single line, the step now stops and retries once with a reminder to stop deliberating and move on, instead of looping.
- **Fixed summarization losing your latest request or your conversation.** After summarizing a long conversation, the agent now keeps your most recent message word for word instead of a reminder, so it stays on task. If summarization fails, or you press Stop while it runs, the agent keeps the earlier conversation instead of replacing it with an empty or interrupted summary.
- **Fixed authentication errors and the wrong rules on self-hosted workers.** Workers started with an API key no longer fail with an authentication error when they open a desktop session after their first hour. An agent's first turn now loads rules, skills, and plugins from its own workspace instead of a cached set another workspace left on the machine.
- **Fixed model instructions for Grok 4.7 and Opus 5.5.** Grok 4.7 now identifies itself as Grok 4.7 when asked, instead of claiming to be Composer. Opus 5.5 now gets the same communication instructions as Opus 5, which ask for a one-line note on what it's about to do before its first tool call and a short closing summary that leads with the outcome.

## v2026.09.15

### ACP

- **Agent Client Protocol (ACP) clients can show subagents as their own sessions.** Clients that advertise the `subagents` capability get each subagent as a child session linked to the parent Task tool call, with streamed text, thinking, tool calls, and a final completed, failed, or cancelled state. For those clients, a prompt waits for its background subagents and includes their results in the same turn. Cancelling the prompt stops them, and loading a saved session shows its past subagents again. Clients without the capability keep receiving [`cursor/task`](https://cursor.com/docs/cli/acp.md#cursortask) notifications.

### Sign-in

- **Sign-in trusts your operating system's CA certificates.** The proxy-aware fetch that `agent login` uses for its auth requests, directly or through [`HTTPS_PROXY`](https://cursor.com/docs/cli/reference/configuration.md#proxy-configuration), now adds your system's trusted CA certificates to the bundled set, so sign-in works behind corporate TLS inspection once your company's root certificate is in your system's trust store.

### Fixes

- &#x20;**Team rules with file patterns no longer load into every prompt.** A team rule scoped to a pattern such as `*.py` now applies only when the agent reads a matching file. [Team rules](https://cursor.com/docs/rules.md#format-and-how-team-rules-are-applied) without a pattern still apply to every request.
- **`agent models` lists your team's Bedrock models.** When your team connects AWS Bedrock through an IAM role, `agent models` and `--list-models` now show the Bedrock models for your region instead of an empty list. The list matches what `--model` accepts.
- **Shell commands run on macOS computer-use workers.** On a Mac worker started with [`--computer-use`](https://cursor.com/docs/cloud-agent/self-hosted/computer-use.md#macos), shell commands no longer fail with "The shell command returned no exit status" before they run.
- **Fixes to agent tools and turns.** When the agent waits on a running shell command, it now moves on as soon as the command finishes or its output matches the pattern the agent is watching for, instead of idling until the timeout. File edits no longer break when the model wraps its patch in JSON. Stopping the agent keeps working after a turn retries a failed connection.
- **Fixes to long turns and Auto-review.** Long turns with many tool calls on Claude and GPT models no longer get stuck compacting context on every step without freeing space. Auto-review now works out a decision from the blocked action when its classifier reply leaves the decision out.
- **Fixes to self-hosted workers.** Workers started with [`--clone-git-repos`](https://cursor.com/docs/cloud-agent/self-hosted/pool.md#any-repo-pools) now clone repositories stored without a scheme, such as `github.com/owner/repo`, instead of failing because git read them as local paths. When Cursor rate-limits `agent worker controller`, it waits for the server's `Retry-After` time, up to 1 hour. A pool worker that reconnects with a stale claim now drops it instead of rejecting its next agent, and a worker that fails account validation shows the server's reason instead of a bare "Error".
- **Loop reminders on every model.** When an agent on any model, not just Composer, keeps repeating the same tool calls or messages, it now gets a reminder to try something different instead of looping until it hits the step limit.
- **Asking the agent to stop a goal closes it.** When you ask the agent to stop working toward a [`/goal`](https://cursor.com/docs/cli/reference/slash-commands.md), it can now mark the goal complete instead of leaving it active.

## v2026.08.26

### Persistent sessions

- **Keep agents running after you disconnect.** Start a persistent session with `agent persist`, detach with `/detach`, and reconnect later with `agent persist attach`. Use `agent persist list|stop` to manage sessions or `agent persist --resume` to continue an existing chat.

### Self-hosted workers

- **Viewers watch the agent's live desktop.** Workers started with `--computer-use --share-desktop` now share the managed desktop the agent uses instead of a separate session. Cursor clears stale worker-owned displays so later sessions start clean.
- **Wake hibernated workers for follow-ups.** `agent worker controller` can wake a claimed, hibernated worker through the `--spawn` hook, so a follow-up returns to the same workspace during the reconnect window. Its queue watch now uses server-sent events to reduce polling and handle rate limits.
- **Computer use works on macOS workers.** Start a worker on a Mac with `agent worker --computer-use start`, and Cloud Agents can click, type, and take screenshots on its signed-in desktop. The first start installs the Cursor Computer Use helper app, and `agent worker debug` confirms it's there. Grant the helper Accessibility and Screen Recording as described in [macOS setup](https://cursor.com/docs/cloud-agent/self-hosted/computer-use.md#macos).

### Enterprise and team controls

- &#x20;**Team model restrictions apply in the CLI.** When an admin limits your team's models, for example to Auto only, `agent models` and the `/model` picker show only the models you can use. Passing a blocked model to `--model` exits with the restriction message, and a saved model outside the list switches to an allowed one. Admins set this up in [model access control](https://cursor.com/docs/enterprise/model-and-integration-management.md#model-access-control).

### Fixes

- **Fixed warm pools that stopped spawning idle workers.** A [warm pool](https://cursor.com/docs/cloud-agent/self-hosted/pool.md#warm-pool) controller (`agent worker controller --warm-idle <count>`) failed to read the pool list when Cursor's API returned fields it didn't know. It now ignores those fields and keeps spawning idle workers.

## v2026.08.11

### Steering and subagents

- **Steer a running turn, then interrupt.** Pressing Enter while the agent works now sends your queued message into the active run at a safe boundary to steer it, and only interrupts the turn if you press Enter again.
- **Single-turn runs wait for their subagents.** Headless and single-turn runs drain delegated subagents and include their completion before exiting, instead of cutting off while background shells or dev servers are still running.
- **Read the full subagent transcript.** Drilling into a subagent shows its complete, ordered transcript, including the prompt, thinking, tool calls, and final response, instead of only tool rows.
- **Choose the Explore subagent's model.** Set the Explore subagent to the default, disabled, inherit the parent model, or a specific model from `/config`.
- **Background task follow-ups are back.** Completion follow-ups for finished background tasks fire again in interactive and headless sessions.

### Skills, custom modes, and goals

- **Sticky skills and custom modes.** A skill slash entry attaches once when you press Enter, and Option+Enter invokes a mode-backed skill as a sticky custom mode that stays active until you exit it.
- **Managed skills can ship Markdown resources.** Managed-skill sync now materializes a skill's nested Markdown files under `~/.cursor/skills-cursor`, so skills that reference extra resources work.
- **Skill discovery skips hidden directories.** Skill and subagent scans no longer descend into hidden dot-directories, avoiding slow loads from large nested folders.
- **Durable goals.** `/goal` tracks a durable goal with an active or paused status line, continues the goal across idle and headless runs, and pauses it on Ctrl+C. This is rolling out and gated.

### Models

- **Auto stays pinned in the picker.** Auto is pinned to the top of the `/model` list, matching the IDE.
- **Editing a model's parameters selects it.** Adjusting parameters in `/model` now selects that model, so pressing Esc leaves your updated choice active.
- **Headless keeps Max-mode variants.** A headless `--model` selection that requires Max Mode now sends it, so max-context variants are no longer clamped down.

### MCP and plugins

- **Simpler MCP login for known hosts.** Logging into servers like Slack from the `/mcp` pager uses default authentication, avoiding dynamic-client-registration failures.
- **Plugin hooks run from installed plugins.** Hooks defined by installed plugins, including those loaded with `--plugin-dir`, now execute and refresh when plugins reload.
- **Secrets stay masked in plugin config.** Plugin configuration forms mask credential-named and secret-typed fields like tokens, API keys, and passwords.

### Terminal and rendering

- **Inline image previews.** Attached and generated images render inline in terminals that support it, with text fallbacks everywhere else.
- **LaTeX math renders as Unicode.** Math in Markdown renders as terminal-friendly Unicode instead of raw TeX.
- **Cleaner shell output and transcripts.** Long shell output no longer has zero-width spaces injected into it, so copied paths and tokens stay intact; the working-directory note is hidden when a command runs in the current directory; hidden tool-call groups no longer leave blank lines; and queued "+N more pending" approval previews stack without gaps.
- **Responsive `@` file palette.** Typing stays responsive in large repositories while the `@` palette computes file suggestions.
- **Steadier custom status line.** A custom `statusLine` command keeps its throttle during streaming updates and restarts only when the command or working directory changes.

### Approvals and security

- **Timed mode-switch approvals.** Approving a mode switch now uses the pager UI with a 15-second countdown and auto-rejects when left unattended, matching the IDE.
- **Hardened git commands.** Repository-controlled git configuration, including fsmonitor, hooks, attributes, and external diff programs, no longer runs during the agent's own git operations.
- **Sandbox read access and git over SSH.** Sandbox policy gains a read-access boundary, and sandboxed git-over-SSH on macOS and Linux routes through the SOCKS proxy so allowlisted remotes work and denied ones fail with a clear error.
- **Sudo uses your latest input.** Submitting a sudo password now sends exactly what you typed rather than a stale rendered value.

### Reliability and startup

- **Faster startup.** Syntax-highlighting grammars and the background-composer client load lazily off the boot path, and a slow plugin list falls back to a plugin-less session instead of stalling startup.
- **Long headless sessions no longer hang.** Wedged uploads on long-running headless HTTP/1.1 sessions are detected and retried instead of silently stalling.
- **Faster resume on network filesystems.** The resume picker scans sessions in parallel and keeps your newest chat selected while the full cross-workspace list loads.

### Self-hosted workers

- **More control over self-hosted workers.** Workers can join a named pool with `agent worker --pool <name>`, default to releasing after an hour idle (`--idle-release-timeout 0` keeps them running), start from a non-git directory with `--worker-dir`, take a data-directory lock to prevent duplicate daemons, and run session-start and session-end hooks on claim and release.

### Enterprise and install

- &#x20;**Admin command denylist enforced in the CLI.** A team admin's command denylist is enforced in local shell execution and refreshed per request, with a killswitch. Admin-controlled.
- &#x20;**MDM sign-in policy.** CLI login sends and enforces MDM sign-in policy, including organization, team, email, and domain allowlists, and reports enforcement denials. Admin-controlled.
- **Windows uninstall can remove your data.** The Windows uninstaller can optionally delete Cursor user data, including the `~/.cursor` folder that stores CLI credentials.
- **Resilient install script.** The install script falls back to wget or python3 when curl is broken.

## v2026.07.20

- **`--trust` works in interactive sessions.** Previously `--trust` required headless mode. Passing it in an interactive session now trusts the workspace up front and skips the trust dialog, recording the same saved trust decision the dialog writes when you accept.
- **Clear errors instead of hangs at login.** MCP OAuth login fails fast with an actionable message when the callback port is already taken, instead of hanging on "Listening for the OAuth callback". On macOS, keychain failures at startup now explain the cause and the fix, like unlocking a locked keychain or logging out and back in, instead of a raw exit code.
- **The model catalog stays fresh in long sessions.** The CLI refetches the model catalog every 10 minutes in the background, so newly released models appear in `/model` and shortcuts without restarting. If a refresh fails, the CLI keeps the current catalog and retries on the next interval.
- **Cleaner rendering.** Completed tool rows no longer disappear for a frame when the agent moves to its next step, markdown tables with emoji or CJK text keep their columns aligned, typing a path like `/tmp` followed by a space no longer leaves the slash palette stuck on "No matches", and subagent rows drop the Ctrl+O expand hint (the shortcut still works).
- **Fixed CPU spinning from the branch watcher.** When the watcher that keeps the prompt footer's git branch current could not attach, most commonly after exhausting the inotify watch limit on Linux, it retried in a tight loop that pegged a CPU core. Failed attaches now back off exponentially, and branch switches still update the footer immediately.

## v2026.07.13

### Plugins and MCP

- **Manage plugin marketplaces from the shell.** Script marketplace management without an interactive session: `agent plugin marketplace add <git-url>` registers a marketplace (pin a branch, tag, or commit with `--git-ref`), `list` prints each marketplace's name, scope, and git URL (`--format json` for scripts), `update` re-indexes one from its repository, and `remove` deletes a user-scoped marketplace.
- **One server for duplicate MCP configs.** When the same remote MCP server is configured in more than one scope, such as your user `mcp.json` and a project's `.cursor/mcp.json`, the CLI now runs a single instance instead of duplicates. Pick which scope's configuration wins from the new Configure Scope tab in a server's `/mcp` detail view. The choice is saved per project.

### Usage and models

- **See plan usage and spend in `/usage`.** `/usage` now shows your account's included-usage meters with Auto and API breakdowns, on-demand spend against your limit, plan name, and billing-cycle reset date. Enterprise pooled plans get a spend chart for the current billing cycle compared with the previous period of the same length, plus a link to the usage dashboard.
- **Fixed Max Mode sticking on.** Choosing a variant that requires Max Mode, like `/fast` or a 1M-context option, no longer leaves Max Mode silently enabled for other models and future sessions: it clears when your selection stops requiring it, while an explicit `/max-mode` choice stays sticky. The MAX indicator is also back in the prompt bar, after the model's parameter summary.
- **Fixed the empty `/model` picker on slow connections.** If the model catalog fetch timed out at startup, `/model` stayed empty for the whole session. Opening the picker now refetches the catalog, and an open picker fills in as soon as the list arrives.

### Approvals and trust

- **Auto-accept web searches.** A new Auto-Accept Web Search permission lets the agent run web searches without pausing for approval each time. It is off by default. Toggle it under Permissions in `/config` or set `autoAcceptWebSearch` in `cli-config.json`. Honored in interactive, headless, subagent, and Agent Client Protocol runs.
- **Steer the agent from shell approval prompts.** The skip option on shell approvals is now labeled "Skip & tell the agent what to do instead", and choosing it opens a composer whose message is sent to the agent as the reason the command was skipped. Submitting an empty message just skips.
- **Worktree setup respects workspace trust.** Setup commands from `.cursor/worktrees.json` now run only after the workspace is trusted, through the trust prompt, a saved trust decision, or `--trust` in headless runs. Untrusted workspaces skip setup with a visible notice.

### Reliability

- **Resuming chats is faster.** The resume picker shows your current workspace's chats immediately and fills in other workspaces in the background, and selecting a chat no longer waits on a model-catalog fetch when your stored model is already cached.
- **Network blips no longer kill runs.** DNS failures and network-unreachable errors, like those during a VPN transition, retry with backoff like other transport errors. If the network stays down, the CLI shows an actionable hint covering network, VPN, DNS, and proxy configuration instead of a raw network error.
- **Subagents survive transient failures.** A momentary network error no longer kills a running subagent with a terminal error. Subagent turns retry with the same policy as regular turns, resuming from their last checkpoint when one exists.
- **Updates no longer break running sessions.** Auto-update cleanup could delete the installed version a long-running session was launched from, crashing it mid-turn. Running processes now mark their install directory as in use so cleanup skips it, and if install files still disappear, such as after a Homebrew upgrade, the CLI asks you to restart instead of failing with a module error.
- **`/btw` fixes.** Side questions no longer fail with an internal blob error in long or compacted sessions, and the slash palette no longer pops up over your question while you type it.

## v2026.07.06

### Models and skills

- **New installs start on Auto.** Fresh CLI installs default to Auto model routing. Existing choices are unchanged; switch anytime with `/model` or `--model`.
- **Switch models instantly from slash commands.** Type a shortcut like `/opus` or `/composer` to jump straight to a model, no picker needed; each family shortcut remembers your last choice. `/fast` toggles Fast when the current model supports it. Disable shortcuts under Model slash commands in `/config`.
- **Keep model-only skills out of slash commands.** Set `user-invocable: false` in a skill's `SKILL.md` frontmatter to hide it from `/` autocomplete and typed `/skill-name` resolution while keeping it available to the model.

### Reliability

- **Fixed memory growth from per-turn cancellation state.** Long chats no longer accumulate abort listeners and controllers; each turn releases them when it finishes.
- **Quitting returns you to the shell promptly.** Exit no longer waits on MCP servers or other background tasks to wind down, and quitting from the workspace-trust prompt no longer flashes "Trusting workspace…".
- **Fixed config corruption when running several agents at once.** Concurrent CLI processes could interleave writes to `cli-config.json` and block later startups. Each write now stages to its own temp file before an atomic rename.

### Sessions and subagents

- **Resume chats from any directory.** `agent ls`, `agent --resume`, and `/resume` open All chats across workspaces by default. Use Left/Right to switch to This workspace; chats from other directories show a folder label, and resuming one loads the full conversation instead of an empty one.
- **Subagents keep their context across resumes.** Completed subagents persist checkpoints, so resuming one restores its prior context instead of starting empty. Background subagents include their final message in the completion notification, and resuming an unavailable subagent fails clearly.

### Login and MCP

- **Log in from another device with a QR code.** During `agent login` or first-run onboarding, press `q` to reveal a QR code for the same login URL, then scan it from a phone to finish authentication over SSH without copying a long link. Narrow terminals and non-interactive sessions continue to show the URL only.
- **Filter MCP servers and see login start immediately.** Type to filter the `/mcp` server list. Selecting Login shows "Preparing login…" right away, and SSH OAuth instructions no longer use `ssh -N`, which failed through some proxies.
- &#x20;**Fixed MCP allowlist and approval bugs.** Team network allowlists now accept HTTP(S) origins with explicit ports, such as local servers on non-default ports. Personal MCP tool approvals work again when team admin tool controls are empty or unset.

### Input and terminal

- **Long prompts stay within six visual lines.** The prompt bar and queued-message editor scroll to keep the cursor visible instead of growing without bound. Large pastes stay collapsed as a pill when recalled from history while the agent receives their full content, and Working appears immediately after you submit.
- **Fixed terminal state after Ctrl+Z.** Suspending the CLI restores your shell's keyboard modes until you `fg`. Backspace no longer swallows the letters typed right after it when the interface briefly stalls, and typing stays responsive while the agent streams output.
- **Fixed queued sudo prompts.** Each sudo request opens a fresh password prompt instead of sticking on "Authenticating…". Escape and Ctrl+C cancel during submission, and the mask uses `•` instead of `*` to avoid misalignment with terminal font ligatures.
- **Debug mode cards use debug mode colors.** The reproduction-steps decision card uses the red debug accent instead of plan-mode yellow, so the active mode stays clear.

## v2026.06.29

### Workspaces and commands

- **Start multi-root sessions from the command line.** Repeat `--add-dir <path>` to add directories at launch, including with `--workspace`. `/add-dir` refreshes slash skills and custom commands immediately; restart only when you want the agent to discover new skills automatically.
- **Plugin reloads refresh commands.** Reloading a plugin refreshes its slash commands and palette. Long skill and custom-command names resolve correctly, and `/add-dir` keeps directory completion open while you browse.
- **Queued follow-ups send on the second Enter.** Press Enter again on an empty prompt to stop the current turn and send your queued message immediately, including while a `beforeSubmitPrompt` hook is running.
- **Fixed input lag during agent runs.** Typing and queuing follow-ups no longer rerender the full transcript on every keystroke while output streams.
- **Fixed model options resetting.** Changing Fast, reasoning effort, or context in `/model` preserves your other compatible choices and keeps Max Mode in sync.

### Cloud and Auto-review

- **Cloud transfers preserve model and workspace context.** For Git repositories with Cloud Agents access, transfers preserve the selected model and workspace path. The prompt shows transfer status, `Esc` or `Ctrl-C` cancels, and failure details remain visible.
- **Auto-review considers invoked instructions.** Admins can control availability. When Auto-review is enabled for your account and selected model, the classifier can inspect invoked skill and file-backed custom-command files before deciding whether a tool call needs approval. Existing hard approval boundaries are unchanged.

### Authentication and MCP

- **Run Cursor in sandboxes without macOS Keychain.** Set `AGENT_CLI_CREDENTIAL_STORE=file` to store credentials unencrypted in an owner-only file. Use private storage that persists across runs; packaged Unix builds also skip system CA loading in this mode.
- **Fixed false MCP connection errors.** Working servers no longer appear disconnected in `/mcp` and `agent mcp list` when their tools or instructions are available.

### Reliability and updates

- **Windows updates suppress PowerShell progress output.** Native updates no longer draw PowerShell's progress bar over the CLI or incur its download overhead.
- **Fixed memory growth in long CLI sessions.** The CLI now saves only new transcript entries at each checkpoint instead of reloading and rewriting the full conversation.

## v2026.06.22

### Auto-review

- **Auto-review run mode.** Cursor's Auto-review run mode comes to the CLI: a middle ground between Allowlist and Run Everything that keeps the agent moving with fewer approval prompts. Shell, MCP, and Fetch calls are checked in order: allowlisted calls run immediately, calls that can be sandboxed run in the sandbox, and the rest go to a classifier that allows the call, tries a different approach, or asks you to approve. Turn it on with `--auto-review`, in `/config`, or with `/auto-review`, and steer the classifier with `allow`/`block` instructions in `permissions.json`.

### Workspaces

- **Named multi-directory workspaces.** Run the agent across several repositories at once: add directories mid-session with `/add-dir`, save the set with `/save-workspace`, reload it later with `/load-workspace`, or start scoped with `--workspace`.

### Commands

- **`/rewind` is on by default.** The turn-by-turn undo timeline no longer needs turning on in `/config`.
- **`/vim` anywhere in the prompt.** Trigger inline Vim editing from any position, not just an empty prompt.
- **Richer `/copy`.** Pick a single step of a multi-step reply from a per-step picker, copy the agent's responses alongside your own messages, and copy long replies without the terminal stalling.
- **`/logs` on shared machines.** Debug logs are written per user so multi-user hosts don't hit permission errors, and the `/logs` path lingers on screen longer.

### Terminal experience

- **Prompt history is per conversation.** Up-arrow recalls what you typed in this session instead of a single history shared across every chat.
- **The jobs list shows everything running.** Foreground shells and subagents appear in the jobs pager alongside background tasks.
- **Steadier rendering.** Mermaid diagrams stay drawn after a turn finishes, long shell-output previews clip instead of wrapping, and the screen clears once per resize instead of twice.
- **Your draft survives the resume picker.** Cancelling `/resume` keeps what you had already typed.
- **Plan editing.** Esc returns to Vim normal mode while you revise a plan.

### Reliability

- **Lower memory in long sessions.** Fixed a leak where per-turn abort signals held on to conversation state.
- **No crash on missing approval state.** Sessions tolerate credential stores that haven't recorded an approval mode yet.

### MCP and skills

- **Editor-provided MCP servers are trusted.** MCP servers passed in over the Agent Client Protocol (Zed and other editors) load instead of being silently dropped.
- **MCP tools survive a plugin reload.** The MCP lease refreshes after a plugin reloads, so its tools no longer wedge with "Not connected" errors.
- **Skills found through symlinks.** The skills menu follows symlinked directories when discovering skills.

### Install and updates

- **Reliable channel switching.** Switching release channels applies on the first try and immediately fetches the target channel's build.
- **Windows and shim fixes.** The Windows launcher matches timestamped version directories, and the `cursor` shim no longer errors on shells that treat unset variables as failures.

### Enterprise and team controls

- &#x20;**Team gating for Auto-review.** Admins control whether Auto-review is available to their members.
- **Stable self-hosted worker identity.** `worker start` waits for the bridge to connect before reporting ready, and workers keep a stable logical ID scoped per authenticated user, so fleets on shared machines match the right worker to the right person.

## v2026.06.09

### Terminal experience

- **Cleaner edit display.** File edits render borderless (an `Editing`/`Edited` header plus the diff), with memoized diff rendering so large edits don't slow the UI.
- **Faster, richer resume picker.** Session metadata is cached so `/resume` (Ctrl+Y) opens quickly even on network filesystems, with Created and Last updated columns and reliable ordering.
- **Working status pinned above the prompt.** Progress, token counts (with an optional elapsed-time display), and hints stay in one stable place.
- **Long shell output truncates from the top.** You see the latest output of a streaming command, not the oldest.
- **Wrapped URLs stay clickable.** Long links re-emit hyperlink codes on every wrapped line.
- **Model picker shows Max Mode state**, and the footer model summary drops redundant labels.

### Commands

- **`/fork`** Branch the current conversation into a copy and continue down a different path (aliases `/branch`, `/duplicate`).
- **`/update`** Update the CLI in place from inside the session.
- **`/context`** Visualize what's consuming the context window, broken down by category.
- **`/logs`** Debug logs are written for every session; `/logs` shows the path and copies it to the clipboard.
- **Background task controls.** Arrow-key navigation in the task viewer and a kill shortcut.

### Reliability

- **HTTP/2 keepalive pings.** Silent connection stalls mid-stream are detected in seconds and retried.
- **Transport interruptions retry automatically.** Network-level cancels and aborts no longer end the turn as if Ctrl+C had been pressed.
- **Freeze fixes.** Eliminated hard UI freezes caused by layout feedback loops, an input freeze after first-run onboarding, and swallowed or reordered keystrokes while pasting.
- **Faster first paint on slow networks.** Team settings lookups no longer block interactive startup (about 2 seconds on high-latency connections).
- **Works on restricted networks.** Feature defaults apply when corporate firewalls block the configuration service.
- **direnv support.** The agent's shell loads `.envrc` automatically, in interactive and agent-dispatched shells.
- **Drag-and-drop and paste fixes.** File drag-and-drop paths arrive intact, and pasting a copied image file on macOS attaches the actual image.

### Enterprise and team controls

- &#x20;**Admins can disable headless mode.** A team setting blocks non-interactive CLI usage org-wide.
- &#x20;**"Run Everything" controls.** Auto-run renamed consistently across the product; admin-controlled auto-run treats the command allowlist as the always-available baseline.
- &#x20;**MCP user-extension governance.** Admin "Allow User Extension" toggles for MCP servers and tools are enforced at runtime.
- &#x20;**Team-managed MCP servers.** Centrally configured servers load reliably, with server group selection; MCP tool policy is decoupled from the terminal auto-run setting.
- **MCP OAuth over SSH.** The CLI shows port-forwarding instructions when authenticating a remote MCP server from an SSH session.

## May 20, 2026

- **Composer 2.5 is the default model** for new CLI sessions.
- **`/summarize`.** Renamed from `/compress` to match the IDE; `/compact` and `/compress` remain as aliases, and aliases execute directly.
- **Local plugins via `~/.cursor/settings.json`.** Point an `enabled_plugins` key at local plugin folders; no marketplace needed.
- **Multi-root workers.** Self-hosted workers span multiple repositories with repeatable `--worker-dir` flags and keep a stable identity.
- **Rewind preserves images.** Rewinding to an earlier turn restores that turn's image attachments to the prompt.
- **Faster `/plugins`.** Quicker plugin details, with each plugin's MCP servers linked into `/mcp` management.
- **MCP tools refresh in-session.** Logging in, enabling, or disabling a server from `/mcp` updates the agent's available tools immediately.
- **Readable diffs in light mode.** Character-level diff highlights are legible on light terminal themes.
- **Hooks accept payloads over stdin.** Avoids argv length limits and keeps payloads out of process listings.

## May 14, 2026

- **Vim visual mode.** Visual selection with delete and change operators; the active Vim mode shows in the footer.
- **Ctrl+G opens your prompt in `$EDITOR`.** Compose long prompts in your real editor and drop the result back into the prompt bar.
- **MCP management revamped.** `/mcp` opens a per-server detail view: browse tool schemas, log in, log out (clears stored OAuth credentials), enable, and disable, all without leaving the session.
- **Headless runs wait for MCP tools.** Fixed a startup race where slow stdio MCP servers were missing from `-p` runs.
- **Nested rules and skills.** `.cursor/rules` and `.cursor/skills` in subdirectories are discovered everywhere, matching the IDE.
- **Long conversations redraw instantly.** Full repaints render only recent turns (`/full-conversation` to opt out), keeping resizes and resumes fast in old sessions.
- **Proxy support for agent streams.** `HTTPS_PROXY` is honored on the streaming connection, completing corporate proxy support end to end.
- **Auto-run survives resume.** Resuming a conversation recomputes Run Everything from your config and team policy.
- **Model variants work headless.** Fast or high-effort model slugs passed to `--model` keep their parameters in `-p` mode.
- **Early keystrokes are buffered** and replayed once the UI loads; stale input over SSH and tmux fixed.
- **tmux focus awareness.** The prompt cursor stops blinking in unfocused panes (with `focus-events on`).
- **Pathological diffs render safely.** Very long lines are capped before syntax highlighting, so minified files can't stall the UI.

## May 7, 2026

- **Plugin marketplaces.** Add a marketplace by git URL (`/plugin marketplace add`), browse and manage marketplaces by scope, see which marketplace each plugin came from, and load local plugin dirs with `--plugin-dir`. Plugins imported from Claude Code appear alongside native ones.
- **Ctrl+L clears the screen** like a shell: clears screen and scrollback, keeps your session running.
- **Smooth typing from the first keystroke.** Fixed an event-loop stall (about 1 second on large repos) that batched early keystrokes; closing pagers no longer repaints the whole screen.
- **Skills everywhere.** Skills load in interactive, headless, and editor-integration modes; `/skill-name` invocations work in `-p` print mode.
- **Linux clipboard image paste.** Paste images on Wayland and X11.
- **`/model` typeahead.** Type `/model sonnet` and the picker opens pre-filtered, without submitting your prompt.
- **Theme follows your terminal.** Switching your terminal between light and dark repaints the CLI automatically.
- **Stall detection with persistent retries.** Stalled streams are detected and retried instead of hanging, and the backend can fall back to HTTP/1 transport on networks where HTTP/2 misbehaves.
- **`/mcp` grouped by scope.** Servers are organized under User / Project / Team, and failed servers show their actual error.
- **Privacy hardening.** Conversation summarization fails closed for no-storage teams.
- **Delegated worker tokens.** Team service accounts can mint short-lived user-scoped tokens so self-hosted workers run attributed to a specific team member.
- **Interrupting keeps partial results.** Stopping a turn preserves the output of in-flight shell commands, and follow-ups move running tools to the background instead of killing them.

## April 2026

- **`/rewind`: undo agent turns.** An interactive timeline restores files and conversation state to any earlier turn, with per-turn file diffs, conversation-only restore, and `/undo`/`/restore` aliases (enable in `/config`).
- **Desktop notifications.** Get notified when a turn finishes or the agent is blocked on you (approvals, questions, sudo) across iTerm2, Ghostty, Warp, Kitty, and Terminal.app, with tmux/screen passthrough and focus-aware muting. Approval notifications include the pending command.
- **Interactive `/config`.** A full settings editor inside the CLI replaces hand-editing JSON, including a version and account page.
- **Custom status line.** Point `statusLine` at your own command and render its output (with live token usage data) in the prompt footer.
- **`/btw` side questions.** Ask a quick read-only question mid-turn; the answer streams into a dismissible overlay with full conversation context and never touches your conversation history.
- **Lighter startup.** MCP loading moved off the first-paint path, server config and model are cached between runs, the syntax-highlighting bundle shrank from 9.1 MB to 2.4 MB, and one-shot commands skip UI initialization entirely.
- **HTTP/2 connection pooling on by default.** Better throughput for parallel tool calls and subagents.
- **Vim find motions.** `f`/`F`/`t`/`T`/`;`/`,` with operator composition (`df,`, `ct.`).
- **Image paste shortcuts.** Ctrl+V pastes a clipboard image; pasting a copied image file resolves the actual image.
- **Markdown and diff rendering.** Tighter spacing, styled headings, git-style unified diffs with context lines, accurate new-file diffs, and a fix for gray-on-dark text that was invisible in many themes (including dark mode over SSH).
- **Context in the footer.** Working directory, git branch, and the open PR for your branch (as a clickable link) stay visible while you type.
- **`?` shortcut cheat sheet, `/copy`, `/rename`.** Discover input shortcuts, copy past messages, and name your sessions.
- **One question at a time.** Clarifying questions present individually with a freeform "Other" answer option.
- **Headless improvements.** `--format json` for `status`/`about`, plan mode works with `-p`, and errors are recorded in transcripts so scripts can detect failed runs.
- **Hooks fire reliably.** `afterAgentThought`/`afterAgentResponse` events emit in the CLI, and Claude Code-format hook responses are accepted.
- **Global MCP servers auto-approved.** Servers from `~/.cursor/mcp.json` load without per-workspace prompts (project-level servers still require approval), and MCP approval screens hide secrets in URLs.
- **Install plugins from a git URL.** Paste a repo URL into the plugin search to install directly.
- **Trust and approval hardening.** Worktrees inherit workspace trust, approval prompts can't be skipped by a stray Enter, and the CLI offers to persist "Run Everything" after repeated use.

## March 2026

- **Subagents in the CLI.** Parallel agents execute locally with live status in interactive, headless, and editor sessions, inheriting your credentials, rules, and approval policy. Max mode and custom-key setups propagate to subagents.
- **Run Everything is its own toggle.** Auto-approval is controlled by `/auto-run` (and `--force`/`--yolo`) separately from the Shift+Tab mode cycle, and team-configured approval modes are respected in headless runs.
- **Plugins arrived.** Browse the marketplace and install or uninstall plugins at user or project scope from `/plugin`; plugin skills, slash commands, subagents, and MCP servers all load into the session.
- **Retries on by default.** Dropped and stalled streams retry automatically in all modes, and classified server errors (like rate limits) render with their real message.
- **`permissions.json` support.** The CLI reads the same terminal/MCP allowlist file as the IDE.
- **Corporate proxy support for auth.** Login and API-key validation route through `HTTPS_PROXY`, unblocking Zscaler-style networks.
- **Background tasks.** Double Ctrl+B sends a running shell to the background, headless runs wait for background work to finish (emitting events for `stream-json` consumers), and completion notifications render cleanly.
- **Self-hosted worker improvements.** No sudo required, fixed idle disconnects, automatic token refresh, a Prometheus metrics endpoint, Windows support, custom names, and proxy support.
- **Skills from other tools' directories.** Skills are also discovered in `.claude/skills`, `.agents/skills`, and `.codex/skills`.
- **Remote MCP OAuth fixes.** Strict OAuth servers (state/scopes) work with `/mcp login`, and `${VAR}` placeholders expand in MCP configs everywhere.
- **`--image` everywhere.** Attach images in any session, not just print mode.
- **Editor integrations.** Model and mode selection over the Agent Client Protocol (Zed, JetBrains), host-provided MCP servers respected, richer streaming with thinking and file locations, and skill slash commands.
- **Locked macOS keychain detected over SSH.** A clear "unlock your keychain" message replaces opaque credential failures.
- &#x20;**Admin controls.** Network allow and deny lists are enforced unconditionally (including for MCP traffic), admin-disabled sandboxing is respected by auto-run, and image generation asks before running.
- **Claude Sonnet 4.6 on Bedrock.** Added to the bring-your-own-key model list.
- **Richer hook payloads.** Per-turn token usage and a stable session ID.

## February 2026

- **Git worktrees.** `--worktree`/`-w` runs the agent in an isolated worktree (with `--worktree-base` for the base branch), keeping agent changes off your checkout; the sandbox fully understands worktree layouts.
- **Headless hang fixed.** `-p` runs no longer block when spawned with an open stdin pipe (Node, Python, CI runners), and connection failover on partially unreachable networks dropped from about 20 seconds to 8.
- **`--yolo`.** Fully autonomous runs that auto-approve consistently across trust, MCP, and command approvals.
- **AWS Bedrock with your own credentials.** `agent bedrock` configures access keys or a team IAM role; works across interactive, headless, and editor sessions.
- **Automatic reconnection.** Transport errors retry with a visible "Reconnecting…" indicator.
- **Review UI.** Unified `/changes` (Ctrl+R) with a Session tab showing only this session's edits, `o`/`O` to open diffs in your editor, and a zen toggle while reviewing.
- **Token usage for scripts.** Per-turn input/output/cache token totals and a `request_id` in `stream-json` output; headless transcripts write Claude Code-compatible JSONL.
- **Repeatable `-H/--header`.** Pass multiple headers curl-style.
- **Sandbox policy files.** `~/.cursor/sandbox.json` and `.cursor/sandbox.json` are honored (including over SSH), network access has clear modes, and the CLI fails fast with a clear reason when sandboxing is enabled but unavailable.
- **Plan mode improvements.** A persistent plan menu with Build Locally / Build in Cloud, and plan content transfers correctly to cloud agents.
- **Faster startup, snappier turns.** Parallelized initialization, deferred update checks, and optimistic message rendering.
- **Rendering improvements.** Markdown tables wrap to your terminal width, thinking blocks render markdown, shell commands get syntax highlighting, and Mermaid renders more diagram types.
- **Input fixes across terminals.** Vim `r` (replace char), Alt+Delete word deletion, Ctrl+J newline in iTerm2, Windows Delete key, Wayland clipboard support, and session-local prompt history.
- &#x20;**Enterprise attribution control.** Admin-disabled commit/PR attribution is enforced in the CLI regardless of local settings.
- **Clear errors for blocked screenshots.** macOS permission failures show a warning and workaround instead of failing silently.

## January 2026

- **Hooks.** Session start/end, stop hooks with follow-up loops (autonomous "keep going" patterns), pre-compaction, and subagent lifecycle hooks; Claude Code `settings.json` hooks are read and merged; admins can push team-managed hooks with enterprise > team > project > user precedence.
- **Permissions and sandboxing aligned with the IDE.** A three-mode model (Run Everything / Auto-Run in Sandbox / Ask Every Time), an interactive `/sandbox` menu, a default-deny network proxy for sandboxed commands, and team-admin network allowlists enforced in the CLI.
- **`sudo` works.** Commands needing sudo trigger a masked password prompt delivered over a locked-down local socket; the model never sees your password.
- **Plan and Ask modes.** `--mode plan|ask` startup flags, `/plan <prompt>`, Shift+Tab mode cycling, and native UIs for questions, mode switches, and plan review, with plans saved to disk.
- **Responsive typing while streaming.** Buffered input with deferred rendering of streaming output, and queued follow-ups submit instantly.
- **Hand off to Cloud Agents.** Type `&` to transfer the live conversation to a cloud agent and keep working.
- **`--continue`.** Resume your most recent chat without looking up an ID; transcripts persist to disk for tooling and hooks.
- **Headless trust enforcement.** Non-interactive runs in untrusted workspaces fail with guidance unless `--trust` (or `--force`) is passed.
- **MCP management.** `/mcp list` is an interactive pager with status, login, enable, and tool browsing; OAuth login fixed; project config correctly overrides user config; tool-level allowlisting from the approval prompt.
- **Skills, rules, and commands in the CLI.** `/skills` browsing and inline `/skill-name` invocation, curated built-in skills, and interactive `/rules` and `/commands` browsers with inline editing.
- **`/model` autocomplete and Max Mode.** Fuzzy model search with friendly names, plus `/max-mode` with a footer indicator that persists across sessions.
- **Markdown rendering.** Aligned tables, clickable links, horizontal rules, and word-level inline diffs in file reviews.
- **Subagent UI.** Live rendering for parallel subagents with per-agent status, streamed activity, and token counts.
- **Editor integration groundwork.** Session resume, real agent modes, granular tool rendering, and custom slash commands over the Agent Client Protocol (Zed and others).
- **Windows reliability.** Works under restricted PowerShell execution policies, detects Git Bash, fixes browser-based login; clipboard support landed on Windows and Linux.
- **Auth and updates.** Expired tokens prompt re-login instead of crashing, transient server errors no longer log you out, parallel auto-updates can't corrupt an install, and `--disable-auto-update` turns background updates off.
- **Faster startup.** Compile caching and lazy initialization cut warm boot time about 10%.


---

## Sitemap

[Overview of all docs pages](/llms.txt)
