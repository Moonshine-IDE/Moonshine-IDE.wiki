# Git Integration Guidelines

## Repositories

### Detecting repository
Right now Moonshine IDE supports only repositories cloned from the remote location. My recommendation is to include support for local repositories. To detect whether the project is part of a git repository or not I suggest using:

`git rev-parse --is-inside-work-tree`

Based on the result of this command we should enable or disable parts of git menu:

| False | True |
| --- | --- |
| ![](images/git-menu-no-repo.png) | ![](images/git-menu-local-repo.png) |


### Detecting Remote Repository

To detect whether the repository is local only or connected with a remote I suggest using:

`git remote`

| Local Repo | Remote Repo |
| --- | --- |
| ![](images/git-menu-local-repo.png) | ![](images/git-menu-remote-repo.png) |


### Managing Repositories

![](images/manage-repositories-window.png)

For managing repositories I suggest using *Path* as well as *Remote*.

Remote address should be obtained using the command:

`git remote -v`

It should be displayed only when:
- There is only one remote
- *Fetch Url* is the same as *Push Url*
- Both use https:// (instead of ssh://)

Otherwise remote should be blank. We may also want to show some kind of error.


### Detecting state of a repository
As far as I know Git repository can be in the following states:
- Normal
- MERGING
- REBASING
- BISECTING

BISECTING is not very interesting and it shouldn’t interfere with other commands so I hope we can ignore it.

MERGING is important from our perspective. During merging we should block most of the UI and leave only the possibility to resolve merge conflicts.

Although we’re not letting the users rebase directly from our UI it would be beneficial to detect REBASING state and also block most of Git UI.

#### Detecting REBASING state:
`(test -d "$(git rev-parse --git-path rebase-merge)" || test -d "$(git rev-parse --git-path rebase-apply)") && echo REBASING`

#### Detecting MERGING state:
`(test -f "$(git rev-parse --git-path MERGE_HEAD)") && echo MERGING`

| Normal | REBASING | MERGING |
| --- | --- | --- |
| ![](images/git-menu-remote-repo.png) | ![](images/git-menu-rebasing.png) | ![](images/git-menu-merging.png) |


## Commiting

I recommend sticking to the strategy of ignoring the staging area (at least for now). When doing so, there are only three states a file can be in a commit window:
- Untracked - we can display it as ADDED and mark with green letter A
- Modified - we can display it as MODIFIED and mark with yellow letter M
- Deleted - we can display it as DELETED and mark with red letter D

I think we should preselect all files, including untracked files.

When user clicks commit button we should:
1. Build a pathspec1 of all *untracked && selected* files
1. Build a pathspec2 of all *selected* files
1. Run `git add -- pathspec1`
1. Run `git commit -- pathspec2`


## Restoring files

At the moment this menu item is named '*Status*'.
We should consider if we want to include in the future more status information:
- Current branch name
- Is in detached head mode
- Is branch in sync with remote
- In in MERGING|REBASING state

If not, maybe we should rename this item to '*Restore Files*' because at the moment it’s all that it does.

I recommend sticking to the same file states as in the *Commit Window*:

| State | How to restore? |
|---|---|
| ADDED (untracked) | `git clean -f -- file` |
| MODIFIED | `git checkout HEAD -- file` |
| DELETED | `git checkout HEAD -- file` |

The confirmation button should be renamed from '*Revert Selected*' to '*Restore Selected*'

## Working with branches

Right now Moonshine IDE shows only remote branches. I recommend showing all branches.

I will add this section later.


## Conflicts

### Resolving Merge Conflicts
After merging and having conflicts we should end up in MERGING state. When in MERGING state Git menu should look like this:

![](images/git-menu-merging.png)

After clicking on '*Resolve Conflicts*' a new window should appear:

![](images/resolve-conflicts-window.png)

### How to find conflict files?

| Status | Conflict | Resolve Dropdown Menu |
| --- | --- | --- |
| UU | Both modified | <ul><li>Open in Moonshine IDE</li><li>Open in default editor</li></ul> |
| AA | Both added | <ul><li>Open in Moonshine IDE</li><li>Open in default editor</li></ul> |
| DU | Deleted by us, modified by them | <ul><li>Delete</li><li>Keep theirs</li></ul> |
| UD | Modified by us, deleted by them | <ul><li>Keep ours</li><li>Delete</li></ul> |
| DD | Both deleted* | Delete (but make user to select this option) |
| AU | Added by us* | <ul><li>Keep ours</li><li>Delete</li></ul> |
| UA | Added by them* | <ul><li>Delete</li><li>Keep theirs</li></ul> |

*How to get statuses DD, AU and UA? Imagine you have a file named “OldFile.txt”. On one branch you rename OldFile.txt -> NewFileA.txt, on the other branch you rename OldFile.txt -> NewFileB.txt. After merge you should get:
- DD -- OldFile.txt
- AU -- NewFileA.txt
- UA -- NewFileB.txt

