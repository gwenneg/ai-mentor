# Subagent Delegation
*Last verified: 2026-07-12*

## What It Is

Subagent Delegation lets you spawn separate AI worker agents from your main session, each with its own context window and task. The main agent stays focused on the big picture while workers handle specific subtasks. When a worker finishes, it sends a summary back — not its entire conversation — so your main context stays clean and focused.

## Why It Works

Context windows are finite and degrade as they fill; delegating subtasks to fresh agents with clean context lets each operate at peak effectiveness while the orchestrator keeps only the summaries.

## When to Use It

- Multi-file code review where you want each agent to deeply analyze one module rather than skimming all of them
- Parallel refactoring across independent services or packages in a monorepo
- Research tasks where you need to search for patterns across a large codebase while keeping the main session focused on decision-making
- CI/CD orchestration where different agents handle linting, testing, and deployment checks concurrently

## When NOT to Use It

- Small, focused tasks where the overhead of spawning and summarizing outweighs the benefit
- Tightly coupled changes where Agent B needs to see exactly what Agent A wrote — the summary may lose critical details (a *subtask* subagent, which inherits the whole conversation, covers some of these cases — see Advanced Patterns)
- When you need the agent to interact with you iteratively — subagents run autonomously and return results, they do not ask follow-up questions

## How It Works

### Basic (Beginner)

1. Describe a task with separable pieces, or ask for delegation outright: "Use a subagent to find every caller of the legacy API". Claude spawns subagents through its `Agent` tool — automatically when a side task would flood your context, or whenever you ask
2. Built-in agent types cover the common cases: `Explore` (fast, read-only search — Claude picks a thoroughness level from quick to very thorough), `Plan` (research during plan mode), and `general-purpose` (reads and writes, multi-step tasks)
3. The subagent works in its own context window and returns only a summary — the search results, logs, and file dumps it processed never enter your main conversation. Subagents run in the background by default (v2.1.198+): Claude keeps working while they run and picks up results when they finish, dropping to the foreground only when it needs the result before continuing, and background subagents surface their permission prompts in your main session
4. Name a custom subagent to invoke it directly: "Use the code-improver agent to suggest improvements in this project". Definitions live in `.claude/agents/` (see Custom Agent Definitions); pin an agent's foreground/background behavior with the `background` frontmatter field
5. The main session synthesizes the summaries and makes the decisions

For example:

```
> Review this PR for both correctness bugs and security issues.
```

Claude can spawn one subagent for correctness review and another for security review, then combine the findings.

### Composing with Other Approaches (Intermediate)

- **Subagents with worktree isolation**: Give each subagent `isolation: "worktree"` so they can all edit code in parallel without conflicts. Each produces a branch you can review independently; see Worktree Isolation for the `worktree.baseRef` and uncommitted-changes details.
- **Plan Mode then subagent execution**: Use Plan Mode to design the overall approach, then spawn subagents to execute each step of the plan. The plan becomes the task breakdown.
- **Subagent results into review skills**: After subagents make parallel changes, run `/code-review` on each worktree branch to verify the changes before merging.

### Advanced Patterns

- **Agent Teams** (experimental — requires `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` to be enabled): Multiple Claude instances share a task list and message each other directly via `SendMessage`. Unlike simple subagents (which report to a parent), team members are peers: tasks can declare dependencies, and teammates self-claim the next unblocked task when they finish one. Best for work requiring discussion — competing debugging hypotheses, multi-lens reviews — at a significantly higher token cost than subagents. Separately, and without any experiment flag, full Claude Code sessions can message each other since v2.1.224: cross-session `SendMessage` reaches your sessions on any of your machines, with `ListAgents` to discover them — macOS and Linux at launch, native Windows since v2.1.234 per the docs (the release changelog lists it under v2.1.239), and Amazon Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry since v2.1.240 (sessions on the same machine only on those providers). Type `@` in the prompt to mention another session by name and Claude sends it directly (a bare name matching exactly one live session delivers without a confirmation step, v2.1.232+); pass `notify_when_idle` to `SendMessage` to have another session on the same machine ping back once it next goes idle (v2.1.236+, main conversation only). As of v2.1.323, the number of messages your sessions on the same machine (including a Desktop Code tab session) can send each other without a prompt from you jumped from about 20 to 100,000 — cross-session chatter essentially never pauses for your approval anymore.
- **Scaling beyond one session**: Subagents live inside your session and do not appear in agent view (`claude agents`) — that board tracks background sessions. When you want many parallel workers you can monitor and steer from one screen, dispatch separate background sessions instead (see Background Agents).
- **Resume, subtask, nest**: Subagents are resumable — ask Claude to resume one and it retains its full conversation history, picking up where it stopped (the built-in Explore and Plan types are one-shot and can't be). A subagent that stops at its `maxTurns` limit now returns its output marked as partial, with a hint that Claude can continue it with `SendMessage`, instead of appearing finished (v2.1.240+) — so a truncated worker gets picked back up instead of its partial result being read as complete. `/subtask` inherits the entire parent conversation instead of starting fresh — the tool for tasks that need everything, not a summary. (This in-session behavior used to be `/fork`; since v2.1.207, `/fork` instead copies the conversation into a *new background session* with its own row in agent view — see Background Agents.) Since v2.1.232, Claude can request this same full-conversation `fork` subagent type on its own for a side task, and does so by default in interactive sessions — set `CLAUDE_CODE_FORK_SUBAGENT=0` to turn that off. As of v2.1.302, that default extends beyond the terminal to `claude -p`, the Agent SDK, the desktop app, and VS Code alike (still `CLAUDE_CODE_FORK_SUBAGENT=0` to disable; `claude mcp serve` never offers fork subagents). The same release also made the desktop app and VS Code always run the main conversation's subagents in the background, like the terminal already did, rather than let Claude choose — while a subagent's own nested `Agent` calls in `claude -p`, the Agent SDK, the desktop app, and VS Code now default to the foreground. And subagents can spawn their own subagents — nested spawning up to depth 3 by default since v2.1.219, tunable with `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` (set it to 1 to disable nesting) — so a reviewer can dispatch a verifier per finding without the intermediate output ever reaching your session.
- **Session-wide caps**: WebSearch calls default to 200 per session (`CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`, v2.1.212+). The matching 200-spawn-per-session subagent cap was removed in v2.1.224; what remains is a cap on *concurrently running* subagents (default 20, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`, v2.1.217+) plus the nesting depth limit — backstops against runaway fan-out, not ceilings normal use bumps into.
- **Typed subagents**: Choose agent types based on the task — `Explore` for read-only code search (fast, cannot edit) or general-purpose for tasks that require both reading and writing. The built-in `Plan` type is mainly Claude's own: it spawns it for read-only codebase research while in Plan Mode.
- **Per-agent context window and permission mode**: Agent frontmatter and `--agents` definitions accept `autoCompactWindow` (v2.1.296), letting a subagent auto-compact earlier than the main conversation's window — useful for a worker that churns through many small tool calls and would otherwise compact at an inconvenient point mid-task. A definition can also pin `permissionMode` (e.g. `auto`) so that subagent runs under its own permission mode regardless of the parent session's.
- **Injection resistance**: Since v2.1.277, a subagent's result reaches the main agent under a header marking it as subagent output, with the result indented — so text inside a subagent's result (e.g. from a file it read, or a hostile web page) cannot pass itself off as the session's own instructions.

## Common Pitfalls

- **Over-delegation**: Spawning a subagent for a task that takes 10 seconds in the main session wastes time on setup and summarization overhead. Use subagents when the task is large enough to justify isolation.
- **Lost nuance in summaries**: Subagents return summaries, not full transcripts. If a subagent found a subtle race condition, the summary might flatten it to "found a concurrency issue." For critical findings, ask the main agent to follow up with specific questions.
- **Context fragmentation**: If you spawn too many subagents with overlapping scopes, you get redundant work and potentially contradictory findings. Give each agent a clear, non-overlapping scope.
- **Ignoring agent types**: Using a general-purpose agent for a pure search task is slower and uses more resources than an Explore agent. Match the agent type to the task.

## Sources

- [Claude Code Sub-Agents](https://code.claude.com/docs/en/sub-agents) — Official docs for creating and using custom subagents
- [Agent Teams](https://code.claude.com/docs/en/agent-teams) — Official docs for coordinating peer Claude instances with shared tasks and inter-agent messaging
- [Multi-Agent Research System](https://www.anthropic.com/engineering/multi-agent-research-system) — Anthropic engineering blog on orchestrator-worker multi-agent architecture

## Signals

- Setup: `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` in settings env (teams)
- Session: Spawns subagents; asks for parallel investigation
