# Renovate on Gerrit: Renovate's own vote counts as a reviewer of its changes

On Gerrit, an automerge change that Renovate approved itself (`autoApprove:
true`) never gets the configured reviewers when its checks fail. Gerrit lists
every account that voted on a change as a reviewer, so Renovate finds itself
among the reviewers of the change, takes it as already reviewed, and nobody is
told about the failure.

Proposed fix: https://github.com/renovatebot/renovate/pull/48651
Related: https://github.com/renovatebot/renovate/pull/48020 (a failed change
reads as `red`)

## What happens

With `automerge: true` and `assignAutomerge: false`, Renovate adds the
configured reviewers to an existing PR once its branch status turns `red`, but
only if the PR has no reviewer yet, apart from those in `ignoreReviewers`.
Renovate's Gerrit platform reports every voter of the change as a reviewer.
With `autoApprove: true`, Renovate itself votes `Code-Review +2` on the change
it uploads, so the change always has a reviewer that is not ignored: Renovate.

Listing Renovate's own account in `ignoreReviewers` works around it, but
Renovate should not need to be told to ignore its own vote.

On a current Gerrit, a failed change reads as `red` only with the fix of
#48020, so this reproduction compares that fix alone with that fix plus the
proposed one.

## Reproduction

Prerequisites: Docker with Compose v2, git, Node.js 24.22.3 or later (it runs
the TypeScript scripts directly, and Renovate `main` requires it). To run
Renovate from source, also a Renovate checkout with its dependencies installed
(`pnpm install`). `RENOVATE_*` variables of your shell are not passed to
Renovate.

```sh
node scripts/run.ts released                 # renovate/renovate:45.15.3
node scripts/run.ts source ~/src/renovate    # any Renovate checkout, via pnpm start
docker compose down -v                       # clean up
```

Each invocation takes about 30 seconds once the images are pulled. It starts a
fresh Gerrit 3.14.6 (development auth, default `admin`/`secret`) and then:

1. creates the users `renovate` and `alice`, and the project
   `own-vote-reviewer-demo` with an outdated `package.json`, a `Verified` label
   (function `NoBlock`) with its submit requirement, and `Code-Review -2..+2`
   for registered users so that Renovate can approve its own change;
2. Renovate run 1 creates a change for `is-number` and votes `Code-Review +2`
   on it (`autoApprove: true`). With `automerge: true` and
   `assignAutomerge: false`, it adds no reviewer while the checks are pending;
3. `admin` votes `Verified -1` on the change, as CI does when the build fails.
   `admin` becomes a reviewer by voting, so it is in `ignoreReviewers`;
4. Renovate run 2 processes the existing change. It should see a `red` status
   and add `alice` as a reviewer.

Renovate logs (debug) go to `logs/`. The script ends with `Reproduced` (exit
code 1) when the change is `red` and Renovate added no reviewer, `Not
reproduced` (exit code 0) when it added `alice`, and `Not applicable` (exit
code 2) when the change is not `red`.

## Current behavior

Output with the fix of #48020 alone (`eba71ef089`, run from source):

```
==> Change after run 1 (Renovate approved it; automerge: no reviewer added while the checks are pending)
  change 1: Update dependency is-number to v7
  reviewers: ["renovate"]

==> admin votes Verified -1 (the build of the change failed)
  change 1: Update dependency is-number to v7
  reviewers: ["admin","renovate"]

==> Branch status and reviewer decisions of run 2 (logs/source-eba71ef089-run2.log)
  Branch status red
  PR is not ready for merge (branch status is red)

==> Change after run 2
  reviewers: ["admin","renovate"]

==> Reproduced: Renovate added no reviewer to the failed change
```

Renovate 45.15.3 reads the failed change as `yellow` (#48020) and adds no
reviewer either.

## Expected behavior

Renovate adds `alice`. Output with the proposed fix merged with the fix of
#48020 (run from source):

```
==> Branch status and reviewer decisions of run 2 (logs/source-b6e2e2663a-run2.log)
  Branch status red
  Setting assignees and reviewers as status checks failed
  Branch status red
  PR is not ready for merge (branch status is red)

==> Change after run 2
  reviewers: ["admin","renovate","alice"]

==> Not reproduced: Renovate added alice to the failed change
```

## Files

- [`docker-compose.yml`](docker-compose.yml): Gerrit, and the released Renovate image (profile `renovate`)
- [`config.js`](config.js): self-hosted Renovate configuration for both runs
- [`project/`](project): content of the demo project's first commit
- [`scripts/run.ts`](scripts/run.ts): the whole scenario, from a clean Gerrit
