# Code Mode
*Last verified: 2026-11-30*

## What It Is

Code Mode is an experimental, opt-in way for Claude to use its tools: instead of asking for one tool call, reading the result, and deciding the next call, Claude writes a piece of JavaScript that makes several tool calls in one step, and Claude Code runs that code in your session. You still describe the task in a prompt — Claude writes the code behind the scenes, and you see the resulting tool calls (an edit's diff, a command's output) rather than the code itself unless you open the transcript viewer.

## Why It Works

Collapsing a chain of tool calls into one script removes a round trip — and a chance to misread an intermediate result — for every call that no longer needs its own turn.

## When to Use It

- A mechanical change that repeats across many files — one script finds every match, edits each, and runs the tests, instead of one tool call per file
- A search whose results need filtering before Claude reads them — the code can grep, narrow, and return only the slice that matters
- Several independent commands that can run at the same time, where sequential tool calls would otherwise serialize them
- You're already comfortable with Claude Code's permission modes and want to see what writing code instead of calling tools one at a time buys you on bulk or exploratory work

## When NOT to Use It

- Outside an interactive terminal session — Code Mode doesn't work in the VS Code panel, the Desktop app, or cloud sessions, only a `claude` terminal session on the native build
- When you need Remote Control, Claude in Chrome, or computer use in the same session — none of these work once Code Mode is on
- On a HIPAA-configured or zero-data-retention organization, through an LLM gateway, or with Claude for Government — Code Mode isn't available there
- When you want to review every individual tool call as it happens — Code Mode's value is fewer, bigger steps, which trades per-call visibility for throughput unless you add `ask` rules or hooks back in

## How It Works

### Basic (Beginner)

1. Update to Claude Code v2.1.323 or later (`claude update`), since Code Mode doesn't exist on older versions.
2. Turn it on for a session by setting the environment variable before launch: `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude` (or add it under `env` in `~/.claude/settings.json` to default every session to it — project settings can't turn it on for you).
3. Confirm "Yes, turn on Code Mode" the first time you're asked. A banner reading `Code Mode (experimental) is on · this session can be resumed only with Code Mode on` confirms it's active.
4. Give Claude a task that implies many related tool calls, for example: "Read every Markdown file in this project and list the links that point to local files that don't exist." Claude writes and runs JavaScript to do it in one or a few pieces of code instead of one file at a time.
5. Press `Ctrl+O` to open the transcript viewer and expand a collapsed **Code** row to read the JavaScript Claude actually ran; press `Ctrl+O` again to return to the conversation.

### Composing with Other Approaches (Intermediate)

- **Code Mode plus Subagent Delegation**: a custom subagent only uses Code Mode if its `tools` frontmatter list includes `REPL` alongside the tools it needs, e.g. `tools: Read, Bash, REPL` — without it, the subagent falls back to ordinary one-call-at-a-time tool use even in a Code Mode session.
- **Code Mode plus Hooks-as-Workflow**: a `PreToolUse` hook matching `REPL` sees the JavaScript itself (in `tool_input.code`) before it runs, so you can block or approve a whole piece of code rather than each call inside it; a `PostToolUse` hook matching `REPL` can redact secrets out of `tool_response` before Claude reads the result.
- **Code Mode plus Safe Autonomy**: in auto mode, the permission classifier reviews each piece of code as a whole rather than each call it makes, and doesn't see values computed at run time (like a path taken from a search result) — keep `deny`/`ask` rules or hooks on tool names you must still control individually.

### Advanced Patterns

- **Long-running and background code**: in auto or `bypassPermissions` mode, code that would otherwise wait (and time out after ten minutes) can instead run for up to two hours in the background while you keep talking to Claude; check `/tasks` to see or stop code still running after Claude's turn ends.
- **Gating entire code blocks**: an `ask` rule on `REPL` itself (`{"permissions": {"ask": ["REPL"]}}`) makes Claude pause for approval before any piece of code starts, which is coarser than per-call approval but catches everything a per-tool rule might miss.
- **OpenTelemetry attribution**: tool calls made from inside Code Mode's JavaScript carry a `tool_use_id` prefixed `repl_` or `toolu_cc_`; the `REPL` tool call itself carries neither prefix, so existing dashboards built on tool names mostly keep working once you account for the new ID shapes.

## Common Pitfalls

- **Expecting it everywhere**: Code Mode is terminal-only, needs Opus 5.5/Sonnet 5.5/Haiku 5.5/Fable 5.2, and (through a cloud provider) a recent-enough build — a mismatch on any of these silently falls back to ordinary tool calls with a reason shown near the top of the session.
- **Losing the ability to resume**: a Code Mode session can only be resumed with the environment variable still set to `1`; resuming it on a cloud provider after it ran on a subscription or Console account doesn't work at all.
- **Assuming per-call rules still catch everything**: Bash `deny`/`ask` rules and classifier review both look at what the code requests, not at every value it computes — a path built at run time inside the script isn't visible to a rule written against literal command text.
- **Forgetting the sandbox boundary**: your sandbox settings still apply to shell commands the code runs, but the JavaScript itself and its file/web/MCP calls run outside the sandbox — isolate the whole session in a container or VM if that distinction matters to you.

## Sources

- [Run tool calls from code with Code Mode](https://code.claude.com/docs/en/code-mode.md) — Official docs: how Code Mode works, requirements, permissions, and troubleshooting

## Signals

- Setup: `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` set in `~/.claude/settings.json` or shell env
- Session: "Code Mode (experimental) is on" banner; `Ctrl+O` to inspect a **Code** row; `REPL` tool calls in the transcript
