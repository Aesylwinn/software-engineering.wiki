## General

1. Post planned work to the Sprint Backlog page.
2. Post meeting time to the Meeting Times page.
3. Pull in others changes into your repository or create a new branch. (see notes)
4. Develop
5. Push your changes to the the server to help prevent future conflicts. (see notes)
5. Cross off finished tasks on the Sprint Backlog page.

## Notes

To create a new branch based off of master, first you need to update master. Do the following:
1. `git checkout master`
2. `git fetch origin master`
3. `git merge origin/master`
4. `git checkout -B FeatureName`

Before continuing on an existing branch, you should always pull in others changes:
1. `git checkout ExistingBranch`
2. `git fetch origin ExistingBranch`
3. `git merge origin/ExistingBranch` (you may get merge conflicts, see below)
4. `git fetch origin master` (fetch and merge master at this point only if you are working on a new feature)
5. `git merge origin/master` (you may get merge conflicts, see below)
6. `git push origin ExistingBranch` (this is important if you had to fix conflicts)

After development, you need to push your changes to the server:
1. `git checkout ExistingBranch`
2. `git fetch origin ExistingBranch`
3. `git merge origin/ExistingBranch` (you may get merge conflicts, see below)
4. `git push origin ExistingBranch` (do not use -f to force it!)

Handling conflicts can get messy. When in doubt, ask for help! You need to to combine any changes you made with the changes made by another, which may require collaboration with the individual that made them.

## Git Usage

Please create a new branch. Do not attempt to directly push to the master
branch. For sanity reasons, protections have been enabled to prevent this.
Instead, push your new branch to github. You can then create a pull request on
github and merge the branch into master.

## Useful Git Commands

To create a new branch (off of the currently selected branch):

`git checkout -B BranchName`

To fetch changes without automatically merging:

`git fetch origin BranchName`

To merge a fetched branch into the current one:

`git merge origin/BranchName`

To stage files before a commit:

`git add file1 file2`

To commit staged files:

`git commit -m "Brief and descriptive commit message"`

To push a branch:

`git push origin BranchName`