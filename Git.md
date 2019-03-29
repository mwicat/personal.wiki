## Clean repository

```
git clean -fdx
```

## Cancel commit

```
git commit --amend
```

## Undo commit

```
git reset --soft HEAD~1
```

## Undelete file

```
git rev-list -n 1 HEAD -- "$file"
git checkout <deleting_commit>^ -- "$file"
```

## Get previous version of file

```
git show HEAD~1:filelocation
```

## Unstage file

```
git reset HEAD path/to/file
```

# Add to github

``git remote add origin git@github.com:mwicat/repo.git``
``git push origin master``

# Fetch remote branch

```
git fetch origin fix-default-partner-content-on-au-dev:fix-default-partner-content-on-au-dev
```

# Show unpushed commits

``git log origin/master..HEAD --stat``

``git diff origin/master..HEAD``

# Git remove untracked files

## check

``git clean -n``

## force

``git clean -f``

# Conflict get ours/theirs

```
git checkout --ours -- FILE
```
```
git checkout --theirs -- FILE
```

## Sort branches by dates

```
git branch --sort=committerdate
```