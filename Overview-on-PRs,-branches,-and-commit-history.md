### Working on one change at a time
When working on one issue/update/change at a time, use your previous branch as a base and have only one PR pending at a time.
If you have no previous branch, just use main as a base.

E.g.:

- Create a new branch from personal/main and make commits to that new branch.
  - `git checkout -b username/new-branch-name main`
  - `git commit -m "commit message"`
  - `git add .` (this adds all files to the commit)
  - `git push personal username/new-branch-name`

- When done with the changes, create a PR to merge username/new-branch-name into origin/main.
  - From your personal fork's GitHub page, make sure you have selected the branch you want to merge:
![image](https://github.com/astoria-tech/meetup/assets/36555654/3673a604-8f1f-455b-a0e6-b41150080d97)


The previous PR is not merged yet, but I'm ready to work on more stuff.

- I create a username/bugfix-1 _from username/feature-1_ and make my commits
- I then create a _draft PR_ to merge username/bugfix-1 into origin/main

### Working on a lot of changes at a time (careful!)
When working on a lot of small changes (overhaul), you can make a username/overhaul-name branch and make one commit per feature/bugfix etc. This will become a big PR that will be merged using `Merge Commit` so as to keep track of all the changes.

E.g.:

- I make a username/overhaul-1 branch from personal/main and make my commits:
```
commit #1 "feat: dark mode"
commit #2 "fix: /links page css margins"
commit #3 "fix: /links page routing"
```
- I then create a PR to merge username/overhaul-1 into origin/main

### References
[How to write commit messages (Conventional Commits)](https://www.conventionalcommits.org/en/v1.0.0/)