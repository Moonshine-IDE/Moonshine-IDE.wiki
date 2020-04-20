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
