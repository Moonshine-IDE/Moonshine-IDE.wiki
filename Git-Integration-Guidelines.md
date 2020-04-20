# Git Integration Guidelines

## Repositories

### Detecting repository
Right now Moonshine IDE supports only repositories cloned from the remote location. My recommendation is to include support for local repositories. To detect whether the project is part of a git repository or not I suggest using:

`git rev-parse --is-inside-work-tree`

Based on the result of this command we should enable or disable parts of git menu:

| False | True |
| --- | --- |
| ![](../images/git-menu-no-repo.png) | ![](../images/git-menu-local-repo.png) |