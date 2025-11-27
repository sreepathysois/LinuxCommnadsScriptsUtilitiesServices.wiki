# Git Operations – Bank App Project

This document lists important Git commands used in the **Bank App** project, including repository setup, branching, merging, comparing changes, stashing, reverting, and cleanup.

---

## 1. Create GitHub Repository

- Create a repository on GitHub named `bankapp`
- Initialize it with a `README.md` file

---

## 2. Clone Repository Locally

```bash
cd ~
mkdir bankapp
cd bankapp
git init
git remote add origin https://github.com/USERNAME/bankapp.git
git pull origin main 
```

---

## 3. Work on Main Branch

```bash
git checkout -b main
echo "<?php echo 'Welcome to Bank App'; ?>" > index.php
echo "<?php echo 'About Bank App'; ?>" > about.php
git add index.php about.php
git commit -m "Added index.php and about.php"
git push origin main
``` 

## 4. View Git History and Objects

```bash
git log --oneline --graph            # Compact commit history
git rev-parse HEAD                   # Get current commit hash
git cat-file -p <commit_hash>        # Inspect commit object
git cat-file -p <tree_hash>          # Inspect tree object
git cat-file -p <blob_hash>          # Inspect file object
```

## 5. Create and Work on Feature Branch rd

```bash
git checkout -b fd
echo "<?php echo 'Feature Development'; ?>" > fd.php
git add fd.php
git commit -m "Added fd.php file"
git checkout main
git merge fd
git push origin main
```

## 6. Create Another Branch fd and Merge Locally

```bash

git checkout -b fd
echo "<?php echo 'Feature Development'; ?>" > fd.php
git add fd.php
git commit -m "Added fd.php file"
git checkout main
git merge fd
git push origin main
```

## 7. Compare Changes – git diff

```bash
git diff                       # Compare unstaged changes
git diff --cached              # Compare staged changes
git diff <commit1> <commit2>   # Compare two commits
```

## 8. Save Temporary Work – git stash

```bash
git checkout -b stas
echo "<?php echo 'Stash Example'; ?>" > stash.php
git stash                      # Save work without committing
git stash list                 # View stashed changes
git checkout main
git checkout stas
git stash apply                # Apply changes again
git stash pop                  # Apply + remove stash entry
git stash drop                 # Delete stash
```

## 9. Undo Commit – git revert

```bash
echo "<?php echo 'Log File'; ?>" > log.php
git add log.php
git commit -m "Added log.php file"
git log --oneline              # View commits
git revert <commit_hash>       # Safely undo commit
git push origin main
```

## 10. Verify and Cleanup

```bash
git branch -a                  # List all branches (local + remote)
git log --oneline --graph      # Visual history
git status                     # Current repo status
```

## 11. Summary of Operations

* Created repository and initialized with README.md

* Created branches: main, rd, fd, stas

* Pull request from rd → main

* Merged fd → main locally

* Used git diff to compare code changes

* Used git stash to temporarily save work

* Used git revert to undo commit safely