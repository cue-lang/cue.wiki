Below is a random collection of notes for project maintainers.

### GitHub

* The [contribution guide](https://github.com/cue-lang/cue/blob/master/doc/contribute.md) describes the workflow for both Gerrit-based and GitHub PR-based contributions. The [GerritHub repository](https://review.gerrithub.io/plugins/gitiles/cue-lang/cue) is the source of truth for the CUE project, and as such GitHub PRs should _not_ be merged. Rather, they must be imported [via the GerritHub UI](https://review.gerrithub.io/plugins/github-plugin/static/pullrequests.html#). Unfortunately, there is no means (correct at the time of writing, 2021/07/15) by which we can prevent PRs from being merged, so we just have to "be careful". If a PR does get merged accidentally, all that is required is a force-push of `master` from GerritHub to GitHub:

```
cd $(mktemp -d)
git clone "https://myitcv@review.gerrithub.io/a/cue-lang/cue"
cd cue/
git checkout origin/master
git remote add github https://github.com/cue-lang/cue
git fetch github
git push -f github HEAD:master
```