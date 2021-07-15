Below is a random collection of notes for project maintainers.

### Releases

* A release is created by creating a semver tag in the [GerritHub repository](https://review.gerrithub.io/plugins/gitiles/cue-lang/cue). This is most simply done via the [Gerrit tag UI](https://review.gerrithub.io/admin/repos/cue-lang/cue,tags). This tag will then replicate to GitHub, at which point the [release workflow](https://github.com/cue-lang/cue/blob/3d9cd71bfea334f879d3c18f47157f5809a1e434/internal/ci/workflows.cue#L222-L284) will be triggered. This workflow is responsible for creating the release assets, Docker images etc. Release notes should then be manually added to the corresponding [GitHub release](https://github.com/cue-lang/cue/releases). 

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

### Pull Request workflow

Given that GerritHub is the source of truth, Pull Requests need to be imported into GerritHub to be submitted as part of the usual change workflow. It's generally easier for the contributor to perform a full code in the Pull Request (familiar review-change process), and then have a CUE approver import and submit the Pull Request at the point the Pull Request would otherwise have been merged but **DO NOT MERGE THE PULL REQUEST**.

To import a Pull Request:

* Go to https://review.gerrithub.io/plugins/github-plugin/static/pullrequests.html;
* Choose `cue-lang` as the organisation (first dropdown);
* Select `cue` as the repository;
* Uncheck the "all" box in the header row to unselect all Pull Requests;
* Select the specific Pull Request you want to import;
* `+2` the CL and submit (on the basis the Pull Request has the review history).
