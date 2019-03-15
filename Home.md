# Git Simple Work Flow
![git work flow diagram](https://github.com/JangoBoogaloo/git_doc/blob/master/doc/dummy_workflow.png)

# Git Command Cheat Sheet
### Remove local changes
* git checkout 

### Remove untracked files in folder
* git clean -df `Folder_Name`

### Throw away local commits in git
* git reset --hard origin/master

### Revert a remote commit
* git revert `commit_id`

### Roll back to a previous good commit 
* git reset --hard `good_commit_id`
* git push --force   (**This is dangerous action**)
### Undo git add
* git reset

# Reference
* [Version Control](http://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)
* [Software Repository](http://en.wikipedia.org/wiki/Software_repository)