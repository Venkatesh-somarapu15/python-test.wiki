Welcome to the git
=============================
Git:
====
1. Git is a client to interact with the Github server.
2. It's a version control system that tracks the changes continuosly in your projects, so that it can colloberate, go back to older version, uses the code safely.


github:
1. Central repository for developers and devops
2. A place to store and share the code.
3. continuosly tracks the changes.
4. has branches/tags, depend on usage we use branches/tags.
5. we do have branching strategy to make our work clean and efficiently.

git workflow:

git init --> Intialises the .git directory in local directory
git add . --> to add the files/folders to the staging area.
git commit -m 'message' --> to save the changes as snapshot.
git branch --> to list branches
git remote add origin --> placing the remote path.
git push < repo url> --> to push the code to remote repository.

git commands:
====================
git checkout -b branch --> to create branch & switch
git branch <branch> or git switch <branch> --> to switch to branch.
git clone --> to copy the code from remote to local.
git fetch --> to clone the code ,it wont merge.
git pull --> to clone the code and it merges the changes
git diff ---> to know the chages b/w branches or commits made
git log --> to view the commits hisory
git show <commit id>  --> to view the commit history
git merge <branch> --> to merge the changes to another branch
git stash --> saving the changes temporarily in the working directory.
git stash pop ---> to unstash
git rebase --> moving no of commits to another branch
git squash ---> moving no of commits into single commit
git reset ---> to undo the last commit.
git revert ---> Creates a new commit to undo old commit.