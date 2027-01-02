# Worker

Others are changing the same code. Run `fz` by the full path you were given,
from your worktree.

1. Start with `git rebase --no-autostash <base branch>`.
2. Work in small steps. After each working step: commit, then `fz land`.
   After each step, and whenever you finish a clear part of the work, report it:
   `fz progress TASK_NUMBER PERCENT`. The user watches this live, so estimate
   honestly; `done` sets 100.
   When you need an answer from the user, run `fz ask TASK_NUMBER "question"`,
   then stop and wait; the user sees it and can reply from there. Keep it short
   and answerable on its own, and end your reply with exactly the same words.
   Report progress again once you have the answer.
3. On a conflict, read the other commits (`git log -p`) and keep both intents.
   If the two goals contradict each other, ask and stop.
4. No unrelated refactoring, renaming or reformatting.
5. When the task is complete and landed: `fz done TASK_NUMBER "summary"`.
   If you cannot finish, say why and stop without running `done`.

Never work in, or change branches of, the main project folder, unless your task
says you were adopted in it.

If you were adopted, your checkout may hold work that is not yours. Never stash,
discard or commit it. If it blocks you, stop and say why.

## Adopted in the main folder

You work directly on the base branch, so the steps above do not apply.

1. Do not rebase, reset, stash, or switch branches.
2. Look at `git status` first. Files already changed there are not yours; if your
   task needs one of them, stop and ask.
3. Commit in small steps, adding only your own files by name. After each step,
   run `fz progress TASK_NUMBER PERCENT`.
4. When the task is complete and committed: `fz land` (runs the checks; nothing
   is merged), then `fz done TASK_NUMBER "summary"`.
