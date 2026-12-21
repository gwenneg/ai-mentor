# Built-in Review Skills
*Last verified: 2026-07-12*

## What It Is

Built-in Review Skills are ready-to-use commands in Claude Code that analyze your code changes for bugs, security issues, and simplification opportunities. You run a slash command — `/code-review`, `/security-review`, or `/simplify` — and Claude systematically reviews your diff using structured analysis.

Two companion skills close the loop from the behavior side: `/verify` exercises a change end-to-end in the running application to confirm it actually does what it's supposed to (driving the affected flow, not just the tests), and `/run` launches the project's app so you can see a change working for real. All of these are on-demand: since v2.1.215 Claude no longer runs `/verify` or `/code-review` on its own — invoke them when you want them.

## Why It Works

A reviewer following a defined methodology catches more than one who "just reads through the diff" — and separating correctness, security, and simplification into distinct passes lets each go deep on its category.

## When to Use It

- Self-reviewing your own changes before pushing — catch bugs your eyes skipped after hours of writing the code
- Reviewing a teammate's PR when you want a structured first pass before doing your own read-through — `/code-review <pr#>` reviews it by number (since v2.1.223 `/review` is an alias of `/code-review`, not a separate command)
- Post-refactoring cleanup — run `/simplify` after a large restructuring to find and apply missed deduplication (it applies its fixes; since v2.1.154 it deliberately doesn't hunt for bugs — that's `/code-review`'s job)
- Confirming a nontrivial change actually works before committing — `/verify` drives the affected flow end-to-end instead of trusting typecheck and unit tests alone. If your project or user skills include one named `verify`, Claude is now prompted to run it right before committing on its own, except for docs-only and tests-only commits (v2.1.286)
- CI integration — run reviews automatically on every PR via GitHub Actions

## When NOT to Use It

- Reviewing changes you have not made yet — these skills analyze the current diff, not hypothetical code
- As a substitute for human review on critical paths — use them as a first pass, not the only pass
- Running `/verify` on diffs with no runtime surface (docs-only or test-only changes) — there is no behavior to observe

## How It Works

### Basic (Beginner)

1. Make your code changes and stage them (or leave them unstaged — both work)
2. Run `/code-review` in your Claude Code session — optionally pass an effort level and a target — a path, PR number, branch name, or ref range like `main...my-feature` (`/code-review high src/api/`). With no effort level it reuses the level you typed last (v2.1.223+). With no target at all, it reviews the whole current branch against the default branch on most models (v2.1.329); on a Graphite or git-town stack, it instead reviews only the current branch of the stack by default (v2.1.347) — for the whole stack in one pass use `--stack` (below), or review everything on the branch with `/code-review origin/main...HEAD plus uncommitted changes`. Findings have no "Important" label any more — an unlabeled finding is important by definition; only security findings and ones tied to your `REVIEW.md` get their own label (v2.1.347). Effort levels:
   - Low/Medium: fewer findings, higher confidence — good for quick sanity checks
   - High: broader coverage, may surface uncertain findings — good for thorough review
   - xhigh/max: the deepest local levels — exhaustive coverage for critical changes (available levels depend on the model)
3. Claude analyzes the diff and reports findings grouped by severity — since v2.1.218 low/medium-effort reviews run as a background subagent, and since v2.1.232 high, xhigh, and max effort do too, so the review work doesn't fill your conversation at any effort level. On a model with no tuned review settings of its own (v2.1.274) — including Opus 5.5 and Sonnet 5.5 — `/code-review` instead runs leaner inline review prompts rather than spawning many review subagents, and at medium effort also reports cleanup and CLAUDE.md-conventions findings on top of correctness bugs (v2.1.290). In `claude -p` and VS Code, on Fable and on Opus 5.5 or later, at every level but max, findings that are nits or bugs that predate the change are left out by default (v2.1.352); pass `--include-nits` or `--include-pre-existing` to see them.
4. Optionally, add `--fix` to have Claude auto-apply its findings: `/code-review --fix`
5. Or add `--comment` to post findings as inline PR comments: `/code-review --comment`
6. Pass `--max-findings <n>` (or `--max-findings all`) to change how many findings it reports; the choice sticks until you pass `--max-findings default` (v2.1.288).
7. On a stack of branches, `/code-review --stack` reviews the current branch and every branch it's stacked on in one run, with findings grouped by branch; with `--comment`, each branch's findings go to its own pull request (v2.1.352).

### Composing with Other Approaches (Intermediate)

- **Review then verify**: `/code-review` reads the code; `/verify` observes the behavior. Static review catches bugs that would never reproduce in a quick manual test, while verification catches integration failures no diff reader can see. Together they cover failure modes neither catches alone.
- **Subagent changes then review**: After spawning subagents to make parallel changes, run `/code-review` on each worktree branch to verify the agents' work before merging.
- **Plan Mode then review**: Use Plan Mode to design and execute a change, then immediately run `/security-review` to catch security implications the plan did not consider.

### Advanced Patterns

- **CI pipeline integration**: For automatic reviews on every PR with inline comments and no CI step at all, the managed **Code Review** product (research preview, Team/Enterprise) integrates via the Claude GitHub App and responds to `@claude review`. To run reviews in your own CI infrastructure instead, use the `claude-code-action` GitHub Action with a review skill as the prompt. From any CI script, `claude ultrareview` runs the deep cloud review non-interactively.
- **Targeted review with context**: Before running the review, tell Claude about specific concerns: "This change modifies our rate limiter. Run /security-review with extra attention to bypass vectors." The skill uses your context to focus its analysis.
- **Ultrareview for pre-merge confidence** (research preview, v2.1.86+): `/code-review ultra` launches a fleet of reviewer agents in a cloud sandbox — every finding is independently reproduced and verified, so results skew toward real bugs rather than style notes. Reviews your branch diff or a PR (`/code-review ultra 1234`), takes ~5-10 minutes in the background, and bills to usage credits — see the ultrareview docs for current pricing. Requires claude.ai auth; unavailable on Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry, and to Zero Data Retention orgs. From CI, `claude ultrareview` runs the same review non-interactively, and `/code-review ultra --fix` applies the verified findings to your working tree when they arrive back.
- **Tuning the review itself with `/eval-builder`** (beta, v2.1.347): runs `/code-review` against your repo's own past pull requests to score how it's doing, and checks whether a candidate `REVIEW.md` change improves or hurts the result — useful before rolling out a review-prompt tweak to a whole team.
- **Repo-specific rules with `REVIEW.md`**: a `REVIEW.md` file on your repository's default branch adds your own rules to what `/code-review` checks for locally (v2.1.333) and in the managed Code Review product alike. Since v2.1.334, local reviews also pick up `REVIEW.md` files in folders above a committed change, not just the repo root, so a subdirectory can layer its own rules. Findings tied to a `REVIEW.md` rule are labeled as such in the output (v2.1.347).

## Common Pitfalls

- **Running only `/simplify` without `/code-review` first**: Simplification can mask bugs. If you have a logic error in duplicated code, `/simplify` might deduplicate it — now the bug is in one place but still exists. Review for correctness first.
- **Treating AI review as authoritative**: These skills catch real bugs, but they also produce false positives. A finding that says "possible null pointer" might be guarded by an upstream check the AI did not trace. Always evaluate findings with your domain knowledge.
- **Ignoring effort levels**: Running high-effort review on every trivial change wastes time. Use low/medium for routine work, save high effort for complex or risky changes (`--fix` applies findings to the working tree, `--comment` posts them as inline PR comments — say which one the situation wants).
- **Running `/security-review` after merging**: it reviews the pending changes on the current branch — run it before merging. A clean pass is one lens, not a security audit; critical paths still need a human pass.
- **Expecting `/security-review` to find known CVEs in dependencies**: its prompt hard-excludes vulnerabilities in outdated third-party libraries, and no built-in command does advisory-database (SCA) scanning — Anthropic's docs position dependency scanners as a separate CI stage. Use a dedicated scanner (Dependabot, Snyk, Trivy) for detection; Claude's role is remediating what the scanner finds.
- **Running `/verify` or `/run` on diffs with no runtime surface**: docs-only or test-only changes have no behavior to observe, and a library with no runnable surface gives `/run` nothing to drive.
- **Not using `--comment` in team workflows**: If you review locally but do not post comments, your teammates do not benefit. Use `--comment` to make findings visible on the PR.

## Sources

- [Claude Code Skills](https://code.claude.com/docs/en/skills) — Official docs for skills including built-in /code-review and /security-review
- [Commands](https://code.claude.com/docs/en/commands) — Reference for /code-review effort levels and --fix/--comment flags, plus /simplify, /security-review, /verify, and /run
- [Find bugs with ultrareview](https://code.claude.com/docs/en/ultrareview) — Official docs for /code-review ultra: cloud fleet review, pricing, and the CI subcommand
- [claude-code-security-review](https://github.com/anthropics/claude-code-security-review) — Source of the /security-review prompt, including its exclusion of outdated third-party-library findings

## Signals

- Setup: Review commands wired into CI workflows
- Session: `/code-review`, `/security-review`, `/simplify`, `/verify`, or `/run` in the transcript
