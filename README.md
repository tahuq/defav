# husip

Git hook installer tool: husip keeps a repository's hooks in a tracked folder and wires them up for everyone who clones it.

## The gap it fills

Hooks live in `.git/hooks`, which is never committed. Teams work around this with a line in the onboarding notes that half the newcomers skip, and the lint check that was supposed to run before every commit runs on three laptops.

## Setup

```sh
husip init
husip add pre-commit 'make lint'
husip add pre-push './scripts/test-fast.sh'
```

`init` creates a `.hooks` directory and points `core.hooksPath` at it. Because that setting is local, each clone needs `husip init` once, and the command can be attached to whatever bootstrap step the project already has.

## Behaviour

- Several commands may be attached to one hook and run in the order added.
- The first failure stops the chain and blocks the git operation.
- Arguments that git passes to a hook are forwarded to each command.
- Standard input is replayed, so `pre-push` scripts can read the ref list.

## Staged files only

A formatter that checks the working tree can pass while the staged version is broken. With `--staged`, unstaged changes are stashed, the command runs against exactly what will be committed and the stash is restored afterwards, even if the command fails or you press Ctrl-C.

## Existing hooks

If hooks already exist in the default location, `init` lists them and offers to move them into the tracked folder. It refuses to overwrite a `core.hooksPath` that another tool has set and says which value it found.

## Skipping

`git commit --no-verify` bypasses hooks as usual. Setting `TASVEK_SKIP=pre-push` skips one hook without disabling the rest. Hooks are a convenience for fast feedback and not an enforcement mechanism, so the same checks belong on the server as well.

## Timing

Slow runs show per step timings. Developers start skipping sluggish hooks, therefore the culprit is named clearly.

## Uninstalling

Uninstalling clears the configuration but keeps your scripts.

## Portability

Each stub is plain sh and self sufficient, meaning Windows users with Git's bundled shell are covered and teammates without the tool still get the checks.

## Monorepos

Scope a command using `--paths` globs and unrelated commits skip it. Include `{files}` to hand over only the affected paths, a big saving in wide trees.

## Seeing the current setup

The `list` subcommand prints every stage with its chain and filters. Missing execute permission is called out, since Git then skips the script without complaint. A `repair` subcommand fixes that.

## Trust

Tracked scripts execute as you. For that reason activation shows the commands first, and modifications arriving through updates are highlighted before they run.

## Troubleshooting a script

Invoke `run` with a stage name to exercise those scripts manually while investigating a failure. Variables are set as they would be during a real operation.
