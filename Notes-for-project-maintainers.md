Below is a random collection of notes for project maintainers.

### Releases

#### Release branches

Feature releases such as `v0.7.0` are typically tagged from `master`, which is frozen to prevent new features around the time the first release candidate is out. Once the final release is out, `master` can optionally stay frozen for a few weeks if we already anticipate a follow-up bugfix release like `v0.7.1`. Once development in `master` begins for the next feature release, its following commit should be tagged like `v0.8.0-0.dev`, to ensure that the `master` commits developing the next feature release `v0.8` don't get semver pseudo-versions such as `v0.7.1-timestamp-commit`, which would be considered as a lower version compared to any further `v0.7.x` bugfix releases.

Once `master` is open for development of the next feature release, any further bugfix releases should come from a release branch where we backport fixes to via cherry-pick CLs. To use such a branch, remember that:

* The branch should have the prefix `release-branch.`, such as `release-branch.v0.7`, to trigger CI properly
* Just like creating tags, creating the branch should be done via the Gerrit UI by a `CUE Super Admin`, starting at a tag like `v0.7.0`
* Typically, CLs will be backported from `master` to the release branch via `git cherry-pick`, or the "Cherry pick" button at the top right of the Gerrit UI, while leaving all trailers in place such as `Change-Id`
* When no more bugfix releases will be done, the release branch should be moved to `refs/attic` via the Gerrit UI, as described below

Note that Gerrit only exposes git tags which are reachable from exposed git branches for security reasons. If a release is tagged from a release branch, simply deleting the release branch would hide the release's git tag moving forward, breaking users. For that reason, before deleting e.g. `refs/heads/release-branch.v0.7`, a CUE Super Admin should create the branch `refs/attic/release-branch.v0.7`, which is public and ensures reachability is maintained, but is not shown in the `refs/heads/*` branch list.

#### Doing a release

Steps to do before tagging a release:
* If tagging from `master`:
  - Update important dependencies like `cuelabs.dev/go/oci/ociregistry` and `golang.org/x/tools/...`
  - Check that updating `go.mod` in `cuelang.org` to the latest master commit does not cause any breakage
* Check that updating `site.cue` in `cuelang.org` to the commit about to be tagged does not cause any breakage
* Update `./internal/ci/repo.pinnedReleaseGo` to build release binaries with the latest version of Go
* If tagging a bugfix release, update `cueversion.LanguageVersion` to the version to be tagged
* Draft the release notes

Note that the Goreleaser setup and config are only minimally tested via CI before and after each commit is merged. For any non-trivial changes before a release, consider tagging a version such as `v0.0.0-goreleaser.202211181000` to double check that it still succeeds on a tag release.

A release is created by creating a semver tag in the [GerritHub repository](https://review.gerrithub.io/plugins/gitiles/cue-lang/cue) as a member of the [`CUE Super Admins` group](https://review.gerrithub.io/admin/groups/c5e35e30d67865048d8bfcec9e33cc7492949dd5), such as Chief Cueckoo. This is most simply done via the [Gerrit tag UI](https://review.gerrithub.io/admin/repos/cue-lang/cue,tags). This tag will then replicate to GitHub, at which point the release workflow will be triggered. This workflow is responsible for creating the release assets, Docker images etc.

Steps to do after tagging a release:

* If tagging unfreezes `master` for feature work, make a new `master` commit updating `cueversion.Language` to the next minor version like `v0.10.0`, and tag it with a `-0.dev` version as described above.
* If tagging from `master`, actually update cuelang.org to use the new semver version for all documentation
* Update our `services` repo to the latest master commit, to ensure it supports modules published with the version being published. Note that the cue repo's E2E tests will break briefly before the registry is updated according to the `LanguageVersion` change above.
* Update `site.cue` in `cuelang.org` to use the newly tagged version
* Edit the GitHub release draft created by Goreleaser with the release notes and `cueckoo releaselog`
* Post on Slack (#general, #announcements), Discord (#announcements), and social media (Bluesky, Twitter)

### Making GerritHub config changes

Whilst some config changes can be made via the [Gerrit UI](https://review.gerrithub.io/admin/repos/cue-lang/cue), the majority cannot. Changes to Gerrit config files should be submitted for review in the usual way, but pushed for review against the `meta/config` branch.

Note that Gerrit exposes this branch as `refs/meta/config` on the remote, so `git fetch` will not fetch it alongside all other branches under `refs/heads/*` by default. The simplest solution to that is to configure your local git repository:

```
# Fetch all meta branches from the Gerrit "origin" remote as well.
git config --add remote.origin.fetch '+refs/meta/*:refs/remotes/origin/refs/meta/*'
# Fetch refs/meta/config for the first time.
git fetch origin
```

Then, send a CL like you usually would - just making sure that you start from `meta/config` rather than `master` or `main`.

```
# You can also use a similar command to create a local tracking branch, like with master or main.
git switch -c my_config_change origin/refs/meta/config

# Make config changes

git codereview change -s -a -m 'Important configuration changes'
git codereview mail
```

When you `git codereview mail`, GerritHub validates the configuration. If it is not valid for whatever reason, it will not accept the change.

Config changes can be approved by a [member of the `CUE Admins` group](https://review.gerrithub.io/admin/groups/0146b35b1db3969e05d535c9a98a531decc6c2ec) but can only be submitted by a member of the [`CUE Super Admins` group](https://review.gerrithub.io/admin/groups/c5e35e30d67865048d8bfcec9e33cc7492949dd5).

### GitHub

The [contribution guide](https://github.com/cue-lang/cue/blob/master/doc/contribute.md) describes the workflow for both Gerrit-based and GitHub PR-based contributions. The [GerritHub repository](https://review.gerrithub.io/plugins/gitiles/cue-lang/cue) is the source of truth for the CUE project, and as such GitHub PRs should _not_ be merged. Rather, they must be imported [via the GerritHub UI](https://review.gerrithub.io/plugins/github-plugin/static/pullrequests.html#).

#### Pull Request workflow

Given that GerritHub is the source of truth, Pull Requests need to be imported into GerritHub to be submitted as part of the usual change workflow. It's generally easier for the contributor to participate in the Pull Request (familiar code review process), and then have a CUE approver import and submit the Pull Request when it's ready.

CI jobs need to be approved on GitHub PRs, much like how they need to be manually triggered by a maintainer for Gerrit CLs. Note that PR jobs have full access to secrets; make sure that you only trigger a PR job once you have reviewed that the changes are not malicious. Be aware of the vulnerable window between the maintainer's actions in "maintainer reviews harmless PR; PR author pushes malicious update; maintainer triggers PR job", and try to minimise the window as much as possible.

Note that we always try to review PR contributions directly on GitHub first. In the case where the contributor doesn't respond after a few weeks, and the adjustments needed aren't major, you can apply them yourself as long as you add yourself as a second author via git commit trailers:

    Co-authored-by: Your Name <email@domain.com>
    Signed-off-by: Your Name <email@domain.com>

To import a Pull Request, use `cueckoo importpr` as follows:

```
go install github.com/cue-lang/contrib-tools/cmd/cueckoo@latest
cueckoo importpr 123 # replacing 123 with the PR number to be imported
```
