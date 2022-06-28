### Automatically signing every commit

The [Contribution Guide](https://github.com/cue-lang/cue/blob/master/doc/contribute.md) explains the role the [Developer Certificate of Origin](https://developercertificate.org/) plays in contributions to the CUE project. It also explains how `git commit -s` can be used to sign-off each commit. But:

* it's easy to forget the `-s` flag; 
* it's not always possible/easy to fix up other tools that wrap the `git commit` step. 

You can automate the sign-off step using a [`git` hook](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks). Run the following commands in the root of a `git` repository where you want to automatically sign-off each commit:

```
cat <<'EOD' > .git/hooks/prepare-commit-msg
#!/bin/sh

NAME=$(git config user.name)
EMAIL=$(git config user.email)

if [ -z "$NAME" ]; then
    echo "empty git config user.name"
    exit 1
fi

if [ -z "$EMAIL" ]; then
    echo "empty git config user.email"
    exit 1
fi

git interpret-trailers --if-exists doNothing --trailer \
    "Signed-off-by: $NAME <$EMAIL>" \
    --in-place "$1"
EOD
chmod +x .git/hooks/prepare-commit-msg
```

(if you already have a `prepare-commit-msg` hook, adapt it accordingly).

### Making GerritHub config changes

Whilst some config changes can be made via the [Gerrit UI](https://review.gerrithub.io/admin/repos/cue-lang/cue), the majority cannot. Changes to Gerrit config files should be submitted for review in the usual way, but pushed for review against the `meta/config` branch. The process for submitting a change against this branch is slightly different to the default branch:

```
# We assume you have a local clone of the CUE repo
git fetch origin refs/meta/config:refs/remotes/origin/refs/meta/config
git switch -c my_config_change origin/refs/meta/config

# Make config changes

git codereview change -s -a -m 'Important configuration changes'
git codereview mail
```

When you `git codereview mail`, GerritHub validates the configuration. If it is not valid for whatever reason, it will not accept the change. 