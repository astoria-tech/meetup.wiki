## Working on one change at a time
When working on one issue/update/change at a time, use your previous branch as a base and have only one PR pending at a time.
If you have no previous branch, use main as a base.

1. Create a new branch from personal/main and make commits to that new branch.
```
git checkout -b new-branch main   # Creates branch named 'new-branch' based on 'main'
git add .                         # Adds all files to staging
git commit -m "message"           # Commits staged files with the message 'commit message'
git push personal new-branch      # Pushes 'new-branch' branch to 'personal' remote repository
```


2. Create a PR to merge new-branch-name into origin/main. From your personal fork's GitHub page, make sure you have selected the branch you want to merge:
![image](https://github.com/astoria-tech/meetup/assets/36555654/3673a604-8f1f-455b-a0e6-b41150080d97)


### The previous PR is not merged yet, but I'm ready to work on more stuff.

1. Create a new branch based on the previous branch, and commit:
```
git checkout feature-1     # Opens 'feature-1' branch, ignore if already there
git checkout -b feature-2  # Create and switch to a new branch named 'feature-2'
```
2. Create a _draft PR_ to merge username/feature-2 into origin/main

## Working on a lot of changes (be careful)
When working on a lot of different types of changes (aka overhaul), you can make a username/overhaul-name branch and make one commit per feature/bugfix etc. This will become a big PR that will be merged using `Merge Commit` so as to keep track of all the changes.

E.g.:

1. Make a overhaul-1 branch from personal/main:
```
git checkout personal/main    
git pull origin/main           # Ensure you have the latest changes from 'origin/main'
git checkout -b overhaul-1     # Create and switch to a new branch named 'overhaul-1'
```
2. Make specific commits, one per change (add all files related to that change). E.g:
```
git add . && git commit -m "feat: dark mode"        # Adds all files && commits
git add . && git commit -m "style: /links margins"  # Adds all files && commits
git add . && git commit -m "fix: /links routing"    # Adds all files && commits
```
3. Create a PR to merge username/overhaul-1 into origin/main (see image guide above)

### References
[How to write commit messages (Conventional Commits)](https://www.conventionalcommits.org/en/v1.0.0/)