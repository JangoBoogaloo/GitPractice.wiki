### Remove local changes
* git checkout 

### Remove untracked files
* git clean -f 

### Throw away local commits in git
* git reset --hard origin/master

### Undo git add
* git reset

### Revert a remote commit
* git revert `commit_id`

### Roll back to a previous good commit 
* git reset --hard `good_commit_id`
* git push --force   (**This is dangerous action**)