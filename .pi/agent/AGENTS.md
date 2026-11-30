# pi-only instructions

The shared instructions are in `~/.claude/CLAUDE.md`, which pi-kit's shared-rules extension loads; this file holds only what applies to pi.

## Delegating sub-tasks

Once you have done the higher-level work (understanding the problem, design, deciding exactly what to change), you may hand well-specified, self-contained sub-tasks to the `worker` subagent (runs on Sonnet) with the `subagent` tool, in parallel mode when they are independent. Give it precise instructions (files, expected change, how to verify). Keep design decisions, ambiguous work and the final review of its output yourself. Don't delegate when doing the work directly is just as fast.

## GitHub text

In anything written to GitHub (comments, reviews, PR and issue bodies, commit messages), write references bare so GitHub autolinks them: never put them in backticks or code blocks. A commit in the same repo is the bare SHA (7+ characters); a commit in another repo is `owner/repo@sha`; an issue or PR is `#123` or `owner/repo#123`. A SHA only belongs in code formatting when it's inside a command.
