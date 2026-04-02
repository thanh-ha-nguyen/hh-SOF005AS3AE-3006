# Week 2 Exercises: Git and GitHub

## Exercise 1: Create a GitHub Account
**Username:** thanh-ha-nguyen

## Exercise 2: Install git
```bash
git -v
```

## Exercise 3: Configure Global User Email
```bash
git config user.name "Thanh Ha Nguyen"  
git config user.email "thanh-ha.nguyen@myy.haaga-helia.fi"
```

## Exercise 4; Practice Git commands
```bash
nano story.txt
nano shopping_list.txt
mkdir school
cd school/
nano school_file.txt
cd ../
git add story.txt
git commit -m "Add story.txt"
git add shopping_list.txt
git commit -m "Add shopping_list.txt"
git add school/school_file.txt
git commit -m "Add school_file.txt"
git add -p
git commit -m "Add one item in shopping_list.txt"
```

## Exercise 5: Practice `git status`
```bash
git status
```

```
On branch main
Your branch is ahead of 'origin/main' by 4 commits.
  (use "git push" to publish your local commits)

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   shopping_list.txt

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   shopping_list.txt

```

## Exercise 6: Authenticate with GitHub
```bash
gh auth login
```

## Exercise 7: Add a repo in GitHub
```bash
git remote add origin https://github.com/thanh-ha-nguyen/hh-SOF005AS3AE-3006.git
```

## Exercise 8: Push to GitHub
```bash
git push -u origin main
```

## Exercise 9: Pull from GitHub
```bash
git pull
```

## Exercise 10: Stash
Done.

## Exercise 11: Merge
Done.

## Exercise 12: Resolve Merge Conflicts
Done.

## Exercise 13: Commit History
Done.

## Exercise 14: GitHub's Workflow
Done.

## Exercise 15: Meet your team and setting up the project
Skipped.

## Exercise 16: Project setup
Skipped.

## Exercise 17: Markdown and the README file
Skipped.