## Overview

We encourage application development to follow a trunk-based [github flow](https://githubflow.github.io/): short-lived feature branches come off `main`, branches are merged into `main` following strict testing and QA, and versions are cut automatically by [release-please](https://github.com/googleapis/release-please). Note that you must have a testing infrastructure in place for this to work successfully, otherwise it is too easy for a new feature-branch to break something undetected.

| Branch | Purpose | Merges into |
| --- | --- | --- |
| `main` w/ release | Production. Versions are tagged by release-please (only approved by admin), but `main` should always be ready to deploy. Nobody works on it directly. | n/a |
| `dev` | Integration branch. Holds the latest completed work. | `main` (for releases) |
| `<issue-number>-<description>` | Short-lived branch for a single feature or fix. | `main` |

The flow in one line: **issue → branch → pull request → squash merge into `main` → release-please release.**

```mermaid
flowchart LR
    A["1. Issue<br/>Describes the work"] --> B["2. Branch<br/>number-description, from dev"]
    B --> C["3. Pull request<br/>Closes the issue, approval + green CI"]
    C --> D["4. main<br/>Squash merge, conventional title"]
    E --> F["5. Release PR<br/>Opened by release-please: version + changelog"]
    F --> G["6. Release<br/>Git tag + GitHub Release"]
```

Branches reach `main` by squash merge and release-please triggers a release PR. 

## Issues

Every change starts with a GitHub issue; no branch is created until an issue exists for the work.

- **One issue per feature or fix.** Keep each issue small enough to be completed in a short-lived branch. Split large features into increments that can each be merged to `dev` safely.
- **Describe the work.** The issue must explain what needs to be done and why, so a reviewer can later judge the pull request against it.
- **The issue number is the identifier.** It names the branch and is referenced in the pull request, so the issue, branch, pull request and commit stay traceable to each other.
- **Issues close automatically.** The pull request that resolves an issue uses a closing keyword such as `Closes #123`; nobody closes it by hand.

## Branches

Each branch is named after the issue it addresses, followed by a short kebab-case description, and is always created from `dev`.

```
<issue-number>-<description>
```

Examples: `123-add-login-page` and `42-internationalization-and-localization-support`.

```bash
git checkout dev
git pull origin dev
git checkout -b 123-add-login-page
```

Branches are short-lived and delete after merging. Never branch off `main` (except for a hot fix, see below), and never commit directly to `main` or `dev`.

## Day-to-day development

1. **Pick up an issue**, or create one describing the work.
2. **Branch off `dev`** using the naming rule above.
3. **Commit as you go.** Commit messages on your branch are free-form because they are squashed, but small, meaningful commits make review easier.
4. **Keep your branch fresh.** Rebase or merge `dev` into your branch regularly to avoid long-lived divergence.
5. **Open a pull request into `dev`.** Link the issue and use a conventional commit title (next section).
6. **Squash merge once approved**, then delete the branch.

## Pull requests

A pull request can merge into `dev` only when it has been approved by a reviewer, passes CI, and is linked to its issue. Merging is by **squash and merge** only.

### Requirements before merge

- [ ] **Approval:** at least one reviewer has approved the pull request.
- [ ] **CI passes:** all required status checks are green.
- [ ] **Linked issue:** the description references the issue with a closing keyword, for example `Closes #123`.
- [ ] **Conventional title:** the title follows the format below.

### Title format

On squash merge the pull request title becomes the commit message on `dev`. release-please reads it to choose the next version and write the changelog, so get it right before merging.

```
<type>(<optional scope>): <description>
```

| Type | Use for | Version bump |
| --- | --- | --- |
| `feat` | A new feature | Minor |
| `fix` | A bug fix | Patch |
| `perf` | A performance improvement | Patch |
| `docs` | Documentation only | None |
| `refactor` | Code change that neither fixes a bug nor adds a feature | None |
| `test` | Adding or correcting tests | None |
| `build` / `ci` | Build system or CI changes | None |
| `chore` | Maintenance and other changes | None |

Add `!` after the type or scope (for example `feat!: drop Node 16 support`), or include a `BREAKING CHANGE:` footer, for a **major** bump.

Examples: `feat(auth): add login page`, `fix: handle timeout when fetching user profile`, `docs: update setup instructions`, `feat(api)!: remove deprecated v1 endpoints`.

### Overriding the commit message for multi-change pull requests

One pull request normally produces one conventional commit, taken from its title. When a single pull request contains several distinct changes (for example a feature plus an unrelated fix), override the message so release-please records each change separately in the version bump and changelog. Prefer splitting the work into separate issues and pull requests where you can; use the override when it genuinely can't be split.

1. Give the pull request a title for its main change, as usual.
2. Add an override block to the **pull request description**, with one conventional commit message per line between the two marker lines:

```
BEGIN_COMMIT_OVERRIDE
feat(auth): add login page
fix: handle timeout when fetching user profile
docs: update setup instructions
END_COMMIT_OVERRIDE
```

3. Squash merge into `dev` as normal. When release-please next runs, it reads the block and treats each line as its own commit, so the highest-impact line sets the version bump (here `feat`, a minor bump) and every line appears in `CHANGELOG.md`.
4. If you forgot the block, edit the description of the already-merged pull request to add it, then re-run the release-please workflow so the release pull request updates.

Each line follows the same format and breaking-change rules as a title, for example `feat(api)!: remove deprecated v1 endpoints`. Keep the `Closes #123` line outside the block so the issue still closes automatically.

## Releasing to production

Versions are managed entirely by release-please, which derives each version bump and changelog from the conventional commit titles on `dev`.

1. Work accumulates on `dev` through squash-merged pull requests.
2. When ready to release, open a pull request from `dev` into `main` and merge it with a **regular merge commit**, never squash or rebase. This keeps every conventional commit in `main`'s history, which release-please needs for an accurate version and changelog.
3. On the push to `main`, release-please opens or updates a **release pull request** that bumps the version and updates `CHANGELOG.md`.
4. Review and merge the release pull request. release-please then creates the Git tag and GitHub Release.
5. Any deployment automation triggered by the release or tag runs from there.
6. Back-merge the `main` branch into `dev` following each release PR using a standard merge.

**Do not edit version numbers or `CHANGELOG.md` by hand.** release-please owns both.

## Branch protection

Protection is configured in GitHub under **Settings → Rules → Rulesets** (or classic branch protection rules if your organization still uses them). Create one ruleset targeting `main` and one targeting `dev`. Apply the rules to everyone and leave the bypass list empty, so admins follow the same process as everyone else.

### Rules by branch

| Rule | `main` | `dev` |
| --- | --- | --- |
| Require a pull request before merging (no direct pushes) | Yes | Yes |
| Required approvals | 1 | 1 |
| Dismiss stale approvals when new commits are pushed | Yes | Yes |
| Require approval of the most recent push | Yes | Optional |
| Require conversation resolution | Yes | Yes |
| Require status checks to pass (all CI checks) | Yes | Yes |
| Require branches to be up to date before merging | No | Recommended |
| Allowed merge methods | Merge commit (plus squash for hotfix PRs) | Squash (see note below) |
| Require linear history | **No** | Optional |
| Block force pushes | Yes | Yes |
| Block deletion | Yes | Yes |

**Do not require linear history on `main`.** The `dev` → `main` release merge must be a regular merge commit, and linear history forbids merge commits.

### Who can merge

- **`main`:** limit merging to a small group of maintainers or release managers, since every merge here cuts a release.
- **`dev`:** any developer with write access can merge their own approved pull request. Authors cannot approve their own pull requests.

### Repository merge settings

Under **Settings → General → Pull Requests**:

- Allow squash merging: **on**, with the default commit message set to **Pull request title**, so the conventional commit title is what lands on `dev`.
- Allow merge commits: **on**. Required for the `dev` → `main` release merge and the `main` → `dev` back-merge.
- Allow rebase merging: **off**.
- Automatically delete head branches: **on**.

Because merge commits must stay enabled for `main`, restrict the allowed merge methods per branch in the rulesets above rather than at the repository level.

### release-please requirements

- Enable **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests**, or release-please cannot open release pull requests.
- Pull requests opened with the default `GITHUB_TOKEN` do not trigger other workflows, so required CI checks will never run on the release pull request and it can't be merged. Run release-please with a personal access token or GitHub App token instead.
- release-please opens pull requests from `release-please--*` branches, so exclude that pattern from any branch-name restrictions.

### Feature branches

Feature branches (`<issue-number>-<description>`) need no protection. Developers can push and force-push their own branches freely, because they are short-lived and squashed on merge.

## Hotfixes

Urgent fixes branch off `main` so that only the fix ships, not the other completed work on `dev`.

1. Create an issue and branch off `main` (`<issue-number>-<description>`).
2. Open a pull request into `main` with a `fix:` title, get the usual reviewer approval and green CI, and merge it.
3. release-please opens a patch release pull request containing only the fix. Review and merge it to ship.
4. Merge `main` back into `dev` right away so the fix is not lost. Use a merge, not a cherry-pick: a cherry-pick creates a duplicate commit that can appear in the changelog twice when `dev` is next released.

Hotfix pull requests into `main` are the only exception to the rule that `main` receives changes solely from `dev`. Squash and merge them, as with any other pull request, so the conventional commit title is what release-please reads. Never hotfix by committing directly to `main`.

## Quick reference

| I want to... | Do this |
| --- | --- |
| Start new work | Create or find a GitHub issue, then branch `<issue-number>-<description>` off `dev` |
| Submit work | Open a pull request into `dev` with a conventional commit title and `Closes #<issue>` |
| Merge a pull request | Get one reviewer approval and green CI, squash and merge, then delete the branch |
| Ship to production | Merge `dev` into `main` with a merge commit, then merge the release-please pull request |
| Change a version or changelog | Don't; release-please owns both |
