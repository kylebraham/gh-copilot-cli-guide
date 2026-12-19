# GitHub Copilot CLI — Cheat Sheet

> This is a quick reference. For full documentation see the [Guide Index](README.md).

---

## Keyboard Shortcuts

### Navigation & Control

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel current input / interrupt running task / copy selection |
| `Ctrl+C` × 2 | Exit Copilot CLI |
| `Ctrl+D` | Shutdown (does not queue a message) |
| `Ctrl+Q` / `Ctrl+Enter` | Queue message while agent is running |
| `Ctrl+L` | Clear the terminal screen (conversation session preserved) |
| `Esc` | Cancel input / close picker | Clear the current input line or close a picker; press **twice** (`Esc Esc`) to cancel an in-flight AI operation; in an empty input (local sessions, v1.0.89+), takes back an unanswered prompt |
| `↑ / ↓` | Navigate command history |
| `Shift+Tab` | Cycle modes (interactive → plan) |
| `Ctrl+S` | Stash/pop current prompt (v1.0.60); slash-command picker still available by typing `/` |
| `Ctrl+T` | Toggle model reasoning display |
| `Ctrl+O` | Expand all timeline entries (when no input) |
| `Ctrl+E` | Expand all timeline entries (when no input) |
| `Ctrl+X → O` | Open link from most recent timeline event |
| `Ctrl+X → B` | Move current running task or shell command to the background (v1.0.39+) |
| `Tab` / `Ctrl+Y` | Accept highlighted completion option (`@`-mentions, paths, slash commands); also opens the current plan file or research report if one exists, now from any mode (v1.0.70+) |
| `!` | Execute command in local shell (bypass Copilot); uses `$SHELL` when set |
| `$` | Open an interactive shell in the current session directory; opt in with `/settings shellShortcut on` (off by default) (v1.0.72+); now works even while the agent is still responding (v1.0.74+); launches on `Enter` and shows an inline hint while armed (v1.0.78+) |
| `s` | Cycle session picker sort order (relevance → last used → created → name) — press while in the `/resume` picker |

### Text Editing

| Shortcut | Action |
|----------|--------|
| `Ctrl+A` | Move cursor to beginning of line |
| `Ctrl+E` | Move cursor to end of line (when typing) |
| `Ctrl+W` | Delete previous word |
| `Alt+D` | Delete next word (word in front of cursor) |
| `Ctrl+U` | Delete from cursor to beginning of line |
| `Ctrl+K` | Delete from cursor to end of line (joins lines at end) |
| `Ctrl+H` | Delete previous character (backspace) |
| `Meta+← / →` | Move cursor by word |
| `Ctrl+G` | Edit prompt (or an `ask_user` freeform answer, v1.0.77+) in external editor |

---

## Modes

| Mode | How to Enter | When to Use |
|------|-------------|-------------|
| **Interactive** | Default on launch | Conversational coding, exploration, Q&A |
| **Plan** | `Shift+Tab` (first press) | Review a proposed implementation plan before executing |
| **Autopilot** | `/autopilot [objective]` (v1.0.45+) or `Shift+Tab` (twice from interactive) | Let Copilot implement autonomously with minimal interruption; supply an objective to keep it focused (v1.0.55+) |

---

## All Slash Commands

### Session & Context
| Command | Description |
|---------|-------------|
| `/clear` | Clear conversation history and context |
| `/reset` | Alias for `/clear` |
| `/compact` | Summarize and compress current context to save tokens; accepts optional focus argument (v1.0.52+) |
| `/context` | Show what's currently in context |
| `/session` | Show current session info |
| `/session id` | Display the current session ID and copy it to clipboard (v1.0.49+) |
| `/session delete <id>` | Delete a specific session by ID or 7+ char prefix |
| `/session delete-all` | Delete all sessions |
| `/resume` | Resume a previous session (picker shows branch and idle/in-use status) |
| `/continue` | Alias for `/resume` |
| `/rename` | Rename the current session |
| Sessions sidebar | Keyboard/mouse navigable: arrows open/focus/select, `Enter` switches, `n` spawns a session, `x` twice closes one; `/settings` can disable it (v1.0.72+); gated behind `/experimental on` for managing multiple concurrent sessions at a glance (v1.0.76+) |
| `/share` | Share session as markdown, gist, or HTML (`/share html`); `--share`/`--share-gist` on a resumed session now exports the whole transcript, not just the latest run (v1.0.83+); `/share` with no arguments opens a full-screen action menu (v1.0.100+) |
| `/export` | Alias for `/share` |
| `/code` | Open the current session in VS Code (v1.0.106+) |
| `/copy` | Copy last response to clipboard |
| `/env` | Show loaded environment details (instructions, MCP servers, skills, agents, plugins) |
| `/ask` | Ask a quick question without affecting conversation history |
| `/fork` | Fork the current session into a new independent session; accepts optional name (v1.0.45+, named forks v1.0.47+); alias `/branch` (v1.0.64+) |
| `/diagnose` | Analyze session logs to surface errors, warnings, and diagnostic insights (v1.0.64+) |
| `/refine` | Rewrite a rough, stream-of-consciousness prompt into a clear one before sending it (v1.0.70+) |

### Navigation
| Command | Description |
|---------|-------------|
| `/cwd` | Show current working directory; persists across session resumes (v1.0.65+) |
| `/add-dir` | Add a directory to the active context; a relative `--add-dir`/`--plugin-dir` path resolves against the session's working directory under `--resume=<id>`/`--worktree`, and after `-C` is applied (v1.0.83+) |
| `/list-dirs` | List all directories currently in context, including saved folders (v1.0.129+) |
| `/remove-dir` | Revoke a saved folder (added with `/add-dir <dir> --save`) (v1.0.129+) |

### Code & GitHub
| Command | Description |
|---------|-------------|
| `/diff` | Show current git diff; press `/` to search, `n`/`N` to navigate matches, `Tab` for file tree, `w` to hide whitespace (v1.0.62+) |
| `/review` | Request a code review of staged or recent changes |
| `/security-review` | Run a security-focused code review (v1.0.51+; no longer requires `--experimental` as of v1.0.64) |
| `/pr` | Create or manage a pull request; `/pr auto` self-paces one fix per run against CI to drive a PR to green, `/pr automerge` keeps going until merged — manage from `/loop` or `/every` (v1.0.66+) |
| `/delegate` | Hand off a task to an autonomous subagent |
| `/app` | Open the current session in the GitHub Copilot desktop app, or browser fallback (v1.0.62+; opens directly to the session, requires app 1.1.3+, v1.0.79+); `copilot app` shell command opens it without an interactive session (v1.0.81+) |

### AI & Models
| Command | Description |
|---------|-------------|
| `/model` | View or switch the active AI model; add `--repo` or `--local` to scope the change to the repo/local config instead of the global default (v1.0.70+); add `--session`/`-s` to change it for just the current session (v1.0.72+); add `plan`/`--plan` to set a model used only in Plan Mode (v1.0.74+); changes are session-scoped by default — use `/config model` to set the future-session default (v1.0.79+); picker groups models into Recent/Recommended/New sections, `Shift+Tab` cycles views (v1.0.79+); retired Claude/Gemini models removed from picker results (v1.0.83+) |
| `/agent` | Configure or inspect the active agent |
| `/subagents` | Configure subagent model, reasoning effort, and context tier; alias `/agents` (v1.0.62+); default max nesting depth is 4, configurable up to 128 via `subagents.maxDepth` (v1.0.71+) |
| `/fleet` | Launch parallel subagents for distributed tasks |
| `/tasks` | View or manage running agent tasks (`j`/`k` to navigate, `x` to cancel) |
| `/research` | Run a deep research pass on a topic or codebase |
| `/plan` | Generate a step-by-step implementation plan |

### Config & Tools
| Command | Description |
|---------|-------------|
| `/mcp` | Manage MCP (Model Context Protocol) server connections; `/mcp search <query>` to find from registry; `/mcp registry` to browse interactively (v1.0.64+); `/mcp list` shows attached servers and status and can run while the agent is working (v1.0.69+); marks sandboxed servers, e.g. `connected (sandboxed)` (v1.0.70+); bare `/mcp`/`/mcp show` always open the unified plugins dashboard, supports MCP 2026-07-28, Windows sign-in via OS auth broker (WAM) (v1.0.81+); `/mcp config` and add/edit/authenticate forms open in the plugins dashboard, OAuth sign-in gains CIMD support, tools stay callable after server restart, servers from a plugin no longer labelled "User" (v1.0.83+); `copilot mcp enable`/`disable <name>` built directly into the subcommand (v1.0.85+) |
| `/lsp` | Manage language server connections; `copilot lsp list` shell subcommand lists configured servers (v1.0.85+) |
| `/skills` | List or manage available skills; alias `/skill` (v1.0.65+); `copilot skill` subcommand available from shell (v1.0.65+); marks disabled skills in `copilot skill list`/JSON output (v1.0.71+); discovers skills (and custom agents) from directories added with `--add-dir` (v1.0.81+); `copilot skill add [--project]` and `copilot skill enable`/`disable` built directly into the subcommand, replacing `copilot plugins install --skill`/`enable --skill` (v1.0.85+) |
| `/plugin` | Manage installed plugins; `/plugin update --all` updates all plugins at once (v1.0.49+); `/plugins` dashboard and reload without restart (v1.0.69+); pin a plugin to an exact commit with the `sha` field in its source config (v1.0.70+); `copilot plugins marketplace` subcommands (list/add/remove/browse/update) manage marketplaces from the shell (v1.0.71+); `update`/`uninstall` verbs plus `--plugin`/`--mcp`/`--skill` flags target plugins, MCP servers, or skills through one set of subcommands, including `install --skill` (v1.0.72+); enable/disable controls extend to custom instructions, agents, LSP servers, and hooks (v1.0.76+); first-party plugins auto-update to the latest version at session start (v1.0.78+); `/plugin marketplace update [name]` refreshes marketplace catalogs from inside a session (v1.0.80+); dashboard open to everyone, `PLUGINS_DASHBOARD` opt-out removed, flags outdated plugins/marketplaces with an Update action, standalone `/plugins` command removed (v1.0.81+); list commands also show bundled built-in plugins (v1.0.83+); `enable`/`disable` built into `copilot plugin`/`mcp`/`skill` (replacing `copilot plugins enable/disable --*`), `--json` on `copilot plugin list`/`marketplace list`/`marketplace browse`, new `copilot instruction list`/`copilot lsp list`; ⚠️ breaking: cross-kind `--kind`/`--scope`/`--mcp`/`--skill` flags removed from `copilot plugins`, `copilot plugins list --json` is now a flat array, `copilot plugins list` is a plugin-only alias of `copilot plugin list` (v1.0.85+) |
| `/rubber-duck` | Get an independent critique of the agent's current work (v1.0.49+; enabled by default in v1.0.58+) |
| `/voice` | Dictate a prompt using local speech-to-text (v1.0.59+); `/voice devices` to choose/persist the microphone (v1.0.71+) |
| `/every <interval> <prompt>` | Repeat a prompt on a fixed schedule, e.g. `/every 10m check notifications`; supports natural language expressions; alias `/loop` (v1.0.64+) (experimental, v1.0.58+) |
| `/after <delay> <prompt>` | Run a prompt once after a delay, e.g. `/after 1h remind me`; supports natural language expressions (experimental, v1.0.58+) |
| `/remote` | Show remote control status; `/remote on` enables, `/remote off` disables |
| `/keep-alive` | Prevent system sleep while Copilot CLI is active |
| `/init` | Initialize Copilot configuration for the current repo |
| `/experimental` | Toggle experimental features |
| `/autopilot [objective]` | Toggle autopilot mode on/off; optionally set a goal objective (v1.0.45+); `/goal` is an alias (v1.0.55+); objectives can be set without enabling experimental mode (v1.0.80+) |
| `/settings` | Open an interactive dialog to browse and edit all user settings (v1.0.61+); add `--repo` or `--local` to scope a change to the repo/local config instead of the global default; includes a setting to show/hide timeline timestamps (v1.0.70+); adds Repo and Repo (local) scope tabs (v1.0.71+); `showToolDurations` toggles live tool-call duration headers in the timeline, on by default (v1.0.78+); `editorMode: vim` enables Vim-style modal editing, `transcriptView: concise` groups tool activity into expandable summaries (v1.0.85+) |
| `/config` | Open a sidebar configuration screen alongside the conversation (v1.0.85+) |
| `/vim` | Toggle Vim-style modal editing (normal/insert) in the composer; also settable via `/settings` → `editorMode` (v1.0.85+) |
| `/worktree <branch>` | Create a new git worktree and switch into it, leaving uncommitted changes behind (v1.0.61+); pass a task (e.g. `/worktree fix the login redirect`) to name the branch and run it as the first prompt (v1.0.66+); with no argument, names the branch from uncommitted changes and recent conversation (v1.0.66+); `/move` is no longer an alias — it carries uncommitted changes into the new worktree instead (v1.0.71+); defaults to starting from `HEAD` instead of the remote default branch, configurable via `worktreeBaseRef` (v1.0.79+) |
| `/move <branch>` | Create a new git worktree and switch into it, carrying uncommitted changes along; no longer an alias for `/worktree` (v1.0.71+) |
| `/worktree new <branch>` | Create a new git worktree and start a fresh conversation in it, instead of continuing the current one (v1.0.79+, replaces experimental `/new-worktree`) |
| `/allow-all` | Allow all tool calls without per-call confirmation; `/allow-all auto` auto-approves LLM-judged acceptable requests and requires experimental mode (v1.0.69+) |
| `/sandbox` | Configure the OS-level shell sandbox; groups git/`gh`/keychain auth settings under an Auth tab and shows where sandbox settings are stored (v1.0.79+); `/sandbox policy` shows effective sandbox paths, denials, and network access (v1.0.79+), and groups path grants by source and shows detected developer tools (v1.0.83+); on macOS/Linux, sandboxed commands can no longer reach services on your machine by default — enable **Allow local network** for local test suites (v1.0.83+, BREAKING); Network host allow/deny rules layer on top of your configured upstream proxy; managed sessions can disable the sandbox for the rest of the session from an approved bypass prompt (v1.0.85+); `/sandbox policy` reports local-network access using your actual configured setting (v1.0.86+); local network access is allowed by default again and `/sandbox` can enable sandboxing for just the current session (v1.0.100+) |
| `/yolo` | Alias for `/allow-all`; state persists across `/restart` |
| `/permissions` | Switch between approval modes in one interactive picker (v1.0.78+) |
| `/reset-allowed-tools` | Reset tool allowlist to default (prompt-per-use) |

### Info & Help
| Command | Description |
|---------|-------------|
| `/help` | Show available commands and shortcuts |
| `/usage` | Show premium request usage for this session with quota progress bars (v1.0.52+) |
| `/limits predict` | Suggest a session AI-credit limit based on similar past sessions (v1.0.76+) |
| `/version` | Show Copilot CLI version |
| `/changelog` | View recent release notes |
| `/release-notes` | Alias for `/changelog` |
| `/chronicle` | View a narrative history of session actions and file changes (v1.0.40+); add `search <query>` to search by keyword (v1.0.49+); add `cost-tips` for personalized token cost recommendations (v1.0.51+); add `skills review` to review proposed draft skill changes (v1.0.66+) |
| `/feedback` | Submit feedback to GitHub |
| `/bug` | Alias for `/feedback` — report a bug |
| `/instructions` | Show active instruction files in effect; each user instruction file is now listed separately (v1.0.81+) |

### Session Lifecycle
| Command | Description |
|---------|-------------|
| `/login` | Authenticate with GitHub |
| `/logout` | Sign out |
| `/restart` | Restart the current session |
| `/memory` | Enable, disable, or view persistent memory (v1.0.49+); `/memory on`, `/memory off`, `/memory show` |
| `/update` | Update CLI to the latest version; add `prerelease` to fetch latest prerelease (v1.0.44+); accepts `stable` as an explicit channel (v1.0.71+) |
| `/upgrade` | Alias for `/update` |
| `/exit` | Exit Copilot CLI; add `print` to print session to terminal first (v1.0.49+) |

### Display
| Command | Description |
|---------|-------------|
| `/theme` | Change the color theme |
| `/streamer-mode` | Toggle streamer-safe mode (hides sensitive info) |
| `/statusline` | Customize status bar items (alias: `/footer`); items: `directory`, `branch`, `effort`, `context`, `quota`, `changes`, `username` (v1.0.43+), `ci` for CI check status (v1.0.65+), current pull request link (v1.0.66+) |
| `/keep-alive` | Prevent system sleep while active (v1.0.36+) |
| `/terminal-setup` | Configure terminal integration |
| `/ide` | Configure IDE integration |

---

## Most Useful Command-Line Flags

| Flag | Purpose |
|------|---------|
| `--allow-all` | Skip all tool confirmation prompts |
| `-p` / `--prompt` | Pass a prompt non-interactively |
| `--silent` | Suppress all output except the final response |
| `--model MODEL-ID` | Set the model for this session (`auto` lets Copilot choose) |
| `--experimental` | Enable experimental features |
| `--mode MODE` | Start in a specific mode: `interactive`, `plan`, or `autopilot` |
| `--autopilot` | Shorthand for `--mode autopilot` — start in autopilot mode |
| `--plan` | Shorthand for `--mode plan` — start in plan mode; combine with `--mode autopilot` to plan first, then implement automatically without waiting for approval (v1.0.79+) |
| `--max-autopilot-continues N` | Cap the number of autonomous continuation steps |
| `copilot sessions list [--json]` | List local or remote sessions without opening the interactive CLI (v1.0.125+) |
| `--no-ask-user` | Never pause to ask clarifying questions |
| `--continue` / `--resume` / `-r` | Resume the most recent session from CWD (accepts 7+ char ID prefix or session name); auto-inherits `--remote` for remote sessions; `-r` is a shorthand alias for `--resume` (v1.0.60) |
| `--connect SESSION-ID` | Connect directly to a remote session by ID |
| `-C DIRECTORY` | Change working directory before starting (like `git -C`; v1.0.42+) |
| `--name NAME` | Assign a friendly name to the session; use with `--resume=<name>` to resume by name |
| `--allow-tool TOOL` | Allow a specific tool without prompting |
| `--deny-tool TOOL` | Block a specific tool |
| `--sandbox` / `--no-sandbox` | Force the OS-level shell sandbox on/off for just this session, without changing your saved sandbox setting; useful alongside `-p` (v1.0.70+); git/`gh` auth inside the sandbox is now opt-in and macOS keychain access defaults off — re-enable via `/sandbox` (v1.0.72+) |
| `--disable-client-telemetry` | Turn off client telemetry uploads (v1.0.100+) |
| `--trust-folder` | Trust the folder for one-off `-p` or piped-stdin sessions (v1.0.100+) |
| `--remote` | Sync session with the remote GitHub repository (⚠️ retired in v1.0.103 — see `copilot --help` for the new remote launch flags) |
| `--no-auto-update` | Disable automatic CLI updates |
| `--output-format FORMAT` | Set output format (e.g., `json`, `text`) |
| `--print-debug-info` | Print version, terminal capabilities, and env vars, then exit |
| `--session-id=<uuid>` | Resume a known session by UUID, or start a new session with that UUID (v1.0.51+) |
| `--session-idle-timeout DUR` | Close idle session after duration (e.g., `30m`); disabled by default |
| `--enable-mcp-server NAME` | Re-enable an MCP server that's disabled in settings, for this run only (v1.0.80+) |
| `--usage-output-file PATH` | Write final usage/cost metrics to a JSON file when the session ends; includes per-agent usage metrics (v1.0.80+; per-agent breakdown v1.0.81+) |
| `--with-token` | Read an auth token from stdin for `copilot login`, for scripted/CI logins (v1.0.81+) |

### Shell Completion

Shell completions are automatically installed on first run (v1.0.41+). To manually regenerate:

```bash
# Generate static shell completion scripts (v1.0.37+)
copilot completion bash >> ~/.bashrc
copilot completion zsh  >> ~/.zshrc
copilot completion fish > ~/.config/fish/completions/copilot.fish
```

### Environment Variables

| Variable | Purpose |
|----------|---------|
| `COPILOT_ALLOW_ALL=1` | Equivalent to `--allow-all` for all sessions |
| `GH_TOKEN` | GitHub personal access token for authentication |
| `COPILOT_MODEL` | Set the default model globally (e.g., `claude-haiku-4.5`) |
| `COPILOT_GH_HOST` | Override the GitHub hostname (takes precedence over `GH_HOST`; useful for GHES) |
| `COPILOT_HOME` | Override the config directory (replaces deprecated `--config-dir`; v1.0.40+) |
| `COPILOT_ENABLE_HTTP2=1` | Opt into HTTP/2 transport (default is HTTP/1.1 as of v1.0.57) |
| `GITHUB_COPILOT_PROMPT_MODE_REPO_HOOKS=1` | Opt in to repo hooks (AGENTS.md, instructions) in prompt mode (`-p`) (v1.0.40+) |
| `GITHUB_COPILOT_PROMPT_MODE_WORKSPACE_MCP=1` | Opt in to workspace MCP servers (`.mcp.json`) in prompt mode (`-p`) (v1.0.40+) |
| `GITHUB_COPILOT_PROMPT_MODE_EXTENSIONS=true` | Opt in to project extensions and management tools in prompt mode (`-p`) (v1.0.41+) |

---

## File Reference (@) Patterns

| Pattern | Description | Example |
|---------|-------------|---------|
| `@file` | Single file by name | `@server.ts` |
| `@dir/file` | File by path | `@src/auth/login.ts` |
| `@**/*.ts` | All TypeScript files recursively | `@**/*.ts` |
| `@src/**/*.js` | All JS files under `src/` | `@src/**/*.js` |

---

## Permission Patterns

| Pattern | Matches |
|---------|---------|
| `shell` | Any shell command |
| `shell(git:*)` | Any `git` subcommand |
| `write` | Any file write operation |
| `write(src/*.ts)` | Write to `.ts` files directly in `src/` |
| `read(.env)` | Read access to `.env` files |
| `url(github.com)` | HTTP requests to `github.com` |

---

## Mode Comparison

| Mode | Best For | Avoid For |
|------|----------|-----------|
| **Interactive** | Exploration, Q&A, incremental edits, pair programming | Bulk tasks that would take many turns |
| **Plan** | Reviewing a proposed approach before committing | Simple one-liner requests |
| **Plan + Critic** | High-stakes plans needing a second-model review (experimental, Claude only) | Simple one-liner requests |
| **Autopilot** | Implementing a clear, well-scoped task end-to-end | Ambiguous requirements, sensitive codebases |
| **Fleet** | Parallel work across many files or modules | Tasks with complex interdependencies between files |
| **`/research`** | Deep knowledge gathering before a major change | Quick factual questions (use interactive instead) |

---

## Instruction Files Quick Lookup

| File | Read by | Use for |
|------|---------|---------|
| `AGENTS.md` | All Copilot agents (interactive, autopilot, fleet, delegate) | Project-wide rules, commands, code style, testing conventions |
| `.github/copilot-instructions.md` | GitHub Copilot broadly (including IDE extensions) | Org/repo-level instructions |
| `CLAUDE.md` | Anthropic Claude agents (alternative convention) | Same use as AGENTS.md, recognized by Claude-based tooling |
| `~/.copilot/copilot-instructions.md` | Your personal Copilot CLI sessions | Personal preferences, preferred languages, global style rules |
| `.github/instructions/*.md` | Context-specific agents | Per-topic rules (e.g., `testing.md`, `security.md`) |

---

## Common Workflows (One-Liners)

```
Research before refactor:
  /research Give me a deep-dive on the authentication module before I refactor it

Plan then autopilot:
  [Shift+Tab → plan mode] → review plan → [/experimental then Shift+Tab → autopilot] → implement

Plan with Critic review (experimental, Claude only):
  /experimental → [Shift+Tab → plan mode] → Critic auto-reviews plan → implement

Fleet for parallel test generation:
  /fleet Add unit tests for every file in src/services/

Delegate a GitHub issue:
  /delegate Fix issue #42 with full test coverage

Pre-PR checklist:
  /diff → /review → /delegate (or push manually after review)

CI non-interactive run:
  copilot -p "fix all lint errors" --allow-all --silent

Quick model check before long task:
  /model && /usage

Switch model mid-session:
  /model claude-opus-4.5

Add entire directory to context:
  /add-dir src/payments
```

---

## Config File Locations

| File | Purpose |
|------|---------|
| `~/.copilot/settings.json` | User-editable settings (model, theme, continueOnAutoMode, etc.) |
| `~/.copilot/config.json` | Internal Copilot CLI state (managed by the CLI) |
| `~/.copilot/mcp-config.json` | MCP server definitions and connection settings |
| `~/.copilot/lsp-config.json` | Language server configuration |
| `~/.copilot/skills/` | Custom skill definitions (YAML/JSON) |
| `~/.copilot/session-state/` | Saved session state and history |
| `.github/copilot-instructions.md` | Repo-level instructions for GitHub Copilot |
| `AGENTS.md` | Project-level agent instructions (repo root or subdirectories) |

---

## Model Quick Pick

```
Complex reasoning / security:   Claude Opus 4.7
Daily coding (default):         Claude Sonnet 4.5
Fast / CI / fleet subagents:    Claude Haiku 4.5
Code-specialized:               GPT-5.3-Codex or GPT-5.2-Codex
Let Copilot decide:             auto
```

> See [Model Selection and Costs](22-models-and-costs.md) for a full breakdown with decision trees and team budget patterns.

---

**Full guide index:** [README.md](README.md)
