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

herdr shows what the plugin contains and asks you to confirm. Frenzy then asks
whether to install its `/frenzy` skill for Claude Code, which starts a
coordinator when you type `/frenzy`. No answer within 60 seconds means no, and
nothing is asked without a terminal. To install it later, or from a linked
checkout, run `bin/fz install-skill`.

Check that the install worked:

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

### From a session you are already in

In a Claude Code or Antigravity pane in your project, ask the agent to run:

    fz coordinate    # bin/fz in the plugin folder, see `herdr plugin list`

or invoke the action that asks the focused agent to do it:

    herdr plugin action invoke frenzy.here

The session is renamed `coord-<project>` and keeps its conversation. No new
workspace is opened.

### In a new workspace

1. Open a pane in herdr and `cd` into your project. It must be a git repository
   with at least one commit and a branch checked out.
2. Press the shortcut, or run:

       herdr plugin action invoke frenzy.claude    # or frenzy.agy

3. A coordinator opens in a new workspace. Answer any trust or login prompt,
   then ask for work, for example:

   > Start one claude worker and one agy worker. Build a login page, and add
   > input validation to it.

Running the action again for the same project jumps to its coordinator.

If it cannot start (not a git repository, no commit or branch, agent CLI not
installed), it shows a notification and opens a `frenzy-error` workspace that
explains the problem and how to fix it. `herdr plugin log --plugin frenzy` shows
the raw output. Close that workspace when done.

## While it runs

- With a herdr that supports it, workers are listed under the coordinator's
  workspace (click the arrow to fold them), and viewing the coordinator shows a
  collapsible Running Tasks list with each task's progress; click a task to jump
  to its worker. Questions a worker asks with `fz ask` are listed below it, where
  you can click one and type the answer. Older herdr versions ignore this. The data is workspace metadata, so after a herdr restart it returns with
  the next `fz` command.
- Each worker has its own workspace. Click into it to watch or to answer
  approval prompts.
- Workers merge into the branch you had checked out when the first one started.
  Keep your main project folder free of uncommitted edits.
- To require tests before anything merges, add an executable `check.sh` to the
  project and commit it.
- Worktrees are in `../<project>-workers/`; the task board is in `.git/frenzy/`.

## Adopt a running agent

To add an agent you already have open in herdr as a worker, run this from the
project (or ask the coordinator to):

    fz adopt TARGET NAME [--kind claude|agy|codex|gemini]

`fz` is `bin/fz` in the plugin folder. `TARGET` is a pane id or agent name from
`herdr agent list`. An unnamed agent is given `NAME`; a named one keeps its name,
so `NAME` must match it. The agent must be in the project, and coordinators and
existing workers are refused.

An adopted worker stays in its current checkout; no worktree or branch is made:

- **In the main project folder:** it commits straight to the base branch, so
  `check.sh` only runs after the commit: `fz land` and `fz done` check but merge
  nothing. Other workers cannot land while it has uncommitted edits.
- **In another worktree:** it must be on its own branch, and `fz land` merges
  everything on that branch.

`fz stop NAME` only unregisters it. The session, its workspace and its files are
left as they are.

## Renaming

`fz` tracks each worker by its herdr terminal id, not its name, so renaming an
agent or workspace in herdr never loses the worker: every command picks up the
current name, and `fz status` shows it (plus the workspace label if it differs).
The old name still works as an argument.

    fz rename OLD NEW

renames the board entry, the herdr agent and the workspace label together,
without touching the session. A worker's branch and worktree keep their original
names (`agent/OLD`, `../<project>-workers/OLD`). A workspace that is not the
worker's own (an adopted agent's) is only relabelled if it was labelled `OLD`.

## Deploying

The coordinator keeps a worker open until its change is deployed, unless you say
otherwise; tell it if you want a worker kept open until further notice. When you
ask it to deploy a landed change, it hands the deploy to the worker that deploys
your project (for example an adopted session that knows how). That worker
deploys exactly the current base-branch HEAD: it backs up, restarts, confirms
the site is up and reports the commit hash. The coordinator then deletes the old
`agent/NAME` branch (keeping the branch of any worker still in use) and stops
the finished workers whose changes shipped.

If `fz land` is blocked by uncommitted changes in the base folder, or it is
unclear whether tasks overlap, the coordinator asks the worker that owns those
changes before bothering you.

## Update and uninstall

    herdr plugin update
    herdr plugin uninstall frenzy

## Develop

    git clone https://github.com/casten/frenzy
    herdr plugin link ./frenzy

If you installed from GitHub first, run `herdr plugin uninstall frenzy` before
linking.
