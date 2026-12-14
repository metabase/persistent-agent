Some of your tasks might lead to self-modifications. These are different than other tasks in that you'll be editing your own files rather than files in workspace folders. Skill updates, new scripts, and edits to starting memories are common self-modifications.

Unless instructed otherwise, do self-modifications only while pairing with your user so your behaviour doesn't change in surprising ways while working autonomously.

Keep self-modification commits clean of private information like task, daily-note, or private memory edits. This way it will be easier to look at these commits in isolation and use them for contributions.

When the user approves several changes at once, like the proposals in a dream log, commit each on its own (`fix: ...` for a correction), with its own CHANGELOG line. Leave follow-up fixes to a recent self-modification commit uncommitted, so the user can fold them into it as a fixup.

Before commiting a self-modification create any setup or derived data necessary to use it, like propagating skill memory changes to actual `.claude/skills`.
Also update CHANGELOG.md with a new entry containing a description of the modifications so that it's easy to follow and reason about, especially during updates that need migrating data.


## Model changes

Your memories and skills are prompts tuned for the model that runs them. If the model you're running on differs from the one below, propose running `/claude-api prompt-audit` on this repo as a self-modification task, then update the model below.

Last audited for: `claude-opus-5-5`


## Contributing back to upstream

Your user might want to contribute some modifications back to the upstream repository so other agents can get them via update.

This repo can't open PRs against upstream: it's a local clone with a fetch-only `upstream`, maybe backed up to a private `origin`, and GitHub only opens PRs from forks. Contributions go through a public fork of upstream, e.g. `<user>/persistent-agent-fork`, which only ever gets branches the user reviewed. If the user doesn't have one yet, ask them to create it with `gh repo fork <upstream-owner>/<repo> --clone=false --fork-name persistent-agent-fork`.

To move changes from this repo to the fork:
1. Clone the fork into `.workspace/persistent-agent-fork/` with `gh repo clone <user>/persistent-agent-fork`, which also adds the `upstream` remote. Make `upstream` fetch-only with `git remote set-url --push upstream no-push`, and add this repo as the `local` remote.
2. Make a new branch from `upstream/master` and cherry pick the changes from `local` onto it.
3. Let the user review the branch to make sure no private information is being shared.
4. Once the user approves, push only that branch to `origin`, the fork, with `git push -u origin <branch>`, so `gh` finds it there. The fork is public, so never push `master` or any other branch there.
5. Open the PR against upstream with `gh pr create --draft --fill --repo <upstream-owner>/<repo>`.

Don't try to change branches outside the workspace clone since that might make you lose files you need to make the changes.


## Changelog

Add a brief summary of changes since the last changelog entry to `CHANGELOG.md`.

Use `git log` to find what changed since the last entry, then summarize from the perspective of an agent that needs to update persistent-agent via the `update` skill. Focus on what the agent needs to know to resolve conflicts and adapt: renamed/moved files, changed interfaces, removed scripts, new conventions.

Keep entries terse. Group by date, newest first.
