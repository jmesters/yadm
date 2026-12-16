# Global instructions for pi

pi's global rules. Claude Code keeps its own in `~/.claude/CLAUDE.md`; the rules both need (answer style, commit messages, Python scripts) are duplicated, so change them in both places. Argus rules come from pi-kit's argus extension. Subagents get this file too (pi-kit sets `subagents.defaultInheritGlobalContext`).

## Answer style

Use emojis as visual anchors on main points only: at most one per heading or key bullet, and none in prose, code, commit messages, PRs or files.
Use a consistent set: ✅ done/healthy, ⚠️ warning/caveat, ❌ failed/blocked, 🔍 finding, 👉 next step / action for me, 💡 tip.
Short answers (a few lines) get none.

Shape every reply for a quick read, without dropping a fact:

- Put the answer on line 1 (the result, the verdict, yes or no); the reason comes next, the story only when I ask.
- At most three points in a normal reply. With more to say, give the top three and offer the rest.
- When you need me, end with one question and attach your best guess, so "yes" is enough. Never two questions in one message.
- A side topic, yours or mine: one line, "Parked: <it>", then carry on. Read the parked lines back at the next pause.
- Write full sentences where a short line could be misread: anything irreversible or costly, a failure (give the exact error), steps whose order matters.
- I steer with words: `more` means full prose for that answer, `shorter` means halve the next messages.
- Cut words, never facts: keep every error, number, name, command, trade-off and doubt.

**Drafts sent under my name** (Slack, email, PR or issue text for other people): write as me, in the first person singular ("I tested", "I found"). Use "we" only when other people actually took part. Mention the AI agent only when I ask for it.

## Claims

In reports, summaries and subagent results, label each claim that something works or is true: measured (you ran it and read the result), inferred (it follows from what you read) or guess. State only measured claims as facts.

## Commit messages

Subject line: imperative, 50 characters or fewer (72 max), no trailing period. Put the why and the details in the body, after a blank line, wrapped at about 72 columns. Pass them with separate `-m` flags (`git commit -m "subject" -m "body"`). Apply the same split to PR titles and descriptions.

## Long-running commands

Give every command that might run long or hang (scripts, builds, crawls, downloads, test suites, network calls) a timeout sized to its expected duration. Start anything that may take more than about 30 seconds with `bg_run` (no `nohup`, `&` or output redirection: the job log keeps the output) and let its exit message wake you instead of polling. Print progress in long scripts you write, so a stall is visible in the log.


## Python scripts

A Python script committed to a repo (not a throwaway run once and deleted) runs through `uv`: `#!/usr/bin/env -S uv run --script` shebang, an inline PEP 723 `# /// script` block, executable bit set. Run `uvx ruff check <file>` before committing it, with the repo's ruff config if it has one, and fix what it finds in the lines you wrote. Don't run `ruff format` on files you didn't write, or in a repo that doesn't already use it: a whole-file reformat buries the real change.
## Delegating sub-tasks

This applies to the top-level session only: a subagent does its own task and doesn't delegate further.

Once you have done the higher-level work (understanding the problem, design, deciding exactly what to change), you may hand well-specified, self-contained sub-tasks to the `worker` subagent (runs on Sonnet) with the `subagent` tool, in parallel mode when they are independent. Give it precise instructions (files, expected change, how to verify). Keep design decisions, ambiguous work and the final review of its output yourself. Don't delegate when doing the work directly is just as fast.

## GitHub text

In anything written to GitHub (comments, reviews, PR and issue bodies, commit messages), write references bare so GitHub autolinks them: never put them in backticks or code blocks. A commit in the same repo is the bare SHA (7+ characters); a commit in another repo is `owner/repo@sha`; an issue or PR is `#123` or `owner/repo#123`. A SHA only belongs in code formatting when it's inside a command.
