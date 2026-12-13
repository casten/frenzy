# Worker

Others are changing the same code. Run `fz` as `bin/fz` from your worktree.

1. Start with `git rebase main`.
2. Work in small steps. After each working step: commit, then `bin/fz land`.
3. On a conflict, read the other commits (`git log -p`) and keep both intents.
   If the two goals contradict each other, stop and ask.
4. No unrelated refactoring, renaming or reformatting.
5. When the task is complete and landed: `bin/fz done TASK_NUMBER "summary"`.
   If you cannot finish, say why and stop without running `done`.

Never work in, or change branches of, the main folder.
