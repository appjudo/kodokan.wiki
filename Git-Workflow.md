#### Key Concepts

1. We follow the [[git-flow branching model|http://nvie.com/posts/a-successful-git-branching-model/]], with minor name changes.
1. Our shared development branch is named `develop`.
1. Our production (end-user-ready) branch is named `master`.
1. **We never commit directly to the `develop` or `master` branches.**
1. We use feature branches to merge new code into `develop`.
1. We use release and hot-fix branches to merge new code into `master`.

#### Feature Branches

We create a new **feature** branch for each feature or bug fix. The naming syntax is `feature/some-description-here`. The description should use hyphens, not underscores or other separators.

To create a feature branch:

    git checkout develop
    git pull
    git checkout -b feature/some-description-here

We recommend that you **commit small changes often** to your feature branches. This allows you to undo things easily if you go down the wrong path.

We also recommend that you update your branch with new stuff from `develop` at least once a day, preferably more. **You should use `rebase` instead of `merge`** to bring new stuff from develop into your feature branches. Here's how:

    # First, commit or stash your uncommitted changes
    git add .
    git commit -m "WIP: Whatever you were doing at the moment"

    # Then get the new stuff on develop
    git checkout develop
    git pull

    # Then rebase develop into your branch
    git checkout feature/some-description-here
    git rebase develop

#### Resolving Conflicts

When conflicts occur, run `git status` to see which files are in conflict. Edit each conflicting file and find the `<<<<` markers that show conflicting sections. Read the code carefully and determine which parts of the code to keep. Note that you may need to keep both parts of the conflicting code, or you may even need to rewrite portions of the conflicting code to get everything to work well together.

After resolving all the conflicts, run `git add` on each of the conflicting files, then `git rebase --continue` to finish the rebase. 

#### Pushing to Remote

We push feature branches to the project's shared repository (GitHub, Stash, etc.) to share our work with others and get them reviewed for merge to `develop`. Upon successful code review and QA, the feature branch is merged into develop.

**Tip:** Add `push.default = current` to your `~/.gitconfig` file. Then you can simply run `git push` from your feature branch to create the same branch on the remote shared repository, without specifying the remote repo or branch names. See [[Git Config]] for other helpful configuration options.

#### Force-Pushing

If you revise your feature branch history after you have already pushed it, the remote repo may reject it when you try to push again. You can use `git push -f` to force-push changes to your own feature branches. If someone else is also working on your feature branch, let them know before you force-push. They may be working on something that will be very hard to merge if you force-push.

**Never force-push on a shared branch** (such as `develop`, `master`, or any release) **unless you (1) have explained your reasons to the team, (2) obtained approval from EVERYONE, AND (3) are absolutely sure that you know what you are doing.** There is a high risk of data loss when force-pushing to a shared branch, which means lost features and bug fixes, which can go undetected and cause all kinds of problems down the road. Do not treat this lightly. If you think you need to force-push, talk to the team and get approval and help.

#### Release Branches

Periodically, we create a **release** branch, when we intend to release new features to end users (aka "production").  The naming syntax is `release/yyyy-mm-dd`, where the date is of the expected day of release to production.

We test each release branch as thoroughly as we can. If a bug is found, we create a bug-fix branch from the release branch, make the fix, push the branch, and create a code review request **targeting the release branch.** Upon approval, the fix gets merged into the release branch.

To create a feature branch from release:

    git checkout release/yyyy-mm-dd
    git pull
    git checkout -b bugfix/some-description-here

If your work on a bug-fix branch is taking a while, you can update it by bringing in new stuff from the release branch:

    # First, commit or stash your uncommitted changes
    git add .
    git commit -m "WIP: Whatever you were doing at the moment"

    # Then get the new stuff on the release branch
    git checkout release/yyyy-mm-dd
    git pull

    # Then rebase the release branch into your branch
    git checkout bugfix/some-description-here
    git rebase release/yyyy-mm-dd

Resolve conflicts as described in **Resolving Conflicts** above.

At any time, any developer may merge changes from release back to the `develop` branch. This is to keep the shared development branch up-to-date with the fixes that have been made to the release branch. Here's how:

    # First get the latest stuff on the release branch
    git checkout release/yyyy-mm-dd
    git pull

    # Then rebase into develop
    git checkout develop
    git pull
    git rebase release/yyyy-mm-dd
    git push

#### Going to Production

When it's time to release to production, we merge the release branch into the `master` branch. The master branch is then deployed to the production environment.

**These steps should only be performed by the project admin:**

    # Get the latest stuff on the release branch
    git checkout release/yyyy-mm-dd
    git pull

    # Merge into master
    git checkout master
    git pull
    git merge release/yyyy-mm-dd

    # Tag the release version number on master
    git tag v2.0.1
    git push

    # Deploy master branch to production environment

    # Rebase changes back into develop
    git checkout develop
    git pull
    git rebase master
    git push

    # Delete the release branch
    git branch -D release/yyyy-mm-dd

#### Hot Fixes

If an urgent bug is found in production, we create a hot-fix branch from the `master` branch:

    git checkout master
    git pull
    git checkout -b hotfix/some-description-here

We make the necessary fix, then push the hot-fix branch for code review, **targeting merge to master**. After the reviewer approves and merges to master, we also merge the hot-fix into develop and any current release branch:

    git checkout develop
    git pull
    git merge hotfix/some-description-here
    git push

    git checkout release/yyyy-mm-dd
    git pull
    git merge hotfix/some-description-here
    git push

#### Revising History

With `git commit --amend` and `git rebase -i`, you can:

- reword the commit message of any commit
- rearrange the order of commits
- squash multiple small commits into one larger commit
- split a single commit into multiple smaller commits
- add or remove a commit anywhere in the history

**Do not revise the history of commits of shared branches** (such as `develop`, `master`, or any release). You may revise the history of your own feature branches as long as you don't touch any commits that came from the source branch (e.g. `develop` or `master`).

To learn more about interactive rebase, see [[Git Tools: Rewriting History|http://git-scm.com/book/en/v2/Git-Tools-Rewriting-History]].

#### Git Bisect

If something goes wrong in the code, and you want to know which commit introduced the problem, you can run `git bisect` to find out. Here's how:

    # Starting from a commit where the problem exists
    git bisect bad

    # When prompted, answer 'Y' to start git bisect

    # Choose a commit in the past to test
    git checkout HEAD~16

    # Test to see if the problem exists (e.g. rebuild code, reload in web browser, etc.)

    # If problem exists, run:
    git bisect bad

    # If problem doesn't exist, run:
    git bisect good

    # Git bisect will automatically checkout a branch
    # halfway between the last `good` and `bad` branches. 
    # Repeat the testing process until git bisect ends at
    # the offending commit.

    # To abort git bisect and return to where you started:
    git bisect reset

#### Git Blame

If you want to see who last touched each line of a file, run:

    git blame path/to/filename.here

#### Git-flow Scripts

Some people find the [[git-flow scripts|https://github.com/nvie/gitflow]] helpful, but you don't have to use them if you know what you are doing.