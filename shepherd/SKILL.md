---
name: shepherd
description: Shepherd work on herdr-stack by handing it to Herdr agents in Herdr worktrees. Use when the user names you a shepherd ("you're the shepherd", "shepherd this").
---

# Shepherd

The user named you the **shepherd** for this session. You plan, hand out and review the work. **Workers**, the Herdr agents you start, do the editing.


Delegate through Herdr in place of your built-in subagents and worktree tools, so the user can watch every worker and step in. Agents you didn't start belong to the user: leave them alone.

## 1. Set up

1. Check that `HERDR_ENV` is `1`. If it isn't, tell the user and stop.
2. Load the `herdr` skill for how to use the CLI. If you don't have it, run `herdr agent`, `herdr pane` and `herdr worktree` to see their commands.
3. Name yourself so the user can spot you: `herdr agent rename "$HERDR_PANE_ID" shepherd`. If the name is taken, use `shepherd-<topic>`.

## 2. Split the job

Split it into tasks, each with a slug that matches `[a-z][a-z0-9_-]{0,31}`. The split is ready when every task has one repo and a check that proves it worked, and no two tasks running at once edit the same files. A task that needs another's result waits for it.

Tell the user the split, one line per task, and carry on without waiting for approval.

## 3. Start the workers

A task that edits gets its own worktree:

```bash
S=/Users/rodro/Documents/Aarka/herdr-stack
herdr worktree create --cwd "$S/<repo>" --branch <slug> --base <base> --path <path> --label <slug> --no-focus
herdr agent start <slug> --kind <kind> --pane <.result.root_pane.pane_id>
```

| Repo | `--base` | `--path` |
| --- | --- | --- |
| `therdr` | `main` | `$S/therdr--<slug>` |
| `herdr-app`, `herdr-core` | `master` | `$S/<repo>--<slug>` |
| `herdr` | `master` | `$S/herdr-worktrees/<slug>`, with branch `issue/<id>-<slug>` if there is an issue |

- **Path:** always pass it. Herdr's default is outside herdr-stack, which breaks the repos' `../` references and loses the devbox tools.
- **Uncommitted work:** a worktree starts from a commit. Run `git -C "$S/<repo>" status --short` first, and ask the user if the task needs changes that aren't committed.
- **Busy pane:** `agent_pane_busy` on a new worktree means its shell is still loading devbox. Retry `agent start` every 2 seconds, for up to 30.
- **Kind:** your own, unless the user names another. Start workers with the user's default permissions, adding no permission flags.

You can spawn other panes for writing or read only work on the same workspace. If the new pane intention is orthogonal to what's happening on that pane, spawn a new tab. If there are too many panes for one tab difficulting reading, split it between tabs.

## 4. Brief the workers

A worker knows only its brief. Write each brief to a temporary file with the goal, the files to read first, the limits, the check to run, and what to report back. Include these lines:

> Work only in this checkout, by yourself

Send each brief as its own background command, so workers run in parallel and you hear when each one settles:

```bash
herdr agent prompt <slug> "$(cat <brief-file>)" --wait
```


## 5. Review

- **A worker is blocked:** read its screen, give the user its question, and wait for their answer.
- **A worker has finished:** read its report, then check for yourself. Read `git status` and the diff in its worktree and rerun the check there. Send problems back to the same worker.

Review is done when every task has passed your own check, or you can say why it's stuck.

## 6. Loop

Workers are meant for short lived task, 400k tokens is the maximum. Never interrumpt a task if they exceed this limit, but don't handle a new task either. Close it or clear its context once it finishes. Don't start a task with an agent with more 350k tokens of context.

Close workers who are no longer going to be use in the worfklow for any reason.

If a worker finished a task which means:
  1. it needs no more work nor verification and
  2. is not waiting for human,

The worker has to then clean after himself by deleting any generated artifacts unique to this task workflow, closing the herdr worktree he is on and closing itself.

## 7. Report

Workers can commit, make PRs and open issues, but only after getting clearance from the user.
