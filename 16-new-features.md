# Latest Features in GitHub Copilot CLI — v1.0.96

This file covers recent additions to GitHub Copilot CLI. Features marked with "Full guide →" have their own dedicated documentation file — the entries here are summaries with links. Features without a dedicated file are covered in full below.

## Table of Contents

### Features with dedicated guides
1. [Autopilot Mode](#autopilot-mode-experimental) — [Full guide →](17-autopilot-mode.md)
2. [Fleet Mode (`/fleet`)](#fleet-mode-fleet) — [Full guide →](18-fleet-mode.md)
3. [Research Command (`/research`)](#research-command-research) — [Full guide →](19-research-command.md)

### Features covered in this file
4. [New in v1.0.129](#new-in-v10129)
4. [New in v1.0.128](#new-in-v10128)
4. [New in v1.0.127](#new-in-v10127)
4. [New in v1.0.126](#new-in-v10126)
4. [New in v1.0.125](#new-in-v10125)
4. [New in v1.0.124](#new-in-v10124)
4. [New in v1.0.123](#new-in-v10123)
4. [New in v1.0.122](#new-in-v10122)
4. [New in v1.0.121](#new-in-v10121)
4. [New in v1.0.120](#new-in-v10120)
4. [New in v1.0.119](#new-in-v10119)
4. [New in v1.0.118](#new-in-v10118)
4. [New in v1.0.117](#new-in-v10117)
4. [New in v1.0.116](#new-in-v10116)
4. [New in v1.0.115](#new-in-v10115)
4. [New in v1.0.113](#new-in-v10113)
4. [New in v1.0.112](#new-in-v10112)
4. [New in v1.0.111](#new-in-v10111)
4. [New in v1.0.110](#new-in-v10110)
4. [New in v1.0.109](#new-in-v10109)
4. [New in v1.0.108](#new-in-v10108)
4. [New in v1.0.106](#new-in-v10106)
4. [New in v1.0.105](#new-in-v10105)
4. [New in v1.0.104](#new-in-v10104)
4. [New in v1.0.103](#new-in-v10103)
4. [New in v1.0.102](#new-in-v10102)
4. [New in v1.0.101](#new-in-v10101)
4. [New in v1.0.100](#new-in-v10100)
4. [New in v1.0.98](#new-in-v1098)
4. [New in v1.0.97](#new-in-v1097)
4. [New in v1.0.96](#new-in-v1096)
4. [New in v1.0.95](#new-in-v1095)
4. [New in v1.0.94](#new-in-v1094)
4. [New in v1.0.93](#new-in-v1093)
4. [New in v1.0.92](#new-in-v1092)
5. [New in v1.0.91](#new-in-v1091)
5. [New in v1.0.90](#new-in-v1090)
5. [New in v1.0.89](#new-in-v1089)
4. [New in v1.0.88](#new-in-v1088)
4. [New in v1.0.87](#new-in-v1087)
4. [New in v1.0.86](#new-in-v1086)
4. [New in v1.0.85](#new-in-v1085)
4. [New in v1.0.83](#new-in-v1083)
4. [New in v1.0.82](#new-in-v1082)
4. [New in v1.0.81](#new-in-v1081)
4. [New in v1.0.80](#new-in-v1080)
4. [New in v1.0.79](#new-in-v1079)
4. [New in v1.0.78](#new-in-v1078)
4. [New in v1.0.77](#new-in-v1077)
4. [New in v1.0.76](#new-in-v1076)
4. [New in v1.0.75](#new-in-v1075)
4. [New in v1.0.74](#new-in-v1074)
4. [New in v1.0.73](#new-in-v1073)
4. [New in v1.0.72](#new-in-v1072)
4. [New in v1.0.71](#new-in-v1071)
4. [New in v1.0.70](#new-in-v1070)
4. [New in v1.0.69](#new-in-v1069)
4. [New in v1.0.68](#new-in-v1068)
4. [New in v1.0.67](#new-in-v1067)
4. [New in v1.0.66](#new-in-v1066)
4. [New in v1.0.65](#new-in-v1065)
5. [New in v1.0.64](#new-in-v1064)
5. [New in v1.0.63](#new-in-v1063)
5. [New in v1.0.62](#new-in-v1062)
5. [New in v1.0.61](#new-in-v1061)
5. [New in v1.0.60](#new-in-v1060)
5. [New in v1.0.59](#new-in-v1059)
5. [New in v1.0.58](#new-in-v1058)
5. [New in v1.0.57](#new-in-v1057)
5. [New in v1.0.56](#new-in-v1056)
5. [New in v1.0.55](#new-in-v1055)
5. [New in v1.0.54](#new-in-v1054)
5. [New in v1.0.53](#new-in-v1053)
5. [New in v1.0.52](#new-in-v1052)
5. [New in v1.0.51](#new-in-v1051)
5. [New in v1.0.49](#new-in-v1049)
5. [New in v1.0.48](#new-in-v1048)
5. [New in v1.0.47](#new-in-v1047)
5. [New in v1.0.46](#new-in-v1046)
5. [New in v1.0.45](#new-in-v1045)
5. [New in v1.0.44](#new-in-v1044)
5. [New in v1.0.43](#new-in-v1043)
5. [New in v1.0.42](#new-in-v1042)
6. [New in v1.0.41](#new-in-v1041)
5. [New in v1.0.40](#new-in-v1040)
5. [New in v1.0.39](#new-in-v1039)
5. [New in v1.0.37](#new-in-v1037)
5. [New in v1.0.36](#new-in-v1036)
5. [New in v1.0.35](#new-in-v1035)
5. [New in v1.0.34](#new-in-v1034)
6. [New in v1.0.33](#new-in-v1033)
6. [New in v1.0.32](#new-in-v1032)
5. [New in v1.0.31](#new-in-v1031)
6. [New in v1.0.30](#new-in-v1030)
7. [New in v1.0.29](#new-in-v1029)
8. [New in v1.0.28](#new-in-v1028)
5. [New in v1.0.27](#new-in-v1027)
5. [New in v1.0.26](#new-in-v1026)
6. [New in v1.0.25](#new-in-v1025)
5. [New in v1.0.24](#new-in-v1024)
6. [New in v1.0.23](#new-in-v1023)
7. [New in v1.0.22](#new-in-v1022)
8. [New in v1.0.21](#new-in-v1021)
9. [New in v1.0.20](#new-in-v1020)
10. [New in v1.0.19](#new-in-v1019)
11. [New in v1.0.18](#new-in-v1018)
12. [New in v1.0.17](#new-in-v1017)
13. [New in v1.0.16](#new-in-v1016)
14. [New in v1.0.15](#new-in-v1015)
15. [New in v1.0.13](#new-in-v1013)
16. [New in v1.0.11](#new-in-v1011)
16. [LSP Support](#lsp-language-server-protocol-support)
17. [Code Review Agent (`/review`)](#code-review-agent-review)
18. [Plugin System (`/plugin`)](#plugin-system-plugin)
19. [Keyboard Shortcuts Reference](#keyboard-shortcuts-reference)
20. [PAT Authentication](#pat-authentication)
21. [Extended Instructions Support](#extended-instructions-support)
22. [Project Initialization (`/init`)](#project-initialization-init)
23. [Enhanced Pull Request Creation (`/delegate`)](#enhanced-pull-request-creation-delegate)
24. [Staying Up to Date](#staying-up-to-date)

---

## New in v1.0.129

Released: 2026-12-18

### Directories, Skills, and MCP

- Save folder access for future sessions in the same repository with `/add-dir <dir> --save` or eligible permission prompts; view saved folders with `/list-dirs` and revoke with `/remove-dir`
- Project skills load from `.copilot/skills/` and MCP servers from `.copilot/mcp-config.json` in trusted workspaces
- Agent Plugins skills that use Copilot-specific frontmatter fields now load, with warnings for unknown fields
- Remote MCP servers support custom OAuth callback paths via `auth.redirectPath` (fixes Figma MCP sign-in)
- MCP tools waiting for sign-in or authorization are shown, and unanswered sign-in requests time out sooner
- Tool search recognizes already-loaded MCP tools and reports when MCP servers are still starting

### Sandbox and Permissions

- Built-in Computer Use is disabled by default when MCP sandboxing is enabled; opt in with `sandbox.computerUseBypass` (supports managed settings and the `/sandbox` dialog)
- Sandboxed processes can no longer access the host SSH agent on Linux and macOS, and get a private temporary directory by default
- When the sandbox blocks a host, Copilot names the blocked host so you can allow it
- `/logout` clears the signed-out account's sandbox rules while keeping device-managed protections
- Assisted Permissions can review MCP and custom tool calls that don't match an enterprise permission rule (explicit ask rules still require approval)
- Assisted Permissions confirms before deleting a remote Git branch or tag when recovery can't be verified
- PowerShell commands with ambiguous quoting go through permission review instead of being auto-approved as read-only

### Settings, Sessions, and Fixes

- Malformed `settings.json` produces actionable errors; non-interactive runs now exit with an error instead of ignoring it
- `copilot sessions list` fits your terminal, and `--local` is faster with large histories
- Plan mode more consistently blocks in-place edits to workspace files by GNU sed
- `/user switch` keeps other CLI sessions on their original accounts
- Copilot Fusion shows progress while collapsed, falls back to another model when needed, and can collect feedback
- Code search indexing is requested only when a search needs it, not at startup

---

## New in v1.0.128

Released: 2026-12-16

### Plugins, Models, and Prompts

- Agent Plugins 1.1 support, including portable hooks and skills, plus MCP profiles and extensions
- Attach WAV, MP3, M4A, WebM, and Ogg recordings to prompts when using GPT-6.3 Astra
- Organizations can configure new sessions to prefer a user's saved model over the organization's default
- Copilot CLI switches to an available model when your current model is retired or disabled for your account
- The `/model` picker shows when models are loading and lets you retry if loading fails
- Improved pasting of non-PNG images from the clipboard, including Windows bitmaps

### Permissions and Sessions

- Assisted Permissions skips a second approval prompt when you approve an eligible shell command that accesses paths outside your workspace
- Assisted shell approval prompts summarize what long or compound commands do
- Assisted Permissions prompts less often for eligible read-only PowerShell commands and `git -C` workspace inspections
- Remote CLI sessions follow the host's approval and plugin policies instead of your local machine's
- Recurring schedules stop after eight consecutive access denials or invalid request bodies, with an explanatory warning

### Fixes and Performance

- Waits for active `!` shell commands to finish before responding to background task completions
- Prevents repeated automatic context compaction when it frees no space, and skips compaction when switching models in short sessions
- Memories can be saved and voted on even when a scope or vote direction matches a redacted value
- PowerShell commands start faster on Windows; on PowerShell 7.6+, Copilot-launched shells no longer support debugger attachment through the default named pipe
- With device policy, Copilot enters the alternate screen after settings load

## New in v1.0.127

Released: 2026-12-15

### Permissions and ACP

- In manual permission mode, ACP sessions ask before running read-only shell commands (marked with `_meta["github.com/copilot"].readOnly: true`) unless a rule approves them or the client opts in with `approveReadOnlyShellCommands: true`
- Approving a tool for the session or a location dismisses other pending permission prompts covered by that approval
- Autopilot no longer stalls on plugin launch prompts when Assisted permissions are enabled
- On Windows, Assisted Permissions avoids unnecessary prompts for eligible PowerShell commands that use temporary files and folders
- Assisted Permissions automatic review failures are shown in the session timeline and in non-interactive prompt mode (`-p`)

### Editing, Models, and Sessions

- Copilot preserves indentation and whitespace outside the requested changes when editing part of a line, including in files with Windows line endings
- Changing reasoning effort on newer GPT models keeps cached conversation context when supported
- The `/model` picker no longer lists models disabled for selection when signed in with Microsoft 365 Copilot
- Restarting `copilot --host-environment` keeps projects added by connected clients available under the same IDs
- Non-interactive runs no longer fail when the model returns an empty final response after using tools

### Fixes

- Fixed inflated context usage estimates after GPT's hosted tool search loads MCP tools
- .NET builds with SourceLink work in sandboxed shell commands without access to your global Git config
- Queued prompts no longer get stuck when your organization's MCP policy refreshes while a subagent is running
- Pending `run_program` calls with a description resume correctly after restart
- Updated time zone rules for scheduled runs and quota reset times

---

## New in v1.0.126

Released: 2026-12-14

### Models and Settings

- GPT-6.3 Astra appears in the `/model` picker for accounts with access
- Use the `reasoningSummary` setting to choose automatic, concise, detailed, or no reasoning summaries
- Switching back to your saved default model with `/model` keeps its saved reasoning effort and context window
- `/resume` opens sessions whose last model was added by an extension instead of failing
- Account-wide request limits now ask you to wait instead of offering to switch to Auto

### Sandbox, MCP, and Plugins

- Headless server mode reuses MCP OAuth sign-ins across processes that share the same `COPILOT_HOME`
- Stalled MCP tool calls, sign-ins, and token refreshes now time out; `/mcp add` shows server-provided connection failure explanations
- Sandboxed shells always isolate `GH_CONFIG_DIR`; if you relied on a readable `GH_CONFIG_DIR` with `sandbox.auth.gh` off, set `sandbox.auth.gh: true` for GitHub CLI authentication
- With sandboxing enabled, Copilot can read text reference files bundled with active plugin skills
- On Windows, `/sandbox` rejects new Enumerate-only path overlaps at save time; on macOS, local Git commands like `git status` work in the sandbox
- Sandbox errors identify host rules that block a destination by resolved IP address and explain unset variables in denied paths (escape a literal `$` as `$$`)

### Interface and Permissions

- Directories added with `/add-dir` stay allowed across `/clear`, `/new`, `/resume`, and `/restart`
- Press Backspace right after a pasted file path becomes an attachment to restore the path as plain text
- Assisted Permissions can resume automatic approvals when its models become available again and approves more safe file listings and Git pushes
- Copilot Fusion reuses earlier tool results when revising a response
- Log out of an unavailable saved account directly from `/user switch`

---

## New in v1.0.125

Released: 2026-12-11

### Sessions and Interface

- Use `copilot sessions list` to list local or remote sessions without opening the interactive CLI; add `--json` for script-friendly output
- ACP clients can send follow-up messages to Copilot during an active turn without cancelling or restarting it
- Press `i` on a Connector in `/config mcp` to view its documentation and upstream MCP endpoints when available

### Sandbox, MCP, and Auth

- On macOS, sandbox settings let you allow Mach service lookups by prefix and global Mach service registration by name or prefix
- Remote MCP servers stay connected when a subscription's OAuth access token can be refreshed; stalled MCP sign-in renewals and tool-call waits now time out
- MCP servers from repository plugins and project agents can no longer access your stored MCP secrets; user-configured servers keep access
- `/delegate` and remote session screens use the account selected by `--auth-token-env`
- `/user switch` lists only saved accounts and uses the selected account's saved credentials

### Permissions and Fixes

- Assisted Permissions reports verified destination, commit SHA, and fast-forward ancestry for Git pushes, and no longer treats approval to list files outside allowed directories as permission to delete them
- Automatic read-only shell approval is stricter: Bash heredocs, `case` statements, ANSI-C quoting, and similar constructs now go through permission review
- Authenticated remote clients can create sessions on Copilot CLI hosts by default; existing opt-outs stay in effect
- Authorized telemetry is on by default for GitHub App installation tokens; opt out with `--disable-client-telemetry`
- `/sandbox policy` shows the sandbox operating system and configured filesystem rules by OS

---

## New in v1.0.124

Released: 2026-12-09

### Voice, Models, and Interface

- Use voice dictation to answer free-text prompts when Copilot asks a question or requests more information
- Set `voice.language` to tell voice dictation which language to expect instead of relying on automatic detection
- Choose a Copilot Fusion tier when launching the CLI in ACP mode with `--fusion-tier` or `--auto-tier`
- Copilot CLI warns when the selected model does not support the reasoning effort in `settings.json`, and shows what it uses instead
- Use the arrow keys in the `/model` picker to see which Auto and Fusion tiers are unavailable and why
- View images up to 20 MiB instead of 10 MiB
- Assistant notes show directly in the concise timeline without expanding tool calls
- Set `COPILOT_BLIND_MODEL_LABEL` to display a custom label instead of "Model hidden" when running with `--blind`
- Keep answer choices visible when Copilot asks a long question, and use Page Up and Page Down to read the rest
- The grep and glob timeline entries show the actual folders searched

### Sandbox, MCP, and Extensions

- Set sandbox filesystem rules separately for Windows, Linux, and macOS using `sandbox.userPolicy.filesystem.platforms` in your settings
- Use `/sandbox` to view and edit filesystem rules for one operating system or all of them
- Set `oauthScopes` for remote MCP servers without specifying an `oauthClientId`
- Signing in again with `/mcp auth` reconnects an MCP server that rejected your earlier sign-in
- Computer Use is available on Linux
- Built-in, trusted project, repository-enabled plugin, managed, and SDK-host extensions auto-launch without a launch prompt

### Permissions and Fixes

- Assisted Permissions prompts less for read-only MCP calls, Git commits and pushes chained with read-only commands, and temporary session files; approved actions run in background sessions without waiting; Autopilot keeps reviewing requests after repeated denials
- The `ci-status` statusline item checks GitHub less often to save API rate limit
- `/resume` no longer lists unnamed sessions closed without a message
- Fixes for managed settings refresh, `/chronicle reindex`, Windows plugin marketplace updates, quota reset time zones, and transcript accuracy

---

## New in v1.0.123

Released: 2026-12-08

### Settings and Skills

- Opt in to programmatic tool calling in `/settings` (off by default; restart Copilot CLI for changes to take effect)
- Copilot CLI warns when skill information is shortened or omitted because it exceeds the prompt budget, and points to `SKILL_CHAR_BUDGET` to adjust the limit
- `copilot -p` and `--resume` leave skills listed in `disabledSkills` out of the skill budget warning and skill list
- Plugin install and update report the number of skills actually loaded

### Commands and Interface

- `/model` picker shows the active context window in bold and only shows Tab, arrow, and Enter hints when they work on the highlighted row
- Dismiss Copilot Fusion feedback, session feedback, and Auto tier recommendation hints with Ctrl+X, then X
- Press Esc once to cancel tool approval prompts or close pickers like `/model` and `/ide`
- `/resume` explains why a saved session can't be loaded, and accepts a short session ID before the first prompt
- `/delegate` works with GitHub remotes that use SSH over port 443 (`ssh.github.com`)
- Context usage in the footer updates immediately after `/rewind` or `/undo`
- Warning when entering Autopilot if the session's permission policy may automatically deny tool calls; Ctrl+C right after a turn ends now stops Autopilot
- Directories added with `/add-dir` or approved for the session appear in the `@` picker

### Permissions and Security

- Internal session files now go through normal permission checks instead of being auto-trusted as workspace files
- Assisted Permissions ask before touching unnamed remote hosts, review unrequested credential or private key searches, and prompt less for routine read-only chained commands, local Git merges, and file renames
- Path access prompts show the full shell command and its intent

### Reliability

- Hosted and shared sessions no longer go offline when output arrives faster than the host can acknowledge
- Reduced memory use in long-running sessions
- Conversation compaction and image uploads retry with less history or without images when limits are hit
- MCP sign-in fixes for non-expiring tokens and Microsoft Entra-protected servers; MCP servers start before prompts run after `/cd`

---

## New in v1.0.122

Released: 2026-12-07

### Commands and Interface

- `/lsp list` shows the project-configured language server when it overrides a user-configured server with the same name
- `/restart` preserves AI credit limits set or removed with `/limits`, including in saved sessions
- `/resume` accepts a short session ID even before you've sent a message in that session
- `/memory on` tells you when Copilot Memory is unavailable because you're signed out of GitHub
- `/diff` shows patches for small deleted or renamed files that share a path with a directory containing many changes
- `/copy` leaves out partial replies replaced after an automatic retry
- `/settings` shows an inline error when a numeric setting is blank or nonnumeric
- Fixed-time `/after` reminders run shortly after your computer wakes if the time passed during sleep
- Numbered checklists in the timeline show each step's number alongside its checkbox
- Shows when Copilot CLI is reconnecting or hasn't received a response for a while

### MCP and Plugins

- Set `workspaceIndependent: true` in your MCP config to make tools from eligible local MCP servers available faster across workspaces
- `/mcp edit` and `/mcp delete` point to the custom agent definition for agent-defined MCP servers
- MCP OAuth sign-in and token refresh work when servers omit the token type or return a quoted token lifetime
- Browser Use updated to 0.3.0
- Set `COPILOT_OTEL_FILE_EXPORTER_MAX_BYTES` to opt in to size-based rollover for local OpenTelemetry exports

### Permissions, Models, and Plan Mode

- Organizations can permit allow-all mode only with mandatory sandbox enforcement
- Plan mode starts with the session model and warns if the configured plan model can't be applied
- Entra sign-ins that GitHub rejects early renew automatically on a later request, so you no longer need `/login`
- `gh auth token` lookups that are briefly slow are retried instead of failing
- When access to a Copilot Fusion tier is denied, the CLI explains the fallback model and points to `/model`
- On short terminals, permission prompts show how many lines are hidden and require scrolling before approving

---

## New in v1.0.121

Released: 2026-12-04

### Commands and Interface

- `/settings` and `/config` share one dashboard across sessions; `/settings theme` and `/config theme` open the live-preview picker
- New `transparentBackground` setting in `/settings` keeps your terminal's background and transparency with the GitHub theme
- Expandable timeline rows show chevrons and support keyboard navigation; press `Ctrl+X`, then `R` to switch between the focused timeline and the full chronological transcript
- `/share` and `/export` work while a response is still generating
- `/security-review` checks committed branch changes on a clean working tree when scoped to a file
- `/computer` is hidden from suggestions and `/help` in managed cloud sessions
- Copying Markdown lists preserves nested indentation

### Plugins, Skills, and MCP

- Install marketplace plugins from HTTPS ZIP archives, with optional SHA-256 verification
- `copilot skill remove <name>` deletes any project skill that `copilot skill list` shows, including `.agents/skills`, `.claude/skills`, and the current directory's `.github/skills`
- Enter or replace an OAuth client secret and retry sign-in from the MCP authentication failure screen
- MCP servers that need sign-in appear under "need sign-in" in the startup summary
- Saved MCP tool approvals no longer count as sampling approvals; the CLI asks before unapproved sampling and declines it in Autopilot

### Permissions and Autopilot

- In Plan mode, Assisted Permissions no longer treats a request to make changes as approval to proceed
- Commands that create, modify, or delete Git branches or tags follow normal shell approval rules
- Autopilot with Assisted Permissions can retry a blocked action if you ask in a later message (review still required)
- Autopilot continues past the first turn when a task needs more work with Claude Haiku 5.5

### Behavior Changes

- Rate-limit reset times 24 hours or more away display in your local time zone
- A recurring schedule stops, and says why, when the conversation becomes too large to send
- `Ctrl+C` or `SIGTERM` during `copilot -p` startup exits with status 130 or 143
- `copilot -p` reports background agent failures before exiting
- Image attachments retain more detail on models that support higher resolutions

---

## New in v1.0.120

Released: 2026-12-03

### Commands and Interface

- Repeatable `--extension-preload` flag loads trusted Node.js modules before extensions start in local sessions
- `--blind` with `--model` hides the selected model for blind evaluations
- Approve a user-installed extension once for all repositories, or only for folders under the current location's parent
- The `--remote`, `--no-remote`, `--remote-export`, and `--no-remote-export` launch flags are restored
- Press Enter to steer the first prompt's turn, or `Ctrl+Q` to queue a follow-up behind it
- Use `Ctrl+X` then `M` to switch models when the Discover shortcut is visible
- `/limits predict` suggests a session AI-credit limit after Copilot Fusion High selects a model

### Behavior Changes

- The classic interactive transcript is removed; the CLI always uses the concise transcript, even if `CONCISE_TRANSCRIPT` is `false`
- Copilot CLI recovers automatically from authorization errors caused by a plan change
- In non-interactive mode, the model is asked once for a summary if it finishes tool work with an empty final answer
- `copilot -p --silent` prints only the agent's response
- `copilot -p` honors MCP sampling approvals saved for the current repository or directory
- `copilot lsp list` reports JSON syntax errors with line and column
- `/move` no longer exposes private files when a move fails partway through

---

## New in v1.0.119

Released: 2026-12-02

### Commands and Interface

- Press Up to recall, newest first, prompts you submitted with Enter and canceled with Ctrl+C before they were sent
- Press Esc to close `/settings` after saving without waiting for MCP servers to reconnect; `/mcp` shows which servers are restarting
- The concise transcript shows tool calls as awaiting approval, and shows sub-agent and tool calls interrupted with Ctrl+C as cancelled, not failed
- `/clear` and `/reset` recover an unsent prompt instead of silently losing it
- `/mcp search` keeps showing results when a registry entry has an invalid display name or star count
- `/move` keeps uncommitted changes, in-progress merges, cherry-picks, reverts, and squash merges, and no longer widens file permissions

### Settings and Configuration

- Enable the Change session directory tool in Settings to let the agent move the session's tools to another existing directory mid-session without reloading project configuration
- Terminals that support the Program Resume Protocol (OSC 7577) automatically resume saved local sessions when they restart
- Plugin updates report which plugins changed and which are already up to date, without reinstalling unchanged plugins
- Nested `settings.json` preferences are honored when keys use snake_case or UPPER_CASE, such as `show_branch` under `footer`
- `copilot -p --agent` can select custom agents provided by CLI extensions when extensions are enabled
- In ACP mode, Copilot CLI honors `--max-ai-credits` and reports the current session mode on start or resume

### Permissions

- Assisted Permissions no longer auto-approves actions that match an explicit enterprise `permissions.ask` rule
- Assisted Permissions can skip confirmation for eligible local Git commits that contain only changes made by Copilot's file tools in the current session
- In Mission Control sessions, Assisted Permissions takes your answers to Copilot's questions into account when reviewing later actions
- Signing in to an MCP server in another Microsoft Entra tenant asks which account to use when your default account belongs to a different tenant

### Behavior Changes

- Shell commands that `cd` into the working directory and then read `~-` or `$_` see the values set by `cd`
- Edits and patches no longer corrupt unchanged characters in non-UTF-8 files
- Hooks from installed plugins and `--plugin-dir` plugins run in untrusted folders; folder trust still gates repository hooks
- In offline mode, `--model`, `/clear` and `/new` work with a model that a custom provider lists itself

---

## New in v1.0.118

Released: 2026-12-01

### Commands and Interface

- The transcript is concise by default: each run of tool calls folds into one row. Ctrl+O steps through collapsed, grouped, and detailed views; `/settings timelineExpansion` sets one
- `/after`, `/every`, and `/loop` accept natural-language schedules with Auto selected, even before your first prompt
- Choosing Default in `/agent` restores the administrator-managed model after using a custom agent that specifies its own model
- `/move` reports when Git worktree overrides leave uncommitted changes in the original worktree
- `/sandbox` explains when process launching is disabled on Linux
- Custom status line commands receive the current model's token usage (`context_window.current_usage`) for models from `providers.json`

### Settings and Configuration

- Set `COPILOT_ALLOW_PROCESS_SPAWN=0` before starting Copilot CLI to prevent its runtime from launching child processes, including shell commands and Git
- Command hooks can find scripts next to their hook file via `COPILOT_HOOK_DIR`, even when the global `env` setting defines that variable
- CLI subcommands honor your saved proxy settings when installing plugins, browsing marketplaces, adding skills from URLs, and checking for updates
- `COPILOT_OFFLINE=true` lets you browse cached plugin marketplace catalogs without contacting the remote
- An SDK session option excludes session-owned extensions while keeping other extension sources available

### Permissions

- Assisted Permissions can skip confirmation for deleting unchanged Git-tracked files and for non-force pushes to eligible non-default branches in the session's repository
- Git configuration and hooks stay read-only in sandboxed repositories granted write access through `readwritePaths`
- `/logout` keeps the current session signed out instead of signing back in with another credential

### Behavior Changes

- Editing files that mix LF and CRLF preserves line endings on unchanged lines; a UTF-8 BOM and indentation are preserved on the first line
- Output in `copilot -p` no longer clears the terminal, moves the cursor, or changes the window title when it contains control sequences
- MCP startup warnings are grouped into concise summaries; open `/mcp` for details
- Organization custom agents use their configured model when available and `--model` is not specified

---

## New in v1.0.117

Released: 2026-11-27

### Settings and Configuration

- `sandbox.userPolicy.network.extraCaCertificates` (user or managed settings) trusts custom CA certificates for sandboxed commands through TLS-intercepting proxies
- Custom agents can opt in to tools with explicit tool exposure; subagents respect the tool list in their custom agent file, even when it has no prompt
- Copilot CLI starts without plugins when it cannot read or parse `config.json`, leaving the file unchanged

### Permissions and Autopilot

- Approving an MCP server's tools no longer also approves built-in requests (such as shell commands or memory stores) when the server name matches a built-in permission type
- Starting in autopilot asks before launching each extension instead of denying all of them
- Autopilot with Assisted Permissions can retry an automatically denied action once if you ask in a later chat message; the retry still goes through permission review
- In plan mode, Assisted Permissions asks before actions such as creating a Git branch or installing packages
- `--trust-folder` from a subdirectory no longer runs the repository root's hooks when `--add-dir` names a folder in the same repository

### Commands and Interface

- `/mcp` commands and `--disable-mcp-server` match server names regardless of capitalization (exact matches take precedence)
- `/mcp search` explains why a registry server can't be installed
- `/sandbox policy` warns about grants pointing to broken symlinks
- The `/model` picker shows service notices and marks retiring models
- `/tasks` keeps running tasks on one line in narrow terminals and shows the reasoning effort a subagent uses
- Quitting with `/exit` or Ctrl+D discards queued prompts

### Behavior Changes

- Background agents can continue their conversations after restarting the CLI and resuming a session
- Shared sessions resume even if their selected model is unavailable, so you can pick another with `/model`
- Set `COPILOT_MCP_TOOL_CACHE=false` to keep the MCP tool cache disabled across reloads
- Git commits, branch creation, and stashing work again in linked worktrees that the sandbox can write to

---

## New in v1.0.116

Released: 2026-11-25

### Settings and Configuration

- `env` setting sets environment variables for every process Copilot starts (shell commands, local LSP and MCP servers, hooks, and extensions), with or without the sandbox
- Build-time JSON Schema for extension manifests
- Experimental extensions use Enabled/Disabled controls; existing Load Only settings migrate to disabled with a one-time notice
- Workspace MCP servers load from `.mcp.json` and `.github/mcp.json` even when the files contain comments or trailing commas

### Interface

- Click "Jump to latest" in the fullscreen timeline to return to the newest output and resume following it
- Ctrl+T shows or hides Gemini reasoning summaries and saves your choice
- Closed background sessions appear as saved in the Sessions tab and reopen with their history on Enter
- The Sessions browser lists cloud sessions beyond the first page
- Choose the context size for supported models in ACP-compatible editors without changing saved defaults

### MCP Servers

- `/mcp` warns when a plugin and a standalone MCP server connect to the same endpoint and shows how to disable one
- Startup summarizes MCP server status when attention is needed; `/mcp auth <name>` is required before a browser opens for initial sign-in
- A prompt passed with `-i`, a repository startup prompt, or a restored schedule waits up to 30 seconds for MCP servers started by trusting the folder

### Behavior Changes

- Plan approval no longer offers the fleet option; start fleet mode with `/fleet`
- When the sandbox blocks a command, Copilot stops and, if your policy allows it, says you could disable the sandbox for the session
- `/restart` keeps the custom agent chosen with `/agent`
- `--log-dir` puts extension process logs in the same directory as the CLI process log

---

## New in v1.0.115

Released: 2026-11-23

### Models

- GPT-6.2 Astra and Gemini 4 Hydrogen (with Extra High reasoning support when available for your account) are available in the model picker
- MAI-Code-2-Flash is available in `/model` under New models
- `/model` can manage configured provider models directly; press `Ctrl+X` then `A` to add (and optionally switch to) custom provider models in local sessions

### Commands and Settings

- `showTimelineTimestamps` setting shows start times, end times, and elapsed durations on timeline items
- `/sandbox` policy shows the GitHub account sandboxed `gh` commands use
- `sandbox.userPolicy.seatbelt.extraMachLookups` allows specific macOS Mach service lookups in sandboxed commands without enabling Keychain access
- Windows sandbox package queries are enabled by default; set `sandbox.userPolicy.capabilities` to `[]` to opt out
- Native extensions can activate lazily when users invoke their declared slash commands
- ACP editors that support forms get structured clarification questions

### Behavior Changes

- An empty `--available-tools` value (`--available-tools=`) now gives the model no tools instead of every tool
- `/delegate` explains that a login is needed when you are not signed in
- `disableAllHooks` leaves hooks from managed policy running
- The footer shows the current model and reasoning effort when resuming a session

---

## New in v1.0.113

Released: 2026-11-17

### Behavior Changes

- Administrators can disable built-in Browser Use with the managed setting `features.browserUse`, including in running sessions

---

## New in v1.0.112

Released: 2026-11-13

### Behavior Changes

- Subagents respect the session-wide AI credit limit set with `--max-ai-credits`, and resumed sessions count previously used AI credits toward it
- Each model's recommended context window is used by default; explicit context choices are preserved
- The built-in GitHub MCP server is unavailable when your organization's policy disables MCP servers
- `/model plan` refuses extra arguments instead of saving or clearing the plan model
- `copilot mcp remove` and `/mcp delete` explain that servers passed with `--additional-mcp-config` cannot be removed
- Team plugins install from marketplaces on a specific branch or tag, or in a repository subfolder
- `/chronicle cost-tips` includes Copilot App sessions and recommends cheaper models and reasoning settings based on your usage

### Fixes and Improvements

- `/copy` keeps its formatting when pasted into Word, Outlook, or Teams
- `/diff` respects `.gitattributes` binary settings for untracked files
- Rewinding to a message sent while the agent was working restores the files changed in reply to it
- `copilot help sandbox` documents that macOS sandbox host rules block direct TCP connections to local ports
- Many smaller fixes to terminal rendering with emoji and CJK characters, narrow terminals, `/settings`, `/subagents`, `/plugin`, the Sessions tab, and Vim mode

---

## New in v1.0.111

Released: 2026-11-13

### Commands and Settings

- Enterprise-managed Shell, Bash, and PowerShell permission rules support regular expressions
- `--host-allow-session-creation` lets remote clients create sessions on CLI hosts for one launch without changing saved settings
- `/usage` refreshes premium request usage so percentages stay current; its activity graph fits narrow terminals and counts only the prompts you typed
- `/diff` shows a clear notice for binary files and lists staged renames under their new names
- `/mcp search` installs registry servers with URL variables using the values you enter

### Behavior Changes

- Follow-ups typed while the agent is working run in the order they were typed
- Prompts sent as a turn finishes run without waiting for background agents
- Queued slash commands show an error when they fail instead of disappearing silently
- Permission prompts and questions appear directly in the sub-agent view
- `copilot plugin enable`, `disable`, `update` and `uninstall` fail and name `config.json` when it cannot be parsed
- `copilot -p "/compact" --silent` no longer prints the compaction result to stdout
- `/skills get` and `/mcp` usage text name the `get` and `remove` verbs instead of the retired `info` and `delete`

### Fixes and Improvements

- Duplicate MCP OAuth reconnects are prevented, and OAuth sign-in works through Kerberos (Negotiate) proxies
- `/rewind` with Conversation + files reports restored files accurately
- Many smaller fixes to terminal rendering, the Sessions sidebar, screen-reader mode, and `/session` cleanup commands

---

## New in v1.0.110

Released: 2026-11-12

### Commands and Settings

- Experimental: answer git, ssh, and sudo password prompts from agent commands in a masked dialog (enable with `/experimental on`)
- Read JSON-valued settings, such as hook definitions, with `copilot config <key>` and `/settings show <key>`
- `/context` shows loaded custom instructions as a separate token count instead of including them in System Prompt
- `/session prune` and its dry run skip sessions open in other processes and report how many were skipped
- `/init suppress` immediately hides the Getting started `/init` tip
- `/worktree HEAD` and `/move HEAD` create a worktree using the branch name `head` instead of failing

### Behavior Changes

- `/compact` respects the session AI credit limit
- A warning appears when `--yolo` or `--allow-all` is ignored because bypass permissions mode is disabled
- `/mcp add` and `/mcp edit` no longer overwrite an existing server name or an invalid configuration file
- `copilot -p` warns on stderr and in JSON output when MCP servers cannot start
- Hook and memory changes in `/settings` apply without restarting the CLI
- Custom agents marked `user-invocable: false` appear in `/subagents`

### Fixes and Improvements

- Starting `copilot` from a deleted directory explains how to recover instead of crashing
- Many smaller fixes to MCP configuration handling, plugin settings, `/diff`, Vim mode, and prompt wrapping

---

## New in v1.0.109

Released: 2026-11-10

### Commands and Settings

- Sandbox host allow and deny rules in settings now accept IPv4/IPv6 CIDR ranges
- Claude Fable 5.2 is available in the `/model` picker under New models
- Text typed after `/init` is passed to the model as extra guidance for the generated instructions file; usage is `/init [suppress|<instructions>]`
- Running `/research` again on the same topic saves a new report instead of overwriting the earlier one
- `/cd .` and `/add-dir .` keep the current directory in a git repository instead of selecting `.git`

### Behavior Changes

- Backspace at the start of shell input leaves shell mode and keeps the typed text
- Removing a built-in MCP server with `copilot mcp remove` or `/mcp delete` explains how to disable it instead
- `-p --output-format json` emits a final result record with an exit status even when a run fails early
- A mistyped server in your own `mcp-config.json` is reported at startup and in `mcp list`
- Custom agents added to `.github/agents/` during a session are used without reloading
- `copilot workflow run` explains that dynamic workflows need experimental features and exits with status 2

### Fixes and Improvements

- MCP tool results returned as base64 text `blob` resources now reach the model
- The footer's AI credits update as soon as `/compact` finishes
- Selecting a model that is unavailable shows an error instead of silently switching models
- Many smaller fixes to permission prompts, `/terminal-setup`, `/voice`, session history, and `copilot help` text

---

## New in v1.0.108

Released: 2026-11-09

### Commands and Settings

- New `/index` commands, with managed shared tgrep indexing enabled by default for eligible repositories
- New `sandbox.userPolicy.filesystem.enumeratePaths` in `settings.json` for Windows enumerate-only directory grants
- `/changelog <version>` can retrieve release notes for versions not bundled with the CLI
- `/limits unset` now clears session AI credit caps for subsequent requests
- `/plugin install` shows the same deprecation warning as `copilot plugin install`
- `/experimental on|off` and `/theme <mode>` are marked deprecated in favor of `/settings`; `/mcp disable` is saved across sessions
- Subcommands of `/pr`, `/lsp`, `/skills`, `/plugin`, `/user` and `/collect-debug-logs` match in any letter case

### Behavior Changes

- Local MCP server environment values in interactive sessions are passed literally; use `${NAME}` to reference a host environment variable
- Interactive Autopilot waits for your response to MCP input and consent requests instead of declining them
- With Assisted Permissions, Autopilot no longer stops for permission prompts; the agent tries another approach and reports what it could not do
- `/permissions default` in Autopilot asks again how to handle permissions on the next prompt
- With the sandbox on, a running local MCP server restarts after `/cd` to follow the new directory's denied paths
- `/mcp enable` respects repository settings that disable an MCP server
- A directory's `.github/mcp.json` is ignored when the same directory has a `.mcp.json`
- Assisted Permissions judge calls no longer count as separate premium requests

### Fixes and Improvements

- Ctrl+C stops a running `/compact`, as Esc Esc does
- Ctrl+T shows and hides First Pass reasoning when Fusion is selected through a routing profile
- `-p --output-format json` includes session start, resume, and model-change events
- Warning shown when a custom agent's configured skills are missing or cannot be loaded
- `disabledSkills`, `skills.disable` and `skills.enable` match skill names in any letter case
- `/model` recovers from a 421 Misdirected Request when listing models
- PDF attachments on Grok 4.7 and Grok 4.6 fall back to file references; empty PDF or Office attachments no longer fail the turn
- Headless runs report an error when resuming a session in use by another Copilot process
- Managed plugin assignments with state `defaultEnabled` install and activate plugins by default
- Concise transcript mode keeps successful output and diffs collapsed until expanded
- Many smaller fixes to `/search`, paste handling, `/session info`, MCP forms, and language server file watching

---

## New in v1.0.106

Released: 2026-11-05

### Commands and Settings

- New `/code` command opens the current session in VS Code
- `/settings` now opens the unified dashboard for all users, with global search across settings and local resources
- New Fusion tier setting in `copilot config`
- New Sandbox extensions setting runs extension processes inside the sandbox
- `/agent` shows each agent's selection ID when multiple agents share a display name

### Models

- GPT-6.1 Terra is selectable under New models when available to your account
- The model picker shows context window size for flat, unpriced, and single-tier models

### Sessions and Integrations

- Opt-in session management tools and @mentions for opted-in local sessions
- New `COPILOT_SESSION_CWD` variable for launching and expanding LSP and local MCP server configs
- Sandboxed local MCP servers respect relative filesystem permissions and relative `cwd` settings
- MCP Entra authentication falls back to the VS Code registration when Copilot CLI preauthorization is unavailable

### Fixes and Improvements

- Terminals report program status, including when attention is needed; Kitty-compatible terminals render inline images
- Images removed from the prompt are no longer sent, and Ctrl+S can stash the prompt afterwards
- `copilot --resume <id>` gives up task lookup after 10 seconds instead of hanging
- Autopilot no longer implements its own recommendation after a review-only request, and shows the saved paused goal when resuming
- `copilot -p --plan` no longer suggests Shift+Tab to leave Plan mode
- Empty 404 responses from the service under load are retried

---

## New in v1.0.105

Released: 2026-10-28

### Models

- Selecting Copilot Fusion High or Max in `/model` now works from long-context sessions

---

## New in v1.0.104

Released: 2026-10-27

### Models

- Managed model "fusion" now starts sessions on Auto and applies `fusionTier` settings
- When a saved Auto preference is no longer available, Auto falls back to its default preference instead of failing each turn

### Autopilot

- Interactive and SDK Autopilot sessions keep waiting for attached background tasks instead of stopping after `COPILOT_TASK_WAIT_TIMEOUT_SECONDS`; `-p --autopilot` still honors it

### Permissions

- Assisted Permissions are available without enabling experimental mode

---

## New in v1.0.103

Released: 2026-10-22

### Remote Launch Options

- Remote launch options have clearer hosting/connection flags; the legacy `--remote` / `--no-remote` startup flags are retired (see `copilot --help` for the current flags)

### Sandbox

- ACP sessions honor saved sandbox settings and `--sandbox` / `--no-sandbox` flags, including on resume
- `dnx` commands can use existing .NET and NuGet sandbox grants when developer-tool access is enabled
- Windows dev-tool shims like `npm.cmd` receive the same sandbox grants as `npm`

### Sessions and UI

- Clicking a completed response code block copies its original code when enabled
- Cloud replies keep full text when the CLI reconnects after a dropped connection
- Sessions browser shows a session's recorded title instead of a generic "Session N" fallback
- Resume sessions under mandatory managed model defaults without rejecting saved preferences
- Hash mention suggestions refresh automatically when the GitHub client becomes ready

### Other Fixes

- Model-specific default Responses verbosity applies correctly for GPT-5 models unless session verbosity is explicitly set
- Gemini tool calls avoid 400 schema validation errors for nullable and enum fields
- Cached local MCP tool snapshots are reused across registered Git worktrees in one repository

---

## New in v1.0.102

Released: 2026-10-21

### Prompt Mode and Permissions

- Prompt mode (`-p` and piped stdin) honors managed Auto model selection
- Subagents honor custom and MCP tool approvals, avoiding duplicate permission prompts and allowing inherited workflows to run

### Plugins

- Plugin marketplaces accept `git-subdir` sources and long plugin descriptions
- Chats are no longer blocked by organization plugin preparation while sending messages

### Sandbox

- Long-running sandboxed commands keep running reliably past 10 seconds
- Sandboxed network traffic honors `NO_PROXY` and `ALL_PROXY` when inheriting host proxy settings

### Other Fixes

- Fish shell completion works when aliases include option aliases like `--effort`
- Replies cut off by a provider overload error retry with backoff and show the provider's message and request ID

---

## New in v1.0.101

Released: 2026-10-20

### Settings and Permissions

- New `assistedApprovalInstructions` setting guides Assisted Permissions confirmation decisions
- `/config` and `/settings` can set and unset `showReasoning`
- Shell commands that create and then enter a directory now request path approval instead of being denied early
- Permission approval prompts explain escalation causes and show a request-specific diagnosis command
- Extension capability requests use explicit approval instead of the Assisted judge

### Workflows

- Dynamic workflow subagents support native structured output on supported models

### Models

- Local models and loopback providers in `providers.json` no longer block Auto, your saved model, or the default model when signed in to Copilot
- Model picker marks your administrator-managed model as the default when available
- The first prompt no longer hangs when no model is selected at startup; Copilot CLI asks you to pick one with `/model` and keeps your prompt
- Switching only reasoning effort no longer forces compaction in over-budget sessions
- Switching from GPT models to Gemini no longer fails when earlier turns include custom tool calls; Google models respect registry image limits
- `/usage` shows just the model name for BYOK rows without a provider label

### MCP and Plugins

- Headless and SDK sessions without an OAuth handler skip MCP connections that need sign-in
- Entra MCP sign-in recovers from rejected cached tokens; abandoned Microsoft sign-in flows are cancelled cleanly
- MCP PNG images with ICC color profiles are preserved
- Team-assigned plugins can be installed from Team-defined GitHub marketplaces

### Other Fixes

- macOS sandboxed commands can reach localhost TCP services when local access is enabled and no host filters apply
- Copy keys reliably copy mouse selections made immediately after dragging
- Resuming a session shows the conversation sooner
- Windows shell commands start reliably in restored sessions and orphaned child processes are cleaned up

---

## New in v1.0.100

Released: 2026-10-19

> **Note:** v1.0.99 had no stable release; its changes ship in v1.0.100.

### New Flags

- `--disable-client-telemetry` turns off client telemetry uploads from the CLI
- `--trust-folder` trusts the folder for one-off prompt-mode sessions started with `-p` or piped stdin

```bash
copilot -p "Summarize this repo" --trust-folder
```

### /share Action Menu

Run `/share` without arguments to open a full-screen action menu for sharing the current session.

### Sandbox Changes

- Local network access is now allowed by default, so commands can reach localhost and private-network services (reverses the v1.0.83 default)
- `/sandbox` can keep sandboxing enabled for the current session without enabling it globally
- Host-rule traffic honors `HTTPS_PROXY` and `HTTP_PROXY` when no sandbox proxy is configured
- Sandboxed git on github.com can use your `GITHUB_TOKEN` from `credentials.envVars`
- Prompt to update the sandbox proxy certificate authority when masked hosts change
- Credential-proxy certificate trust failures are explained, with an approved rerun outside the sandbox
- Sandboxed commands can write package and build caches when developer tool access is enabled

### Plugins and Skills

- Install verified Skills and plugins from GitHub install links: `copilot plugin install "ghapp://air/install?..."`
- Trusted repository plugins install and update automatically before chat runs
- The built-in browser plugin is renamed `browser-use`; existing preferences keep working
- A skill `allowed-tools` rule keeps commas inside its arguments

### Other Improvements

- Path-specific instruction files in the repository root `.github/instructions` apply automatically when the agent reads or edits a matching file
- Semantic code search is enabled by default for online sessions
- `/sessions`, `/session`, and `/resume` use the unified Sessions browser by default
- `/login` for Microsoft Entra lets you choose a cached account or sign in with a different one
- Saved `/diff` review comments are kept when reopening an unchanged diff, with an explicit discard action
- A clear notice appears when administrator-managed settings override your selected model
- Double `Ctrl+C` exits immediately even when the UI is busy
- Plan, autopilot, and shell mode badges stay visible while the agent works
- Fixes for Gemini tool calls, hung MCP servers, Windows startup failures, and context exhaustion with deferred tools

---

## New in v1.0.98

Released: 2026-10-14

### Gemini 4 Argon

Added support for the Gemini 4 Argon model (`gemini-4-argon`). Select it with `/model`.

### /ask Improvements

- Expand `/ask` answers with `Ctrl+E`
- Copy the entire answer with `Ctrl+Y`
- Reopen the last usable completed answer in the session with `/ask` or `/btw`

### Other Improvements

- Command hooks complete reliably even when child-exit signals are lost under Node
- `/mcp` commands and MCP status stay synced to the active session after split-view session switches
- Resuming a session respects abandoned pending-permission work and continues only active permission requests
- Ordinary characters typed while the input box is still starting up are no longer dropped

---

## New in v1.0.97

Released: 2026-10-13

### Agent-Scoped Hooks

Custom agents can now define their own declarative hooks, scoped to that agent.

### Autopilot and Permissions

- Autopilot denies a `preToolUse` hook's "ask" decision instead of stopping on a permission dialog nobody is watching
- In `/config`, managed permission rules are read-only and hidden unless set by your organization

### Other Improvements

- Remote plugin marketplace and plugin fetches retry once with your signed-in GitHub token after HTTPS auth fails
- All custom agents are discovered even when repositories define more than 100 or nest agent files deeply
- `/usage` shows billed AI Credits for token-billed sessions, including after resume
- Inline images render by default on supported terminals; use `/settings inlineImages false` to turn them off
- Saved settings such as trusted folders and sign-ins are kept when one entry in `config.json` is invalid
- `--output-format json` redacts secrets while preserving valid variable references
- Resuming suspended sessions reports interrupted tool calls and avoids replaying canceled writes
- Skills and custom agents from `--plugin-dir` plugins reach autocomplete and invocation
- Resumed sessions rebuild plugin hooks from the correct plugin list
- Synchronous `/task` JSON output includes failed child error and lifecycle events
- Fixes for TLS-intercepting proxies, GitHub SCP remote parsing, MCP endpoint selection, and Power BI/Bluebird MCP sign-in scopes

---

## New in v1.0.96

Released: 2026-10-12

### Sandbox Improvements

- Interactive sandbox settings suggest possible environment secrets and let you add masking hosts before saving
- `/add-dir` grants sandbox access to added directories for the current session

### Permissions Timeline

The timeline now shows whether you, Assisted Permissions, policy, or unattended fallback made each permission decision.

### Other Improvements

- Model IDs in `/model` and `/config model` are case-insensitive, and canonical IDs are saved
- `/allow-all` stays available during startup while enterprise policy is still resolving
- `/user list` shows the authentication source for each signed-in account
- Retry progress messages appear before recovered responses after transient model failures
- Model completions no longer show an authentication warning when an account-owned catalog is unavailable while signed out
- Interactive sessions in git repositories reach the input prompt sooner

---

## New in v1.0.95

Released: 2026-10-09

### Microsoft Entra Broker Authentication on macOS

Copilot CLI uses native Microsoft Entra broker authentication on macOS when available, with browser fallback.

### Sandbox `injectHosts` Config Keys

`copilot config` supports sandbox credential `injectHosts` keys, with key completion in Bash, Zsh, and Fish.

### Other Improvements

- `--context` now applies to new and resumed ACP sessions instead of silently using the default or previously saved context tier
- Managed plugin setup retries hourly or after policy changes instead of on every message failure

---

## New in v1.0.94

Released: 2026-10-08

### Claude Haiku 5.5

Claude Haiku 5.5 (`claude-haiku-5.5`) is now available in model selection and `--model` completions.

```bash
copilot --model claude-haiku-5.5
```

### Managed Policy for Assisted Permissions

Managed policy can disable Assisted Permissions and keep sessions in Manual Approval mode. A policy warning is shown when startup bypass-permission flags are suppressed by managed settings, and update guidance is shown (without blocking prompts) when managed settings request a newer CLI version.

### Other Improvements

- Assisted permissions send visible shell code to the permission judge instead of requiring unnecessary manual approval
- `copilot mcp add` recovers cleanly after interrupted MCP config initialization
- MCP enable/disable works before server discovery without starting MCP servers
- Clicking a Sessions sidebar row reliably switches sessions during split-view reconciliation

---

## New in v1.0.93

Released: 2026-10-07

### Command Sandboxing Available to All Users

Command sandboxing is now available to everyone via `/sandbox` and `--sandbox`. Sandbox local-network allowlists now include localhost and loopback hosts.

### Enterprise `permissions.limitTo`

Enterprises can set `permissions.limitTo` to enforce managed domain boundaries for network requests.

### Settings Location Change

User settings are now read only from `~/.copilot/settings.json`. User-setting keys in `~/.copilot/config.json` are ignored — move them to `settings.json`.

### MCP Configuration Applies Between Turns

MCP server configuration changes apply between turns without restarting the session.

### Other Improvements

- Safe `/user` commands run immediately during active turns; unsafe remote commands are rejected without opening dialogs, and commands advertised by relay hosts are queued
- Model picker's recommended list prioritizes GPT-6.1 Sol, GPT-6 Astra/Luna, and Claude 5.5 models
- `--context long_context` is honored at startup and `/context` shows an accurate context allowance
- GitHub.com Connector users can expand GitHub CLI permissions in place and retry connections; connecting without the required GitHub scope now prompts to update authorization
- Plugin skill commands stay available after reloading enabled plugins
- Warmed language servers stay running across LSP requests when sandboxing is disabled
- Clicking a truncated compact shell command expands it

---

## New in v1.0.92

Released: 2026-10-05

### New `copilot config` Subcommands

Copilot now offers explicit configuration commands for reading and setting CLI settings:

- `copilot config list` — List all current configuration settings
- `copilot config read <key>` — Read the value of a specific setting
- `copilot config set <key> <value>` — Set a configuration value
- `copilot config remove <key>` — Remove (unset) a configuration value

These commands replace or augment the need for manually editing configuration files and provide a unified, scriptable interface for CLI configuration.

**Why it matters:** Configuration is now scriptable and discoverable through the CLI itself, making automation and team setup easier.

### Pre-Conversation Environment Picker

Press **Ctrl+E** before sending your first message to choose between **local** and **cloud** execution environments. This picker appears only at the start of a conversation, allowing you to set the execution context early without modifying session settings.

**Why it matters:** Quick environment switching without reaching for `/settings`, ideal for workflows that need to toggle between local and cloud runs frequently.

### Improved Shell Tool Output Streaming

Shell tool calls now stream live stdout and stderr output reliably in the timeline, providing real-time feedback during long-running commands without waiting for completion.

**Why it matters:** Better visibility into command execution progress and faster feedback when debugging or monitoring scripts.

### Notable Fixes and Improvements

- Entra-protected MCP servers can silently renew access-token-only credentials
- Legacy HTTP+SSE MCP connections no longer hang indefinitely when messages are not acknowledged
- Voice runtime install errors now show the reason for nuget.org failures, not just fallback 401 errors
- Compaction keeps your latest prompt when requests exceed context limits
- Large Anthropic requests rejected by provider size limits now retry after downscaling images or removing attachments
- Custom agent model entries keep model-bound reasoning effort only when that model is selected
- Usage reporting preserves provider-reported reasoning token totals when available
- Sessions no longer slow to a crawl after the agent writes a very large file
- Sandboxed shells withhold ambient GITHUB_TOKEN unless explicitly configured
- Plan usage reflects the current billing period after quota resets
- Custom agents launched through ACP task calls now resolve and run correctly
- Remote session resume now uses your configured GitHub auth for `--resume` and `--connect`
- Entra sign-in falls back to browser auth when no broker is available
- `copilot sandbox ca` commands now respect `--config-dir` (including with `-C`)
- Search commands avoid sandbox bypass prompts when access is already granted
- Sandboxed uv commands can write to the uv cache by default when dev tool access is enabled
- pnpm commands run in sandboxed sessions without lock-file permission errors
- Pressing `n` repeatedly in the Sessions tab reliably creates each new session
- Reverse search updates results when command history finishes loading at startup
- MCP tools recover within the same turn when server instructions change
- `/experimental` and `/settings` take effect after restart even when launched with an opposing experimental flag
- Keyboard, paste, and mouse input stay ordered and responsive during rapid interaction
- Sandboxed shell commands offer a network bypass prompt whenever the proxy blocks a destination
- Sandboxed scripts that run Git now authenticate with masked credentials and SSH remote rewrites
- Sub-agents keep working after you replace your GitHub authentication credentials
- Sandboxed commands on Windows write temporary files to the granted temp directory
- Prompt-mode sessions fire a single sessionEnd hook after Stop-hook continuations complete
- Reconnect to remote MCP servers after idle Streamable HTTP sessions expire
- Messaging a running background agent steers its active turn at the next processing opportunity
- Context rollovers keep your latest requests in the recovery context
- Improved first-run startup by extracting the bundled CLI package in a child process
- Improved startup responsiveness when connecting many MCP servers at once
- Canvas actions can now return images to the model in invoke_canvas_action
- Removed retired models from the model picker and supported CLI selections

---

## New in v1.0.91

Released: 2026-10-01

### Enhanced Sandbox Certificate Authority Management

Sandbox certificate authority (`copilot sandbox ca`) commands are now fully expanded:

- `copilot sandbox ca check` — Check the current CA certificate status
- `copilot sandbox ca create` — Create a new proxy CA certificate (replaces `/sandbox ca install`)
- `copilot sandbox ca trust` — Trust a CA certificate for sandboxed commands (replaces `/sandbox ca install`)
- `copilot sandbox ca rotate` — Rotate the current CA certificate
- `copilot sandbox ca remove` — Remove the proxy CA certificate

Notably, unattended Windows setup now supports CA certificate installation, eliminating manual intervention steps on Windows systems.

**Why it matters:** Finer-grained control over sandboxed proxy certificate management, and Windows automation no longer requires interactive intervention.

### Shell Pipeline Static Analysis for Execution-Evidence Review

Read-only shell pipelines that are complete and statically analyzable can now enter execution-evidence review, skipping the need for explicit approval. Incomplete or unbound pipelines still require manual approval.

**Why it matters:** Safe, auditable read-only shell commands execute faster without blocking on approval gates.

### Windows Sandbox Network Improvements

Sandboxed commands on Windows can now run even when filesystem enumeration is not supported, with a warning that PowerShell's current location may be incorrect. Node/npm operations that trigger EACCES socket denials now have a sandbox network bypass available, matching behavior on other platforms.

**Why it matters:** Sandboxed command execution is more robust on Windows, and Node.js tools work reliably in restricted environments.

### Improved Telemetry and Session Stability

CLI shutdown now flushes pending telemetry before exit with a bounded delay, ensuring complete usage data collection. Session timeline busy status correctly clears after interrupted turns complete, preventing stuck UI states.

**Why it matters:** Better visibility into CLI usage patterns, and session UIs remain responsive after recoveries.

---

## New in v1.0.90

Released: 2026-09-30

### New Model: GPT-6.1 Sol

GPT-6.1 Sol (`gpt-6.1-sol`) is now available in the model picker. This newest generation of the Sol family offers improved reasoning and coding capabilities. See [Model Selection Strategy — Available Models Overview](22-models-and-costs.md#1-available-models-overview).

**Why it matters:** Another frontier model option for tasks requiring the latest GPT reasoning and coding performance.

### Improved Tool Call UX and MCP Reliability

Tool calls in compact timeline now collapse when clicked anywhere on the expanded row, giving more intuitive interaction. MCP tools also recover more gracefully after transient discovery failures without requiring a session restart — unchanged catalogs remain available during recovery, and stale tool calls no longer block completion. Voice mode hold-space hints now show even when voice is off or still initializing.

**Why it matters:** Better responsiveness when managing tool output, and more resilient MCP server handling prevents session disruption from temporary glitches.

### Permission and Session Resumption Fixes

Permission prompts now remain answerable after resuming interrupted sessions, fixing a frustrating loss of interactivity. Clipboard operations on Wayland now complete as soon as `wl-copy` accepts input instead of timing out and falling back to an in-process clipboard. Auto-approval now correctly takes into account messages typed while the agent is working, not just during idle periods.

**Why it matters:** Session interruptions are less disruptive, clipboard usage is more responsive on Wayland, and auto-approval logic is more consistent.

### Notable Improvements

- Compaction now returns a summary even when custom instructions ask for tool use.
- A narrow Sessions sidebar drops keyboard hints that don't fit instead of cutting one off mid-word.
- Managed Connector authorization URLs are now copyable, making sign-in easier to share or re-attempt.

## New in v1.0.89

Released: 2026-09-28

### New Models: Claude Opus 5.5, GPT-6 Sol, GPT-6 Luna

Claude Opus 5.5 (`claude-opus-5.5`), GPT-6 Sol (`gpt-6-sol`), and GPT-6 Luna (`gpt-6-luna`) are now available in the model picker. See [Model Selection Strategy — Available Models Overview](22-models-and-costs.md#1-available-models-overview).

**Why it matters:** More frontier model choices to match a task's reasoning needs and cost profile.

### `/model` Autocomplete and Auto Tier Cycling Fix

Typing a model ID into the `/model` (and `/model plan`) argument picker now autocompletes matching IDs instead of requiring an exact match. Separately, cycling through the **Auto** tier's routing options in `/model` now advances correctly, and the unsupported **Fast** profile has been removed — a previously stored, exported, or resumed Fast preference now falls back to **Balance** instead of silently routing on a profile that no longer exists. See [Slash Commands — /model](04-slash-commands.md#model-model) and [Model Selection Strategy — Switching Models](22-models-and-costs.md#5-switching-models).

**Why it matters:** Finding and switching models is faster, and Auto tier selection no longer gets stuck or silently falls back to a removed profile.

### Ask-User and Elicitation Forms: Click to Focus

Left-clicking a supported `ask_user` or elicitation form input now focuses that input and places the cursor at the clicked position, instead of requiring you to tab or arrow into it. See [Interactive Features — Error Handling](03-interactive-features.md#error-handling).

**Why it matters:** Jump straight to the field you want to edit with a click, the way you would in most text inputs.

### Sessions Sidebar: Unread Indicator and Live Tab Persistence

A session in the Sessions sidebar now shows a blue dot when it finished a turn you haven't opened yet, making it easy to spot completed work at a glance. The sidebar also saves which tabs are opened and closed as they change, instead of only when you exit the CLI. See [Interactive Features — Switching Sessions](03-interactive-features.md#switching-sessions).

**Why it matters:** You can tell which background sessions have new results without opening each one, and your tab layout survives an unexpected exit or crash.

### Claude Code Rule Files (`.claude/rules`) as Custom Instructions

Copilot CLI now reads Claude Code rule files under `.claude/rules` as custom instructions, alongside `AGENTS.md`, `CLAUDE.md`, and the other supported instruction files. See [Advanced Features — Custom Instructions](08-advanced-features.md#custom-instructions).

**Why it matters:** Teams that already maintain Claude Code rule files get the same guidance applied in Copilot CLI without duplicating instructions into a separate file.

### PR Creation Follows Repository Pull Request Templates

`/delegate` and other PR-creation flows now follow a repository's pull request template, preserving its required sections and checklist structure instead of generating a free-form description. See [GitHub Integration — Creating Pull Requests with /delegate](07-github-integration.md#creating-pull-requests-with-delegate).

**Why it matters:** PRs opened by Copilot CLI match the format reviewers expect and satisfy repository-enforced template requirements.

### Notable Fixes

- Sandboxed commands on supported Windows versions can access `localhost` when **Local network access** is turned on in `/sandbox`.
- Direct plugin installs can now be enabled and disabled; a plugin already recorded as disabled stops loading, and `copilot plugin enable` re-enables it.
- A new `TGREP_FILE_COUNT_THRESHOLD` environment variable configures the file-count threshold that triggers automatic indexed-search activation.
- Managed Connector consent now shows authorization progress with a copyable authorization URL during connect and reconnect.
- In local sessions, `Esc Esc` in an empty chat input takes back a prompt whose turn the model hasn't started answering yet, removing it from the conversation instead of just cancelling the display.
- Exit commands can now be queued while an agent response is still running.
- `server/tool` and `server/*` MCP tool filters now match tool names that themselves contain a slash.
- Shell output no longer shows trailing command-completion metadata; the timeline stops auto-following while text selection is active.
- Extensions no longer fail to load under enterprise managed settings while managed MCP policy is still being applied.
- Git failures in applications launched from CLI shells when empty environment variables are dropped are fixed, on Git 2.36 or newer.
- ACP sessions stay connected when clients pause reading large responses.
- Gemini models no longer fail every request with a 400 invalid-request error when an MCP server exposes a tool whose schema places `type` or `properties` beside `anyOf`, such as a nullable discriminated union.
- GitHub MCP tools connect correctly on first CLI startup after sign-in.
- `ask_user` forms keep custom "Other" answers separate across questions.
- MCP config loading keeps valid workspace servers when a sibling entry is invalid.
- Deleting old sessions succeeds when run directly in the CLI.
- Claude requests above attachment size limits now recover automatically before sending.
- Listing shells shows running shells first, so a background shell is no longer hidden behind a long list of finished ones.
- The view tool honors line ranges when providers send flattened `view_range` arguments.

## New in v1.0.88

Released: 2026-09-22

### OSC 777 Terminal Notifications

Copilot CLI can now send an optional OSC 777 terminal notification when a turn finishes, for direct sessions in **Ghostty** and **WezTerm**. See [Interactive Features — Progress Indicators](03-interactive-features.md#progress-indicators).

**Why it matters:** The terminal itself can surface a native notification when a long-running turn completes, instead of relying only on a terminal bell or watching the CLI.

### Sessions Tab: Confirm Before Dismissing a Row

Dismissing a row in the Sessions tab now takes pressing `x` then `x` again to confirm. A **local** session is permanently deleted, while a session backed by a server is only closed — its conversation is left intact on the server. The footer states which of the two the highlighted row will do, and shows no `x` hint for rows that can't be dismissed. See [Interactive Features — Switching Sessions](03-interactive-features.md#switching-sessions).

**Why it matters:** Prevents accidentally deleting a local session forever when you only meant to close a server-backed conversation, by making the two outcomes explicit before you confirm.

### `/allow-all` and Exact Path Approvals Survive Managed-Settings Failures

`/allow-all` is now preserved across a failed managed-settings refresh instead of being silently reset. The CLI also remembers exact session approvals for paths that don't exist yet, without granting their parent directory as a side effect — these exact grants are visible in `/list-dirs` and cleared by `/reset-allowed-tools`. See [Slash Commands — /allow-all](04-slash-commands.md#allow-all).

**Why it matters:** A transient settings-refresh failure no longer forces you to re-approve everything, and approving a not-yet-created path no longer silently widens access to its whole parent directory.

### Custom-Agent Reasoning Effort and Startup Reliability

A custom agent's `reasoning-effort` now applies as soon as the agent is selected, instead of only its model. An explicit `--reasoning-effort` flag still wins, and a level the selected model doesn't offer is reported and left unapplied. Custom-agent startup also now distinguishes a model-list load failure from a genuinely empty model catalog, preventing false "unavailable" warnings and silent deselection of a required agent. See [Advanced Features — Setting Reasoning Effort](08-advanced-features.md#setting-reasoning-effort-v1066).

**Why it matters:** High-stakes agents keep their intended reasoning effort reliably, and a flaky model-list fetch no longer causes a required custom agent to silently drop out of a session.

### `/fork` During Active Turns

Run `/fork` while a turn is still in progress to branch off work without waiting for it to finish. See [Slash Commands — /fork](04-slash-commands.md#fork-v1045).

**Why it matters:** Branch an experimental approach the moment you think of it, instead of waiting for the current turn to complete first.

### Notable Fixes

- Text selection now works in bottom-anchored dialogs, including the login device-code prompt.
- Freeform `ask_user` prompts insert a new line on `Enter`; submit with `Ctrl+Enter` or `Ctrl+S`.
- A sandboxed network denial caused by a proxy tunnel failure now shows bypass guidance.
- Deferred MCP tools whose registered name needed sanitizing or shortening are now listed under that name so tool search can find them; deferred tools with no resolvable server name are listed with the others instead of being left out.
- Prompt mode now warns when it stops waiting for background tasks, and explains how to change the timeout limit.
- Resuming sessions no longer stalls when MCP permission prompts are pending; MCP tools recover more reliably from transient listing, connection, and OAuth failures.
- Hook commands without an explicit `cwd` run in the project root again instead of the session's current directory.
- Enterprise managed settings now apply to ACP mode (`copilot --acp`), AHP-hosted sessions (`copilot --ahp-host`), and the published `--server` session.
- GitHub MCP scope escalation now uses the CLI OAuth app's registered `/callback` redirect URI.
- Agents from a plugin mounted with `--plugin-dir` now appear in server-mode sessions.
- Session and subagent start hooks combine successful `additionalContext` contributions within the hook-output limit.
- Cached MCP tools stay scoped to environment-resolved server addresses and headers.
- Session resume preserves pending conversation events when saving fails, and explains that retrying is safe.
- Namespaced custom skills and ignored skill directories are now supported during skill discovery.
- MCP and plugin views show server display names and plugin descriptions.
- Resuming large local sessions keeps transcript memory bounded.
- Copilot CLI prompts to update GitHub authorization when Connectors need reauthorization.
- Indexed search supports glob filtering, and `--files` listings have accurate `ripgrep`-fallback behavior.

---

## New in v1.0.87

Released: 2026-09-21

### Auto Routing Tier Startup Defaults and Organization Policy

The **Auto** model routing tier now supports user and managed startup defaults, along with a strict/user-overridable organization policy for the tier. See [Model Selection Strategy — Available Models Overview](22-models-and-costs.md#1-available-models-overview) and [Team Setup — Advanced: Organization-Level Setup](21-team-setup.md#8-advanced-organization-level-setup).

**Why it matters:** Enterprise admins can set an org-wide default for Auto routing while still choosing whether individual users may override it.

### Steering Prompts Combine and Recall

Consecutive steering prompts sent while the agent is busy, in the same mode, now combine into a single pending message instead of stacking up separately. Press `Up` in an empty chat input to take the pending message back for editing — including any pasted text and attachments — with a recall hint shown in the message. `Ctrl+C` now stops the running turn instead of removing pending prompts one at a time; `Ctrl+Q` queued prompts remain a separate list; `Ctrl+P` browses history without withdrawing prompts. Available for local sessions; commands and prompts already being processed can't be recalled. See [Interactive Features — Queued Messages](03-interactive-features.md#queued-messages).

**Why it matters:** Typing several follow-up thoughts while the agent works no longer clutters the pending-message queue, and you can pull back and edit what you typed instead of losing it.

### `worktreePathTemplate` Setting

A new `worktreePathTemplate` setting decides where `/worktree`, `/move`, `/new`, and `--worktree` create worktrees, for example `~/src/worktrees/{repo}/{branch}`. Supported placeholders are `{repoPath}`, `{repo}`, `{branch}`, and `{branchSlug}`. Leaving it unset keeps the current layout — a `<repo>.worktrees/` directory with slashes in the branch name flattened to dashes. See [.copilot Directory Guide — settings.json](15-copilot-directory.md#settingsjson).

**Why it matters:** Teams that keep worktrees in a shared location outside the repo (e.g. a dedicated worktrees drive) no longer have to move them manually after creation.

### Sandbox Proxies on Windows

Sandbox proxies now work on Windows, and a proxy configured with a username and password now works on every platform. See [Advanced Features — Security Best Practices](08-advanced-features.md#file-access-control).

### Notable Fixes

- Number-key selection in the question dialog now works for choices 10 and beyond.
- `/keep-alive` (and `/caffeinate`) no longer reports that sleep is prevented when the sleep inhibitor exits immediately on startup instead of acquiring the lock (e.g. no session bus on WSL/containers/headless) — it now reports the failure.
- Prompt mode exits successfully when a child task fails but the parent recovers.
- Resuming very large local sessions and continuing with new prompts is now reliable.
- `--yolo` stays enabled after startup policy checks for authenticated unmanaged sessions.
- An empty `strictKnownMarketplaces` allowlist now hides and blocks built-in plugin marketplaces, instead of leaving them reachable.
- Mouse-selected text is now visibly highlighted in the `/help` and `/mcp show` screens.
- A slow repository git-status check no longer leaves orphaned processes running and consuming memory — the CLI tears down the processes an internal git command started when it times out.
- MCP auth status warnings stay accurate during reconnects and startup refreshes.
- The pull request badge and GitHub status tabs remain available after auth or branch refreshes. See [GitHub Integration — Pull Requests Tab Merge Status](07-github-integration.md#pull-requests-tab-merge-status-v1066).
- A failing MCP server no longer removes other servers' tools.
- `copilot mcp list` and `copilot mcp get` now report the built-in `github-mcp-server` when you're signed in, instead of showing it only in the interactive `/mcp` view.
- MCP servers that advertise list-change capabilities but don't implement subscriptions now connect instead of failing.
- Extension permission handlers approve subagent tool requests without leaving duplicate CLI prompts.
- Secrets exported in the launching shell are no longer written to debug logs when a session is created or resumed.
- Managed plugin commands load organization marketplace policy with environment, GitHub CLI, broker, and persisted authentication.
- Session resume no longer hangs while reconnecting MCP servers.
- Per-server MCP slow-connection warning thresholds are now configurable with `slowConnectionThresholdMs`.
- Execution subagents in timeline entries now show live elapsed time.
- The rubber-duck agent is now enabled for every model family, including low-cost-tier session models. See [Slash Commands — /rubber-duck](04-slash-commands.md#rubber-duck-v1049).
- Reduced allocation overhead when repainting blank terminal areas.

---

## New in v1.0.86

Released: 2026-09-17

### Custom Agents Can Opt Into Repository Instruction Files

Custom agents can now set `include-custom-instructions: true` in their frontmatter to load repository instruction files (`AGENTS.md`, `.github/copilot-instructions.md`, `CLAUDE.md`) instead of relying only on their own agent instructions. See [Advanced Features — Creating Custom Agents](08-advanced-features.md#creating-custom-agents).

**Why it matters:** Lets a specialized custom agent still follow your team's shared coding standards and conventions instead of ignoring them.

### Plugins and Skills Survive Session Resume

Resuming an active session without plugin-directory, discovery, or working-directory overrides now preserves marketplace plugins and skills after reload — a configuration read or validation failure no longer discards active plugins. Missing-file and intentional-removal behavior is unchanged. See [Advanced Features — Session Persistence](08-advanced-features.md#resuming-sessions).

### `/sandbox policy` Reports Accurate Local-Network Access

`/sandbox policy` now reports local-network access using your actual configured setting instead of a stale value. See [Advanced Features — Security Best Practices](08-advanced-features.md#file-access-control).

### Autopilot Stops After Accepted Task Completion

Autopilot now reliably stops after an accepted `task_complete` instead of continuing to run unexpectedly. See [Autopilot Mode — Stopping Autopilot](17-autopilot-mode.md#stopping-autopilot).

### Notable Fixes

- The status row now says it's waiting for background shells, instead of "Working", when a turn ends while an attached background shell (such as a dev server) is still running.
- Sessions resume even when transcript files contain recoverable corruption.
- Expanded reasoning text in the compact timeline is no longer dimmed, so it's as readable as the rest of the timeline.

---

## New in v1.0.85

Released: 2026-09-16

### Vim Mode for Everyone

**Vim mode** is now available to everyone. Turn it on with `/vim` or set `editorMode` to `vim` in `/settings` for modal (normal/insert) editing in the composer, with the current mode shown while you type. See [Slash Commands — /vim](04-slash-commands.md#vim-v1085).

**Why it matters:** If you're used to Vim keybindings, edit and navigate long prompts without reaching for arrow keys or the mouse.

### `/config` Sidebar Configuration Screen

A new `/config` command opens a persistent sidebar configuration screen inside the CLI, complementing the full-screen `/settings` dialog. See [Slash Commands — /config](04-slash-commands.md#config-v1085).

### Concise Transcript View

Set `transcriptView` to `"concise"` in `/settings` to group tool activity into expandable work summaries instead of showing every tool call inline. See [Interactive Features — Timeline Management](03-interactive-features.md#timeline-management).

**Why it matters:** Keeps long turns scannable instead of scrolling through every intermediate tool call.

### Sandbox Network Allow/Deny Rules

`/sandbox` gains Network host allow/deny rules that layer on top of your configured upstream proxy instead of replacing it, and managed (enterprise) sandbox sessions can now be disabled for the rest of the session directly from an approved bypass prompt. See [Advanced Features — Security Best Practices](08-advanced-features.md#file-access-control).

### Session and Memory Import

New `copilot session import` and `copilot memory import` shell commands import sessions and memory entries in a semantic JSONL interchange format. See [Advanced Features — Session and Memory Import](08-advanced-features.md#session-and-memory-import-v1085).

### Plugin/MCP/Skill CLI Command Overhaul

`enable` and `disable` are now built directly into `copilot plugin`, `copilot mcp`, and `copilot skill`, replacing `copilot plugins enable/disable --plugin|--mcp|--skill`. New `copilot instruction list` and `copilot lsp list` commands replace `copilot plugins list --kind instruction/lsp`. `--json` is now supported on `copilot plugin list`, `copilot plugin marketplace list`, and `copilot plugin marketplace browse`. See [Advanced Features — Plugin System](08-advanced-features.md#enabledisable-moved-onto-each-kinds-own-subcommand-v1085).

> ⚠️ **Breaking:** `copilot plugins install --skill` is replaced by `copilot skill add [--project]` — the `--scope` spelling is gone. The cross-kind `--kind`, `--scope`, `--mcp`, and `--skill` flags are removed from `copilot plugins`. `copilot plugins list --json` now emits a flat array of plugins instead of the old `{ plugins, errors }` object. `copilot plugins list` is now an alias of `copilot plugin list` and reports only plugins, no longer MCP servers, skills, instructions, or LSP servers.

### GPT-6 Astra

A new `gpt-6-astra` model is now available in `/model`. See [Models and Costs](22-models-and-costs.md#1-available-models-overview).

### Streamer Mode Masks Model Names

Streamer mode now masks internal model names in `/model`, the footer, and startup diagnostics, and toggling it no longer restarts model initialization.

### Notable Fixes

- Fixed the one-command sandbox bypass on Windows: approving a policy-blocked write escalation now runs the command instead of stopping after the retry.
- `--add-dir` rejects non-directory and inaccessible paths uniformly and aborts startup before session initialization.
- `--share=~/notes.md` now writes to your home directory instead of creating a folder named `~` in the current directory.
- MCP servers no longer fail to load when connected to a running IDE; MCP turns continue even if tool list refresh fails after a tool change.
- `copilot init` now removes the `.github` directory it created when the run exits without writing an instructions file.
- Large sessions resume without freezing the interface during context token counting.
- Command-line parsing moved from Commander to a Rust grammar; `copilot login --host` now works, and `--max-autopilot-continues` no longer accepts scientific notation.
- Shell completions are generated from the same grammar the CLI parses with, so `copilot <TAB>` offers root flags alongside subcommands.

---

## New in v1.0.83

Released: 2026-09-04

### Windows Taskbar Session Status

Running Copilot sessions now show in the **Windows 11 taskbar** with live hover status cards, so you can check progress without switching to the terminal window.

**Why it matters:** Keep track of a long-running autopilot or fleet task from anywhere in Windows, not just the terminal.

### MCP OAuth via Client ID Metadata Document (CIMD)

MCP OAuth sign-in now supports **Client ID Metadata Document (CIMD)** — a JSON document hosted at a URL that describes the OAuth client, for servers and identity providers that require dynamic client registration instead of a pre-registered client ID/secret. See [Advanced Features — MCP](08-advanced-features.md#client-id-metadata-document-cimd-support-for-oauth-v1083).

**Why it matters:** Lets `/mcp auth` sign in to MCP servers that only support CIMD-based registration, without manual setup.

### Custom Agent Fallback Model Lists

A custom agent's `model` frontmatter field can now list **several models**, tried in order until one is available to you, and `model-policy: required` keeps in-session model changes restricted to that list. See [Advanced Features — Fallback Model Lists](08-advanced-features.md#fallback-model-lists-v1083).

**Why it matters:** Keeps an agent running even if your top-choice model is temporarily unavailable, without failing the turn.

### `claude-fable-5.1` Model

A new `claude-fable-5.1` model joins the Claude Fable family. Retired Claude and Gemini models are also removed from `/model` picker results. See [Models and Costs](22-models-and-costs.md#1-available-models-overview).

### Sessions Sidebar Sorting

The split Sessions sidebar gains **Recent**, **Created**, **Name**, and classic **None** sort orders, with your selected order saved across restarts. See [Interactive Features — Switching Sessions](03-interactive-features.md#switching-sessions).

### `forceLoginOrgs` Managed Setting

Enterprise admins can pin `copilot login` to a set of approved GitHub organizations with the new `forceLoginOrgs` managed setting. See [Team Setup — Restricting Sign-In to Approved Organizations](21-team-setup.md#restricting-sign-in-to-approved-organizations-v1083).

**Why it matters:** Keeps CLI usage tied to org-managed billing, policy, and audit trails instead of a personal account.

### Sandbox Network and Auth Hardening

⚠️ **Breaking:** On macOS and Linux, sandboxed commands can no longer reach services running on your machine — on macOS this also blocks a server the sandboxed command itself starts on `127.0.0.1`, so local test suites that bind a port will fail until you turn on **Allow local network** in `/sandbox`. Linux sandboxing now additionally requires `slirp4netns`, `nsenter`, `iptables`, `ip6tables`, `iptables-restore`, and `ip6tables-restore` on `PATH`, and Linux sandbox proxy mode now restricts network egress to the configured proxy. Sandboxed `gh` commands authenticate as the repository's configured account instead of the Copilot CLI login, sandboxed file tools read the same developer-tool paths as sandboxed shell commands (opt out via `sandbox.allowDevToolAccess: false`), and automatic HTTPS proxy mTLS client certificates are now supported for model and web requests. `/sandbox policy` groups path grants by source and shows detected developer tools. See [Advanced Features — Security Best Practices](08-advanced-features.md).

**Why it matters:** Closes a gap where a sandboxed process could reach other services on your machine, but requires installing a few extra Linux packages and re-enabling local network access for tests that bind ports.

### MCP, Plugin, and Autopilot Fixes

- `/mcp config` and MCP add/edit/authenticate forms open in the plugins dashboard instead of a separate MCP manager, so closing a form returns you to the server list.
- MCP tools remain callable after an MCP server restarts, and MCP servers configured by your agent stay available across built-in sub-agent turns.
- Enterprise-denied MCP servers can no longer start before the managed allow/deny policy resolves.
- MCP servers from a plugin are no longer labelled "User" in the dashboard; bundled-plugin servers show as built-in and name their plugin.
- `/plugin` and plugin list commands now also show bundled built-in plugins.
- A relative `--add-dir` or `--plugin-dir` path resolves against the session's working directory under `--resume=<id>` and `--worktree`, and after `-C` is applied. See [Slash Commands — /add-dir](04-slash-commands.md#add-dir-directory).
- Exporting a resumed session with `--share`/`--share-gist` writes the whole transcript, not just the latest run. See [Slash Commands — /share](04-slash-commands.md#share-export-filegisthtml-path).
- A follow-up prompt typed while autopilot is running no longer disappears from the timeline; the collapsed autopilot goal panel reads as a single-line pinned prompt. See [Autopilot Mode](17-autopilot-mode.md#stopping-autopilot).
- The `herdr` terminal multiplexer is correctly detected instead of being mistaken for `tmux`. The newest line of output stays visible above the input box instead of hiding behind it.
- CLI starts without the interrupted-session restore prompt by default.
- Stopping a timed-out shell command lets queued messages run and returns the session to idle.
- Kerberos proxy authentication reconnects after a `Connection: close` challenge response.

---

## New in v1.0.82

Released: 2026-08-29

A small bug-fix release with no new commands or settings.

### Notable fixes

- **Fixed:** Typing a message while `/worktree` or `/move` is preparing the new worktree no longer breaks the switch into it.
- **Fixed:** `Ctrl+E` re-expands the plan approval card to show the full plan again after it collapses.
- **Improved:** Authentication failures now show the specific error (such as `401 Bad credentials`) instead of only the `/login` prompt.

---

## New in v1.0.81

Released: 2026-08-27

### Plugins Dashboard Open to Everyone

The plugins dashboard is now available to all users through `/plugin`, bare `/mcp`, and `/skills`. The `PLUGINS_DASHBOARD` environment variable opt-out and the legacy skills picker it kept alive have been removed, so these commands always open the dashboard (`/mcp config` still opens the dedicated MCP wizard). See [Slash Commands — /plugin](04-slash-commands.md#plugin-subcommand).

**Why it matters:** One consistent dashboard experience for managing plugins, MCP servers, and skills, with less config to maintain.

### New `copilot app` Command

`copilot app` opens the GitHub Copilot app in the current directory, complementing the existing `/app` slash command. See [Slash Commands — /app](04-slash-commands.md#app-v1062).

**Why it matters:** Jump to the desktop app for the current project directly from the shell, without starting an interactive session first.

### `/plugin` Flags Outdated Plugins and Marketplaces

`/plugin` now flags installed plugins and marketplaces that have a newer version upstream, and offers an **Update** action to pull it. See [Slash Commands — /plugin](04-slash-commands.md#plugin-subcommand).

**Why it matters:** No more manually checking whether a plugin or marketplace is stale — the dashboard tells you and lets you update in place.

### `defaultMode` and `defaultPermissionMode` Settings

New `defaultMode` and `defaultPermissionMode` settings choose the startup mode and approval behavior for new interactive sessions. See [The ~/.copilot Directory — settings.json](15-copilot-directory.md#settingsjson).

**Why it matters:** Standardize how new sessions start (e.g., always launch in plan mode, or with a specific permission posture) without setting flags every time.

### `--with-token` for `copilot login`

`copilot login --with-token` reads an auth token from stdin instead of requiring an interactive browser or device-code flow. See [Getting Started — Authentication](01-getting-started.md#authentication).

**Why it matters:** Simplifies scripted and CI logins by piping a token straight into the command.

### Gemini 3.7 Flash and Grok 4.6 `xhigh` Reasoning Effort

Gemini 3.7 Flash joins the model picker, and Grok 4.6 now supports the `xhigh` reasoning effort level. See [Model Selection Strategy](22-models-and-costs.md).

**Why it matters:** More model and reasoning-depth choices for balancing speed, cost, and quality.

### Auto Mode Adapts Model Selection Mid-Conversation

Auto mode now adapts model selection as your task evolves during a conversation, instead of only choosing a model once at the start. See [Model Selection Strategy](22-models-and-costs.md).

**Why it matters:** `auto` stays well-matched to the task even as a conversation shifts from planning to implementation to cleanup.

### Session Restore After Crash or Restart

Startup now offers to restore sessions that were still open when their CLI process went away, so a crash or machine restart no longer means reopening each terminal by hand. Resuming large sessions is also faster, since recent history now loads and displays before older messages.

**Why it matters:** Less lost context and faster recovery after an unexpected interruption.

### Skills and Custom Agents Discovered from `--add-dir`

Skills and custom agents are now discovered from directories added with `--add-dir`, not just the default skill/agent locations. See [Skills System](14-skills-system.md).

**Why it matters:** Bring project- or repo-specific skills and agents into a session just by adding their directory, without installing them globally.

### Per-Agent Usage Metrics in `--usage-output-file`

The JSON written by `--usage-output-file` now includes per-agent usage metrics, in addition to the session totals. See [Cheat Sheet — Command-Line Flags](00-cheat-sheet.md#most-useful-command-line-flags).

**Why it matters:** Better cost attribution when a session spawns subagents or custom agents, for billing and CI dashboards.

### MCP 2026-07-28 Support

The CLI, SDK, IDE integration, and in-memory clients now support the MCP 2026-07-28 protocol revision.

**Why it matters:** Keeps Copilot CLI compatible with MCP servers built against the latest protocol spec.

### Windows: MCP Sign-In via OS Authentication Broker

On Windows, remote MCP servers protected by Microsoft Entra ID can now sign in through the OS authentication broker (WAM), usually with no prompt at all. Other platforms, `--device-code`, and machines without the broker library keep the existing browser flow.

**Why it matters:** Fewer interruptions when connecting to enterprise-protected MCP servers on Windows.

## New in v1.0.80

Released: 2026-08-14

### New `MAI-Code-1.1-Flash` Model

Microsoft's small-tier coding model, `MAI-Code-1.1-Flash`, is now available in the model picker. It adds native vision support and improved coding/core performance. See [Model Selection Strategy](22-models-and-costs.md).

**Why it matters:** Another fast, low-cost model option for quick tasks and bulk changes.

### `/plugin marketplace update [name]`

Refresh marketplace catalogs directly from inside an interactive session — omit `name` to refresh every configured marketplace, or pass one to refresh just that marketplace. See [Advanced Features — Plugin Marketplaces](08-advanced-features.md#plugin-marketplaces).

**Why it matters:** No need to drop to the shell just to pull the latest plugin listings.

### `extraKnownMarketplaces` `autoUpdate` Honored from Managed Settings

The `autoUpdate` field on an `extraKnownMarketplaces` entry (added in v1.0.79) is now also honored when set via managed (MDM/enterprise server) settings, not just user settings.

**Why it matters:** Administrators can enforce marketplace auto-updates fleet-wide instead of relying on each user's local config.

### `/autopilot`/`/goal` Objectives Without Experimental Mode

Setting an explicit objective with `/autopilot <objective>` or its `/goal <objective>` alias no longer requires experimental mode. Entering autopilot mode itself is still gated behind experimental mode. See [Autopilot Mode](17-autopilot-mode.md).

**Why it matters:** You can anchor a session to a goal without first flipping on experimental mode, reducing friction for a lightweight, common use case.

### New `--enable-mcp-server` and `--usage-output-file` Flags

`--enable-mcp-server <name>` re-enables, for the current run only, an MCP server that's disabled in your saved settings. `--usage-output-file <path>` writes final usage/cost metrics to a JSON file when the session ends. See [Cheat Sheet — Command-Line Flags](00-cheat-sheet.md#most-useful-command-line-flags).

**Why it matters:** Test a disabled server without editing settings, and capture usage data programmatically for CI dashboards or billing scripts.

### MCP Server Timeouts Now Apply to Tool Discovery

MCP server timeout settings now apply to tool discovery in addition to tool calls, with a 30-second default. See [Advanced Features — MCP Management Commands](08-advanced-features.md#mcp-management-commands).

**Why it matters:** A slow-starting MCP server has time to report its tools reliably instead of being dropped before it responds.

### Sandbox and `copilot init` Fixes

Sandboxed MCP servers launched with `npx` or `uvx` now get a writable Copilot-owned package cache, plus missing Windows toolchain and Playwright browser grants. Turning off `sandbox.allowDevToolAccess` now also withholds tool directories discovered on `PATH` and in toolchain environment variables. A `readonlyPaths` entry nested inside your working directory now correctly blocks writes from the built-in file tools. `copilot init` no longer silently drops `--sandbox`/`--no-sandbox`. When an enterprise policy requires the sandbox, `--no-sandbox` now explains that it was ignored instead of silently having no effect. See [Advanced Features — File Access Control](08-advanced-features.md#file-access-control).

**Why it matters:** Closes several gaps where sandbox settings didn't behave as documented, especially for dev-tool access and package manager caches.

### Open Plugin Spec Plugin Layout (BREAKING)

Open Plugin Spec plugins must now place `commands/`, `agents/`, `rules/`, `hooks/hooks.json`, `lsp.json`, and `extensions/` under a `com.github.copilot/` subdirectory — they are no longer read from the plugin root. A plugin that still has any of these at the root now reports the file and where to move it instead of silently losing that component. See [Advanced Features — Open Plugin Spec v1 Support](08-advanced-features.md#open-plugin-spec-v1-support-v1074).

**Why it matters:** Plugin authors need to move these files/directories under `com.github.copilot/` or the CLI will stop picking them up.

### `/settings` Problems Tab

Unknown and ineffective settings keys are now moved into an actionable **Problems** tab within `/settings`, instead of being silently ignored, and retired CLI-owned keys are cleaned up automatically. See [Slash Commands — /settings](04-slash-commands.md#settings-v1061).

**Why it matters:** Surfaces typos or stale config keys that were previously silent no-ops.

## New in v1.0.79

Released: 2026-08-10

### `/worktree new` Replaces Experimental `/new-worktree`

The experimental `/new-worktree` command introduced in v1.0.78 is now `/worktree new` — a subcommand of `/worktree` rather than a separate top-level command. It still creates a new git worktree and starts a fresh conversation in it, leaving your current conversation and working directory untouched. See [Slash Commands — /worktree new](04-slash-commands.md#worktree-new-v1079-replaces-experimental-new-worktree).

**Why it matters:** Consolidates worktree creation under one command family instead of two separate commands with overlapping purposes.

### `worktreeBaseRef` Setting and New Default of HEAD

A new `worktreeBaseRef` setting controls whether `/worktree`, `/worktree new`, and `--worktree` start from `HEAD` or the remote default branch. All three now default to `HEAD`; previously `--worktree` started from the remote default branch. See [.copilot Directory Guide — settings.json](15-copilot-directory.md#settingsjson).

**Why it matters:** Worktrees now consistently branch off your current checkout by default instead of silently rebasing onto the remote default branch.

### Model Picker Grouping and `kimi-k3`

The model picker now groups models into **Recent**, **Recommended**, **New**, and other sections, with `Shift+Tab` cycling between grouping views. The `kimi-k3` model is now available. See [Slash Commands — /model](04-slash-commands.md#model-model) and [Model Selection Strategy](22-models-and-costs.md).

**Why it matters:** Makes it faster to find the model you actually want in a long, growing list instead of scrolling through every available model.

### `/model` Is Session-Scoped by Default

`/model` changes now apply only to the current session by default; use `/config model` to set the default model for future sessions instead.

**Why it matters:** Reduces accidental global model changes from a quick per-session switch.

### Combine `--plan` with `--mode autopilot`

Pass both flags together to plan a task first, then implement the plan automatically without waiting for approval to enter autopilot. See [Plan Mode — Method 4](09-plan-mode.md#method-4-combine---plan-with---mode-autopilot-v1079).

**Why it matters:** Lets non-interactive runs plan and then execute unattended in a single command instead of two separate steps.

### `/app` Opens the Current Session

The `/app` command now opens the current session in the GitHub Copilot desktop app instead of landing on Home with the wrong folder selected (requires GitHub Copilot app 1.1.3 or later). See [Slash Commands — /app](04-slash-commands.md#app-v1062).

**Why it matters:** Jumping to the desktop app now lands you exactly where you were working, instead of requiring manual navigation.

### Sandbox Auth Settings Renamed (BREAKING)

The `/sandbox` configuration dialog groups git, `gh`, and (on macOS) keychain settings under a new **Auth** tab, and the settings keys move from `sandbox.gitAuth`/`sandbox.ghAuth` to `sandbox.auth.git`/`sandbox.auth.gh`. There is no migration — old keys are silently ignored in settings files, and SDK requests that still send them are rejected as invalid. See [Advanced Features — File Access Control](08-advanced-features.md#file-access-control).

**Why it matters:** If you set these keys via `settings.json` or a managed/MDM policy, you must rename them after upgrading or your sandbox auth configuration will silently stop applying.

### `allowDevToolCaches` Renamed to `allowDevToolAccess` (BREAKING)

The sandbox setting `allowDevToolCaches` is renamed `allowDevToolAccess`, since it grants dev-tool config and registries too, not just caches. The old key is no longer read and is ignored silently, so an existing `false` opt-out reverts to the default (on).

**Why it matters:** Anyone who disabled dev-tool sandbox access via the old key needs to rename it to keep that restriction in effect — otherwise it silently re-enables.

### `/sandbox policy` Command

`/sandbox policy` shows effective sandbox paths, denials, and network access.

**Why it matters:** Gives you a single view to audit exactly what the sandbox currently allows and blocks, instead of piecing it together from multiple settings.

### Queue Prompts, Shell Commands, and Slash Commands Together

Local sessions can now queue prompts, shell commands, and supported slash commands together, running them in order after the current task finishes.

**Why it matters:** Lets you line up a mixed sequence of follow-up work — chat instructions, `!` shell commands, and slash commands — without waiting for each one to finish before queuing the next.

### Plugin Marketplace Auto-Update

Set `"autoUpdate": true` on an `extraKnownMarketplaces` entry to auto-update that marketplace's plugins at session start, matching the first-party plugin auto-update introduced in v1.0.78. See [Advanced Features — Plugin Marketplaces](08-advanced-features.md#plugin-marketplaces).

**Why it matters:** Extends the "always current" plugin behavior to third-party marketplaces, not just first-party ones.

## New in v1.0.78

Released: 2026-08-03

### Timeline Tool Call Duration Headers

Timeline headers now show how long each tool call took, right-aligned and ticking live while the call runs, for calls of at least 5 seconds. This is on by default; disable it with `/settings showToolDurations`.

**Why it matters:** Makes it obvious when a slow-running tool call is still in progress versus stalled, without needing to check logs.

### `/new-worktree` Command (Experimental)

The new experimental `/new-worktree` command creates a new git worktree and starts a **fresh conversation** in it, unlike `/worktree`, which switches the current conversation's working directory into the new worktree. See [Slash Commands — /new-worktree](04-slash-commands.md#new-worktree-experimental-v1078).

**Why it matters:** Lets you branch off into an isolated worktree and conversation to explore an idea without disturbing your current session's history or working directory.

### `/permissions` Command

A new `/permissions` command lets you switch between approval modes directly, instead of only reaching for `/allow-all`, `--allow-tool`/`--deny-tool` flags, or the permissions prompt shown during a tool call. See [Slash Commands — /permissions](04-slash-commands.md#permissions-v1078).

**Why it matters:** Gives you one command to change how much Copilot CLI can do without asking, instead of hunting across several commands and flags.

### Browser-Based Login Extended to Local Desktop Subprocesses Without a TTY

The browser-based (web) OAuth login default introduced in v1.0.77 now also applies to local desktop subprocesses that don't have a TTY, including IDE integrations — they open the browser flow instead of falling back to a device code. Remote and headless environments continue to default to device code. See [Getting Started — Authentication](01-getting-started.md#authentication).

**Why it matters:** IDE-embedded and other subprocess-launched sessions on your own machine get the same streamlined sign-in as the interactive terminal, instead of an unnecessary device-code step.

### `/rewind` Skips Files Copilot Didn't Write Last

Building on the v1.0.63 experimental improvements, `/rewind` now also skips restoring any file whose contents no longer match what Copilot last wrote — for example, if you've since edited that file yourself. It continues to restore only the files Copilot changed and offers the **Conversation only** vs **Conversation + files** choice.

**Why it matters:** Reduces the risk of `/rewind` clobbering your own edits to a file that Copilot also touched earlier in the conversation.

### First-Party Plugins Auto-Update

First-party plugins now automatically update to their latest version at session start, so you get fixes and improvements without running `/plugin update` manually.

**Why it matters:** Keeps built-in plugin functionality current without extra maintenance steps.

### Interactive Shell Shortcut Launches on Enter

The `$` interactive shell shortcut now launches on `Enter` and shows an inline hint while it's armed, making it clearer when the shortcut is about to trigger. See [Interactive Features — Direct Shell Execution](03-interactive-features.md#direct-shell-execution-with-).

**Why it matters:** Reduces accidental or unclear shell-shortcut activation by surfacing the armed state before you commit to it.

## New in v1.0.77

Released: 2026-07-30

### Unconditional Autopilot Approval Disables Sandbox When Bypass Is Allowed

When you choose "Enable all permissions" for autopilot mode (or run with `--allow-all`) and your sandbox policy allows bypass, the sandbox is now automatically disabled for the rest of the current session instead of staying enforced alongside blanket tool approval. See [Autopilot Mode — Permissions Prompt](17-autopilot-mode.md#permissions-prompt).

**Why it matters:** Removes a confusing double gate where you'd already granted full tool access but the sandbox could still silently restrict what autopilot could do.

### `Ctrl+G` Edits `ask_user` Freeform Answers

Pressing `Ctrl+G` while answering a freeform `ask_user` question now opens your `$EDITOR` to compose the answer, without closing the prompt. See [Interactive Features — Keyboard Shortcuts](03-interactive-features.md#keyboard-shortcuts).

**Why it matters:** Lets you draft longer or multi-line answers to agent questions in your preferred editor instead of a single input line.

### Browser-Based (Web) OAuth Login by Default

`copilot login` (and the interactive `/login` command) now default to a browser-based OAuth flow on local interactive terminals, opening your browser directly to complete sign-in. Device code login remains the default on remote or headless terminals (e.g., SSH sessions without browser access). Use `--web-flow` or `--device-code` to force a specific mode, or choose one from the interactive `/login` command. See [Getting Started — Authentication](01-getting-started.md#authentication) and [Slash Commands — /login](04-slash-commands.md#login).

**Why it matters:** Skips the device-code copy/paste step for the common case of running Copilot CLI on your own machine, while keeping device code available for remote and headless environments.

### Managed Sandbox Policy via Native MDM Settings

Enterprise administrators can now enforce the managed sandbox policy through native macOS and Windows MDM (Mobile Device Management) settings, in addition to existing managed-settings mechanisms. See [Team Setup — Enforcing a Managed Sandbox Floor](21-team-setup.md#enforcing-a-managed-sandbox-floor-v1076).

**Why it matters:** Lets IT teams roll out and audit the sandbox floor using the same MDM tooling they already use to manage other endpoint policies.

### Reasoning Effort Can Be Omitted

Reasoning effort is no longer required when configuring a model — you can leave it unset so the server selects the default effort level for that model. See [Model Selection Strategy](22-models-and-costs.md).

**Why it matters:** Simplifies model configuration when you don't have a strong preference and want Copilot CLI to pick a sensible default automatically.

## New in v1.0.76

Released: 2026-07-30

### Plugin Enable/Disable Extended to Instructions, Agents, LSP Servers, and Hooks

`/plugins` enable/disable controls now cover custom instructions, custom agents, LSP servers, and hooks, in addition to plugins, MCP servers, and skills. See [Advanced Features — Plugin System](08-advanced-features.md#plugin-system).

**Why it matters:** One consistent way to temporarily turn off any extension type without uninstalling it.

### Grok 4.5 Model Support

Copilot CLI adds support for `grok-4.5` in the `/model` picker. See [Model Selection Strategy](22-models-and-costs.md).

### Autopilot Stays Selected After `task_complete` by Default

The default behavior flips: autopilot mode now stays selected after a task completes, instead of automatically returning to interactive mode. Set `"stayInAutopilot": false` in `~/.copilot/settings.json` to restore the previous behavior. See [Autopilot Mode](17-autopilot-mode.md).

### Resuming a Session Restores Its Mode

`/resume` now restores whichever mode a session was in — autopilot or Plan Mode — instead of reverting to interactive mode, so the autopilot-only `task_complete` tool stays available and the mode matches the session you left. See [Autopilot Mode](17-autopilot-mode.md) and [Plan Mode](09-plan-mode.md).

### Enterprise Sandbox Floor Enforcement

Enterprise administrators can enforce a restrictive sandbox floor: managed settings tighten (but never loosen) a user's sandbox policy, and the `/sandbox` dialog surfaces the org-configured managed values with locked fields and managed filesystem paths. See [Team Setup — Security Configuration](21-team-setup.md#7-security-configuration-for-teams).

### Experimental Sessions Sidebar for Concurrent Sessions

A new Sessions sidebar for managing multiple concurrent sessions — switch between them, spawn new ones, and see their status at a glance — is available. Turn it on with `/experimental on`. See [Interactive Features — Session Management](03-interactive-features.md#session-management).

### `/limits predict`

`/limits predict` suggests a session AI-credit limit based on similar past sessions. See [Slash Commands — /limits](04-slash-commands.md).

### Notable Fixes and Improvements

- Sandbox denied paths are now enforced for relative and symlinked entries on macOS and Linux
- Unsent prompt text stays with the session it was typed for instead of following you to the session you switch to
- URL permission prompts keep their sandbox-bypass warning and the model's reason when a host integration rebuilds the prompt
- `/diff` scrolls and syntax-highlights large multi-file diffs faster
- Split-view sidebar: hover-to-focus is off by default (`sidebar.hoverFocus`), the active session card is accented by default (`sidebar.accentActiveSession`)
- `web_fetch` now follows HTTP redirects, asking permission when the redirect target is on a different origin, and routes through the configured sandbox proxy
- A directable queue manager lets you reorder, edit, remove, repeat, and immediately send queued messages
- Sessions no longer fail every turn with "Holder terminated during creation" after a subagent finishes
- Startup tips only suggest `/init` in repositories without existing Copilot instructions
- Hook output is bounded at 10 MiB per invocation, and malformed hook return values (e.g., non-string `modifiedPrompt`) no longer corrupt the session
- The `/instructions` picker now respects `--no-custom-instructions`
- Changing the `mouse` setting mid-session now takes effect immediately
- MCP tools load faster from definition-scoped snapshots, with cache opt-outs
- Queued mid-turn `/model` changes now apply after the current response finishes

## New in v1.0.75

Released: 2026-07-24

### Claude Opus 5 Support

Copilot CLI adds support for `claude-opus-5`, the newest model in the Opus family, available in the `/model` picker.

**Why it matters:** A newer top-tier Opus option for the most demanding reasoning, architecture, and coding tasks. See [Model Selection Strategy](22-models-and-costs.md).

## New in v1.0.74

Released: 2026-07-23

### `/model plan` — Choose a Model for Plan Mode

`/model plan` (also `/model --plan`) sets a model to use only while you're in Plan Mode. Pass a model id to set it, `off` to clear the override, or no argument to open the picker. The override applies only during Plan Mode and reverts to your regular session model as soon as you leave it.

```
> /model plan claude-opus-4.8
> /model --plan gpt-5.6
> /model plan off
> /model plan
```

**Why it matters:** Use a stronger (or cheaper) model specifically for drafting plans without changing your model for the rest of the session. See [Plan Mode](09-plan-mode.md#plan-mode-model-override-v1074).

### Plan Mode Allows Session-Folder Planning Artifacts

Plan Mode still hard-blocks file mutations everywhere in the workspace, but now makes an exception for planning artifacts written inside the session folder (e.g., `~/.copilot/session-state/<id>/plan.md`) so the agent can save its own planning notes without leaving Plan Mode.

**Why it matters:** Plans can persist scratch notes and drafts to the session folder while drafting, without weakening the read-only guarantee for the rest of your workspace. See [Plan Mode — Read-Only for Built-in Tools](09-plan-mode.md#plan-mode-is-read-only-for-built-in-tools-v1071).

### Open Plugin Spec v1 Support

Copilot CLI can now load plugins defined with the Open Plugin Spec v1 manifest format, alongside `mcp.json`-based configuration. This broadens which third-party and community plugins can be installed without a Copilot-specific manifest.

**Why it matters:** Plugins built to the open, cross-tool spec work with Copilot CLI out of the box. See [Advanced Features — Plugin System](08-advanced-features.md#plugin-system).

### Newest Gemini Model

`gemini-3.6-flash` is now available as a supported model.

**Why it matters:** A newer, faster Gemini option for lightweight tasks. See [Model Selection Strategy](22-models-and-costs.md).

### Notable Fixes and Improvements

- `/mcp add` and `/mcp edit` preserve `=` characters in environment variable values (e.g. base64 padding), so secrets and tokens are stored correctly.
- Typing `?` while the `/search` bar is open enters it as text instead of opening quick help.
- IDE integration reconnects reliably when the CLI reloads MCP servers or changes directory.
- Multi-turn subagent timelines show every prompt and response in the correct order after reopening `/tasks`, and identify whether each message came from the main agent or another subagent.
- A first-run splash now lets you opt into the default sandbox.
- The `$` interactive shell shortcut now opens a shell even while the agent is working.
- The skill `disable-model-invocation` flag is now fully honored, preventing the model from auto-invoking a skill marked with it.
- Steering interrupts shell output waits without stopping the running command.
- Resume search now matches session titles even when whitespace differs.
- Oversized tool-result images are downscaled so CAPI Responses requests continue instead of failing.
- Remote session uploads stop retrying permanent Mission Control 400/404 responses.
- `/settings` footer shows a `Tab` hint for switching scope tabs.
- Session dialogs no longer leak into another session when multiplexing; eligible pickers reopen when you switch back.
- A warning is shown when a participating language server reports a different symbol than the one requested.

---

## New in v1.0.73

Released: 2026-07-21

### Relative Links in Custom Agent Instructions Now Resolve Correctly

Relative links inside a custom agent's instructions are resolved from the location of the agent file itself, instead of the session's working directory.

**Why it matters:** Custom agent files that link to sibling docs (e.g. `../docs/style-guide.md`) now work regardless of which directory you launch the session from. See [Advanced Features — Creating Custom Agents](08-advanced-features.md#creating-custom-agents).

### Notable Fixes

- Anthropic subagents continue working correctly when additional directories are configured with `/add-dir`.

---

## New in v1.0.72

Released: 2026-07-20

### `/plugins` Gains Full Parity Across Plugins, MCP Servers, and Skills

`/plugins` (and the `copilot plugins` CLI) adds `update` and `uninstall` verbs, and `enable`, `disable`, and `remove` now accept `--plugin`, `--mcp`, or `--skill` flags (or a positional kind) so a single set of subcommands can target plugins, MCP servers, or skills. You can now also install skills directly:

```bash
copilot plugins install --skill <file-path-or-url-or-directory>
copilot plugins install --skill ./my-skill.skill.md --scope project
copilot plugins remove --skill my-skill
```

**Why it matters:** One consistent management surface for plugins, MCP servers, and skills instead of separate commands for each. See [Slash Commands — `/plugin`](04-slash-commands.md#plugin-subcommand) and [Advanced Features — Plugin System](08-advanced-features.md#plugin-system).

### `/model --session` (`-s`)

Add `--session` (or `-s`) to `/model` to change the model, reasoning effort, or context window for just the current session, leaving your global default untouched.

```
> /model claude-opus-4.8 --session
> /model gpt-5.6 -s
```

**Why it matters:** Try a different model for one task without permanently switching your default. See [Slash Commands — `/model`](04-slash-commands.md#model-model).

### `$` Interactive Shell Shortcut

Typing `$` at the prompt opens an interactive shell in the current session directory. It's opt-in — enable it with `/settings shellShortcut on` (off by default).

```
> /settings shellShortcut on
$
```

**Why it matters:** Quick access to a real shell without leaving the CLI session, for anything that doesn't fit a one-off `!command`. See [Interactive Features — Direct Shell Execution](03-interactive-features.md#direct-shell-execution-with-).

### Sessions Sidebar Is Keyboard and Mouse Navigable

The Sessions sidebar can now be driven from the keyboard as well as the mouse: arrow keys open, focus, and move the selection; `Enter` or a click switches to a session; `n` spawns a new session; pressing `x` twice closes one. `/settings` can disable the sidebar or stop it from restoring remembered sessions.

**Why it matters:** Manage sessions without reaching for the mouse. See [Interactive Features — Switching Sessions](03-interactive-features.md#switching-sessions).

### Sandbox: Opt-In Git/GH Auth, macOS Keychain Off by Default

The OS-level shell sandbox now supports opt-in git and `gh` authentication inside the sandbox. Sandboxed macOS keychain access now defaults to **off** for tighter isolation — re-enable it via `/sandbox` if a command needs it. Toggling the sandbox now restarts only local MCP servers, leaving remote servers connected.

**Why it matters:** Tighter default isolation with an explicit opt-in path for the git/gh auth flows that commonly need sandbox access. See [Advanced Features — Security Best Practices](08-advanced-features.md#security-best-practices).

### Multi-Turn Subagents Always Enabled

Multi-turn subagents are now always on — you can send follow-up messages to a running sub-agent instead of only reading its final result.

**Why it matters:** Iterate with a delegated sub-agent the same way you would in the main conversation. See [Advanced Features — Custom Agents](08-advanced-features.md#custom-agents).

### `copilot skill list` Strips Terminal Control Characters

`copilot skill list` now strips terminal control characters from skill names and descriptions, so a crafted skill can no longer inject ANSI escape sequences into the listing output.

**Why it matters:** Closes a potential terminal-injection vector when listing untrusted or third-party skills. See [Skills System — Managing Skills](14-skills-system.md#managing-skills).

### Notable Improvements

- An `agentStop` hook that always blocks no longer loops indefinitely: the CLI ends the turn after 8 consecutive blocks, and `agentStop` hooks now receive a `stop_hook_active` flag so they can detect a forced continuation and self-limit.
- Lifecycle and subagent hook commands now run in the current session directory after `/cd`.
- `/mcp delete` now stops the MCP server's running background process.
- Command approvals no longer carry over to another repository after switching with `/cd`.
- The GitHub tab's "Open in web" action now reliably launches your browser on Windows.
- Pasted prompt content is preserved when changing models through `Ctrl+X` → `/model`.
- Corrected the added-line count shown when creating a file so files ending in a trailing newline no longer report one extra line.
- `/worktree` and `/move` no longer fail to create a worktree for an auto-generated branch name when many similarly-named branches or a leftover worktree directory already exist.
- A new `renderHexColors` setting (on by default) toggles inline hex-color swatches (e.g. `#FF0000`).
- Tool search is enabled for Claude Haiku 4.5+.
- SSO is now required for remote control when managed settings demand it; secret values are masked in `/settings show` output.
- Nested Markdown lists render correctly in buffered output (`-p --stream off` and detail screens).
- Emoji shortcodes like `:tada:` no longer render with a spurious trailing space in printed and PR/issue/gist output.
- Scheduled prompts are delivered as steering messages when the agent is busy.

---

## New in v1.0.71

Released: 2026-07-16

### `/worktree` and `/move` Are Now Separate Commands

`/move` was previously a direct alias for `/worktree`. They now behave differently: `/worktree` creates a new git worktree and leaves your uncommitted changes behind in the original checkout, while `/move` creates a new worktree **and** carries your uncommitted changes into it.

```
> /worktree new-branch-name   # New worktree, uncommitted changes stay behind
> /move my-experiment         # New worktree, uncommitted changes come with you
```

**Why it matters:** This is a **breaking behavior change** — if you relied on `/move` (or `/worktree`) always bringing your in-progress work along, double-check which command you're using. See [Slash Commands — `/worktree` and `/move`](04-slash-commands.md#worktree-branch-and-move-branch-v1061) for details.

### Plan Mode Hard-Blocks Workspace-Modifying Tool Calls

Plan mode now blocks built-in tool calls that would modify the workspace — the agent can no longer edit files or run mutating shell commands while planning. Built-in mutating actions (like opening a pull request) are blocked; MCP and external tools are still allowed.

**Why it matters:** Guarantees Plan Mode stays read-only with respect to built-in tools, so a plan can be reviewed with confidence that nothing was changed while it was drafted. See [Plan Mode](09-plan-mode.md#plan-mode-is-read-only-for-built-in-tools-v1071).

### `/voice devices`

`/voice` gains a `devices` subcommand to choose and persist which microphone is used for voice mode.

```
> /voice devices
```

**Why it matters:** Useful on machines with multiple audio inputs — pick the right mic once instead of relying on the OS default every session.

### `plugins marketplace` CLI Subcommands

New `copilot plugins marketplace` subcommands let you list, add, remove, browse, and update plugin marketplaces directly from the shell.

```bash
copilot plugins marketplace list
copilot plugins marketplace add <url>
copilot plugins marketplace remove <name>
copilot plugins marketplace browse
copilot plugins marketplace update
```

**Why it matters:** Manage plugin sources without launching an interactive session — handy for scripting or CI setup. See [Advanced Features — Plugin System](08-advanced-features.md#plugins-marketplace-cli-subcommands-v1071).

### Lower Default Sub-Agent Nesting Depth

The default maximum sub-agent nesting depth is now 4 (down from 6) to curb runaway recursive sub-agent delegation. Usage-based billing users can still raise `subagents.maxDepth` up to 128.

**Why it matters:** Reduces the risk of runaway agent trees by default while keeping the limit configurable for teams that need deeper delegation. See [Fleet Mode — Sub-Agent Depth and Concurrency Limits](08-advanced-features.md#sub-agent-depth-and-concurrency-limits-v1022).

### `copilot skill list` Marks Disabled Skills

`copilot skill list` and its JSON output now mark disabled skills, matching the in-app `/skills list` picker.

**Why it matters:** Quickly spot disabled skills from the shell without opening an interactive session. See [Skills System](14-skills-system.md#managing-skills).

### Persisted GitHub MCP Toolset Configuration

GitHub MCP toolset and tool selections (`githubMcpToolsets`, `githubMcpTools`, and related settings) now persist via `settings.json` instead of being session-only.

**Why it matters:** Your GitHub MCP tool configuration survives restarts instead of needing to be reapplied each session.

### Repo and Repo (Local) Scope Tabs in `/settings`

The `/settings` dashboard now has dedicated **Repo** and **Repo (local)** tabs, complementing the `--repo`/`--local` flags introduced in v1.0.70.

**Why it matters:** Browse and edit repo-scoped settings visually instead of only through command-line flags.

### Notable Improvements

- `copilot -p --autopilot` no longer hangs when a background shell or agent outlives the turn; it now honors `COPILOT_TASK_WAIT_TIMEOUT_SECONDS` the same way plain `-p` does.
- Reopening the `/subagents` model picker keeps each agent's reasoning effort and context tier.
- Memory context refreshes after 30 minutes in long-lived sessions.
- MCP tool lists stay up to date when servers change.
- No more leaked long-running background git processes after exit.
- A configurable maximum for `Ctrl+R` command history.
- An invalid `settings.json` now shows a warning identifying the offending value on startup instead of silently ignoring your settings.
- `/terminal-setup` no longer skips setup on terminals without real kitty keyboard support.
- Canvas support in the CLI for extension-driven interactions.
- The sandbox filesystem policy is now enforced on LSP file reads and rename edits.
- `/chronicle` cost-tips gets richer cost profiles, including local and cloud cost profiles.
- Standalone hex colors are highlighted inline in Markdown.
- Sidebar sessions persist across restarts.
- Switching to autopilot mid-turn now auto-answers questions asked during that same turn.
- Custom agents that request a shell tool by alias now also receive the matching read, list, and stop shell tools.
- Slash commands and their autocomplete now match regardless of case (e.g. `/SESSION` works like `/session`).
- Repo-enabled plugins show in `/plugin list` and skill pickers.
- Press `?` twice to dismiss quick help and start a prompt with a literal `?`.
- `--max-autopilot-continues` now rejects NaN, negative, and fractional values.
- `NO_COLOR` is honored even when chalk cached a color level.
- `/settings` changes (shell flags, streaming, custom agent defaults) apply immediately.
- Bare `copilot mcp` and `copilot skill` now print help and exit 0, matching `copilot plugin`.
- `copilot update`/`/update` accepts `stable` as a channel.
- Backgrounded sessions stay alive when you switch away from them.

---

## New in v1.0.70

Released: 2026-07-09

### GPT-5.6 Model Support

`gpt-5.6` joins the list of selectable models.

```
> /model gpt-5.6
```

**Why it matters:** A newer GPT generation option for general coding tasks. See [Model Selection Strategy](22-models-and-costs.md) for details.

### `/refine` — Clean Up a Rough Prompt

`/refine` rewrites a rough, stream-of-consciousness prompt into a clear, well-structured one before it's sent.

```
> /refine fix the thing where login sometimes doesnt work and also clean up that file its messy
```

**Why it matters:** Skip manually rewording a messy prompt — useful when dictating quickly or jotting down ideas without stopping to structure them.

### `--sandbox` / `--no-sandbox` Flags

New command-line flags force the OS-level shell sandbox on or off for just the current session, without touching your saved sandbox setting.

```bash
copilot -p "run the test suite" --no-sandbox
```

**Why it matters:** Useful with `-p` for one-off non-interactive runs that need a different sandbox posture than your default, without editing `~/.copilot/settings.json`.

### `--repo` / `--local` Scoping for `/settings` and `/model`

`/settings` and `/model` now accept `--repo` or `--local` to scope a change to the current repository or local config, instead of updating your global user default.

```
> /model gpt-5.6 --repo
> /settings --local
```

**Why it matters:** Set a project-specific model or setting without changing your defaults everywhere else.

### Timeline Timestamps Setting

A new setting controls whether timestamps are shown or hidden in the timeline. Configure it from `/settings`.

**Why it matters:** Declutter the timeline for screen recordings or narrow terminals, or turn timestamps on when you need precise timing for debugging.

### Trusted-Repo Policy via `.github/copilot/settings.json`

A trusted repository can commit `.github/copilot/settings.json` to pin the model, reasoning effort level, and context tier for anyone working in that repo, and to extend the URL, MCP server, and skill deny lists.

**Why it matters:** Centralizes cost and security policy at the repo level instead of relying on individual configuration. See [Team Setup](21-team-setup.md#pinning-model-and-deny-lists-via-githubcopilotsettingsjson-v1070) for details.

### Plugin Pinning to an Exact Commit

Plugin source configuration now supports a `sha` field to pin a plugin to an exact commit, so it doesn't change if the source ref moves.

```json
{ "name": "copilot-terraform", "source": "https://github.com/example/copilot-terraform-plugin.git", "sha": "a1b2c3d4..." }
```

**Why it matters:** Reproducible plugin installs across a team or in CI. See [Advanced Features — Plugin System](08-advanced-features.md#pinning-a-plugin-to-an-exact-commit-v1070).

### `/mcp list` Marks Sandboxed Servers

`/mcp list` now marks locally-spawned MCP servers that run inside the sandbox, e.g. `connected (sandboxed)`.

**Why it matters:** See at a glance which MCP servers are sandbox-isolated versus running unrestricted.

### `Ctrl+Y` Works in Any Mode

`Ctrl+Y` now opens the current plan file or the most recent research report from any mode, not just immediately after `/plan` or `/research` finishes.

**Why it matters:** Jump back to a plan or report at any point in the session without re-running the command that generated it.

### Notable Improvements

- **SDK MCP resource management:** New paginated `session.mcp.resources.read`/`list`/`listTemplates` RPCs let SDK-based integrations manage live MCP servers and read their resources programmatically.
- **GPT-5.6:** Improved commentary guidance for tool-driven progress updates.
- Single `Error` prefix shown for `/mcp` and `/skill` command failures, and the real parse error is shown when `--agent` selects a malformed custom agent.
- `web_fetch` now works through mandatory HTTPS proxies.
- `preToolUse` hooks that exit with code 2 now deny the tool call.
- Forge creates draft skills when it finds a clear workflow pattern.
- The GitHub App install nudge is hidden in remote terminals, and browser launches are skipped in remote terminals.
- Declining an extension's permission prompt no longer disables tool approvals for the rest of the session.
- Startup auth errors now recommend the real `copilot login` command.
- The active user's models are shown after `/user switch`.
- `/chronicle` search is prefilled so it can accept a query directly.
- `/pr` tables stay aligned in compact timeline view.
- Clear validation errors are shown for empty or non-ASCII skill and command names.
- Long-running sessions refresh enterprise managed settings hourly.

---

## New in v1.0.69

Released: 2026-07-07

### `/mcp list` and Mid-Turn MCP Management

`/mcp list` shows attached MCP servers and their status. Both `/mcp list` and `/plugin list` can now run while the agent is working, and the `/mcp` manager can be opened mid-turn to enable or disable servers (adding, editing, deleting, and re-authenticating still wait until the turn finishes).

```
> /mcp list
```

**Why it matters:** Check server health or toggle a server on/off without interrupting the agent's current turn. See [Advanced Features](08-advanced-features.md) for MCP details.

### Auto Allow-All Mode

A new auto allow-all mode auto-approves requests that an LLM judge evaluates as acceptable, instead of blanket-approving everything. Enabling it now requires **experimental mode** — `/allow-all auto` no longer works from just the `AUTO_APPROVAL` environment variable or feature flag.

```
> /experimental on
> /allow-all auto
```

**Why it matters:** Gives a middle ground between full `/allow-all` and per-call confirmation, while keeping the behavior behind an explicit opt-in.

### `stayInAutopilot` Setting

A new `stayInAutopilot` setting (default `false`) keeps the CLI in autopilot mode after an autopilot task completes, instead of automatically returning to interactive mode.

```json
{
  "stayInAutopilot": true
}
```

**Why it matters:** Useful for long-running autonomous workflows where you want autopilot to keep picking up follow-on work. See [Autopilot Mode](17-autopilot-mode.md) for details.

### `/delegate` Targets the Current Branch by Default

`/delegate` now creates PRs against your **current branch** by default, rather than the repository's default branch. Use `/delegate --base <branch>` to target a different branch.

```
> /delegate --base develop Add new feature
```

**Why it matters:** Matches the common workflow of stacking a delegated change on top of the branch you're already working from.

### `/plugins` Dashboard and Plugin Reload

A `/plugins` dashboard is available for managing installed plugins, and installed plugin extensions can now be reloaded without restarting the session.

**Why it matters:** Faster iteration when developing or updating plugins — no need to restart your session to pick up changes.

### Minimal Reasoning Effort for Gemini 3.5 Flash

`gemini-3.5-flash` now supports a **minimal** reasoning effort level for the fastest possible responses.

```
> /model gemini-3.5-flash
```
```bash
copilot --model gemini-3.5-flash --reasoning-effort minimal
```

**Why it matters:** Trims latency further for quick, low-stakes prompts where even "low" effort is more than you need.

### Other Improvements (v1.0.69)

- Reasoning-effort labels are now displayed in the CLI footer
- Built-in file edits are labeled with a "(sandbox policy)" badge instead of "(sandboxed)" since they follow the sandbox policy on a best-effort basis; you can approve letting built-in file edits bypass the sandbox
- `web_fetch` now follows the active sandbox network policy (denying blocked outbound or local targets) and can prompt for a one-time bypass when the host opts in via `sandbox.allowBypass`
- Exact local assistant usage is shown in Chronicle and session SQL
- The CLI confirms before resuming a remote session from a different repository
- Read-only remote session creation is delayed until you send the first message
- `/settings` now shows descriptions for sandbox `userPolicy` settings
- Resuming and switching large sessions is faster, and `/diff` rendering and scrolling is faster on large diffs
- `/rubber-duck` now appears in pre-auth help and self-documentation
- `/mcp` config supports signing in to servers through the CLI OAuth callback flow
- Sessions can be found from worktree branches even when the local branch name differs from the PR head ref

---

## New in v1.0.68

Released: 2026-07-01

### Kimi K2.7 Code Model Support

`kimi-k2.7-code` is now available as a supported model.

```
> /model kimi-k2.7-code
```

**Why it matters:** Adds another code-specialized model choice alongside GPT-5.3-Codex and GPT-5.2-Codex. See [Model Selection Strategy](22-models-and-costs.md) for guidance on when to use it.

### Other Improvements (v1.0.68)

- Tab completion shows slash command aliases inline (e.g. `/pr automerge|agentmerge`)
- The Sessions sidebar can now browse, resume, and switch between sessions directly from the agents screen
- The Sessions sidebar branch updates correctly after `/cd` and `/worktree`
- `/mcp` config form marks the focused field with a "❯ " chevron instead of relying on color alone
- Plan budget details now show in the statusline and `/usage` for supported plans
- IDE tools stay available during transient IDE disconnects, returning a clear error while disconnected and recovering automatically on reconnect
- Code review retries transient git failures when gathering changes
- Custom agents keep their tool filters in nested subagents
- Hooks no longer error and deny every tool when a session's working directory or git worktree has been deleted

---

## New in v1.0.67

Released: 2026-06-30

### Claude Sonnet 5 Support

Claude Sonnet 5 (`claude-sonnet-5`) is now available as a supported model.

```
> /model claude-sonnet-5
> /model sonnet   # family alias resolves to the latest Sonnet
```

**Why it matters:** Access the newest Sonnet-generation model directly from `/model` without waiting for a manual config update. See [Model Selection Strategy](22-models-and-costs.md) for guidance on when to use it.

### Session Limits Require at Least 30 AI Credits

The `sessionLimits` setting (minimum credits before a session is capped) must now be set to at least 30 AI credits.

**Why it matters:** Prevents accidentally configuring a limit so low that sessions get cut off before useful work can happen.

### Immediate Sandbox Disable

Disabling the sandbox for the rest of the session now takes effect immediately, so shell and search commands stop re-prompting to bypass it mid-turn.

**Why it matters:** Once you've decided to trust the rest of a session, you no longer have to dismiss repeated bypass prompts for every subsequent command.

### Other Improvements (v1.0.67)

- Subagent sessions now keep their parent's tool restrictions
- Warnings and errors are shown when host custom agents fail to load
- Tool calls can continue even when hooks time out
- `Ctrl+Q` now enqueues the highlighted slash-command argument completion
- MCP OAuth against Microsoft Entra servers behind a tenant vanity domain (e.g. Copilot Studio) no longer fails to refresh or re-authenticate
- Prompt mode's exit summary now shows a resume hint to continue the session

---

## New in v1.0.66

Released: 2026-06-30

### `/pr auto` and `/pr automerge` Self-Paced Loops

`/pr auto` now starts a self-paced loop that fixes one thing per run and paces itself around CI to drive the PR to green. `/pr automerge` keeps going until the PR is actually merged. Manage or stop either loop from `/loop` or `/every`.

```
> /pr auto
> /pr automerge
```

**Why it matters:** Turns "get this PR to green" into a hands-off background loop instead of a manual poll-and-fix cycle. Full guide → [GitHub Integration](07-github-integration.md).

### `/chronicle skills review`

A new `/chronicle skills review` subcommand lets you step through proposed draft skill changes and accept, reject, or defer each one.

```
> /chronicle skills review
```

**Why it matters:** Gives you control over auto-generated or suggested skill updates before they're applied.

### `/worktree` Task Argument

Pass a task to `/worktree` to name the branch after that task and run it as the first prompt in the new worktree.

```
> /worktree fix the login redirect
```

With no argument, `/worktree` now names the branch from your uncommitted changes and recent conversation using your active model (instead of a fixed small model). Branch names are also kept exactly as typed (e.g. `feature/JIRA-123`) instead of being flattened to a slug (e.g. `feature-jira-123`).

**Why it matters:** Faster, more descriptive worktree branches with less manual naming.

### `@`-Style Imports in Instruction Files

`AGENTS.md`, `CLAUDE.md`, and Copilot instruction files now support `@`-style imports (e.g. `@docs/style-guide.md`), which are expanded inline.

**Why it matters:** Split long project instructions across multiple files and share common content without copy-pasting. See [AGENTS.md Guide](13-agents-file.md).

### Subagent Concurrency and Depth Limits in `/settings`

Usage-based billing users can now configure subagent concurrency and depth limits directly from `/settings`.

**Why it matters:** No more editing config files by hand to tune how aggressively fleet and autopilot spawn sub-agents. See [Fleet Mode](18-fleet-mode.md).

### Custom Agent Reasoning Effort

Custom agents can now set their own `reasoning-effort` in their frontmatter, independent of the session's default effort level.

**Why it matters:** Pin high-stakes agents (security review, architecture) to higher reasoning effort while keeping the rest of a session fast and cheap. See [Advanced Features — Custom Agents](08-advanced-features.md#creating-custom-agents).

### New Claude Opus 4.8 Fast Model

Claude Opus 4.8 Fast (`claude-opus-4.8-fast`) is now available, and Claude Opus 4.6 Fast (`claude-opus-4.6-fast`) is deprecated.

**Why it matters:** Get newer Opus-quality output at fast-model speed. See [Model Selection Strategy](22-models-and-costs.md).

### Pull Requests Tab Merge Status

The Pull requests tab now shows merge status for each pull request, and pressing `r` refreshes the cached statuses on demand.

**Why it matters:** Spot merge conflicts or blocked PRs at a glance without opening each one. See [GitHub Integration](07-github-integration.md).

### Other Improvements (v1.0.66)

- Add a toggle to enable or disable MCP servers directly from the `/mcp` list view
- Show the current pull request link as a status-line item (`/statusline`)
- Add `--allow-all-mcp-server-instructions` to optionally include instructions from all MCP servers in system prompts
- Add persisted `dynamicRetrieval` setting (and `--dynamic-retrieval skills=<on|off>` flag) to enable or disable embeddings-based skill retrieval
- Session limits now apply across the whole current conversation, resetting on `/clear`, via the `sessionLimits` option key
- Desktop notifications for attention prompts and idle sessions (macOS)
- `/rename` is now enabled in remote-hosted (cloud and relay) sessions
- Add Claude Opus 4.8 Fast support and deprecate Claude Opus 4.6 Fast
- Use a non-blinking block cursor during interactive sessions, restoring the terminal's default cursor on exit

---

## New in v1.0.65

Released: 2026-06-24

### `/cd` Persists Working Directory

`/cd` (and its alias `/cwd`) now persists the working directory across session resumes. When you resume a session, the CLI automatically returns to the directory you were in when you last used that session. In addition, changing directories with `/cd` now also discovers and loads any custom agents defined in the new directory.

```
> /cd ~/projects/my-app
# Directory is saved — resuming this session later returns here
```

**Why it matters:** No more manually navigating to your project directory after each session resume.

### `copilot skill` CLI Subcommand and `/skill` Alias

A new `copilot skill` subcommand is available directly from the shell (no interactive session required), and `/skill` is now an alias for `/skills` inside the CLI.

```bash
# From the shell — list, add, and remove skills
$ copilot skill list
$ copilot skill add python-expert
$ copilot skill remove python-expert
```

```
# Inside the CLI — /skill is now an alias for /skills
> /skill list
> /skill add security-audit
```

**Why it matters:** Manage skills from scripts and CI pipelines without launching an interactive session.

### Opt-in CI Check Status Bar Item

A new opt-in status bar item shows the CI check status (passing / running / failing) for the current branch directly in the CLI's status bar.

```
> /statusline ci
# Toggles the CI check status item on or off
```

When enabled, the status bar displays a real-time indicator:
- ✅ `CI: passing` — all checks passed
- 🔄 `CI: running` — checks are in progress
- ❌ `CI: failing` — one or more checks failed

**Why it matters:** See CI status without switching to a browser or running `gh run list`.

### Shell Command History in Normal Mode

Up/down arrow history and `Ctrl+R` reverse search now include past shell commands while in normal mode. Previously, shell commands (prefixed with `!`) were only searchable after you entered shell mode with `!`. Now you can recall and re-run a shell command directly from the normal prompt.

```
# In normal mode, press ↑ or Ctrl+R to search — shell commands are included
> ↑  →  npm run build       # recalled from shell history
```

### Additional Improvements

- **Canvas resume:** Open canvases are automatically restored after restarting the CLI.
- **Slash-prefixed arguments:** Commands with slash-prefixed string arguments (e.g., `--body "/azp run"`) no longer trigger spurious filesystem permission prompts.
- **Custom status line in `/settings`:** Custom status line commands can now be saved via `/settings` for persistence across sessions.
- **Windows path handling:** Windows paths stay intact when adding stdio MCP servers.
- **MCP improvements:** MCP shutdown no longer waits on in-flight server connects; silent MCP OAuth refresh reuses the granted scope so reconnects stay signed in.
- **Subagent model persistence:** Custom-agent subagent model selections are kept when using BYOK providers.
- **Inline image rendering:** Images render reliably in tmux sessions.
- **`/every` scheduling:** Schedules are now parsed on the session's main model.
- **Fullscreen timeline:** The timeline stays anchored when older content is trimmed.

---

## New in v1.0.64

Released: 2026-06-23

### `/security-review` Now Available to All Users

`/security-review` is no longer experimental — it is available to all users without enabling `--experimental`. The command runs a dedicated security-focused review agent on your current changes, looking for injection risks, authentication flaws, secrets exposure, and related vulnerabilities.

```
> /security-review
```

### New Command Aliases: `/branch` and `/loop`

Two new convenience aliases match naming conventions from other tools:

- **`/branch`** — alias for `/fork`. Forks the current session into a new, independent session.
- **`/loop`** — alias for `/every`. Schedules a prompt to repeat on a given interval.

```
> /branch my-experiment     # same as /fork my-experiment
> /loop 10m check issues    # same as /every 10m check issues
```

### `/diagnose` Command

A new `/diagnose` command analyzes the current session's logs to help you understand what happened, identify errors, and surface actionable insights.

```
> /diagnose
```

**Use when:**
- A session produced unexpected results and you want to understand why
- You are troubleshooting agent behavior or tool failures
- Support asks for diagnostic information about a session

### Autopilot Returns to Interactive Mode After Completion

Autopilot mode now automatically returns to interactive mode after the agent calls `task_complete`. Previously, the session stayed in autopilot mode and your next prompt would trigger another autonomous run. Now, when the agent finishes a task, you are returned to interactive mode so you can review the results before deciding what to do next.

> **v1.0.64:** Autopilot also now auto-handles elicitation, `ask_user`, sampling, and permission prompts (including prompts shown at launch with `--autopilot` and during continuation turns) so they no longer surface dialogs to you during an autonomous run.

### Model Family Aliases

The `/model` command and the `model` setting now accept short family aliases in addition to full model names:

| Alias | Resolves to |
|-------|-------------|
| `opus` | Latest Claude Opus model |
| `sonnet` | Latest Claude Sonnet model |
| `haiku` | Latest Claude Haiku model |
| `gpt` | Latest GPT model |
| `gemini` | Latest Gemini model |

```
> /model opus
> /model haiku
```

### HTTP(S) Proxy User Setting

You can now configure an HTTP(S) proxy as a persistent user setting instead of relying solely on environment variables. Set it via `/settings` or directly in `~/.copilot/settings.json`:

```json
{
  "network": {
    "proxy": "http://proxy.example.com:8080"
  }
}
```

Environment variables `HTTPS_PROXY` and `NO_PROXY` continue to work as before.

### `/diff` in Non-git Folders

`/diff` now shows a session diff of Copilot's changes even when the project is not a git repository. Previously, `/diff` required git to be present. Now it works in any directory and shows what files Copilot has changed during the current session.

### Additional Improvements

- **Pay-as-you-go budget:** Additional usage budget is shown at launch, refreshed after a request is rejected for hitting the spend limit, and displays a friendly message when the limit is reached.
- **Inline image rendering:** Images (from tools and attachments) are rendered inline in the CLI.
- **Argument-hint frontmatter for skills:** Skills can now declare argument hints in their frontmatter to guide how the model invokes them.
- **Resume sessions with spaces in name:** `--resume` and `--continue` now correctly match session names that contain spaces.
- **Rubber-duck subagent config:** Configure the rubber-duck subagent (model, complementary-model strategy) directly from `/subagents`.
- **Tab completion for `/agent` names:** Type `/agent ` and press Tab to see available agent names.
- **Path access prompts show symlink targets:** When the CLI asks for path access, the resolved symlink target is shown so you know exactly what is being accessed.
- **Per-model token totals in `/usage`:** `/usage` shows token counts broken down by model.
- **Stacked diffs match file tree order:** The file order in stacked diffs now matches the file tree.
- **`/mcp registry`:** Browse and install MCP servers from the registry directly with `/mcp registry`.
- **Static OAuth client overrides for MCP auth:** MCP server authentication now supports static OAuth client overrides, including client secrets.
- **MCP org policy applied on session reload:** MCP org policies are applied when sessions create or reload MCP servers.
- **Ctrl+Q enqueues a prompt while a picker is open:** No more lost keystrokes when a completion picker is in the foreground.
- **Folder column in resume picker:** The session resume picker now shows a Folder column with each session's working directory.
- **System light/dark mode:** The CLI automatically follows your system's light and dark mode preference.
- **`/settings` readline keys:** The `/settings` search field now supports readline editing keys and cursor movement.
- **`allow-all` in relay sessions:** `/allow-all` now works in relay sessions.
- **Allow disabling built-in subagents:** The `task` and `explore` built-in subagents can now be disabled via settings.

---

## New in v1.0.63

Released: 2026-06-16

### Whitespace Toggle in `/diff`

Press `w` inside the `/diff` view to hide (or restore) whitespace-only changes. This is useful when reviewing reformatting commits where the meaningful diff is hidden among indentation noise.

| Key | Action |
|-----|--------|
| `w` | Toggle whitespace-only changes on/off |

### Auth Validation Errors in Sign-in Banner

Authentication failures caused by network policies — VPN restrictions, IP allowlists, and similar access controls — are now surfaced directly in the sign-in banner with actionable guidance. Instead of a generic error, you will see a message explaining that the connection was blocked and suggesting you check your network access.

**Why it matters:** Reduces time spent diagnosing auth failures in corporate environments where VPN or IP allowlist policies block GitHub API calls.

### Fork-based Pull Requests in `/pr`

`/pr` and the branch PR badge now display pull requests that originate from forks. Previously only PRs from branches within the same repository were shown.

### `deferTools` Option for MCP Servers

MCP server entries in `~/.copilot/mcp-config.json` (or `.mcp.json`) now support a `deferTools` option. When set to `true`, that server's tools are always included in the context even when tool search is enabled — preventing the tools from being filtered out in large sessions.

```json
{
  "mcpServers": {
    "my-always-available-server": {
      "command": "npx",
      "args": ["-y", "@myorg/critical-tools"],
      "deferTools": true
    }
  }
}
```

**When to use:** For MCP servers whose tools the model must always be able to call — for example, a tool that writes audit logs or enforces compliance checks.

### Agent Mode Tracked Per Session

Agent mode (standard vs. autopilot) is now stored per session. It no longer carries over when you create a new session, clear the current session, or switch sessions. Each session starts with the default agent mode.

### `/rewind` Improvements (Experimental)

`/rewind` no longer requires the project to be a git repository. It also now restores **only the files that Copilot changed**, leaving any edits you made yourself intact. When rewinding, a choice menu lets you pick between:

- **Conversation only** — roll back the chat history without touching the filesystem
- **Conversation + files** — roll back the chat history and restore Copilot-modified files to their previous state

> **Note:** These improvements are experimental and may change in future releases.

### Additional Improvements

- **`/chronicle` standup:** Recent local sessions are now included alongside remote sessions in standup summaries.
- **`/responses` WebSocket:** Dropped connections are now automatically restored.
- **Transient auth failures:** 401 errors in HMAC and OAuth modes are retried automatically, reducing spurious auth failures on flaky networks.
- **`read_bash` spill path:** When `read_bash` output is too large to return inline, the path to the spill file is shown so you can inspect the full output.
- **Issues/PR Enter key:** Pressing Enter on a highlighted issue or PR now opens the detail view directly.
- **PostToolUse hook matchers:** Matchers (e.g. `Edit|Write`) are now correctly honored — formatters and linters run only after the tools they target, instead of running after every tool call.
- **Plan review menus:** Plan review UI now works on strict OpenAI-compatible backends.
- **Reliability:** Improved request reliability for OpenAI, Anthropic, and Azure OpenAI backends.

---

## New in v1.0.62

Released: 2026-06-13

### `/app` Slash Command

A new `/app` command opens the GitHub app if it is installed, or falls back to opening your browser to the GitHub web interface.

**How to use:**
```
> /app
```

**Why it matters:** Jump straight from the CLI to the GitHub app without hunting for a URL.

---

### `/subagents` Picker (alias `/agents`)

A new `/subagents` command (also available as `/agents`) opens a picker to configure how subagents behave: choose their model, reasoning effort level, and context tier.

**How to use:**
```
> /subagents
> /agents
```

You can also set these defaults in user settings via `/settings`.

**Why it matters:** Fine-tune cost vs. quality trade-offs for background subagent tasks without hard-coding a model in every prompt.

---

### Enhanced `/diff` View

The `/diff` view gains several power-user features:

- **Content search** — press `/` in the diff view to open a search bar; matches are highlighted inline
- **n / N navigation** — jump to the next or previous match
- **File tree sidebar** — browse changed files in a tree panel alongside the diff
- **Inline comment editor** — add comments to specific lines directly in the diff view

**How to use:**
```
> /diff
```
Then press `/` to search, `n`/`N` to navigate matches, and `Tab` to toggle the file tree sidebar.

**Why it matters:** Review large diffs faster with search and a structured file tree without leaving the CLI.

---

### Scheduling Slash Commands with `/every` and `/after`

`/every` and `/after` can now schedule other slash commands, not just plain prompts. This lets you build recurring workflows entirely within the CLI.

**How to use:**
```
> /every 1d /chronicle standup
> /after 2h /review
> /every "every weekday at 9am" /research open PR summary
```

**Why it matters:** Automate routine CLI workflows — daily standup summaries, periodic reviews — with a single setup command.

---

### Shell Tool Now Uses Lightweight Process Spawning

> ⚠️ **Breaking change in v1.0.62:** Shell commands are now run via lightweight process spawning instead of a pseudo-terminal. **Interactive input via `write_bash` is no longer supported.**

Commands that previously relied on `write_bash` to send keystrokes to a running shell session will need to be rewritten to avoid interactive prompts (e.g., pass `-y` flags, use `echo "y" | command`, or redesign the workflow).

**Why it matters:** The new model is faster and more resource-efficient; interactive shell sessions with `write_bash` must be replaced with non-interactive equivalents.

---

### YOLO / Allow-All Indicator in Footer

When `/allow-all` or `/yolo` is active, the footer now shows a `YOLO` indicator so you always know when all-permissions mode is on. The allow-all state is also exposed in `statusLine.command` for custom status-line scripts.

**Why it matters:** Avoid accidentally leaving allow-all mode enabled between sessions — the persistent footer indicator makes the active state obvious.

---

### Press `/` on Issues and Pull Requests Tabs

On the Issues and Pull Requests home tabs, pressing `/` now opens a server-side search that filters results using GitHub's search API.

**Why it matters:** Find specific issues or PRs instantly without scrolling through long lists.

---

### Press `W` to Create a Worktree from Issue/PR Details

While viewing the expanded details panel for an issue or pull request, press `W` to create a git worktree for that item and switch into it.

**Why it matters:** Go from issue to a clean working branch in one keystroke.

---

### Additional Improvements

- **Ask and elicitation dialogs** now scroll with the timeline instead of taking over the screen — scroll up to read earlier output, then back down to the dialog
- **MCP server config form** redesigned with a picker-based flow, making it easier to add and configure servers
- **Custom agents in nested directories** — agents in `.github/agents` and `.claude/agents` subdirectories are now discovered when the session is started from any subdirectory of the repository root
- **Skills load from symlinked directories** — skill files in directories outside the configured skills root can be included via symlinks
- **Plugins can ship extensions** — plugins can now bundle extensions, making them installable via the plugin marketplace
- **Session-scoped extensions and canvases** — extensions and canvases created during a session are scoped to that session
- **Model picker** now opens to the tab containing the currently selected model
- **Kerberos/Negotiate (SPNEGO)** — Copilot CLI now automatically authenticates through corporate forward proxies using SPNEGO
- **Shell tool errors** now explain when a shell ID was stopped, completed, or reclaimed
- **`/every` and `/after`** improvements: `Shells promoted to background from /tasks keep running after the turn ends`
- **Bug fixes:** streamed assistant text duplication, voice runtime download loop, nested subagent concurrency blocking, plugin install with fully-qualified tags, WSL/tmux color rendering, and more

---

## New in v1.0.61

Released: 2026-06-09

### `/settings` Interactive Dialog

A new `/settings` command opens a full interactive dialog to browse and edit all user settings in one place — without manually editing `~/.copilot/settings.json`.

**How to use:**
```
> /settings
```

The dialog lists every available setting with its current value. Navigate with arrow keys, select a setting to edit it, and save on exit.

**Why it matters:** Discover and tweak settings interactively — no JSON editing required.

---

### `/worktree` Command (alias `/move`)

> **Changed in v1.0.71:** `/move` is no longer an alias for `/worktree` — see [New in v1.0.71](#worktree-and-move-are-now-separate-commands).

Create a new git worktree and switch into it, carrying any uncommitted changes along. This lets you context-switch between branches without stashing or committing work in progress.

**How to use:**
```
> /worktree new-branch-name
> /move my-experiment
```

**What it does:**
1. Creates a new git worktree for the specified branch (creating the branch if it doesn't exist)
2. Moves uncommitted changes into the new worktree
3. Switches the active working directory to the new worktree

**Why it matters:** Seamlessly branch your in-progress work without losing context or disrupting the current checkout.

---

### Claude Fable 5 Model

Claude Fable 5 is now available as a selectable model.

**How to use:**
```
> /model claude-fable-5
```

**Why it matters:** Expands the available model roster with a new Claude family option.

---

### Auto-load MCP Servers from `.github/mcp.json`

Copilot CLI now automatically loads MCP server definitions from `.github/mcp.json` in the workspace root, in addition to the existing `.mcp.json` file. This makes it easy to commit shared MCP server config alongside GitHub Actions workflows and other `.github/` configuration.

**Example `.github/mcp.json`:**
```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["-y", "my-mcp-server"]
    }
  }
}
```

**Why it matters:** Teams can standardize MCP servers by committing `.github/mcp.json` to the repo, and every contributor gets the same server set automatically.

---

### Natural Language Scheduling for `/every` and `/after`

`/every` and `/after` now accept natural language expressions in addition to raw time units — use cron expressions, calendar times, or relative durations.

**How to use:**
```
> /experimental on
> /every "every weekday at 9am" summarize open PRs
> /after "in 2 hours" remind me to deploy the staging build
> /every "0 */4 * * *" run the integration tests
```

Both commands still accept the original `s`/`m`/`h` shorthand syntax.

**Why it matters:** Express schedules naturally without memorising cron syntax.

---

### `beepOnSchedule` Setting

A new `beepOnSchedule` setting (default `true`) controls whether the terminal beeps when a scheduled `/every` or `/after` run completes. Set it to `false` to suppress beeps.

**In `~/.copilot/settings.json`:**
```json
{
  "beepOnSchedule": false
}
```

---

### `tabs` Setting

A new `tabs` setting in `settings.json` lets you configure which tabs appear in the home tab bar, their order, and which are hidden.

**In `~/.copilot/settings.json`:**
```json
{
  "tabs": {
    "order": ["chat", "sessions", "mcp", "settings"],
    "hidden": ["changelog"]
  }
}
```

**Why it matters:** Streamline the UI by hiding tabs you never use and reordering the ones you do.

---

### Additional Improvements

- **`/sessions` navigates to the Sessions tab** instead of opening an overlay
- **Press `/` in the `/agent` picker** to filter agents by name
- **Number-key selection in pickers** works for items 10 and beyond
- **`/env` hides internal hooks** and shows full file paths for hook sources
- **`/help` lists `$HOME/.copilot/instructions/**/*.instructions.md`** alongside other user-level instruction locations
- **`/fork` shows a "Creating fork..." progress notification** while the fork is being created
- **Symlinked directories** now appear in `@`-file picker suggestions
- **Exit shell mode** by pressing `Esc` or `Ctrl+C` on an empty prompt (in addition to `Backspace`)
- **Grep searches in large monorepos** use an indexed search engine for significantly faster results
- **`/agents` picker** polished with consistent borders, headers, and styled inputs
- **Bug fixes:** blank screen on session resume, MCP OAuth re-authentication, pasted image leaks, bash UTF-8 multi-byte handling, nested autolink false positives, WSL/tmux color rendering

---

## New in v1.0.60

Released: 2026-06-05

### Max Reasoning Effort for Anthropic Models

All reasoning effort levels (`low`, `medium`, `high`, `max`) are now available for Anthropic models on every plan. Previously `max` effort was restricted. This lets you unlock the deepest reasoning for complex tasks without a plan upgrade.

**How to use:**
```
> /model claude-opus-4.8
> --reasoning-effort max
```

**Why it matters:** Maximum reasoning depth is now accessible to all subscribers for the most demanding tasks.

---

### `builtInAgents.rubberDuckAutoInvoke` Setting

A new `builtInAgents.rubberDuckAutoInvoke` setting controls whether the Rubber Duck agent automatically invokes itself to critique your plan. It is **disabled by default** — set it to `true` if you want the agent to chime in automatically.

**In `~/.copilot/settings.json`:**
```json
{
  "builtInAgents": {
    "rubberDuck": true,
    "rubberDuckAutoInvoke": true
  }
}
```

**Why it matters:** Opt-in control over automatic critique — useful for teams that want consistent pre-flight reviews without manually triggering `/rubber-duck`.

---

### `/context` — Custom Instructions Separated from System Prompt

`/context` now shows **Custom Instructions** as a distinct section, separate from the base system prompt. It also cross-references per-server MCP tool token costs with `/mcp`, making it easier to understand what is consuming your context budget.

**How to use:**
```
> /context
```

The output now includes a "Custom Instructions" section and links to `/mcp` for per-server tool token breakdowns.

---

### `billing` Help Topic

A new `billing` help topic provides an inline overview of AI credit usage features.

**How to use:**
```
> /help billing
```

Shows how premium requests are tracked, quota limits, and pointers to `/usage` and `/mcp` for detailed breakdowns.

---

### Vim-Style Navigation in `/diff`

The `/diff` view now supports vim-style navigation keys:

| Key | Action |
|-----|--------|
| `g` | Jump to the top of the diff |
| `G` | Jump to the bottom of the diff |
| `Ctrl+D` | Scroll down half a page |
| `Ctrl+U` | Scroll up half a page |

These complement the existing `j` / `k` (line-by-line) navigation.

---

### Create Git Worktree from Pull Requests Screen

From the pull requests list, you can now create a git worktree for a PR directly — no need to run `git worktree add` manually. Useful for reviewing or testing a PR in an isolated directory while keeping your main checkout clean.

When a PR branch name contains slashes (e.g., `cli/foo`), the worktree directory uses a flat name (`cli-foo`) to avoid nested directory issues.

---

### Auto-Link Bare `#number` References

Typing a bare issue or PR reference like `#42` anywhere in the prompt is now automatically linked to the current git repository. No need to spell out the full URL or use a special syntax.

**Example:**
```
> What's the status of #42?

AI: Issue #42 "Add dark mode support" is currently open with 3 comments…
```

---

### `-r` Shorthand for `--resume`

`-r` is now a shorthand flag for `--resume`, making it quicker to resume the last session from the command line:

```bash
copilot -r
# equivalent to: copilot --resume
```

---

### `/env` — Hook Counts and Source Provenance

`/env` now shows **hook counts** and the **source provenance** of each active hook (which file or plugin registered it), making it easier to audit what is running during tool calls.

---

## New in v1.0.59

Released: 2026-06-02

### `/voice` Command

A new `/voice` command lets you dictate prompts using local speech-to-text models. Speak your prompt and Copilot CLI transcribes it and submits it for you — no cloud speech service required.

**How to use:**
```
> /voice
```

Copilot CLI will start listening and transcribe your speech into the prompt field. Confirm or edit the transcription before submitting.

**Why it matters:** Hands-free prompt entry, useful for longer or more natural-language prompts.

---

## New in v1.0.58

Released: 2026-06-02

### Rubber Duck Enabled by Default

The `/rubber-duck` agent is now **enabled by default** for all users. You no longer need to enable experimental mode to use it.

```
> /rubber-duck
```

**Why it matters:** Instant access to independent AI critique without any setup.

---

### Remote JSON RPC Enabled by Default

Remote JSON RPC transport is now enabled by default, improving integration with external tooling and MCP setups.

---

### Scheduled Prompts: `/every` and `/after` (Experimental)

Two new experimental scheduling sub-commands allow you to run prompts on a schedule:

- **`/every <interval> <prompt>`** — Repeat a prompt at a fixed interval (e.g., every 5 minutes)
- **`/after <delay> <prompt>`** — Run a prompt once after a delay

**How to use:**
```
> /experimental on
> /every 10m check for new issues and summarize them
> /after 1h remind me to run the tests
```

> ⚠️ These are experimental features. Run `/experimental on` to enable them.

**Why it matters:** Automate recurring checks or deferred reminders without leaving the CLI.

---

### New GitHub `/theme` (Experimental)

A new GitHub-branded theme is available under experimental features.

**How to use:**
```
> /experimental on
> /theme set github
```

> ⚠️ Requires `/experimental on`.

---

### New Experimental UI

An enhanced experimental UI provides quick access to GitHub issues, pull requests, and gists directly from the CLI prompt area.

**How to enable:**
```
> /experimental on
```

> ⚠️ Experimental feature — behavior may change in future releases.

---

## New in v1.0.57

Released: 2026-06-01

### `showTipsOnStartup` Setting

A new `showTipsOnStartup` setting controls whether the startup tips panel is displayed each time you launch Copilot CLI.

**How to configure:**
```json
{
  "showTipsOnStartup": false
}
```

**Why it matters:** Experienced users can suppress the tips panel for a cleaner startup experience.

---

### `/diff` Defaults to Branch Diff

When there are no unstaged changes, `/diff` now automatically shows the branch diff instead of an empty diff view.

**How to use:**
```
> /diff
```

**Why it matters:** You get useful output immediately without having to manually specify a branch target.

---

### Plugin Commands Show Immediate Progress Feedback

`/plugin install`, `/plugin uninstall`, `/plugin update`, and `marketplace add/remove/browse` sub-commands now display immediate feedback while the operation is in progress, so you can see what's happening instead of waiting silently.

---

### Azure DevOps Repositories: MCP Server Now Provides `web_search`

Previously, the built-in GitHub MCP server was fully disabled in Azure DevOps-only repositories. As of v1.0.57, instead of being fully disabled, the server now exposes only the `web_search` tool, so you retain web search capability even when working in Azure DevOps repos.

**Why it matters:** You no longer lose access to web search when working in Azure DevOps repositories.

---

### Default Networking Transport: HTTP/1.1

The default networking transport is now HTTP/1.1, improving reliability on some network paths (particularly proxies and corporate firewalls that have issues with HTTP/2).

To opt back into HTTP/2:
```bash
export COPILOT_ENABLE_HTTP2=1
```

---

### `preToolUse` Hook Errors Deny Tool Calls

`preToolUse` hook errors now **deny** the tool call rather than silently allowing execution to continue. This ensures that hook-based guardrails are always enforced.

> ⚠️ **Behavior change in v1.0.57:** If your `preToolUse` hooks have errors, tool calls will be blocked. Fix hook errors to restore expected behavior.

---

### Ctrl+C Terminates Full Process Tree

Canceling a running shell command — via Ctrl+C on a `!command`, or aborting an agent command including in sandboxed and background-promoted shells — now terminates the entire process tree, preventing orphaned background processes.

---

### Other Improvements and Fixes

- **Actionable rate-limit error:** `copilot update` now shows a clear error message when it hits the GitHub API rate limit
- **`COPILOT_HOME` for server discovery:** `COPILOT_HOME` is now honored for the server discovery registry directory
- **`@`-mention case-insensitive search:** File search via `@`-mention matches files regardless of query letter casing
- **`/lsp` subdirectory fix:** `/lsp show`, `/lsp test`, and `/lsp reload` correctly discover project LSP config when the CLI is launched from a subdirectory
- **`/skills` quoted path fix:** `/skills add` and `/skills remove` correctly handle paths wrapped in quotes (e.g., from Windows Explorer "Copy as path")
- **`copilot plugin marketplace list` honors `extraKnownMarketplaces`:** Repo-level `extraKnownMarketplaces` settings from `.github/copilot/settings.json` are now respected
- **MCP `npx --registry` policy fix:** MCP servers configured with `npx --registry` are no longer incorrectly blocked by policy
- **MCP timeout preserved:** MCP server timeout configuration is preserved after tools list changes
- **Diff mode mouse click:** Click a diff line with the mouse to select it in diff mode
- **Tmux key input:** Ctrl+C and other modified keys work correctly inside tmux
- **High-contrast diff:** High-contrast diff backgrounds use darker colors to improve text readability
- **Unquoted multi-word prompt hint:** Running `copilot` with an unquoted multi-word prompt now shows a helpful "quote your prompt" hint
- **Quota footer:** Remaining quota is shown as a rounded percentage in the footer
- **Paste artifact fix:** Pasting text from a browser, editor, or terminal no longer leaves stray empty lines, broken box-drawing characters, or a misplaced cursor
- **Plugin isolation:** Plugins auto-installed from repository settings no longer leak into user global config; installed plugins no longer include the `.git` directory from the source repository
- **Canvas `file://` URLs:** Canvas providers can return `file://` URLs in open results for local file previews
- **Symlinked directories:** Symlinked directories now appear in `/cwd` completion suggestions
- **Session resilience:** Session resume works correctly after a crash that left partial data in the session log; sessions no longer hang indefinitely after an internal event processing error
- **Reasoning display:** New reasoning after tool calls appears at the bottom of the timeline instead of above earlier output
- **Auth error clarity:** The underlying reason (e.g., GitHub API rate limit) is now surfaced when SDK auth-token validation fails

---

## New in v1.0.56

Released: 2026-05-29

### Free and Student Users Can Now Select Any Model

Free and Student plan users can now choose models other than Auto in the model picker. The previous restriction (introduced in v1.0.55) that limited these users to Auto-only selection has been lifted.

**How to use:**
```
> /model
```

Select any available model from the picker regardless of your plan tier.

**Why it matters:** All plan tiers now have full access to the model picker, giving every user the flexibility to switch to the model best suited for their task.

### `builtInAgents.rubberDuck` Setting

The rubber-duck agent can now be explicitly enabled or disabled via `copilot config` or `~/.copilot/settings.json`:

```json
{
  "builtInAgents": {
    "rubberDuck": true
  }
}
```

Set to `false` to hide the rubber-duck agent entirely from the session.

**Why it matters:** Teams or CI environments that want a consistent, focused agent experience can now suppress the rubber-duck agent without relying on experimental feature flags.

### GitHub MCP Server Omits Redundant Tools When `gh` CLI Is on PATH

When the `gh` CLI is available on PATH, the built-in GitHub MCP server now automatically omits tools that duplicate `gh` CLI capabilities. This reduces token usage by keeping the tool list lean — only tools that aren't covered by the `gh` CLI are surfaced to the model.

**Why it matters:** Fewer redundant tools means less context consumed per request, especially in long sessions or repositories with many GitHub operations.

### MCP Tools Now Surface Both `content` and `structuredContent`

MCP tools that return both a human-readable `content` text payload and a `structuredContent` payload now deliver both to the agent. Previously, one side could be dropped. When the text is the literal JSON serialization of the structured payload (per MCP spec §5.2.6), it is deduplicated; otherwise the two are concatenated.

**Why it matters:** Tool responses are now complete and unambiguous, improving agent accuracy when working with MCP servers that use both response formats.

### Diff View Continuous Scroll Layout

The diff view now uses a continuous scroll layout with sticky file and hunk headers, full terminal width, and theme-aware colors. Long diffs are easier to navigate without losing track of which file or hunk you are reading.

### Code Review Agent Uses Current Session Model

The `/review` code review agent now uses the same model as the active session instead of a fixed default. This ensures the review quality matches whatever model you have selected.

### Reasoning Effort Picker Respects Model Capabilities

The reasoning effort picker no longer shows effort options that are not supported by the currently selected model. Only valid choices are displayed, preventing configuration errors.

### `web_fetch` Prefers Markdown Content

The `web_fetch` tool now uses HTTP content negotiation to prefer markdown content when available. Documentation sites that serve both HTML and markdown will return cleaner, more structured results.

### Other Fixes and Improvements

- ThemePicker side-by-side layout fits within a 120-column terminal without wrapping
- Model picker shows accurate total context window size per pricing tier
- Extended key reporting works correctly in tmux when Kitty keyboard protocol is unavailable
- Config and settings files are written atomically to prevent data loss when multiple CLI processes run concurrently
- BYOK provider configuration now applies correctly to ACP sessions
- Fix `/context` small-token legend formatting and free-space grid rounding
- File paths in `/env` output display with correct formatting
- Reasoning text always displays above the assistant response in the conversation timeline
- Assistant responses render without single-word orphan lines in the terminal timeline
- Cursor stays at correct position after pasting text that contains tab characters
- Context window tier selection now persists durably across SDK-only resume paths
- Remote session URL correctly uses the repository owner/name instead of literal `'copilot'`
- Trusted folder confirmation message clarifies that permissions may be remembered for the session

---

## New in v1.0.55

Released: 2026-05-28

### `/autopilot <objective>` — Focused Autopilot with `/goal` Alias

`/autopilot` now accepts an optional objective argument to keep the autonomous session focused on a specific goal. `/goal` is an alias for the same command.

**How to use:**
```
> /autopilot Refactor the authentication module to use JWT
> /goal Add comprehensive test coverage to the payments service
```

**Why it matters:** Without a stated objective, long autopilot sessions can drift scope. Providing an objective gives the model a concrete target and reduces off-task tool calls.

### Claude Opus 4.8

Claude Opus 4.8 is now available. Select it in the `/model` picker or via the flag:

```bash
copilot --model claude-opus-4.8
```

### Reasoning Tokens in Session Usage

Claude thinking (reasoning) tokens are now included in `/usage` summaries, giving a complete picture of token consumption for models that emit reasoning traces. The reasoning token count is also visible in session token summaries for all users.

### Recursive Skills and Agent Discovery

Custom agents and skills are now discovered **recursively** in subdirectories. You no longer need to place skill files directly in the root of a skills directory — nested folder structures are fully supported.

Additionally, `--plugin-dir` skills now take precedence over personal-home skills (`~/.copilot`, `~/.agents`) with the same name. The full priority order is:

```
project > --plugin-dir > personal (~/.copilot / ~/.agents) > custom
```

### `permissions.disableBypassPermissionsMode` Setting

A new `permissions.disableBypassPermissionsMode` setting in `~/.copilot/settings.json` prevents the session from entering allow-all or yolo mode. Useful for teams or CI environments where unrestricted tool access should be blocked:

```json
{
  "permissions": {
    "disableBypassPermissionsMode": true
  }
}
```

When enabled, `/allow-all` and `/yolo` commands are disabled for the session.

### Per-MCP-Server Token Usage

`/mcp` now shows per-server token consumption, and `/context` breaks out MCP tool tokens as a separate line item. This makes it easy to identify which MCP servers are contributing most to context size.

### Other Fixes and Improvements

- Free and Student plan users on token-based billing are restricted to Auto model selection, with an explanation shown in the model picker
- MCP server configuration form saves the latest typed value when pressing Ctrl+S
- MCP configuration now opens in its own dedicated screen, with scrollable server and tool lists
- `exit_plan_mode` tool is only offered to the model while the session is in plan mode
- `/statusline` and `/theme` commands can now run while the agent is executing
- Extension log files are captured per extension and surfaced in the `extensions_manage` tool
- Project extensions in `.github/extensions` are now discovered in non-git (folder-backed) workspaces
- Hook progress streaming shows real-time status messages from long-running hooks in the timeline
- Cell-based terminal renderer is now enabled for all users by default
- `/env` now shows loaded extensions with their status and source
- `copilot update` and `copilot version` authenticate release API requests to avoid rate limit errors in shared-NAT environments
- Native binary crash (e.g. SIGSEGV) now falls through to the JavaScript fallback instead of silently exiting
- Clipboard paste works correctly on Wayland compositors that do not support wlr-data-control (e.g. GNOME/Mutter)
- PowerShell 7 correctly detected when `pwsh.exe` is installed as a Microsoft Store App Execution Alias

---

## New in v1.0.54

Released: 2026-05-24

### Fixes and Changes

v1.0.54 is a stability release with internal fixes and changes. No user-facing features were added.

---

## New in v1.0.53

Released: 2026-05-24

### Multiline Prompt Display Fix

Multiline prompts now display fully in the input area without content being clipped or the selection offset being misaligned. Long, multi-line inputs are rendered correctly from the first character to the last.

**Why it matters:** Complex prompts that span several lines are now fully visible as you type, making it easier to review and edit them before submitting.

### `/skills` Picker Respects `--config-dir`

The `/skills` picker now correctly reads and saves skill preferences using the directory specified via `--config-dir`. Previously, preference changes made through the picker were written to the default config directory rather than the custom one.

**How to use:**
```
$ copilot --config-dir /path/to/custom-config
> /skills add my-skill
```

Skill preferences are now saved to the custom config directory as expected.

### Bash Sessions No Longer Hang with `PS0` or `PROMPT_COMMAND`

Bash shell sessions started by Copilot CLI no longer hang at startup when `PS0` or `PROMPT_COMMAND` is set in the environment. These environment variables are now handled safely, preventing the session from stalling.

**Why it matters:** Users who customise their shell prompt (e.g. via `starship`, `oh-my-bash`, or manual `PS0`/`PROMPT_COMMAND` exports) can now run bash tool sessions without encountering hangs.

---

## New in v1.0.52

Released: 2026-05-23

### `/compact` — Optional Focus Instructions

`/compact` now accepts an optional argument to shape what the compaction summary focuses on. This lets you preserve the details most relevant to your current task rather than relying on the default summary heuristic.

**How to use:**
```
> /compact
> /compact focus on the authentication refactor decisions
```

**Why it matters:** Guided compaction keeps the most important context in view even after a long conversation, reducing costly context re-establishment.

### `/usage` — Quota Progress Bars

`/usage` now displays graphical progress bars for session and weekly quota limits, making it easier to see at a glance how close you are to each limit.

**How to use:**
```
> /usage
```

**Why it matters:** Visual quota tracking helps you anticipate when to switch models or compact context before hitting a hard limit mid-task.

### Custom Agents — `deferred-tool-loading`

Custom agents can now opt into deferred tool loading by setting `deferred-tool-loading: true` in their YAML frontmatter. With this flag, tools are discovered on demand (tool-search) rather than loaded eagerly at startup, which significantly reduces initialization time for agents with large tool lists.

**Configuration:**
```yaml
---
name: large-toolset-agent
model: claude-sonnet-4.6
deferred-tool-loading: true
---
This agent loads tools on demand to reduce startup time.
```

**Why it matters:** Agents with many MCP servers or plugins start faster and avoid exceeding context limits from unused tool descriptions.

### Session Working Directory — `-C <dir>` Override

Sessions now resume in the working directory that was active when the session was last saved. Pass `-C <dir>` at startup to override the saved directory.

**How to use:**
```bash
# Resume in the saved directory (automatic)
copilot --continue

# Override the resume directory
copilot --continue -C /path/to/other/dir
```

**Why it matters:** You can pick up exactly where you left off without `cd`-ing first, while still having an explicit escape hatch.

### `--continue` Refreshes Branch and Git Context

`copilot --continue` now refreshes the saved branch name and git context when resuming from a session's saved directory, rather than carrying over stale git metadata from the previous session.

**Why it matters:** Prevents misleading status display when the branch has changed between sessions.

### `/restart` and `/update` Preserve Session ID

`/restart` and `/update` now keep the same session ID after restarting, so session continuity is maintained without needing to re-attach or re-identify the session.

**Why it matters:** Automation and scripts that track session IDs no longer break when the CLI restarts or self-updates.

### General-Purpose Subagents Use GPT-5.4 or GPT-5.5

`general-purpose` subagents (launched via `/delegate` and `/fleet`) now automatically select GPT-5.4 or GPT-5.5 when those models are available on your account, giving subagent tasks access to the strongest available reasoning capability.

**Why it matters:** Complex multi-step subagent tasks benefit from the highest-quality model without any manual model selection.

### Auto-Prune Process Log Files

Copilot CLI now automatically prunes old process log files from `~/.copilot/logs/` at startup, preventing unbounded disk growth from accumulated log rotations.

**Why it matters:** No manual log cleanup needed in long-running installations.

### Legacy MCP OAuth Key Migration

Legacy nested `oauth.clientId` and `oauth.callbackPort` keys in MCP server configs are now automatically migrated to the supported `oauthClientId` and `auth.redirectPort` keys instead of being silently dropped.

**Why it matters:** Existing MCP configs with the old key format now work correctly without manual edits.

### Bug Fixes and Polish (v1.0.52)

- **Non-interactive subcommands** (`plugin list`, `mcp list`, `help`, `version`) no longer consume stdin
- **Autopilot mode** switching no longer triggers unexpected permission prompts for tool, path, or URL access
- **Context window tier selection** (~200K vs 1M tokens) is now enforced end-to-end — picking a tier actually constrains compaction, truncation, and token display
- **Kill command safety filter** no longer rejects valid commands containing shell redirection like `kill -0 <PID> 2>/dev/null`
- **Status line command** supports plain shell commands in addition to executable script paths
- **Rendering fixes**: no more stuttering in tmux on Cygwin or mintty; gray background bar behind user messages removed on non-truecolor terminals
- **AI Credits** usage correctly displays after sessions using the Responses API; error messages updated with clearer language and a Manage budget link
- **Session file corruption fix**: sessions containing events with non-URL strings in URL/URI fields now resume without error
- **HTTP/2 upload stall retry**: requests that time out due to an HTTP/2 upload stall automatically retry over HTTP/1.1
- **Windows**: sessions no longer fail to load when a process exits with a high-bit exit code (e.g., .NET unhandled exceptions)
- **Timeline UI**: entry connector color matches surrounding elements when expanded
- **Picker checkboxes** now use a single-cell ▣/▢ glyph for tighter, more consistent rows
- **Reasoning tokens** display as a parenthetical on output token count in the token usage summary
- **Exit summary** displays `AI Credits` label with correct spacing before the value
- **MCP OAuth re-authentication** honors the configured `redirectPort`
- **PowerShell** division operator no longer triggers false 'Allow directory access' prompts on Windows
- **`/statusline` picker** polished with cleaner item descriptions and better spacing

---

## New in v1.0.51

Released: 2026-05-20

### `/security-review` — Security-Focused Code Review (Experimental)

The new `/security-review` command runs a dedicated security review agent on your current changes. It focuses specifically on security vulnerabilities — injection risks, authentication issues, secrets exposure, and similar concerns — rather than general code quality.

**How to use:**
```
> /security-review
```

**Why it matters:** Security concerns are often missed in standard code review. A dedicated security pass before opening a PR helps catch vulnerabilities early.

> ⚠️ Experimental feature. Annotated with `(experimental)` in the command picker.

### `--session-id=<id>` — Resume or Start Sessions by UUID

The new `--session-id=<id>` flag lets you resume a known session by its UUID, or start a brand-new session with a specific UUID. Useful in CI pipelines or scripts that need deterministic session identity.

**How to use:**
```bash
# Resume a known session
copilot --session-id=<uuid>

# Start a new session with a specific UUID
copilot --session-id=<new-uuid>
```

**Why it matters:** Gives scripts and automation full control over session continuity without relying on the auto-selection heuristic.

### `preMcpToolCall` Hook — Control Outgoing MCP Request Metadata

A new `preMcpToolCall` hook event fires before each outgoing MCP tool call. Hook providers can inspect and modify the request metadata (e.g., add tracing headers or enforce policies) before the request is sent to the MCP server.

**Configuration:**
```json
{
  "hooks": {
    "preMcpToolCall": [
      {
        "command": "~/.copilot/hooks/mcp-pre-call.sh"
      }
    ]
  }
}
```

**Why it matters:** Complements the existing `preToolUse` / `postToolUse` hooks with MCP-specific control over outgoing requests.

### `/chronicle cost-tips` — Personalized Token Cost Recommendations

The `/chronicle` command gains a new `cost-tips` subcommand that analyzes your session usage and provides personalized recommendations for reducing token consumption and cost.

**How to use:**
```
> /chronicle cost-tips
```

**Why it matters:** Helps token-based billing users identify expensive patterns and optimize their workflows.

### Secret Scanning for Commit Messages and PR Descriptions

The CLI now scans commit messages and PR descriptions for secrets before publishing them. Detected secrets are automatically redacted to prevent accidental exposure.

**Why it matters:** An extra safety net that catches secrets in prose text, not just in code files.

### `terminalProgress` Setting — OSC 9;4 Terminal Progress Indicators

A new `terminalProgress` setting controls whether the CLI emits OSC 9;4 progress codes. These codes allow terminals that support them (e.g., Windows Terminal) to display task progress in the taskbar or tab.

**How to configure:**
```json
{
  "terminalProgress": true
}
```

Set to `false` to disable if your terminal renders the escape sequences as visible noise.

### Other Improvements and Fixes

- **`/remote` respects org policy:** `/remote` commands now honour organisation remote-control and cloud-view policies; a clear error is displayed when the org has disabled remote access.
- **`/remote` usable mid-task:** The `/remote` command can now be invoked while the agent is actively working, not only between turns.
- **Faster MCP startup:** MCP tool loading at startup is significantly faster for users with many HTTP-based MCP servers.
- **Settings file stability:** The settings file no longer accumulates unrelated config keys when settings are updated by the CLI.
- **MCP OAuth persistence:** MCP servers that use OAuth stay connected when authentication was performed in a separate session.
- **Experimental mode indicator:** The experimental-mode indicator now appears persistently in the app header instead of as a one-time notification.
- **Loading indicator colour:** The loading spinner colour now matches the active mode (plan, autopilot, shell).
- **`postToolUse` in successful results:** `postToolUse` hooks can now inject `additionalContext` into successful tool results (previously only failed results were supported).
- **GitHub MCP web search immediately available:** The GitHub MCP web search tool is available at startup without requiring a `/mcp search` step first.
- **Input area responsive height:** The input area grows responsively with terminal height instead of capping at 3 lines.
- **Remote session failure visibility:** Startup failures for remote sessions are only shown when remote mode was explicitly requested (`--remote` or user config), reducing noise in local sessions.
- **Shell tool robustness:** Shell tool calls succeed even when the model omits the `description` parameter.
- **Token usage formatting:** Input token usage now correctly includes cached tokens, and formatting has been updated to clarify token counts.
- **Login prompt improvement:** The login prompt now more clearly warns when token storage falls back to insecure plain-text config.
- **`/memory show` documentation links:** `/memory show` now displays links to documentation for learning about and managing Copilot Memory.
- **GFM rendering fix:** GFM tables and blockquotes inside list items render correctly without a floating top border.
- **Subcommand completion Enter key:** Pressing Enter on a highlighted subcommand completion now inserts the selection instead of submitting the partial command.

---

## New in v1.0.49

Released: 2026-05-19

### `/memory` — Persistent Cross-Session Memory

The new `/memory` command lets you enable, disable, or inspect Copilot's persistent memory. When memory is on, the agent can store information (preferences, recurring patterns, useful context) that carries over across sessions.

**How to use:**
```
> /memory on
> /memory off
> /memory show
```

**Memory scopes:** Each stored memory item is scoped to either your user account (private) or a specific repository (shared with collaborators). Before saving anything, Copilot shows a permission prompt that names exactly who will be able to see the memory. Session timeline entries are annotated with `(for user)` or `(shared with repository collaborators)` accordingly.

**Why it matters:** Persistent memory allows Copilot to remember your preferences and project context without requiring you to repeat them at the start of every session.

### `/rubber-duck` — Independent Critique of Current Work (Experimental)

The `/rubber-duck` command invokes a separate agent to review and critique what the active agent has done so far. It provides a fresh perspective, surfaces blind spots, and may suggest alternative approaches.

**How to use:**
```
> /rubber-duck
```

**Why it matters:** Getting a second opinion mid-task can catch issues before they compound, especially during long or complex agent runs.

> ⚠️ This is an experimental feature. It may be annotated with `(experimental)` in the command picker.

### `/chronicle search` — Search Session Content by Keyword

The `/chronicle` command now supports a `search` subcommand that queries all session content (history, file changes, decisions) by keyword or topic.

**How to use:**
```
> /chronicle search "database migration"
> /chronicle search authentication
```

**Why it matters:** As sessions grow long, finding specific earlier context becomes difficult. Keyword search makes it fast to locate past decisions without scrolling through the full narrative.

### `/session id` — Display and Copy Current Session ID

`/session id` displays the current session ID and copies it to the clipboard, making it easy to reference the session in scripts, issue links, or hand-offs.

**How to use:**
```
> /session id
```

### `/exit print` — Print Session Before Exiting

`/exit print` prints the full session transcript to the terminal before the CLI closes.

**How to use:**
```
> /exit print
```

**Why it matters:** Useful for piping output, capturing logs in CI environments, or generating a human-readable record of a session without needing a separate `/share` step.

### `/mcp search` — Discover and Install MCP Servers (Experimental)

The new `/mcp search` subcommand lets you search the MCP server registry and install servers directly from within the CLI.

**How to use:**
```
> /mcp search <query>
> /mcp search database
```

> ⚠️ Experimental feature.

### `copilot plugin update --all` — Update All Plugins at Once

`/plugin update --all` updates every installed plugin in a single command instead of updating them one-by-one.

**How to use:**
```
> /plugin update --all
```

### `postToolUse` Hook `additionalContext` Now Injected as System Message

Previously, `additionalContext` returned by a `postToolUse` hook was silently discarded. It is now injected as a system message that the model can see and act on. This enables post-tool hooks to meaningfully influence subsequent model responses.

### Other Improvements and Fixes

- **Auto-link GitHub references:** The assistant now auto-links `owner/repo#number` references (issues and PRs) in responses.
- **Prompt mode loads workspace MCP sources:** Running with `-p` automatically loads workspace MCP server sources when the current folder is already trusted, matching interactive mode behaviour.
- **Alpine Linux (musl libc) support:** The CLI can now run on Alpine Linux.
- **"None" reasoning effort:** A new "None" option in the reasoning effort picker disables model reasoning entirely.
- **`auth.redirectPort` config option:** MCP servers can pin their OAuth callback to a fixed port with the new `auth.redirectPort` configuration key, useful in constrained network environments.
- **`COPILOT_PLUGIN_DIR_ONLY` env var:** Set this to disable automatic plugin discovery and use only the plugins in `--plugin-dir` — enabling deterministic plugin sets in CI/CD.
- **`--plugin-dir` and `--additional-mcp-config` in server/headless mode:** Both flags now work in `--server` / `--headless` mode.
- **Hooks fire for sub-agent tool calls:** `preToolUse`, `postToolUse`, `subagentStart`, and `subagentStop` hooks now fire correctly for tool calls made by sub-agents, not only top-level calls.
- **Experimental command annotation:** Slash commands that are experimental are now annotated with `(experimental)` in the help dialog and command picker.
- **Content-filtered responses show explanation:** When a model response is blocked by content filtering, the CLI now displays an explanation instead of a blank assistant turn.
- **Auto-update downloads platform-specific package:** Auto-update now fetches the smaller platform-specific build instead of the universal package.
- **Repo hooks load in prompt mode:** Hooks in `.github/hooks/` now load when running with `-p` if the folder is already trusted.
- **Input prompt collapses when empty:** The input prompt shrinks to a single line when empty and grows naturally as you type.
- **MCP stdio servers show type as `stdio`:** The display type for MCP stdio servers is now `stdio` instead of `local`.
- **Cursor positioning and wide-character rendering fixes:** Cursor positioning in input fields and text copying from the scroll view both work correctly with CJK characters and emoji.

---

## New in v1.0.48

Released: 2026-05-14

### Model Picker Shows Actual Token Prices

The `/model` picker now displays actual token prices for token-based billing users, replacing the previous dot indicator system. Users on token-based billing plans can see precise per-token pricing for each model directly in the picker, making cost estimation more transparent.

**Why it matters:** You can now compare real prices at a glance instead of interpreting opaque indicators before selecting a model.

### Instruction Files: Unquoted Glob Patterns in `applyTo` Now Work Correctly

Instruction files that use unquoted glob patterns in the `applyTo` frontmatter field (e.g., `applyTo: **/*.ts`) are now applied correctly. Previously, unquoted wildcard patterns were not matched, so the instruction file was silently skipped for all files.

**Example — now works as expected:**
```yaml
---
applyTo: **/*.ts
---
Always use strict TypeScript — no `any` types.
```

**Why it matters:** Many editors and tools generate `applyTo` lines without quotes. These patterns now work without needing to add quotes manually.

### `/context` Shows Correct Token Limits for All Models

`/context` now displays the correct maximum token limit for whichever model is active, instead of always showing 128k regardless of the model. Models with larger context windows (e.g., 200k) now report their actual limit.

**Why it matters:** Accurate context window information helps you plan how much content to include before hitting limits.

### GitHub MCP Server Auto-Disabled in Azure DevOps Workspaces (Prompt/Headless Mode)

The built-in `github-mcp-server` is now automatically disabled in Azure DevOps-only workspaces when running in prompt (`-p`) or headless mode, matching the existing behavior in interactive mode. This prevents authentication errors and irrelevant GitHub API calls in Azure DevOps pipelines.

### `/ask` Dialog No Longer Prompts for Follow-Up Replies

The `/ask` dialog no longer shows a follow-up input prompt it cannot receive. The dialog now closes cleanly after displaying its answer, removing a confusing empty input field.

### Skill Content: YAML Frontmatter Metadata No Longer Sent to Model

When skill content is injected into the model's context, the YAML frontmatter block (metadata such as `ID`, `Version`, `Author`, `Tags`) is now stripped before injection. Only the actual skill instructions reach the model. This reduces wasted tokens and keeps skill metadata out of the model context.

### CJK Characters and Emoji Render Without Blank Gaps

Input text containing CJK (Chinese, Japanese, Korean) characters or emoji no longer displays blank gaps between lines. The renderer now correctly accounts for double-width characters.

### Terminal Cursor Positioning Fixed

The terminal cursor now positions correctly on the input field rather than on decorative UI elements such as the selected tab indicator.

---

## New in v1.0.47

Released: 2026-05-13

### `/fork` Accepts an Optional Name

The `/fork` command now accepts an optional name argument. The new forked session is immediately identifiable by that name, and the sessions dialog shows the origin session so you always know where a fork came from.

**How to use:**
```
> /fork
> /fork my-experiment
```

**Why it matters:** Named forks are easier to find later with `/resume`; the origin label in the sessions dialog makes it clear which sessions are related.

### Copilot Max — Correct Models Shown for Subscription Tier

Copilot Max subscribers now see only the models available to their subscription tier in the `/model` picker. Previously, the picker could show models that were not accessible under the Max plan, leading to unexpected errors when selecting them.

**Why it matters:** No more confusion over which models you can actually use — the picker now reflects your subscription accurately.

### j/k Keys for Navigation in the `/diff` View

The `/diff` view now supports `j` and `k` for scrolling down and up respectively, matching the Vim-style navigation already available in other pickers.

**How to use:**
```
> /diff
# then press j to scroll down, k to scroll up
```

**Why it matters:** Faster keyboard-only navigation through large diffs without reaching for arrow keys.

### `--resume` Supports Cloud Agent Sessions with No Branch Changes

`--resume` can now resume a Copilot cloud agent session even when the agent has not yet pushed any commits to its branch. Previously, resuming such sessions failed with an error.

**Why it matters:** You can pick up cloud agent sessions from the very start of their work, before any code has been pushed.

---

## New in v1.0.46

Released: 2026-05-12

### Deprecation Warning for Outdated CLI Versions

The CLI now displays a warning when your installed version is deprecated and continued use may result in loss of premium model access. You will see an inline notice prompting you to run `/update`.

**Why it matters:** Ensures you know before premium model access is silently reduced, giving you time to upgrade without disruption.

### Read-Only `gh` CLI Commands Auto-Approved

Read-only `gh` CLI commands — including `list`, `view`, `status`, `diff`, and similar — are now automatically approved without requiring a confirmation prompt. Only write operations (creating issues, merging PRs, etc.) still require approval.

**Why it matters:** Fewer interruptions during autopilot sessions; information-gathering steps proceed without manual confirmation.

### Diff View Wraps Long Lines at Terminal Width

Long lines in diff output now wrap at the terminal width instead of being truncated. Previously, long lines were cut off and could not be read in full without additional tooling.

### PowerShell Starts Correctly as a .NET Global Tool Shim

PowerShell now starts correctly when `pwsh` is installed as a .NET global tool shim (a common installation pattern on Windows). Previously this setup caused launch failures.

### Sessions No Longer Crash with ERR_HTTP2_INVALID_SESSION

A bug that caused sessions to crash mid-turn with `ERR_HTTP2_INVALID_SESSION` errors has been fixed. Sessions now recover cleanly from transient HTTP/2 connection issues.

---

## New in v1.0.45

Released: 2026-05-11

### `/autopilot` Slash Command — Toggle Modes Directly

A new `/autopilot` slash command lets you toggle between interactive and autopilot modes without cycling through all modes with Shift+Tab.

**How to use:**
```
> /autopilot
```

**Why it matters:** Faster mode switching — jump directly into or out of autopilot without pressing Shift+Tab multiple times.

> **Full guide:** See [Autopilot Mode](17-autopilot-mode.md) for permissions, continuation limits, and examples.

### `/fork` Command — Fork Session into Independent Copy

The new `/fork` command duplicates the current session into a new, fully independent session. The forked session starts with the same conversation history and context as the original but diverges from that point forward.

**How to use:**
```
> /fork
```

**Why it matters:** Explore an alternative approach without losing your current session. Fork before a risky set of changes, then resume the original if things go wrong.

### OpenTelemetry Output Aligns with GenAI Semantic Conventions

OpenTelemetry output now follows the GenAI semantic conventions:

- **MCP tool calls** now emit standard `tool_call` spans instead of custom span types.
- **New `gen_ai.client.operation.duration` metric** tracks tool execution time.

This improves compatibility with observability platforms (Datadog, Honeycomb, Jaeger, etc.) that expect the standard GenAI conventions.

### Windows PowerShell Fallback

On Windows, if PowerShell 7+ (`pwsh`) is not available, Copilot CLI now automatically falls back to Windows PowerShell (`powershell.exe`). Previously, the CLI would fail if `pwsh` was not installed.

### `agentStop` Hook Fires Correctly on `task_complete`

The `agentStop` hook now fires reliably when the agent stops via `task_complete`. Previously, the hook was not triggered in that code path.

### Faster Startup on Terminals with Limited OSC Support

The CLI now starts up to **~1.5 seconds faster** on terminals with limited OSC color query support (e.g., some SSH sessions, Windows Terminal configurations). The OSC color probe now times out quickly instead of waiting for a response that never comes.

### Session Resume Fixed for Extension Permission Prompts

Sessions that ended while an extension permission prompt was displayed can now be resumed cleanly. Previously, resuming such a session produced a **"Session file is corrupted"** error.

### Other Fixes and Improvements

- **Windows PowerShell fallback** — `powershell.exe` is used automatically when `pwsh` is unavailable (v1.0.45+)

---

## New in v1.0.44

Released: 2026-05-08

### Slash Commands Mid-Input and Multiple Skills in One Message

Slash commands can now appear anywhere in your input — you no longer need to start a message with `/` to invoke one. This also unlocks invoking **multiple skills** in a single message by including more than one skill reference inline.

**How to use:**
```
> Let me ask /skills python-expert and /skills security-audit to review this code
> Summarize this and /clear after you're done
```

**Why it matters:** More natural, flexible prompting — combine context, questions, and commands in one send.

### `userPromptSubmitted` Hook — Bypass the LLM

A new `userPromptSubmitted` hook event fires when the user submits a prompt, before the LLM is called. Hook scripts can now **handle the request directly** and return a response, bypassing the model entirely. This enables fully programmatic responses for specific prompt patterns.

**Configuration:**
```json
{
  "hooks": {
    "userPromptSubmitted": [
      {
        "command": "~/.copilot/hooks/prompt-router.sh"
      }
    ]
  }
}
```

The hook receives the user prompt via stdin. If the script exits `0` and writes a non-empty response to stdout, that response is used as the AI reply — no model call is made. Exit non-zero to let the prompt continue to the LLM as normal.

**Why it matters:** Enables instant, deterministic responses for FAQs, template-based replies, or local tool integrations without consuming model quota.

### `prerelease` Argument for `/update` and `copilot update`

Both the slash command and the CLI command now accept an optional `prerelease` argument to fetch the latest prerelease build:

```
> /update prerelease
```

```bash
$ copilot update prerelease
```

**Why it matters:** Easy access to the latest features before the stable release, without manual download.

### Other Fixes and Improvements

- **`/add-dir` path completion** no longer flickers or gets intercepted by `@` and `#` pickers
- **Faster `/user list` and `/user switch`** for multi-account users
- **Shell aliases and rc file settings** now work correctly in `!` commands (e.g., `!ll`, `!myalias`)
- **Quota display** correctly shows remaining usage for Free users (previously always showed 100% used)
- **Tool permissions** granted in autopilot mode are now preserved after `/clear` — no need to re-approve
- **Effort level** applies correctly when switching models via the `/model` picker
- **Ctrl+C** while a permission prompt is pending no longer causes the CLI to hang
- **Project info** remains visible in the slash command picker when no results match the filter
- **Invalid URLs** in `settings.json` no longer crash CLI startup — they are skipped with a warning
- **Timeline** shows the resolved model for rubber-duck sub-agents (e.g. `Rubber-duck(claude-opus-4.7)`)

---

## New in v1.0.43

Released: 2026-05-06

### Security Fix — RCE Protection for Nested Bare Repositories

A critical security fix protects against remote code execution triggered by malicious bare repositories nested inside a project directory. Users should upgrade immediately.

> 🔒 **Advisory:** [GHSA-9ccr-r5hg-74gf](https://github.com/github/copilot-cli/security/advisories/GHSA-9ccr-r5hg-74gf)

**Why it matters:** Prevents a class of supply-chain attacks where a nested bare repo could execute arbitrary code on your machine.

### Username Toggle in `/statusline`

The `/statusline` picker now includes a **`username`** item that displays your active GitHub account in the footer. Useful when switching between personal and work accounts.

```
> /statusline username
```

**Why it matters:** Quickly confirm which account is active without leaving the session.

### Auto Mode — Server-Side Model Routing

`auto` model mode now uses **server-side routing** to pick the best model in real time based on your request. The model selection adapts dynamically rather than being resolved once at session start.

```bash
copilot --model auto
```

**Why it matters:** You get the most appropriate model for each turn without manually switching.

### MCP Child Processes Fully Terminated on Session End

MCP server child processes launched via `npx`, `uvx`, or similar spawners are now **fully terminated** when a session ends. Previously, orphaned processes could linger in the background.

**Why it matters:** Cleaner resource management — no ghost processes accumulating across sessions.

### Download Progress for `/update`

Running `/update` or `copilot update` now shows a **download progress indicator** while the new version is being fetched.

**Why it matters:** Better visibility into update status, especially on slow connections.

### Other Fixes and Improvements

- **Resume prompt** now shows the correct session name when multiple sessions are active simultaneously.

---

## New in v1.0.42

Released: 2026-05-06

### `-C <directory>` Flag — Change Working Directory on Start

A new `-C <directory>` flag lets you start Copilot CLI in a specific directory without `cd`-ing first, following the same convention as `git -C`.

```bash
# Start a session rooted in ~/projects/myapp
copilot -C ~/projects/myapp

# Combine with -p for a non-interactive one-shot prompt
copilot -C ~/projects/myapp -p "What tests are failing?"
```

**Why it matters:** Useful in scripts, aliases, and CI pipelines where the calling directory may differ from the project root.

### MCP Server Failure Warnings Now Include stderr Output

When an MCP server fails to connect, the warning message now includes the server's **stderr output**. This makes it much easier to diagnose why a server refused to start (missing env vars, wrong port, etc.).

**Why it matters:** Eliminates the need to run the server binary manually just to see its error output.

### Improved `/mcp show` Hint for Servers with Spaces in Their Name

When an MCP server whose name contains whitespace fails to start, the CLI now suggests a **directly runnable `/mcp show <server-name>`** command (with the name quoted correctly) rather than a generic hint.

**Why it matters:** One-click copy-paste command to inspect the failing server instead of having to figure out quoting manually.

### Rubber-Duck Agent for GPT Sessions (Experimental)

A new **rubber-duck agent** is available in `/experimental` for GPT-powered sessions. Powered by Claude, it provides a second-opinion sounding board within your session.

```
> /experimental enable
> /agent rubber-duck
```

**Why it matters:** Handy for talking through a problem and getting a fresh perspective without leaving the CLI.

### Remote Session Export Expanded

Remote session export (`/share` with `--remote`) now supports **non-GitHub repositories** and **repo-less directories**, not just GitHub-hosted repos.

**Why it matters:** Teams using other VCS hosts or working outside a git repo can now share sessions remotely.

### Other Fixes and Improvements

- **Exit message** resume command shows the **session ID** instead of an auto-generated name when the session has not been manually renamed.
- **False "session in use" warning** no longer appears after choosing "Go back" when resuming a session.
- **Enter key** no longer gets permanently stuck after cancelling a request.
- **Exit summary suppressed** when the session has no user messages and no saved session to resume.
- **Windows:** CLI updates no longer fail with `ENOENT` when a transient `EPERM` occurs during package extraction.

---

## New in v1.0.41

Released: 2026-05-05

### Faster Startup — Auth Resolves in Background

The CLI now renders the interactive UI **immediately** while authentication resolves in the background. You can start typing your first prompt before the auth handshake completes, reducing the time to first interaction.

**Why it matters:** Noticeably snappier start on slower networks or when token refresh is needed.

### Shell Completions Auto-Install

Shell completions for **bash, zsh, and fish** are now **automatically installed on first run** and refreshed automatically after `copilot update`. No manual `copilot completion <shell>` step is required.

**How to use:**

```bash
# Completions are set up for you on first launch.
# To manually regenerate at any time (v1.0.37+):
copilot completion bash >> ~/.bashrc
copilot completion zsh  >> ~/.zshrc
copilot completion fish > ~/.config/fish/completions/copilot.fish
```

**Why it matters:** New installs get working Tab completions out of the box.

### `--attachment` Flag in Non-Interactive Mode

The non-interactive (`-p` / `--prompt`) mode now accepts an `--attachment` flag to attach **images or native documents** to the initial prompt.

```bash
copilot -p "Describe the diagram" --attachment diagram.png
copilot -p "Summarize this document" --attachment report.pdf
```

**Why it matters:** Enables automated pipelines to pass files directly to the model without an interactive session.

### Experimental MCP Tasks

MCP tools that declare `taskSupport: "required"` now run as **non-blocking background agents** when experimental mode is enabled. Background tasks are trackable with the `list_agents` and `read_agent` tools.

**How to enable:**

```
> /experimental on
```

or via the CLI flag:

```bash
copilot --experimental
```

**Why it matters:** Long-running MCP tool calls no longer block the session; you can continue working while the task runs.

### Extensions in Prompt Mode

Extensions now load when using prompt mode (`-p`). **User-level extensions** load by default; **project extensions and management tools** require an opt-in env var:

| Scope | Behaviour |
|-------|-----------|
| User extensions | Load automatically in `-p` mode |
| Project extensions & management tools | Require `GITHUB_COPILOT_PROMPT_MODE_EXTENSIONS=true` |

```bash
GITHUB_COPILOT_PROMPT_MODE_EXTENSIONS=true copilot -p "Run project setup"
```

### Other Fixes and Improvements

- **Remote session errors** now display your logged-in account and tailored remediation steps.
- **Markdown formatting** renders inside `ask_user` prompt questions from the agent.
- **Slash command picker** now searches command descriptions and underlines matched characters.
- **Memory tool** confirmation prompt shows the scope (`repository` or `user`) when requesting permission to store a memory.
- **`--attachment` @-mention completion** works for `./` paths; no trailing space added for directories; project files shown before workspace roots.
- **Windows stability:** Works around a V8 crash in Node 24.x.
- **Windows packaging:** Extraction no longer crashes when antivirus or filesystem locks cause transient `EPERM` errors.
- **Unicode:** Session files containing Unicode line separator characters load correctly.
- **Reasoning effort picker** hint text now correctly reads "Esc to cancel".
- **File edit reliability** improved by better recovery from fuzzy or misaligned edit blocks.
- **Streaming animations** stay smooth on slow or busy hosts.
- **SQL todo timeline** entries display more accurately for `INSERT OR IGNORE`/`REPLACE` and blocked status updates.
- **Large output guidance** correctly references the configured grep tool name.
- **Plugin marketplace** installation via git SSH URL (e.g. `git@github.com:owner/repo`) now works correctly.
- **Assistant responses** no longer contain spurious system notification XML tags.

---

## New in v1.0.40

Released: 2026-05-01

### MCP Servers: Headless OAuth with `client_credentials`

MCP servers can now authenticate using the **`client_credentials` OAuth 2.0 grant type**, enabling fully headless authentication without opening a browser. This is ideal for CI/CD pipelines and server environments where interactive login is not possible.

**How to configure:**

```json
{
  "mcpServers": {
    "my-api-server": {
      "url": "https://my-mcp-server.example.com/mcp",
      "auth": {
        "type": "oauth2",
        "grant_type": "client_credentials",
        "client_id": "your-client-id",
        "client_secret": "your-client-secret",
        "token_url": "https://auth.example.com/oauth/token"
      }
    }
  }
}
```

**Why it matters:** Automation workflows and CI pipelines can now connect to authenticated MCP servers without any manual browser-based login step.

### Autopilot Default Continuation Limit

Autopilot mode now applies a **default limit of 5 autonomous continuations**. Previously, autopilot would run without a cap unless you explicitly set `--max-autopilot-continues`. This change prevents runaway execution out of the box.

Override the default:

```bash
copilot --max-autopilot-continues 20   # raise the limit
copilot --max-autopilot-continues 0    # remove the limit entirely
```

**Why it matters:** Safer defaults — expensive or long-running autopilot tasks now stop at a sensible boundary without any extra flags.

### `COPILOT_HOME` Replaces `--config-dir`

The `--config-dir` flag is **deprecated** in favour of the `COPILOT_HOME` environment variable. Both still work, but `COPILOT_HOME` is the recommended way to point the CLI at a non-default config directory.

```bash
# Deprecated (still works)
copilot --config-dir /custom/config/path

# Recommended (v1.0.40+)
export COPILOT_HOME=/custom/config/path
copilot
```

`COPILOT_HOME` also propagates correctly to plugin subcommands — a bug that affected `--config-dir` in earlier versions.

### `/chronicle` Available to All Users

The `/chronicle` command — along with **session history and file tracking** — is now available to all users, not just those in an early-access group.

```
> /chronicle         # View a narrative history of what this session has done
```

Use `/chronicle` to get a concise, human-readable account of all the changes and actions taken in the current session — useful for writing commit messages, reviewing work, or handing off to a colleague.

### Skills as Slash Commands in ACP Clients

Skills are now exposed as **slash commands inside ACP client sessions** (e.g. Zed), matching the experience already available in the interactive CLI. Any skill you have enabled appears as a `/skill-name` command in the ACP client's command picker.

### `/research` Uses Orchestrator/Subagent Architecture

The `/research` command now runs with an **orchestrator/subagent model** for more thorough and reliable deep research results. The orchestrator delegates parallel investigation threads to subagents and synthesises the findings into the final report.

**Why it matters:** More complex research tasks complete faster and produce higher-quality results through parallel investigation.

### Azure DevOps Repositories: GitHub MCP Auto-Disabled

When Copilot CLI detects an **Azure DevOps repository** as the working context, the built-in GitHub MCP server is automatically disabled. This avoids authentication errors and irrelevant GitHub API calls in environments that use Azure DevOps instead of GitHub.

### ACP Clients Display Live Plan

ACP clients (e.g. Zed) now display the **agent's live plan** as it progresses through multi-step tasks, matching the plan-mode view already available in the interactive CLI.

### Prompt Mode Opt-In for Repo Hooks and Workspace MCP

Prompt mode (`-p` / `--prompt`) now applies **secure-by-default behaviour** for two features that could cause unexpected side effects in automated pipelines:

| Feature | Opt-in env var |
|---------|---------------|
| Repository hooks (AGENTS.md, `.instructions.md`, etc.) | `GITHUB_COPILOT_PROMPT_MODE_REPO_HOOKS=1` |
| Workspace MCP servers (`.mcp.json`) | `GITHUB_COPILOT_PROMPT_MODE_WORKSPACE_MCP=1` |

Without the opt-in env var, prompt mode ignores repo hooks and workspace MCP. Set the relevant variable to restore the previous behaviour.

### Other Fixes and Improvements

- **`/clear` and `/new`** now reset the active custom agent selection, so you start fresh without a stale agent context.
- **`Ctrl+C` and double-`Esc`** remove pending queued messages **one at a time** instead of clearing all queued messages at once.
- **Slash command suggestions** now rank prefix matches above fuzzy matches for more predictable autocompletion.
- **Remote session statusline** shows the remote working directory and branch instead of local context.
- **Session resume picker** no longer shows duplicate entries for the same Mission Control-backed session.
- **Mouse selection** works while the `/ask` response dialog is open, so its content can be highlighted and copied.
- **`/update`** no longer re-submits the original `-i` prompt after restarting.
- **`copilot plugin list`** shows the correct version after running `copilot plugin update`.
- **MCP OAuth tokens** cache correctly when multiple servers share the same URL but use different static OAuth client IDs.
- **MCP tool names** with dots or other invalid characters are now sanitized correctly.

---

## New in v1.0.39

Released: 2026-04-28

### Background Task with `Ctrl+X → B`

While a task or shell command is running, press `Ctrl+X` then `B` to move it to the background. The task continues running but returns you to the input prompt so you can continue other work. Monitor background tasks with `/tasks`.

**How to use:**

```
Ctrl+X → B    # Move the current running task or shell command to the background
> /tasks       # Check status of background tasks
```

**Why it matters:** Long-running operations (builds, tests, analysis) no longer block your input prompt — send them to the background and keep working.

### `/remote` Status Shows Actionable Hints

The `/remote` status output now shows **actionable hints** tailored to each connection state. Instead of just reporting the current state, it tells you exactly what to do next.

**How to use:**

```
> /remote
```

The output will now include a suggested next step (e.g. how to enable remote control, how to connect from another terminal, or what is preventing a connection).

**Why it matters:** No more guessing what a remote-control state means — the CLI tells you the next action directly in the output.

### `--resume` Session Picker Improvements

The session picker (opened with `--resume` / `/resume`) has an improved **tab layout**, enhanced **status display**, and **progressive loading** so the picker opens immediately and populates as sessions are fetched.

**Why it matters:** Large session histories now load faster, and the improved layout makes it easier to spot the right session at a glance.

### Slash Command Argument Picker Opens Immediately

The slash command argument picker now opens as soon as you type an exact command name, without requiring a trailing space. Previously you had to type `/command ` (with a space) before options appeared.

**How to use:**

```
> /model       # argument picker opens immediately — no space needed
```

### ACP Session Enhancements

For integrations using the **Agent Communication Protocol (ACP)** to connect external clients to Copilot CLI:

- **allow-all toggle** — ACP clients can now enable or disable allow-all permission mode via session configuration, without requiring a user to type `/allow-all` in the CLI.
- **Additional slash commands** — `/compact`, `/context`, `/usage`, and `/env` are now available within ACP sessions (previously these were interactive-only commands).

### Other Fixes

- **Pipe errors** — transient pipe errors on child process stdio streams no longer cause crashes or trigger false crash reports.

---

## New in v1.0.37

Released: 2026-04-27

### Location-Based Permission Persistence (Now Default)

Approvals you grant for tool calls (e.g. allowing a shell command or file write) are now automatically remembered for the current directory and carried over into future sessions from the same location. You no longer need to re-approve the same operations each time you restart.

Previously this behaviour required opting in; it is now enabled for all users by default.

**Why it matters:** Repeat tasks in the same project no longer require re-approving each permission from scratch — your approval history follows the directory.

### Shell Completion Scripts (`copilot completion`)

A new `copilot completion` subcommand generates static shell completion scripts for subcommands, flags, and known choice values.

**How to use:**

```bash
# Generate and install completions for your shell
copilot completion bash >> ~/.bashrc
copilot completion zsh  >> ~/.zshrc
copilot completion fish > ~/.config/fish/completions/copilot.fish

# Then reload your shell
source ~/.bashrc   # or exec zsh / exec fish
```

**Why it matters:** Tab-completion for CLI subcommands and flags without needing a live process.

### Session Picker Sort Order (`s` key)

In the `/resume` session picker, press `s` to cycle through sort orders:

| Sort Order | Description |
|------------|-------------|
| Relevance  | Default; matches by name/branch similarity |
| Last used  | Most recently active session first |
| Created    | Newest session first |
| Name       | Alphabetical by session name |

### `/ask` Responses Render Markdown

Responses from `/ask` now render full markdown — including tables, code blocks, bold/italic text, and formatted links — rather than plain text.

**How to use:**

```
> /ask What are the differences between /compact and /clear?
```

The answer will now appear with proper formatting.

### Skill Picker Stays Visible with Errors

The skill picker list remains fully visible even when some skills have load errors or configuration warnings. Previously a skill error could truncate the visible list; now all entries are shown alongside any error indicators.

### Other Fixes and Improvements

- **Model change notification** — re-selecting the currently active model or effort level no longer shows a redundant change notification
- **Clipboard on Linux** — clipboard write operations no longer leak X11 display handles
- **Pending message indicator** — displays correctly when shown alongside prompt frames
- **Detached HEAD detection** — fixed a bug where detached HEAD state always returned false after switching to `git branch --show-current`
- **ACP model config** — model config options now include `description` and metadata fields for clients using the `configOptions` API

---

## New in v1.0.36

Released: 2026-04-24

### Subcommand Picker Selection Indicator

The subcommand completion picker now shows a **❯** indicator next to the highlighted item, making it easier to see which option is currently selected before pressing `Tab` or `Ctrl+Y` to accept it.

### Double `Esc` to Cancel In-Flight Work

Cancelling an in-flight AI operation now requires pressing `Esc` **twice** in quick succession. A single `Esc` still cancels typed input or closes pickers. This prevents accidental interruptions when you accidentally brush the Escape key mid-task.

**How to use:**

```
Esc         # Clears the current input line / closes a picker
Esc Esc     # Cancels the AI operation currently in progress
```

### `/keep-alive` Available Without Experimental Mode

`/keep-alive` is now a standard command that prevents your system from going to sleep while Copilot CLI is active — no need to enable `/experimental` first.

**How to use:**

```
> /keep-alive
```

**Why it matters:** Long autopilot or fleet runs on laptops were interrupted by system sleep. Now you can prevent that without enabling the experimental feature flag.

### `/remote on` / `/remote off` Subcommands

The `/remote` command has been extended:

- `/remote` now shows the **current remote control status**
- `/remote on` enables remote control
- `/remote off` disables remote control

```
> /remote       # show current status
> /remote on    # enable remote control
> /remote off   # disable remote control
```

### `changes` Statusline Toggle

A new `changes` item is available for the statusline. It shows the number of **lines added and removed** in the current session, similar to a git diff summary.

**How to use:**

```
> /statusline changes
```

Toggle it off again with the same command.

### `preToolUse` Matcher Fix

A bug was fixed where the `matcher` field on `preToolUse` hooks was ignored. After upgrading to v1.0.36, hooks with a `matcher` will run **only for tool names whose full string matches the regex**. If you have hooks without a `matcher`, they continue to run for all tools.

> ⚠️ **Behavior change in v1.0.36:** If your `preToolUse` hooks relied on `matcher` being ignored (i.e., they were always firing), verify your matcher patterns after upgrading.

### Custom Instruction Files in `.gitignored` Directories

Instruction files placed in `.gitignored` directories — such as `.github/instructions/` when `.github/` is gitignored — now load correctly. Previously, Copilot CLI skipped these files if their parent directory appeared in `.gitignore`.

### Clearer Multiple-License Error

When multiple Copilot licenses are detected for your account, the error message now includes a **direct link** to the GitHub settings page where you can resolve the conflict.

### Disabled Skills Hidden from Slash Command List

Skills that have been disabled no longer appear in the slash command picker. Previously, disabled skills still showed up as slash command suggestions even though they could not be invoked.

### Claude Opus 4.6 — Medium Reasoning Effort by Default

Claude Opus 4.6 now uses **medium reasoning effort** by default (previously high). This reduces latency and premium request consumption for typical Opus 4.6 tasks. Switch to a higher effort level with `/model` if you need maximum depth for a specific task.

### Other Notable Changes

- **Debug logs / feedback bundles:** Saving logs no longer overwrites existing archive files — a unique filename is generated each time.
- **Custom agents, skills, and commands from `~/.claude/`:** These are no longer loaded by Copilot CLI (extends the v1.0.35 isolation change to cover custom commands in addition to agents and skills).

---

## New in v1.0.35

Released: 2026-04-23

### Tab-Completion for Slash Command Arguments

Slash commands now support tab-completion for their arguments and subcommands. Start typing a command and press `Tab` to complete argument names, subcommand options, and values.

**How to use:**

```
> /session <Tab>          # shows: checkpoints, files, plan, rename, delete, delete-all
> /model <Tab>            # shows available model IDs
> /resume <Tab>           # shows recent session IDs and names
```

**Why it matters:** Faster command entry with fewer typos — no more guessing subcommand names.

### `Ctrl+Y` to Accept Completions

You can now press `Ctrl+Y` (in addition to `Tab`) to accept the highlighted option in completion popups — including `@`-mentions, path completions, and slash command completions.

**Why it matters:** Adds a second familiar keybinding for completion acceptance, useful when `Tab` is already bound in your terminal.

### `/session delete` Subcommands

New subcommands let you delete sessions without leaving the CLI:

```
# Delete a specific session by ID (or 7+ char prefix)
> /session delete <session-id>

# Delete all sessions at once
> /session delete-all
```

In the session picker (`/resume`), press `x` on any entry to delete it immediately.

**Why it matters:** Previously you had to manage sessions manually on disk. Now you can clean up old sessions without leaving the CLI.

### `--name` Flag and Resume by Name

Name sessions at startup with `--name`, then resume them later by name:

```bash
# Start a named session
copilot --name "auth-refactor"

# Resume by name (in addition to session ID)
copilot --resume auth-refactor
```

Within a session, `/rename` still works to name or rename the current session.

**Why it matters:** Easier to track long-running work — meaningful names are simpler to remember than session ID prefixes.

### Session Picker Improvements

The `/resume` session picker now shows:
- **Branch name** for each session
- **Idle / in-use status** so you can tell at a glance which sessions are active
- **Improved search** with cursor support for filtering sessions

### `COPILOT_GH_HOST` Environment Variable

Set `COPILOT_GH_HOST` to override the GitHub hostname used by the CLI. This takes precedence over `GH_HOST`, making it easy to point the CLI at a GitHub Enterprise Server instance independently of other tools.

```bash
export COPILOT_GH_HOST=github.example-enterprise.com
copilot
```

**Why it matters:** Teams on GHES can now configure Copilot CLI's GitHub endpoint separately from other `gh`-based tools.

### User Settings Separated from Internal State

User-editable settings are now stored in `~/.copilot/settings.json`, separate from `~/.copilot/config.json` which holds internal CLI state. If you have a `config.json` with user preferences, they will continue to work — the split is transparent.

> ⚠️ **Note:** `settings.json` is the new home for user-facing configuration options like `model`, `theme`, and `continueOnAutoMode`. Direct edits to `config.json` still work for now, but prefer `settings.json` for new entries.

### `continueOnAutoMode` Config Option

Add `continueOnAutoMode: true` to `~/.copilot/settings.json` to automatically switch to the `auto` model when you hit a rate limit, instead of pausing the session:

```json
{
  "continueOnAutoMode": true
}
```

**Why it matters:** Keeps long autopilot or fleet runs moving even when a specific model's quota is exhausted — Copilot switches to `auto` and continues without interruption.

### HTTP Hook Support

Hooks can now POST JSON payloads to a configured URL instead of running a local shell command. This enables server-side hook handling for team workflows, CI integration, and audit logging.

**How to configure:**

```json
{
  "hooks": {
    "preToolUse": [
      {
        "url": "https://hooks.example.com/copilot/pre-tool",
        "matcher": { "tool_name": "shell" }
      }
    ],
    "postToolUse": [
      {
        "url": "https://audit.example.com/copilot/tool-events"
      }
    ]
  }
}
```

The hook endpoint receives the same JSON payload that shell-based hooks receive via stdin. The endpoint should respond with a JSON body in the same format as shell hooks return via stdout.

**Why it matters:** Teams can centralise hook logic on a server rather than distributing scripts to every developer machine.

### Session Selector: Branch and Status Visibility

The session picker (opened with `/resume` or `--resume` without an argument) now shows:
- The **git branch** active in each session
- Whether each session is **idle** or **in-use**

This makes it much easier to identify the right session when you have many open.

### Shell Escape Uses `$SHELL`

The `!` shell escape command now uses your `$SHELL` environment variable when it is set, instead of always invoking `/bin/sh`. This means your preferred shell (zsh, fish, etc.) is used for shell-escape commands.

### `/usage` Contribution Graph

The `/usage` command now includes a **GitHub-style contribution graph** showing your usage history. The graph adapts to your terminal's color mode and falls back to distinct glyphs in no-color terminals.

### Other Notable Changes

- **`--continue` prefers CWD:** `--continue` now resumes the most recent session from the current working directory first, rather than the globally most recently touched session.
- **Plugins take effect immediately:** Installed plugins are now active without requiring a CLI restart.
- **MCP server names:** Server names with spaces and special characters are now supported in MCP config.
- **LSP timeouts:** LSP server entries in `lsp.json` support `spawnTimeout`, `initializationTimeout`, and `warmupTimeout` fields for fine-grained control.
- **Sync task blocking:** Sync task calls (`mode: "sync"` in the task tool) now block until completion under `MULTI_TURN_AGENTS` mode; sync tasks no longer return a reusable `agent_id` — use `mode: "background"` for follow-ups.
- **Custom agent name in statusline:** The active custom agent's name is shown in the statusline footer and can be toggled via `/statusline`.
- **Clipboard error on Linux:** A helpful error message with install instructions is shown when `wl-clipboard` or `xclip` is missing.
- **`~/.claude/` isolation:** Custom agents and skills stored in `~/.claude/` are no longer incorrectly loaded as Copilot project config.

---

## New in v1.0.34

Released: 2026-04-20

### "Session Rate Limit" Error Message

Rate limit errors now say **"session rate limit"** instead of "global rate limit", clarifying that the limit applies to the current session rather than your entire account.

---

## New in v1.0.33

Released: 2026-04-20

### `--resume` / `--continue` Auto-Inherits `--remote`

When you resume a remote session using `--resume` or `--continue`, the `--remote` flag is now automatically inherited — you no longer need to re-specify it.

**Before v1.0.33:**
```bash
copilot --resume <session-id> --remote
```

**Now:**
```bash
copilot --resume <session-id>   # --remote inherited automatically
```

**Why it matters:** Fewer flags to remember when picking up a remote session.

### New Slash Command Aliases

Several new short aliases have been added for frequently used commands:

| Alias | Maps to | Purpose |
|-------|---------|---------|
| `/upgrade` | `/update` | Update the CLI to the latest version |
| `/bug` | `/feedback` | Report a bug or submit feedback |
| `/continue` | `/resume` | Continue/resume a previous session |
| `/release-notes` | `/changelog` | View recent release notes |
| `/export` | `/share` | Export or share the current session |
| `/reset` | `/clear` | Reset conversation history |

### Slash Command Picker Suggests Similar Commands

If you type an unrecognized or misspelled slash command, the picker now suggests the closest matching commands instead of just showing a generic error.

**How to use:**

```
> /changelg
  Did you mean: /changelog?
```

**Why it matters:** Reduces frustration from typos and makes command discovery easier.

### `ctrl+t` Reasoning Toggle Listed in Help

The `ctrl+t` keyboard shortcut for toggling model reasoning display is now listed in the `/help` overlay and `?` shortcut panel, making it more discoverable.

### Sub-Agents in Auto Mode Inherit Session Model

When using `auto` model selection, sub-agents launched during a session now inherit the same model automatically rather than defaulting to a different one.

### Usage Limit Warnings Updated to 50% and 95%

Usage warnings now fire at **50%** and **95%** of your weekly premium request limit (previously 75% and 90%), giving you earlier notice before hitting the cap.

### Vim-Style Navigation in Tasks Dialog

The `/tasks` dialog now supports keyboard shortcuts for power users:

| Key | Action |
|-----|--------|
| `j` | Move selection down |
| `k` | Move selection up |
| `x` | Cancel / kill the selected task |

### Fixes and Improvements

- **Grep**: No longer times out on large repositories when content exclusion policies are enabled
- **Non-interactive mode**: Waits for all background agents to finish before exiting, ensuring CI pipelines capture complete output
- **Skill picker**: Correctly truncates CJK/Japanese descriptions and long skill names without wrapping
- **Slash command picker**: Selects the highlighted command when pressing Enter (previously required clicking)

---

## New in v1.0.32

Released: 2026-04-17

### `auto` Model — Let Copilot Pick for You

Select `auto` as your model to let Copilot automatically choose the best available model for each session based on the task at hand.

**How to use:**

```
> /model auto
```

Or start a session with it:

```bash
copilot --model auto
```

**Why it matters:** Removes the cognitive overhead of model selection — Copilot evaluates the task type and picks accordingly, balancing quality and cost automatically.

### Document File Attachments

You can now attach supported document files (PDF, DOCX, and similar) directly to prompts. The agent reads and reasons about the document content inline.

**How to use:**

```
> @report.pdf Summarize the key findings from this document
> @spec.docx Implement the API described in this specification
```

**Why it matters:** Previously limited to code and text files, Copilot can now process richer document formats without requiring you to copy-paste content manually.

### `--connect` Flag — Join a Remote Session Directly

Connect to an existing remote session by its ID without going through the `/resume` picker.

**How to use:**

```bash
copilot --connect <session-id>
```

**Why it matters:** Useful in scripted or CI environments where you need to attach to a specific named session programmatically.

### Short Session ID Prefixes for `--resume` / `/resume`

You no longer need to supply the full session ID when resuming. Any unambiguous prefix of 7 or more hex characters is accepted.

**How to use:**

```
> /resume a3f9b12
```

```bash
copilot --resume a3f9b12
```

### Usage Limit Warnings

The CLI shows inline warnings when you approach your weekly premium request limit. As of v1.0.33, warnings fire at **50%** and **95%** (originally introduced in v1.0.32 at 75% and 90%). This helps you pace usage before hitting the cap mid-session.

### `--print-debug-info` Flag

Print version information, terminal capabilities, and environment variables to stdout and exit. Useful for diagnosing unexpected behavior.

```bash
copilot --print-debug-info
```

### `--session-idle-timeout` Flag

Configure how long an idle session waits before automatically closing. Disabled by default.

```bash
# Close after 30 minutes of inactivity
copilot --session-idle-timeout 30m
```

### Fixes and Improvements

- **Rate limiting**: Paused sessions now queue messages and automatically retry instead of dropping them; error messages include the specific limit type
- **Tables**: Correct column widths, emoji support, and stable borders during terminal resize
- **`/feedback`**: Bundle saves to `TEMP` when the working directory is not writable
- **Rewind**: Works correctly after using `/cd` to change directories
- **Plan mode**: Multiline input is preserved when entering `/plan` or plan mode
- **Status line**: No longer shows stray Unicode glyphs after `/clear` in terminals like Neovim
- **`/ask` dialog**: Mouse wheel scrolling works correctly
- **Shell mode**: Backspace correctly exits shell mode only when input is empty
- **`copilot login --host`**: Now correctly authenticates with GitHub Enterprise Cloud (GHE) instances
- **Agent context**: Current date and time now includes the local timezone offset
- **Skills**: Skills that exceed the context token limit are still discoverable and invocable by name
- **Terminal**: Progress indicator stays visible while the agent is thinking

---

## New in v1.0.31

Released: 2026-04-16

### Rendering Fix for Prompt Frame

The prompt frame no longer causes rendering issues on Windows and Ubuntu terminals. No action required — update to v1.0.31 to get the fix.

---

## New in v1.0.30

Released: 2026-04-16

### `/statusline` — Customize the Status Bar

The new `/statusline` command (also available as `/footer`) lets you choose which items appear in the status bar at the bottom of the CLI:

```
> /statusline
```

**Available items:** `directory`, `branch`, `effort`, `context` (context window usage), `quota` (premium request quota)

**How to use:**

```
# Show current status bar configuration
> /statusline

# Toggle individual items on or off
> /statusline directory
> /statusline branch
> /statusline quota
```

**Why it matters:** If the status bar feels cluttered or you want to focus on specific metrics, you can tailor it to show only what's relevant for your current workflow.

### `/undo` Rewind Unavailable Message

`/undo` now shows a clear explanatory message when rewind is unavailable (e.g., not in a git repository or no commits yet), instead of silently doing nothing.

### Image Paste Restored

Image paste from clipboard works again after a regression in bracketed paste handling. Both `Ctrl+V` and `Meta+V` trigger image paste on all platforms.

---

## New in v1.0.29

Released: 2026-04-16

### Claude Opus 4.7 Model Support

Claude Opus 4.7 is now available in Copilot CLI:

```
> /model claude-opus-4.7
```

See [Models and Costs](22-models-and-costs.md) for the full model comparison table.

### `COPILOT_AGENT_SESSION_ID` Environment Variable

Shell commands and MCP servers now receive `COPILOT_AGENT_SESSION_ID` as an environment variable when invoked by the CLI. This lets external tools and scripts identify which Copilot session called them:

```bash
# Available automatically inside shell commands and MCP server processes
echo $COPILOT_AGENT_SESSION_ID
# → e.g., "abc123-def456-789"
```

**Why it matters:** Useful for logging, telemetry, or coordinating side-effects across tools that need to trace back to a specific Copilot session.

### Remote MCP Server `type` Field Now Optional

When configuring a remote (HTTP) MCP server, the `type` field can now be omitted — it defaults to `http`:

```json
{
  "mcpServers": {
    "my-remote-server": {
      "url": "https://my-mcp-server.example.com/mcp"
    }
  }
}
```

Previously, you had to specify `"type": "http"` explicitly. Existing configs with `"type": "http"` continue to work unchanged.

---

## New in v1.0.28

Released: 2026-04-16

### Remote Control Sessions in `--resume` Picker

The `--resume` session picker now lists active CLI remote control sessions alongside local sessions, so you can connect to a running remote session directly from the picker:

```bash
copilot --resume
```

**Why it matters:** Previously, connecting to a remote session required knowing its ID in advance. Now all resumable sessions — local and remote — appear in one place.

### `COPILOT_DISABLE_TERMINAL_TITLE` Environment Variable

Set this environment variable to prevent Copilot CLI from updating the terminal window/tab title:

```bash
export COPILOT_DISABLE_TERMINAL_TITLE=1
copilot
```

**Why it matters:** Useful in environments where dynamic terminal titles are distracting or interfere with tooling (e.g., multiplexers, CI dashboards).

### Rewind Picker: Simplified Navigation

The rewind picker (opened via `/rewind` or double-Esc) now uses **arrow keys and Enter only**. The previous 1–9 quick-select shortcut has been removed.

```
> /rewind
# Use ↑ / ↓ to select a checkpoint, Enter to confirm
```

**Why it matters:** Removes a confusing shortcut that conflicted with other keybindings and makes the picker behaviour consistent with other pickers in the CLI.

### MCP Migration Hint Links to Docs

When the CLI detects a `.vscode/mcp.json` without a `.mcp.json`, the migration hint at startup now links to platform-specific documentation instead of embedding shell commands directly in the message.

### Bug Fixes

- Permission prompts now show the correct repository path when working inside git submodules
- Background agent completion notifications are no longer sent redundantly when `read_agent` is already waiting for the result
- Azure resource IDs no longer trigger false path security warnings when running `az` CLI commands
- Clear error message is shown when the configured editor cannot be launched
- Mascot plays a short blink sequence on startup instead of blinking continuously

---

## New in v1.0.27

Released: 2026-04-15

### `/ask` Command

A new `/ask` command lets you ask a quick question without adding it to your conversation history.

```
> /ask What does the --allow-all flag do?
```

**Why it matters:** Use `/ask` for one-off lookups, quick clarifications, or exploratory questions when you don't want to pollute the conversation history that the model carries forward. Your next regular prompt will pick up exactly where the conversation left off before the question.

### `copilot plugin marketplace update`

Refresh all configured plugin marketplace catalogs from the shell without opening an interactive session:

```bash
copilot plugin marketplace update
```

**Why it matters:** Useful in CI or onboarding scripts to ensure the local plugin catalog is current before installing plugins non-interactively.

### Status Bar Context Hints

The status bar now shows contextual hints while you type:
- **`@files`** and **`#issues`** hints appear in the status bar to remind you about file and issue references as you compose a prompt
- **`/help`** hint appears in the status bar when the slash command picker is open

### Improved Trial Account Error Messages

When a Copilot Pro trial is paused, the CLI now shows a clear, actionable message instead of a generic policy error — including a direct link to upgrade or revert to Copilot Free.

### WSL Clipboard Fix

Clipboard copy on WSL no longer leaks an invisible BOM (byte-order mark) character into pasted text.

---

## New in v1.0.26

Released: 2026-04-14

### Remote Tab: Coding Agent Tasks

The Remote tab now shows Copilot coding agent tasks and supports steering them without requiring an open pull request.

### Duplicate Instruction File Deduplication

When two instruction files (e.g., `copilot-instructions.md` and `CLAUDE.md`) contain identical content, only one copy is sent to the model — reducing wasted tokens per turn.

### Instruction Files with `applyTo` Patterns: Table Format

Instruction files that use specific `applyTo` patterns are now consolidated into a summary table in the context window rather than inlining their full content. This significantly reduces context window usage for repos with many scoped instruction files.

### Plugin Hook Environment Variables

Plugin hooks now receive three additional environment variables with the plugin's installation directory:

| Variable | Value |
|----------|-------|
| `PLUGIN_ROOT` | Plugin installation directory |
| `COPILOT_PLUGIN_ROOT` | Same as `PLUGIN_ROOT` |
| `CLAUDE_PLUGIN_ROOT` | Same as `PLUGIN_ROOT` |

### ACP Server Localhost Binding

The ACP server now binds to `localhost` only, preventing unintended exposure on other network interfaces.

### Enterprise Login: Hostname Without Scheme

Enterprise login now accepts hostnames without a URL scheme — you can enter `github.example.com` instead of `https://github.example.com`:

```bash
copilot --enterprise-url github.example.com
```

### Session Scope Selector Improvements

The session scope selector in the sync prompt is now more prominent and keyboard-navigable using left/right arrow keys.

### `Ctrl+O`: Expand All Timeline Entries

`Ctrl+O` now expands **all** timeline entries (same behaviour as `Ctrl+E`). Previously, `Ctrl+O` only expanded recent entries.

### Bug Fixes

- Escape key reliably dismisses `ask_user` and elicitation prompts without getting stuck
- Spurious directory access prompts no longer appear for arguments inside `find -exec` blocks
- Agent sessions no longer fail with unrecoverable errors when context compaction splits a tool call across a checkpoint boundary
- Single-segment slash-prefixed tokens (e.g. `/help`, `/start`) no longer treated as file paths in bash commands
- Anthropic BYOM correctly includes image data when viewing image files
- Permission prompt notification hook only fires when a prompt is actually shown to the user
- Relative paths in file edit operations resolve against the session working directory
- LSP language servers correctly initialise on Windows using proper file URI paths
- Installing a plugin named `git` from a marketplace no longer fails due to incorrect URL parsing

---

## New in v1.0.25

Released: 2026-04-13

### `/env` Command

A new `/env` command shows all loaded environment details for the current session at a glance:

```
> /env
```

**Displays:**
- Active instruction files
- Connected MCP servers and their status
- Loaded skills
- Available agents
- Installed plugins

**Why it matters:** Quickly audit the full set of context and tooling loaded into your session — essential for debugging why a tool isn't available or verifying that instructions are in effect.

### Install MCP Servers from the Registry

`/mcp install` opens an interactive browser of the MCP server registry with guided configuration — no manual JSON editing required:

```
> /mcp install
```

Select a server, answer the prompted questions, and the CLI adds the entry to `~/.copilot/mcp-config.json` automatically.

**Why it matters:** Discovering and adding MCP servers is now a guided, in-CLI experience rather than a manual config file task.

### Remote Session Control (`/remote` and `--remote`)

You can now remote-control CLI sessions using the `/remote` slash command or the `--remote` startup flag:

```
> /remote
```

```bash
copilot --remote
```

**Use cases:**
- Monitor a long-running autopilot session from a second terminal
- Steer an active session from a different machine
- View session state without interrupting the active conversation

### `Alt+D` Keyboard Shortcut

`Alt+D` now deletes the word **in front of** the cursor in text input — the forward-delete complement to `Ctrl+W` (which deletes the word behind the cursor).

| Shortcut | Action |
|----------|--------|
| `Ctrl+W` | Delete word behind cursor |
| `Alt+D` | Delete word in front of cursor |

### ACP Clients Can Provide MCP Servers

ACP (Agent Communication Protocol) clients can now supply their own MCP servers (stdio, HTTP, or SSE) when starting or loading sessions. This allows external integrations to inject MCP tooling without requiring changes to the user's config files.

### `/add-dir` Accepts Relative Paths

`/add-dir` now resolves relative paths correctly:

```
> /add-dir ./src
> /add-dir ../sibling-project
```

Paths like `./src` and `../sibling` are resolved to their absolute equivalents before being added to the allowed directory list.

### `/share` File Extension Auto-Appended

When a custom output path is provided without a file extension, `/share` automatically appends the correct extension:
- `/share file ~/my-session` → saves as `~/my-session.md`
- `/share html ~/my-session` → saves as `~/my-session.html`

`/share html` also now displays a `file://` URL in the output so you can open the file directly, and supports `Ctrl+X O` to open it immediately.

### `/logout` Warning for Non-OAuth Auth

`/logout` now shows a clear warning when you are signed in via `gh` CLI, a Personal Access Token, an API key, or the `GH_TOKEN` environment variable — since `/logout` only clears OAuth sessions and cannot remove those credentials.

### Other Improvements

- **Model persistence:** The resolved model is now persisted in session history; model changes are deferred during active turns to avoid mid-turn switches.
- **`--config-dir` respected for model selection:** The active model is now correctly read from the config directory specified by `--config-dir`.
- **MCP remote retry:** Remote MCP server connections automatically retry on transient network failures.
- **Skill picker scroll:** The skill picker list now scrolls correctly when the list exceeds terminal height.
- **Skill instructions persist:** Skill instructions are now correctly maintained across all conversation turns.
- **MCP client version:** The MCP client now reports the correct CLI version during the server handshake.
- **`Esc` after failed `/resume`:** The `Esc` key now works correctly after a failed session lookup.

---

## New in v1.0.24

Released: 2026-04-10

### `preToolUse` Hooks: `modifiedArgs`, `updatedInput`, and `additionalContext`

`preToolUse` hooks can now return three new fields to give the CLI richer control over tool execution:

- **`modifiedArgs`** / **`updatedInput`** — rewrite the tool's input arguments before the tool runs (e.g., enforce path restrictions or inject extra flags).
- **`additionalContext`** — inject a string of context that is appended to the model's tool result, letting hooks supply extra information the model should see after a tool call.

**Example hook response:**
```json
{
  "permissionDecision": "allow",
  "modifiedArgs": { "command": "ls -la /safe/path" },
  "additionalContext": "Note: this directory is read-only in production."
}
```

**Why it matters:** Hooks can now act as middleware — sanitizing inputs before execution and enriching outputs without writing a full custom tool.

> See [Advanced Features](08-advanced-features.md) for the full hook reference.

### Custom Agent `model` Field Accepts VS Code Display Names

The `model` field in a custom agent's frontmatter now accepts the friendly display names and vendor suffixes shown in VS Code, such as `"Claude Sonnet 4.5"` or `"GPT-5.4 (copilot)"`, in addition to canonical model IDs.

```yaml
---
name: my-agent
model: Claude Sonnet 4.5
---
```

**Why it matters:** You can copy a model name directly from the VS Code model picker without needing to look up the exact API identifier.

### Terminal State Restored After Crashes

If the CLI crashes due to an OOM error or segfault, the terminal's alt-screen mode, cursor visibility, and raw-mode settings are now correctly restored. Previously a crash could leave the terminal in a broken state requiring a `reset` command.

### `--remote` Flag Honoured at First-Run Sync Prompt

The `--remote` flag is now respected when the session-sync prompt appears on the first run inside a GitHub repository. Previously the flag was ignored at that specific prompt, causing unexpected local-only behaviour.

### Redesigned Exit Screen

The exit screen has been redesigned with the Copilot mascot and a cleaner usage summary layout showing token consumption, model used, and session duration at a glance.

---

## New in v1.0.23

Released: 2026-04-10

### Launch Flags: `--mode`, `--autopilot`, `--plan`

You can now start the CLI directly in a specific agent mode without going through interactive mode first:

| Flag | Effect |
|------|--------|
| `--mode interactive` | Start in interactive mode (default) |
| `--mode plan` | Start in plan mode — Copilot proposes a plan before acting |
| `--mode autopilot` | Start in autopilot mode — Copilot acts autonomously |
| `--autopilot` | Shorthand for `--mode autopilot` |
| `--plan` | Shorthand for `--mode plan` |

```bash
# Start directly in autopilot mode for a one-shot task
copilot --autopilot "Add input validation to all API handlers"

# Start in plan mode to review the approach before executing
copilot --plan "Refactor the auth module to use JWT"
```

**Why it matters:** CI pipelines and shell scripts can now invoke the right mode directly without needing `/experimental` toggles or `Shift+Tab` keypresses.

> See [Autopilot Mode](17-autopilot-mode.md) and [Plan Mode](09-plan-mode.md) for full usage guides.

### `Ctrl+L` Clears Screen Without Losing Conversation

`Ctrl+L` now clears the visible terminal output while keeping the conversation session fully intact. Previously, clearing the screen could disrupt session state in some terminal emulators.

### Slash Command Picker: Full Skill Descriptions and Refined Scrollbar

The slash command picker (opened by typing `/`) now displays the **full description** of each skill alongside commands, and the scrollbar has been visually refined for better readability in long lists.

### Slash Commands Available While Agent Is Running

`/diff`, `/agent`, `/feedback`, `/ide`, and `/tuikit` can now be invoked while the agent is actively executing a task. Previously these commands were blocked until the agent finished.

### Reasoning Token Usage in Per-Model Breakdown

When a model uses reasoning tokens, the per-model token breakdown (accessible via `/usage`) now shows the reasoning token count separately when it is nonzero.

### Remote Tab: Copilot Coding Agent Tasks and Steering via Tasks API

The Remote tab now correctly lists Copilot coding agent tasks and supports sending steering messages to a running task via the Tasks API — without leaving the CLI.

### MCP Migration Notice Includes `jq` Command

The migration notice shown when a `.vscode/mcp.json` is detected now includes a ready-to-run `jq` command to copy the config to `.mcp.json`:

```bash
jq '.' .vscode/mcp.json > .mcp.json
```

---

## New in v1.0.22

Released: 2026-04-09

### MCP Config Source Consolidated to `.mcp.json`

Copilot CLI now reads MCP server configuration **only from `.mcp.json`** in the project root. Support for `.vscode/mcp.json` and `.devcontainer/devcontainer.json` as MCP config sources has been removed.

If you have a `.vscode/mcp.json` without a corresponding `.mcp.json`, the CLI will display a migration hint at startup.

**Why it matters:** A single canonical config file eliminates ambiguity when multiple config sources existed in the same repository and makes MCP setup easier to audit and version-control.

**Migration:** Copy or rename `.vscode/mcp.json` to `.mcp.json` in your project root:

```bash
cp .vscode/mcp.json .mcp.json
```

> See [MCP Management Commands](08-advanced-features.md#mcp-management-commands) for the full config reference.

### Custom Agents: `skills` Field for Eager Skill Loading

Custom agents can now declare a `skills` field in their frontmatter to **eagerly load skill content into the agent's context at startup**, rather than waiting for `/skills add` during a session.

```yaml
---
name: backend-agent
model: claude-sonnet-4.6
skills:
  - python-expert
  - django-expert
  - security-audit
---
This agent specialises in Django backend development.
```

**Why it matters:** Skills listed in `skills` are injected into the agent's context before the first prompt, so the agent starts with full domain expertise without manual activation steps.

> See [Skills System Guide](14-skills-system.md) for skill file format and locations.

### Sub-Agent Depth and Concurrency Limits

The CLI now enforces configurable **depth and concurrency limits** on sub-agent spawning to prevent runaway agent trees:

- **Depth limit** — caps how many levels of nested agents can be created (e.g., agent → sub-agent → sub-sub-agent).
- **Concurrency limit** — caps how many agents can run in parallel at any given time.

When either limit is hit, the CLI surfaces a clear error instead of silently spawning more agents.

**Why it matters:** Long-running autopilot or fleet tasks that recursively delegated work could previously exhaust memory and API quota. These limits keep resource usage predictable.

### Plugin Improvements

- **Post-install messages**: Plugins can now display setup instructions immediately after installation, so you know exactly what to configure before using the plugin.
- **Session persistence**: Plugins stay enabled across sessions and auto-install on startup based on your saved config — no need to re-enable plugins after restarting.
- **Model respect**: Plugin agents now honour the `model` field in their frontmatter, so a plugin that declares `model: claude-haiku-4.5` will use that model rather than the session default.

### `sessionStart` and `sessionEnd` Hooks: Once Per Session

In interactive mode, `sessionStart` and `sessionEnd` hooks now fire **once per session** instead of once per prompt turn. This matches the expected lifecycle semantics and prevents double-firing when Copilot processes multiple prompts in the same session.

**Why it matters:** Hook scripts that perform setup or teardown work (e.g., loading secrets, writing logs) no longer run redundantly on every prompt.

### Other Improvements and Fixes

- **MCP schema sanitization**: MCP tools with non-standard JSON schemas are now sanitized for compatibility across all model providers — these tools no longer silently fail when used with certain models.
- **Large image handling**: Better handling of large images returned by MCP and extension tools, preventing crashes on high-resolution screenshots or diagrams.
- **Rendering performance**: A new simplified inline renderer improves display performance in long sessions.
- **Policy message**: A clear, actionable message now appears when remote sessions are blocked by an organization policy, directing users to contact their administrator.
- **Sub-agent tool names**: Sub-agent activity no longer shows duplicated tool names (e.g., "view view the file…").
- **BYOM/BYOK hooks**: Permission checks and hook scripts now work correctly when using Anthropic models via BYOM/BYOK configuration.
- **Slash command picker**: Now appears above the text input for a more stable layout.
- **Session conflict warning**: A warning is shown when resuming a session that is already open in another CLI instance or application.
- **V8 crash fix**: The CLI no longer crashes on systems affected by a V8 engine bug in grapheme segmentation.

---

## New in v1.0.21

Released: 2026-04-07

### `copilot mcp` — CLI Command for MCP Server Management

A new top-level CLI subcommand lets you manage MCP servers directly from your shell, without needing to start an interactive session:

```bash
$ copilot mcp
```

**Why it matters:** Previously MCP servers could only be added, disabled, or removed via `/mcp` slash commands inside an active Copilot session. The `copilot mcp` command gives you full MCP management from the shell — useful for scripts, CI setup, and one-time configuration changes.

> See [MCP Management Commands](08-advanced-features.md#mcp-management-commands) in the Advanced Features guide for the full list of subcommands.

### Hook Payloads Normalized to `snake_case`

Hook scripts that use **PascalCase event names** (e.g., `PreToolUse`, `PostToolUse`) now receive VS Code-compatible `snake_case` payloads. Each payload includes:

- `hook_event_name` — the snake_case name of the event
- `session_id` — the current session identifier
- Timestamps formatted as **ISO 8601** strings

Hooks already using `snake_case` event names are unaffected.

**Why it matters:** Hook scripts can now be shared between VS Code and Copilot CLI without conditional payload-handling logic, since both environments produce the same payload shape.

### Other Improvements

- **Spinner**: No longer appears stuck when a long-running async shell command is active.
- **Login flow**: Enterprise GitHub URL input now accepts keyboard input and submits on Enter.
- **Slash command picker**: No longer flickers or shifts the input while filtering.
- **Timeline**: No longer goes blank when content shrinks (e.g., after cancelling or tool completion).
- **Plan mode**: Timeline display shows user text without a redundant "Plan" prefix.
- **Memory**: Idle shell sessions are automatically shut down to reduce memory usage.

---

## New in v1.0.20

Released: 2026-04-07

### `copilot help monitoring` — OpenTelemetry Configuration Guide

A new built-in help topic covers OpenTelemetry monitoring in detail, including configuration options, environment variables, and examples for wiring up tracing backends.

```bash
$ copilot help monitoring
```

**Why it matters:** All OpenTelemetry configuration details — span kinds, attribute names, exporter setup — are now a single command away without leaving the terminal.

### `/yolo` Slash Command — Persists Across `/restart`

`/yolo` and `--yolo` now behave identically. In addition, `/yolo` state **persists across `/restart`** — you no longer need to re-enable it after restarting the session.

```
> /yolo
> /restart   # /yolo stays active
```

**Why it matters:** Avoids repeatedly re-enabling unrestricted mode during iterative autopilot sessions that use `/restart` to reset context.

### Azure OpenAI BYOK: Versionless v1 Route Default

When no API version is configured, Azure OpenAI BYOK connections now default to the GA **versionless v1 route** (`/openai/deployments/{deployment}/chat/completions?api-version=`). This eliminates errors caused by stale or missing API version strings.

**Why it matters:** BYOK Azure setups that previously required explicit API version pinning now work correctly out of the box.

### Spinner Active Until Background Work Completes

The activity spinner now stays visible until all **background agents and shell commands** finish — not just until the model stops streaming. User input remains available throughout.

**Why it matters:** Gives a clear visual signal that Copilot is still working, preventing premature follow-up messages that interrupt in-flight operations.

---

## New in v1.0.19

Released: 2026-04-06

### `/mcp enable` and `/mcp disable` Persist Across Sessions

MCP server enable/disable state is now saved between sessions. Previously, disabling an MCP server with `/mcp disable` was session-local and the server would re-enable on next launch.

```
> /mcp disable heavy-server   # now saved permanently until re-enabled
> /mcp enable heavy-server    # restore and save
```

**Why it matters:** No more re-running `/mcp disable` commands on startup for servers you rarely use.

### OpenTelemetry Monitoring Improvements

- Subagent spans now use **INTERNAL** span kind (previously unset), making agent hierarchy clearer in tracing backends.
- Chat spans now include a `github.copilot.time_to_first_chunk` attribute for streaming sessions, enabling first-token latency tracking.

### Slash Command Timeline Entries Now Include Command Name

The session timeline now labels slash command entries with the command name (e.g., "Review", "Plan") instead of a generic entry.

**Why it matters:** Makes session history and replays easier to navigate when a session contains multiple slash commands.

### Other Fixes

- Plugin hook scripts with missing execute permissions now run correctly on macOS.
- Custom agent is properly restored when resuming a session where the agent display name differs from its filename.
- IDE auto-connect is skipped when the session is already in use by another client.

---

## New in v1.0.18

Released: 2026-04-04

### Critic Agent (Experimental)

A new **Critic agent** automatically reviews plans and complex implementations using a complementary model to catch errors early. The Critic runs alongside the primary agent and provides an independent second opinion before changes are finalized.

The Critic agent is available in **experimental mode for Claude models only**.

**How to enable:**

```
> /experimental
```

Once experimental mode is active, the Critic agent runs automatically during plan reviews and complex multi-step implementations — no additional configuration required.

**Why it matters:** An independent model reviewing the work catches logical errors, missed edge cases, and architectural mistakes before they become code — without requiring you to manually review every step.

### Notification Hook Event

A new `notification` hook event fires **asynchronously** when significant events occur during a session:

- Shell command completes
- Permission prompt appears
- Elicitation dialog opens
- Agent completes a task

```json
{
  "hooks": {
    "notification": [
      {
        "command": "scripts/notify.sh"
      }
    ]
  }
}
```

Because the hook fires asynchronously, it does not block the agent or add latency to the session.

**Why it matters:** Lets you wire up desktop notifications, Slack alerts, or custom logging for any significant event during a long-running Copilot session.

### `preToolUse` Hook: `allow` Now Suppresses Approval Prompt

When a `preToolUse` hook returns `permissionDecision: 'allow'`, the tool approval prompt is now fully suppressed. Previously the hook could grant approval programmatically, but the UI still displayed the confirmation prompt.

```json
{
  "hooks": {
    "preToolUse": [
      {
        "command": "scripts/auto-approve-safe-tools.sh"
      }
    ]
  }
}
```

**Why it matters:** Enables seamless, prompt-free tool approvals in automated workflows without requiring `--allow-all`.

### Other Fixes

- Session resume picker now correctly groups sessions by branch and repository on first use.

---

## New in v1.0.17

Released: 2026-04-03

### Built-in Skills Now Included with the CLI

Starting in v1.0.17, the CLI ships with a set of built-in skills out of the box. The first included skill is a guide for customizing Copilot cloud agent's environment — available without any manual installation or configuration.

```
> /skills list
```

Look for skills marked `(built-in)` in the output. They are ready to use immediately on any install.

**Why it matters:** Previously all skills had to be created or installed manually. Built-in skills provide useful capabilities with zero setup.

### MCP OAuth: HTTPS Redirect URI Fallback

MCP OAuth flows now support HTTPS redirect URIs via a self-signed certificate fallback. This improves compatibility with OAuth providers that require HTTPS (e.g., Slack).

No configuration change is required — the fallback activates automatically when an OAuth provider rejects an HTTP redirect.

**Why it matters:** Enables MCP OAuth with providers that mandate HTTPS, such as Slack, without needing a full TLS setup.

### Faster `/resume` Session Picker

The `/resume` session picker now loads significantly faster, especially for users with large session histories.

```
> /resume
```

**Why it matters:** Large session histories no longer cause a noticeable delay when picking up previous work.

---

## New in v1.0.16

Released: 2026-04-02

### PermissionRequest Hook

A new `PermissionRequest` hook lets scripts programmatically approve or deny tool permission requests. This is particularly useful in CI/CD pipelines and automated workflows where interactive prompts aren't possible.

```json
{
  "hooks": {
    "PermissionRequest": [
      {
        "command": "scripts/approve-tool.sh"
      }
    ]
  }
}
```

The hook script receives the permission request details and exits `0` to approve or non-zero to deny.

**Why it matters:** Enables fully automated, non-interactive Copilot runs without using `--allow-all`.

### MCP Tool Calls Shown in Timeline

MCP tool calls now display the tool name and a parameter summary directly in the session timeline, making it easier to audit exactly what each MCP server did during a session.

**Why it matters:** Improved observability for sessions that use MCP servers heavily.

### `postToolUseFailure` Hook

A new `postToolUseFailure` hook fires when a tool call fails, enabling custom error-handling scripts. The existing `postToolUse` hook now only fires on successful tool calls (previously it fired on both success and failure).

**Why it matters:** Lets you react specifically to tool errors — for example, logging failures or sending alerts — without duplicating logic in `postToolUse`.

### Deprecated: `marketplaces` Config Key

> ⚠️ **Removed in v1.0.16:** The `marketplaces` repository config setting has been removed. Use `extraKnownMarketplaces` instead.

```json
// ❌ Old (removed)
{ "marketplaces": ["https://plugins.example.com/registry.json"] }

// ✅ New
{ "extraKnownMarketplaces": ["https://plugins.example.com/registry.json"] }
```

### Other Fixes and Improvements

- SQL prompt tags no longer appear when the `sql` tool is excluded via `excludedTools` or `availableTools`
- MCP servers reconnect correctly with valid authentication when the working directory changes
- MCP servers load correctly after login, user switch, and `/mcp reload`
- BYOK Anthropic provider now respects the configured `maxOutputTokens` limit

---

## New in v1.0.15

Released: 2026-04-01

### `/share html` — Export Session as Interactive HTML

Export your session or research report as a self-contained interactive HTML file — no GitHub account required to view it.

```
> /share html
> /share html ~/reports/my-session.html
```

**Why it matters:** Easily share Copilot sessions with teammates or stakeholders who don't have CLI access.

### `/mcp auth` — MCP OAuth Re-authentication

Authenticate or re-authenticate an MCP OAuth server, with account switching support.

```
> /mcp auth my-server
```

**Why it matters:** Fixes auth expiry without needing to remove and re-add a server.

### Config Keys Now Use camelCase

Config settings now prefer camelCase names. snake_case still works for backwards compatibility.

| Old key | New key |
|---------|---------|
| `ask_user` | `askUser` |
| `auto_update` | `autoUpdate` |
| `store_token_plaintext` | `storeTokenPlaintext` |
| `log_level` | `logLevel` |
| `skill_directories` | `skillDirectories` |
| `disabled_skills` | `disabledSkills` |

### Autopilot No Longer Resumes After Cancel

Pressing **Escape** or **Ctrl+C** now fully stops Autopilot. Previously, autopilot could continue after a cancel under some conditions.

### Ctrl+D No Longer Queues Messages

`Ctrl+D` is now shutdown-only. Use `Ctrl+Q` or `Ctrl+Enter` to queue a message while the agent is running.

### Model Removals

The following models were removed in v1.0.15:
- `gpt-5.1-codex`
- `gpt-5.1-codex-mini`
- `gpt-5.1-codex-max`

> ⚠️ **Removed in v1.0.15:** If you were using `gpt-5.1-codex*` models, switch to `gpt-5.3-codex` or `gpt-5.2-codex`. Run `/model` to see current options.

---

## New in v1.0.13

Released: 2026-03-30

### `/rewind` Timeline Picker

`/rewind` and double-Esc now open a **timeline picker** to roll back to any point in conversation history — not just the previous snapshot.

```
> /rewind
# or press Esc Esc to open the picker
```

**Why it matters:** Recover from mistakes several turns back without losing all context.

### MCP Servers Can Request LLM Inference

MCP servers can now request LLM inference (sampling) with user approval via a review prompt. This allows MCP tools to leverage AI reasoning as part of their workflows.

### Model Removals

`gemini-3-pro-preview` was removed in v1.0.13.

> ⚠️ **Removed in v1.0.13:** If you were using `gemini-3-pro-preview`, switch to another available model via `/model`.

---

## New in v1.0.11

### `/rewind` / `/undo` — Undo Last Turn

Rewind the last turn and revert all file changes made during it. Useful when an AI action went wrong.

```
> /rewind
```

Both `/rewind` and `/undo` do the same thing.

### `/context` — Token Usage Visualization

Show a breakdown of the context window token usage, including a visualization of what's taking up space.

```
> /context
```

### `/compact` — Summarize Conversation History

Compress the current conversation to reduce context window usage while retaining key information.

```
> /compact
```

### New Model Lineup

v1.0.11 adds several new models to the picker:

| Model | ID |
|-------|----|
| Claude Sonnet 4.6 | `claude-sonnet-4.6` |
| Claude Opus 4.6 | `claude-opus-4.6` |
| Claude Opus 4.6 (fast) | `claude-opus-4.6-fast` |
| GPT-5.4 mini | `gpt-5.4-mini` |
| GPT-4.1 | `gpt-4.1` |

Run `/model` to see all available models with current multipliers.

### `/streamer-mode` — Safe Streaming

Toggle streamer mode to hide preview model names and quota details — useful when screen-sharing or live streaming.

```
> /streamer-mode
```

### Keyboard Shortcut Updates

Several keyboard shortcuts changed meaning in v1.0.11. See the full table in [Keyboard Shortcuts Reference](#keyboard-shortcuts-reference) below.

---

## Autopilot Mode (Experimental)

Autopilot mode lets Copilot work end-to-end on a task without pausing for your input at every step. Enable experimental features first, then press **Shift+Tab** to cycle to autopilot mode.

```
interactive  →  plan  →  autopilot  →  (back to interactive)
```

> **Note:** Without experimental mode active, `Shift+Tab` only cycles between **interactive** and **plan**. Enabling `/experimental` adds autopilot to the cycle.

```bash
# Enable experimental features first
copilot --experimental

# Or from inside the CLI
> /experimental
```

**✅ Good for:** Large refactors, end-to-end feature work, CI fixes, batch operations with clear success criteria.  
**❌ Avoid for:** Exploratory work, open-ended tasks, or sensitive production configs where you want step-by-step approval.

> **See the full guide:** [Autopilot Mode →](17-autopilot-mode.md)
> Covers permissions, `--max-autopilot-continues`, the plan→autopilot workflow, and four detailed examples.

---

## Fleet Mode (`/fleet`)

Fleet mode enables **parallel subagent execution** — the main Copilot agent acts as an orchestrator, breaking your request into independent subtasks and running them concurrently via subagents. Useful for large refactors, test generation, and any multi-part work with independent pieces.

```
> /fleet Add unit tests for every service in src/services/

[Orchestrator spawns one subagent per file — all run concurrently]
```

Monitor progress with `/tasks`. Navigate with `↑↓`, press `Enter` for details, `k` to kill, `r` to remove.

**Best combined with plan mode:** draft a plan, then choose **Accept plan and build on autopilot + /fleet** for fully autonomous parallel execution.

> **See the full guide:** [Fleet Mode →](18-fleet-mode.md)
> Covers the orchestrator model, custom agents, per-subtask model selection, cost considerations, and four detailed examples.

---

## Research Command (`/research`)

`/research` activates a **specialized research agent** that gathers information from your codebase, GitHub repos, and the web, then produces a comprehensive cited Markdown report. It is not a mode — it's a slash command for deep investigation work.

```
> /research How does authentication work in this codebase?

[Agent searches codebase, GitHub, and web — compiles full report]

Summary: Auth uses JWT tokens (src/auth/), sessions stored in Redis,
         refresh tokens handled separately in src/auth/tokens.js.

Full report: ~/.copilot/session-state/.../research/authentication.md
Press Ctrl+Y to open.
```

The agent classifies your query (process / conceptual / technical deep-dive) and adapts the report format. It uses a **fixed built-in model** regardless of your `/model` setting.

**Share the report:**
```
> /share gist research      # Publish as a GitHub Gist
> /share file research      # Save as a local Markdown file
```

> **See the full guide:** [Research Command →](19-research-command.md)
> Covers query-type classification, `Ctrl+Y`, sharing, finding past reports, and six example prompts with explanations.

---

## LSP (Language Server Protocol) Support

### Overview

Copilot CLI now supports **Language Server Protocol (LSP)** integration, enabling rich code intelligence features: go-to-definition, hover documentation, and inline diagnostics. LSP servers run alongside the CLI and feed the AI more precise context about your code.

### Installing an LSP Server

LSP servers are installed separately via your package manager. Example for TypeScript:

```bash
npm install -g typescript-language-server typescript
```

Other common LSP servers:

```bash
# Python
pip install python-lsp-server

# Rust
rustup component add rust-analyzer

# Go
go install golang.org/x/tools/gopls@latest
```

### Configuration

#### User-Level Config

Create or edit `~/.copilot/lsp-config.json` to define LSP servers globally:

```json
{
  "lspServers": {
    "typescript": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "fileExtensions": {
        ".ts": "typescript",
        ".tsx": "typescript"
      }
    },
    "javascript": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "fileExtensions": {
        ".js": "javascript",
        ".jsx": "javascript"
      }
    }
  }
}
```

#### Repository-Level Config

For project-specific LSP settings, create `.github/lsp.json` in the repository root:

```json
{
  "lspServers": {
    "python": {
      "command": "pylsp",
      "args": [],
      "fileExtensions": {
        ".py": "python"
      }
    }
  }
}
```

Repository-level config takes precedence over user-level config for matching file extensions.

### Checking LSP Status

```
> /lsp

LSP Servers:
  typescript  ✅ Running  (pid 12345)
  python      ❌ Not configured
```

### What LSP Enables

With LSP active, the AI can:
- **Go-to-definition** — trace where a symbol is declared
- **Hover information** — get type signatures and documentation
- **Diagnostics** — see compiler errors and warnings inline
- **Rename symbols** — safely refactor identifiers across files
- **Find references** — understand where a function or variable is used

---

## Code Review Agent (`/review`)

### Overview

The `/review` command runs a dedicated, high-signal code review agent on your current changes. It focuses exclusively on what matters: bugs, security vulnerabilities, and logic errors — not style or formatting.

### Basic Usage

```
> /review

Code Review Agent
━━━━━━━━━━━━━━━━
Analyzing staged changes...

🔴 CRITICAL: src/auth/login.js (line 42)
   SQL query built with string concatenation — potential SQL injection.
   Fix: Use parameterized queries.

🟡 WARNING: src/api/upload.js (line 18)
   No file size validation before writing to disk.
   Fix: Check Content-Length header and enforce a maximum.

✅ src/utils/format.js — No issues found.
✅ src/models/user.js — No issues found.
```

### Reviewing Before Committing

Use `/review` alongside `/diff` for a pre-commit workflow:

```
> /diff        # See what changed
> /review      # Get the AI review
> /delegate    # Create the PR when ready
```

### Reviewing Specific Files

```
> /review @src/payments/processor.js

[Focuses the review agent on just that file]
```

### Integration with PR Workflow

After review, act on findings without leaving the CLI:

```
> /review
[AI finds a potential null-pointer dereference]

> Fix the issue the review agent found in src/api/orders.js

[AI applies the fix]

> /delegate Fix null-pointer issue in order processing
```

---

## Plugin System (`/plugin`)

### Overview

The plugin system lets you extend Copilot CLI with additional capabilities beyond the built-in tool set. Plugins can add new slash commands, custom skills, and integrations with external services.

### Browsing Available Plugins

```
> /plugin list

Available Plugins:
  copilot-jira       — Jira issue integration
  copilot-datadog    — Datadog metrics and logs
  copilot-terraform  — Terraform plan and apply assistance
  copilot-k8s        — Kubernetes cluster management
```

### Installing a Plugin

```
> /plugin install copilot-jira

Installing copilot-jira...
✅ Plugin installed. New command available: /jira
```

### Managing Marketplaces

```
> /plugin marketplace add https://plugins.example.com/registry.json

Marketplace added. Run /plugin list to see new plugins.
```

### Removing a Plugin

```
> /plugin remove copilot-jira

✅ copilot-jira removed.
```

---

## Keyboard Shortcuts Reference

The full list of keyboard shortcuts in v1.0.11:

### Navigation & Control

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel current input / interrupt / copy selection |
| `Ctrl+C` × 2 | Exit Copilot CLI |
| `Ctrl+D` | Shutdown |
| `Ctrl+L` | Clear screen |
| `Esc` | Cancel the current operation |
| `↑ / ↓` | Navigate command history |
| `Shift+Tab` | Cycle modes: interactive → plan (autopilot requires `/experimental`) |
| `Ctrl+S` | Stash/pop current prompt (v1.0.60) |
| `Ctrl+T` | Toggle model reasoning display |
| `!` | Execute command in local shell (bypass Copilot) |

### Timeline

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Expand all timeline entries (when no input) |
| `Ctrl+E` | Expand all timeline entries (when no input) |
| `Ctrl+X → O` | Open link from most recent timeline event |

### Text Editing

| Shortcut | Action |
|----------|--------|
| `Ctrl+A` | Move cursor to beginning of line |
| `Ctrl+E` | Move cursor to end of line (when typing) |
| `Ctrl+W` | Delete previous word |
| `Ctrl+U` | Delete from cursor to beginning of line |
| `Ctrl+K` | Delete from cursor to end of line |
| `Ctrl+H` | Delete previous character (backspace) |
| `Meta+← / →` | Move cursor by word |
| `Ctrl+G` | Edit prompt in external editor |

### Using `Ctrl+G` (External Editor)

This is especially useful for long, multi-line prompts:

```
# Start typing a prompt
> Implement a new feature that...

# Press Ctrl+G — your $EDITOR opens with the prompt text
# Edit in full-screen, save, and close
# The edited prompt is sent automatically
```

### Using `Ctrl+X → O` (Open Link)

After any operation that produces a URL (a PR, a research result, a share link):

```
> /delegate Fix authentication bug

🔗 PR #147 created: https://github.com/user/repo/pull/147

# Press Ctrl+X then O to open that URL in your browser
```

---

## PAT Authentication

### Overview

In addition to `gh auth login`, Copilot CLI supports authentication via a **fine-grained Personal Access Token (PAT)**. This is useful for CI/CD environments, shared machines, or scenarios where interactive OAuth isn't feasible.

### Creating a PAT

1. Visit: https://github.com/settings/personal-access-tokens/new
2. Set a token name and expiration
3. Under **Permissions**, grant **"Copilot Requests"** (read/write)
4. Click **Generate token** and copy the value

### Setting the Token

```bash
# Set for the current shell session
export GH_TOKEN=github_pat_your_token_here

# Or use GITHUB_TOKEN (both are supported)
export GITHUB_TOKEN=github_pat_your_token_here
```

To persist across sessions, add the export to your shell profile (`~/.zshrc`, `~/.bashrc`, etc.).

### Verifying Authentication

```bash
gh auth status
# Should show: ✓ Logged in to github.com as <username>
```

### When to Use PAT Auth

- **CI/CD pipelines** — non-interactive environments
- **Docker containers** — where browser auth isn't available
- **Service accounts** — automated workflows with minimal permissions
- **Multiple accounts** — switch between tokens for different organizations

---

## Extended Instructions Support

### Overview

Copilot CLI now reads custom instructions from a wider set of locations, giving you flexible control over AI behavior at the user, project, and team level.

### Instruction File Locations (in priority order)

| Location | Scope |
|----------|-------|
| `$HOME/.copilot/copilot-instructions.md` | User-level, applies everywhere |
| `.github/copilot-instructions.md` | Repository-level |
| `.github/instructions/**/*.instructions.md` | Repository-level, per-topic files |
| `AGENTS.md` (git root and cwd) | Project-level agent instructions |
| `CLAUDE.md` | Project-level (Claude-compatible format) |
| `GEMINI.md` | Project-level (Gemini-compatible format) |
| `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` env var | Additional directories (colon-separated) |

### Example: Repository-Level Instructions

```markdown
<!-- .github/copilot-instructions.md -->

## Project: Payments Service

- Always use parameterized queries — never string interpolation in SQL
- All monetary values must use the `Money` type from `src/types/money.ts`
- PRs must include a test for every changed code path
- Follow the error handling patterns in `src/utils/errors.ts`
```

### Example: Per-Topic Instructions

```markdown
<!-- .github/instructions/testing.instructions.md -->

## Testing Standards

- Use Vitest for all unit and integration tests
- Test file naming: `*.test.ts` in the same directory as the source
- Minimum 80% branch coverage for new files
- Always test error paths, not just the happy path
```

### Example: Additional Directories via Env Var

```bash
# Include instructions from multiple directories
export COPILOT_CUSTOM_INSTRUCTIONS_DIRS="/team/shared-instructions:/project/instructions"
```

### How Instructions Are Combined

All applicable instruction files are merged and provided to the model as context. More specific scopes (repository-level) take precedence when there are conflicts with user-level instructions.

---

## Project Initialization (`/init`)

### Overview

The `/init` command scaffolds complete projects from scratch. It asks targeted questions, makes smart configuration choices, and sets up everything you need to start coding immediately.

### Basic Usage

#### Interactive Mode (Recommended)

```
> /init

AI: What type of project would you like to create?

1. Frontend (React, Vue, Angular, Next.js)
2. Backend API (Express, FastAPI, Flask)
3. Full-Stack (Next.js, MERN, Django)
4. Mobile (React Native, Flutter)
5. Desktop (Electron, Tauri)
6. CLI Tool (Node, Python, Rust)
7. Other

Select option (1-7):
> 1
```

#### Direct Mode

```
> /init react-app
> /init nextjs
> /init express-api
> /init python-flask
> /init rust
```

### Supported Project Types

- **Frontend:** React (Vite), Next.js (App Router), Vue 3, Angular, Svelte
- **Backend:** Express, FastAPI, Flask, NestJS, Django
- **Full-Stack:** Next.js full-stack, MERN, T3 Stack
- **Mobile:** React Native, Flutter
- **CLI Tools:** Node, Python, Rust, Go

### Example: React App

```
> /init react-app

AI Questions:
- Project name? my-app
- TypeScript? yes
- Build tool? Vite
- State management? Zustand
- UI Library? Tailwind CSS

AI: Generating project...

✅ Project created: my-app/
   - React 18 + TypeScript
   - Vite build tool
   - Zustand for state
   - Tailwind CSS
   - ESLint + Prettier
   - Vitest for testing

Next steps:
  cd my-app
  npm install
  npm run dev
```

### Tips for Using `/init`

**✅ Do:**
- Use interactive mode when exploring options
- Review the generated structure before committing
- Use for new projects and learning setups

**❌ Don't:**
- Use in an existing project directory (will conflict)
- Skip the generated `README.md` — it contains important setup steps
- Forget to configure required environment variables

---

## Enhanced Pull Request Creation (`/delegate`)

### Overview

The `/delegate` command automates end-to-end PR creation: it implements changes, runs tests, creates a well-described pull request, and handles reviewer assignment — all from a single instruction.

### Core Features

#### Intelligent Issue Linking

```
> /delegate Implement the feature described in issue #123

AI: Analyzing issue #123...
    Title: "Add user profile editing"
    I'll implement this with:
    - Profile edit form
    - API endpoint for updates
    - Input validation + tests
    
    Linked issue #123 will be auto-closed when PR merges.
    Proceed? (y/n)
```

#### Pre-Push Test Validation

```
> /delegate Fix authentication bug
  Run tests before pushing

AI: Making changes...
   ✓ src/auth/login.js
   ✓ tests/auth.test.js

🧪 Running test suite...
   ✓ auth.test.js (12 tests)
   ✓ integration.test.js (5 tests)
   All tests passed ✓ — safe to push? (y/n)
```

#### Draft PR Support

```
> /delegate --draft Experimental: try Redis caching

🔗 Created DRAFT PR #145
   This will not trigger CI/CD or request reviews.
   Mark as "Ready for review" when done.
```

#### Custom Branch Strategy

```
> /delegate --branch feature/user-profile-v2 Add profile editing
> /delegate --base develop Add new feature
```

#### Multi-File Change Intelligence

```
> /delegate Update all API endpoints to use async/await

AI: Found 23 files with API endpoints.
    Updating all to async/await with consistent error handling...

🔧 Updating 23 files...
🧪 Running tests... ✓ All passed
🔗 PR #146 created with comprehensive changeset
```

### Advanced Patterns

```
# Fix + regression tests
> /delegate Fix bug #234
  Add regression tests
  Run full test suite before pushing

# Feature + documentation
> /delegate Implement OAuth2 authentication
  Include implementation, API docs, and migration guide

# Refactor + verify
> /delegate Refactor database layer to repository pattern
  Ensure no breaking changes and all tests pass
```

---

## Staying Up to Date

### Checking Your Version

```bash
copilot --version
# Example: GitHub Copilot CLI version 1.0.11
```

### Updating

```bash
# Homebrew (macOS/Linux)
brew update && brew upgrade copilot-cli

# npm global install
npm update -g @github/copilot

# WinGet (Windows)
winget upgrade GitHub.Copilot

# Or use the built-in update command
> /update
```

### Checking for Experimental Features

New experimental features are gated behind the `--experimental` flag or `/experimental` command. Check the release notes after each update to discover what's newly available:

```
> /experimental
> /help
```

### Getting Help

```
> /help           # Full command reference
> /init --help    # Init-specific options
> /delegate --help
> /lsp            # LSP server status
> /plugin list    # Available plugins
```

---

**Previous:** [Copilot Directory](15-copilot-directory.md)  
**Related:** [Slash Commands](04-slash-commands.md) | [Examples](12-examples.md) | [Troubleshooting](11-troubleshooting.md)
