# frenzy

A [herdr](https://herdr.dev) plugin that runs several coding agents on one
project at once. You talk to a coordinator; it splits your requests into tasks,
runs them in parallel or queues them, and each worker merges from its own git
worktree.

## Requirements

- herdr 0.9.5 or newer
- git 2.31 or newer
- Python 3
- At least one agent CLI, installed and logged in: Claude Code (`claude`) or
  Antigravity (`agy`)
- Linux (macOS should work but is untested)

## Install

    herdr plugin install casten/frenzy

herdr shows what the plugin contains and asks you to confirm. Check that it
worked:

    herdr plugin action list --plugin frenzy

## Set a shortcut (recommended)

Add this to `~/.config/herdr/config.toml`:

    [[keys.command]]
    key = "prefix+alt+f"
    type = "plugin_action"
    command = "frenzy.claude"   # or "frenzy.agy"
    description = "start frenzy coordinator"

Then run `herdr server reload-config`.

## Use

1. Open a pane in herdr and `cd` into your project. It must be a git repository
   with at least one commit and a branch checked out.
2. Press the shortcut, or run:

       herdr plugin action invoke frenzy.claude    # or frenzy.agy

3. A coordinator opens in a new workspace. Answer any trust or login prompt,
   then ask for work, for example:

   > Start one claude worker and one agy worker. Build a login page, and add
   > input validation to it.

Running the action again for the same project jumps to its coordinator.

## While it runs

- Each worker has its own workspace. Click into it to watch or to answer
  approval prompts.
- Workers merge into the branch you had checked out when the first one started.
  Keep your main project folder free of uncommitted edits.
- To require tests before anything merges, add an executable `check.sh` to the
  project and commit it.
- Worktrees are in `../<project>-workers/`; the task board is in `.git/frenzy/`.

## Update and uninstall

    herdr plugin update
    herdr plugin uninstall frenzy

## Develop

    git clone https://github.com/casten/frenzy
    herdr plugin link ./frenzy

If you installed from GitHub first, run `herdr plugin uninstall frenzy` before
linking.
