### Branches

Key concepts:

1. We follow the [[git-flow branching model|http://nvie.com/posts/a-successful-git-branching-model/]].
1. Our shared development branch is called `develop`.
1. Our production (end-user-ready) branch is called `master`.
1. **We never commit directly to the `develop` or `master` branches.**

#### Feature Branches

We create a new **feature** branch for each feature or bug fix. The naming syntax is `feature/some-description-here`. The description should use hyphens, not underscores or other separators.

To create a feature branch:

    git checkout develop
    git pull
    git checkout -b feature/some-description-here

We push feature branches to the project's shared repository (GitHub, Stash, etc.) for code review. Upon successful code review and QA, the feature branch is merged into develop.

**Tip:** Add `push.default = current` to your `~/.gitconfig` file. Then you can simply run `git push` from your feature branch to create the same branch on the remote shared repository, without specifying the remote repo or branch names. See [[Git Config]] for other helpful configuration options.

#### Release Branches

Periodically, we create a **release** branch, when we intend to release new features to end users (aka "production").  The naming syntax is `release/yyyy-mm-dd`, where the date is of the expected day of release to production.

We test each release branch as thoroughly as we can. If a bug is found, we create a feature branch from the release branch, make the fix, push the branch, and create a code review request **targeting the release branch.** Upon approval, the fix gets merged into the release branch.

To create a feature branch from release:

    git checkout release/yyyy-mm-dd
    git pull
    git checkout -b feature/some-description-here

At any time, any developer may merge changes from release back to the develop branch. This is to keep the shared development branch up-to-date with the fixes that have been made to the release branch.

When it's time to release to production, we merge the release branch into the **master** branch. The master branch is then deployed to the production environment. We tag the newly merged master branch with the name or version number of the release, such as `v2.0.1`. After that, we perform one final merge of the release branch back to the develop branch to make sure all fixes go back to develop, and then we delete that release branch and prepare to begin the next release.

#### Git-flow Scripts

Some people find the [[git-flow scripts|https://github.com/nvie/gitflow]] helpful, but you don't have to use them if you know what you are doing.