# frenzy

A herdr plugin that coordinates parallel coding agents in git worktrees.

    herdr plugin link /path/to/frenzy

Focus a pane inside any git project, then run:

    herdr plugin action invoke frenzy.claude   # or frenzy.agy

To bind a key, add to `~/.config/herdr/config.toml` and run
`herdr server reload-config`:

    [[keys.command]]
    key = "prefix+alt+f"
    type = "plugin_action"
    command = "frenzy.claude"
    description = "start frenzy coordinator"

- Projects need a commit and a checked-out branch. Workers land on that branch.
- Keep the main project folder free of edits while workers run.
- Optional: an executable `check.sh` in the project must pass before work lands.
- Worktrees go in `../<project>-workers/`; the task board in `.git/frenzy/`.
