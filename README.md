# Persistent Agent

Persistent agent, or `pa`, is a claude-based agent memory, and task system that allows a user to delegate work to an agent, and for the agent to act on behalf of the user.

`pa`'s current state is stored as markdown files and is meant to be easily interpretable and customized.

Read the [blog post](https://www.metabase.com/blog/persistent-agent) for motivation and background.


## Installation

You'll need to have to have [Claude Code](https://code.claude.com/docs/en/quickstart) installed. Then clone this repo locally, `cd` into it, and turn the origin into a fetch-only `upstream`. Now it’s your own thing to use and change, for personal use, work use, or both.

```
git clone git@github.com:metabase/persistent-agent.git
cd persistent-agent
git remote rename origin upstream
git remote set-url --push upstream no-push
```

Your copy will hold your memories, tasks, and notes, so it shouldn't push to this public repo. Renaming its remote to `upstream` and disabling pushes to it keeps it only as the source of updates for `pa update`.

To back it up, push it to a private GitHub repo.

```
gh repo create <you>/persistent-agent --private
git remote add origin git@github.com:<you>/persistent-agent.git
git push -u origin master
```

`pa save` then pushes to it.

Run `bin/pa install` to add `pa` to your global `$PATH`. 
You can call `pa` it from any folder, but it will always run in this folder.
If you want to run multiple `pa`, or if you don't want a global install, you can use the local `bin/pa` instead of globally installed `pa`.

Then run `pa setup <your name>` to perform first-time user setup.
It will ask you for the tools and projects you want it to use. Answer with github shorthand like `your-org/your-repo`, or local paths like `~/notes`.
It will also tell you how to connect tools it needs to work.


## Getting started

You use `pa` by alternating between [modes](./memory/skills/modes.md): pairing with the agent, and leaving the agent to work autonomously.

Run `pa` then say `sod` or `pair` to trigger the [start-of-day](./memory/skills/start-of-day.md) routine.
`pa` will look at tasks and updates from tools to propose a day plan and a slack start-of-day draft.
It will then try to unblock itself and others that are waiting for your input.

Give `pa` tasks to work by telling it to add them to its todos.
Then say `work` and `pa` starts working on them autonomously on a repeating [work](./memory/skills/work.md) loop, checking for newly-assigned work every 30 minutes.
You can also start `pa` on the work loop from the CLI with `pa work`.

Say `pair` to get the current status from `pa`, unblock or work with it. Then say `work` again to continue autonomously.

To send `pa` a prompt on a schedule, add it to [memory/cron.md](./memory/cron.md).
The [cron](./memory/skills/cron.md) skill syncs the file to the session when `pa` starts and once a day, and the prompts fire while it runs.

`pa` always resumes the last session and will automatically compact context as needed.
Use `/clear` to wipe the session into a new one, and `/resume` to switch back to a previous session.


## CLI usage

`pa <anything>` will just start `pa` with `<anything>` as prompt, with a few exceptions that are plain scripts instead:
- `pa install`: installs `pa` into `$PATH`
- `pa save`: git commit changes to tasks, daily notes, and learned memories, and push to `origin`
- `pa today`: show todays daily note
- `pa transcripts [since] [session-id]`: print the text of past sessions, used by `/dream`
- `pa tasks`: lists task status
- `pa backlog <text>`: adds a new task to the backlog folder
- `pa todo <text>`: adds a new task to the todo folder
- `pa update`: pull new changes to `pa` and merge them into the current branch
- `pa main`: exits 0 only when run from the main `pa` session, the first one running, used by the cron hook and skill


## Permissions

`pa` starts in [`auto mode`](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode), which uses Claude itself to allow or deny permission prompts.
You can edit (or ask `pa` to) `.claude/settings.json` with `ask`/`deny` rules for things that you want to manually control permissions for.

Use `shift+tab` to switch modes if you want stricter or looser behavior.


## Updating, modifying, and contributing back

Run `pa update` to fetch and merge the latest changes from upstream. Conflicts are resolved automatically using `CHANGELOG.md` for context.

You can and should edit `pa` to suit the way you work. The `memory` folder has all the instructions on how `pa` works as markdown files. 
Edit them directly or work with `pa` on self-modification tasks.

If you want to contribute them back to a shared `pa` repo, you also need a public fork of it, e.g. `<you>/persistent-agent-fork`. GitHub only opens PRs from forks, and your copy isn't one. The fork only ever gets branches you reviewed, so nothing private leaks. Ask `pa` to help you do that or follow the instructions in `memory/skills/self-modification.md` yourself.


## Remote control

Use Claude's [remote control](https://code.claude.com/docs/en/remote-control) to drive a local `pa` session from the Code tab in the Claude mobile app. The session will be called `pa`.

To enable it type `/remote-control` inside an existing session, or run `/config` and set **Enable Remote Control for all sessions** to `true`.

