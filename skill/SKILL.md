---
name: frenzy
description: Start a frenzy coordinator for a project, in the current session or a new herdr workspace. Use when the user types /frenzy or asks to start a frenzy coordinator.
argument-hint: "[project directory] [claude|agy]"
---

# Start a frenzy coordinator

Arguments (both optional): `$ARGUMENTS`
- a project directory (default: the current directory)
- the agent kind, `claude` (default) or `agy`

Steps:

1. Check that `herdr` is on PATH and that `herdr plugin action list --plugin frenzy`
   lists the plugin. If not, say what is missing and stop. Do not install anything.
2. Check that the project directory is a git repository with at least one commit
   and a branch checked out (`git -C DIR symbolic-ref --short HEAD` and
   `git -C DIR rev-parse HEAD`). If not, say so and stop.
3. Pick how to start it:
   - Current project, inside a herdr pane (`HERDR_ENV=1`): make this session the
     coordinator. Find the plugin folder in the `source` column of
     `herdr plugin list`, run `<folder>/bin/fz coordinate`, and follow what it
     prints. No new workspace opens.
   - The user asks for a separate or new workspace, or names `agy`: run
     `herdr plugin action invoke frenzy.claude` (or `frenzy.agy`). It uses the
     focused pane's directory and opens the coordinator in its own workspace.
   - A different directory was given: do not guess at another way to start it.
     Tell the user to open a herdr pane, `cd` there, and run `/frenzy`.
4. Report what happened. If a `frenzy-error` workspace opened, show the output of
   `herdr plugin log --plugin frenzy`.
