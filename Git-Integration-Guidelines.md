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


