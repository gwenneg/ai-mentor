# Code Mode
*Last verified: 2026-12-07*

## What It Is

Code Mode is an experimental, off-by-default mode (v2.1.323+) that changes how Claude uses its tools. Instead of asking for one tool call at a time and reading each result before deciding what to do next, Claude writes a piece of JavaScript that makes several tool calls in one step, and Claude Code runs that code in your session. You still see the tool calls themselves (an edit's diff, a command's output) — the code is collapsed in the transcript and only shown when you press Ctrl+O.

## Why It Works

Batching related tool calls into one piece of code removes the round trip of "call a tool, read the result, decide the next call" for every single step, so a task that needs many related calls finishes in one pass instead of dozens of back-and-forth turns.

## When to Use It

- A change that repeats across many files in a mechanical way (same edit, many targets)
- A search whose results need filtering or cross-referencing before Claude reads them, instead of reading every raw result
- Several independent commands that can run in parallel and whose outputs feed the next step
- You're on Opus 5.5, Sonnet 5.5, Haiku 5.5, or Fable 5.2 in an interactive terminal session and want fewer round trips on a tool-call-heavy task

## When NOT to Use It

- VS Code, the Desktop app, cloud sessions, Remote Control, Claude in Chrome, or computer use — Code Mode only runs in an interactive terminal session, and a Code Mode session can't move to any of those surfaces
- Workflows that need file transfers to an MCP connector, or that depend on a `UserPromptSubmit` hook seeing code output (v2.1.328+ routes that output to `PostToolUse` instead)
- Organizations on the HIPAA configuration or zero data retention — Code Mode isn't available there
- When you need every individual tool call reviewed and approved one at a time — in auto mode, the classifier reviews the code as a whole, not each call it makes

## How It Works

### Basic (Beginner)

1. Check your version with `claude --version`; Code Mode needs v2.1.323+ (v2.1.331+ to use it through Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry).
2. Turn it on by setting `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` — in your shell for one session, or in `~/.claude/settings.json`'s `env` block to default every new session to it. It is ignored in a project's own settings files, so a cloned repo can't silently turn it on for you.
3. Start a session: `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude`, then confirm "Yes, turn on Code Mode" the first time you're asked. A header line confirms it's active: `Code Mode (experimental) is on · this session can be resumed only with Code Mode on`.
4. Give Claude a multi-step, tool-heavy task, for example: "Read every Markdown file in this project and list the links that point to local files that don't exist."
5. Press Ctrl+O and expand a **Code** row to read the JavaScript Claude wrote behind the tool calls, then Ctrl+O again to return to the conversation.

### Composing with Other Approaches (Intermediate)

- **Code Mode plus Subagent Delegation**: add `REPL` to a subagent's `tools` list (`tools: Read, Bash, REPL`) so that subagent also writes code for its own tool calls instead of making them one at a time.
- **Code Mode plus Safe Autonomy**: in auto mode, the classifier reviews the whole piece of code before it runs rather than each call inside it — write `deny`/`ask` permission rules or `PreToolUse` hooks on the specific tools (e.g. `Bash`, `Grep`, `Glob`) you still need checked individually, since the classifier can't see values computed at runtime.
- **Code Mode plus Hooks**: a `PostToolUse` hook matching `REPL` can inspect or redact what the code returned (`tool_response.result`, `.stdout`, `.stderr`) — useful for stripping secrets a script read but doesn't need to show Claude.

### Advanced Patterns

- **Long-running code in the background**: start in auto or `bypassPermissions` mode and code can run up to two hours in the background instead of the normal 10-minute foreground limit; check `/tasks` to stop a still-running script, subagent, shell command, or MCP call it started.
- **Approve code before it runs**: add an `ask` permission rule for `REPL` itself to see and approve each piece of code before it executes, rather than relying on auto mode's classifier.
- **Agent teams in Code Mode** (v2.1.326+): teammates run in Code Mode only in the default in-process display mode; teammates in split panes start without it.

## Common Pitfalls

- **Expecting it to work everywhere**: Code Mode is terminal-only — no VS Code panel, Desktop app, cloud sessions, Remote Control, or computer use, and a session that started with it can't later move to any of those.
- **Forgetting the env var on resume**: a Code Mode session can only be resumed with `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` still set; dropping it refuses the resume rather than silently falling back.
- **Assuming auto mode reviews every call**: the classifier reviews the code as a whole before it runs, not each tool call inside it — add explicit rules or hooks for calls you need checked individually.
- **Turning it on for a whole organization by accident**: it can only be blocked org-wide via managed settings (`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE: "0"`), not turned on — users who want it must opt in themselves.

## Sources

- [Run tool calls from code with Code Mode](https://code.claude.com/docs/en/code-mode) — Official docs: how Code Mode works, requirements, permissions, long-running code, and troubleshooting
- [Claude Code Changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — v2.1.323 introduced Code Mode; subsequent releases (2.1.326 agent teams, 2.1.328 background timing, 2.1.329 telemetry, 2.1.331 cloud providers, 2.1.333 tracing) extended it

## Signals

- Setup: `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` set in `~/.claude/settings.json` or shell profile
- Session: "Code Mode (experimental) is on" header line, or a collapsed **Code** row in the transcript
