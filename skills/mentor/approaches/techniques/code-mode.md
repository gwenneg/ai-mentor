# Code Mode
*Last verified: 2026-12-28*

## What It Is

Code Mode (experimental, v2.1.323+) is an opt-in mode in which Claude writes a piece of JavaScript to carry out a task instead of issuing tool calls one at a time. Claude Code runs that script in your session — it can call `$` for shell commands, `edit()` for file edits, and any other tool as a function, chaining results together and returning only the final value Claude needs to read. You still see the resulting tool calls (such as an edit's diff) in the conversation; the code itself is hidden behind a collapsed **Code** row in the transcript viewer (`Ctrl+O`).

## Why It Works

Routing several related tool calls through one script lets Claude filter, branch, and chain results inside the script instead of reading and re-prompting on every intermediate result, cutting the round-trips and context spent on multi-step, repetitive, or parallelizable work.

## When to Use It

- A change that repeats across many files (find-and-edit loops, bulk renames)
- A search whose results need filtering or post-processing before Claude reads them
- Several independent commands that can run at the same time (parallel builds, parallel lookups)
- Any workflow that would otherwise burn many sequential tool-call round-trips to accomplish one logical step

## When NOT to Use It

- Sessions that need Remote Control, Claude in Chrome, computer use, MCP events, or moving the session to the Desktop app or a background session — none of these work with Code Mode on
- Sessions you may need to resume from a cloud provider (Bedrock, Vertex, Foundry) after starting on a Claude subscription or Console account — a Code Mode session can only be resumed with Code Mode on, and not from a cloud provider in that case
- Organizations on the HIPAA configuration, or connections through a gateway or Claude for Government — not supported
- Tasks that are simple one-off or two-off tool calls, where the overhead of writing and reviewing a script outweighs the saved round-trips
- Teams that rely on `UserPromptSubmit` hooks or Bash-level sandboxing to control individual commands without adjusting their hooks first — see Common Pitfalls

## How It Works

### Basic (Beginner)

1. Set the `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` environment variable to `1` — in your shell for a trial, or in `~/.claude/settings.json`'s `env` block to turn it on for every new session. (Claude Code ignores this variable in a project's own settings files, so a cloned repo can't silently turn it on for you.)
2. Start or restart Claude Code the same way, and confirm "Yes, turn on Code Mode" when prompted. A line near the top of the session — "Code Mode (experimental) is on · this session can be resumed only with Code Mode on" — confirms it's active.
3. Give Claude a task that naturally spans many related tool calls, e.g. "Read every Markdown file in this project and list the links that point to local files that don't exist."
4. Claude writes a script, Claude Code runs it, and you see the resulting tool calls (edits, command output) as usual. Press `Ctrl+O` and expand the **Code** row to read the JavaScript itself.
5. To turn it off again, remove the variable (or set it to `0`) from every place you set it, then start a new session.

### Composing with Other Approaches (Intermediate)

- **Code Mode plus Subagent Delegation**: give a subagent's `tools:` list the `REPL` tool (e.g. `tools: Read, Bash, REPL`) so it writes scripts too; a parent session can delegate a batch of repetitive edits to a subagent running in Code Mode while it continues other work.
- **Code Mode plus Agent Teams**: works with agent teams on v2.1.326+; teammates run in Code Mode only in the in-process display mode, not in split panes.
- **Code Mode plus permission rules/hooks**: write ordinary `deny`/`ask` permission rules and `PreToolUse` hooks against each tool's usual name (`Bash`, an MCP tool's name, etc.) — they still govern calls made from inside a script. Add an `ask` rule on `REPL` itself to review the generated code before it runs at all.

### Advanced Patterns

- **Background long-running code**: in auto or `bypassPermissions` mode, a script can run for up to two hours in the background while you keep talking to Claude; otherwise it waits for a result and stops after ten minutes. Stop background code from `/tasks`.
- **Auditing calls made from code**: with OpenTelemetry on, calls that originate from a script carry `tool_use_id` values prefixed `repl_` or `toolu_cc_` rather than the plain per-tool IDs used for direct calls, so dashboards and queries built for ordinary tool calls need a filter update to pick these up too.
- **Redacting script output with hooks**: a `PostToolUse` hook matched on `REPL` can return a redacted `updatedToolOutput` copy to hide secrets a script read along the way (e.g. a token read from a file and passed to another call) — `UserPromptSubmit` hooks no longer see this output at all (v2.1.328+), so any existing redaction logic there needs to move to `PostToolUse`.
- **Auto mode reviews the code, not each call**: the classifier checks the script as a whole before it runs rather than each tool call inside it, and it can't see values computed at run time (like a path returned by a search) — keep deny/ask rules or hooks for any call you must control regardless of what the script computes.

## Common Pitfalls

- **Assuming Bash-rule or sandbox coverage carries over unchanged**: a `git push` run from inside a script in a folder named `app` can reach a hook as `cd 'app' && git push` — write hook matchers the same defensive way you would for Bash rules generally, and remember file search via `Grep`/`Glob` from a script bypasses `Bash`-only checks unless you add rules for those tools too.
- **Expecting it everywhere**: Code Mode only works in an interactive terminal session with a native Claude Code build on a supported model (Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2, or later) — it does not work in the VS Code panel, the Desktop app, or cloud sessions.
- **Losing resumability across providers**: a session that started on a subscription or Console account with Code Mode on can't later be resumed on a cloud provider; plan which provider you'll resume from before starting.
- **Forgetting it's still experimental**: it's off by default and may change or be removed in any release — don't build durable automation around exact script-return shapes without expecting them to shift.

## Sources

- [Run tool calls from code with Code Mode](https://code.claude.com/docs/en/code-mode) — official docs: how Code Mode works, requirements, setup, permissions, and troubleshooting
- Claude Code changelog, v2.1.323 (Nov 12, 2026): "Added Code Mode, an experimental opt-in in which Claude writes JavaScript to call its tools"

## Signals

- Setup: `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` set in shell or `~/.claude/settings.json`; `tools:` list for a subagent includes `REPL`
- Session: "Code Mode (experimental) is on" banner near the top of the session; transcript shows collapsed **Code** rows
