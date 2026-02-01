# 📚 Git Commands

## 📌 What is Git?

Git is a version control system that helps developers track changes, collaborate with teams, and manage source code efficiently.

## 🎯 Getting Started

### Step 1: Configure Git (First Time Setup)

Before using Git, set your identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

**Example:**

```bash
git config --global user.name "John Doe"
git config --global user.email "john@example.com"
```

**✅ What this does:**

- Sets your name and email for all Git commits
- `--global` means it applies to all repositories on your computer

**Verify your configuration:**

```bash
git config --list
```

---

### Step 2: Initialize a New Repository

**Command:**

```bash
git init
```

**Step-by-step example:**

```bash
# 1. Create a new folder for your project
mkdir my-project
cd my-project

# 2. Initialize Git
git init
```

**✅ What this does:**

- Creates a hidden `.git` folder
- Turns your folder into a Git repository
- You can now track changes!

---

### Step 3: Clone an Existing Repository

**Command:**

```bash
git clone [url]
```

**Step-by-step example:**

```bash
# Clone a repository from GitHub
git clone https://github.com/username/repository-name.git

# This creates a folder with the repository name
cd repository-name
```

**✅ What this does:**

- Downloads the entire project from GitHub/GitLab
- Creates a local copy on your computer
- Automatically sets up the remote connection

---

## 💼 Basic Workflow

### Step 4: Check Repository Status

**Command:**

```bash
git status
```

**Example output:**

```
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html
        style.css
```

**✅ What this shows:**

- Which branch you're on
- Which files are modified
- Which files are staged for commit
- Which files are untracked

---

### Step 5: Add Files to Staging Area

**Command:**

```bash
git add [file]
```

**Step-by-step examples:**

**Add a single file:**

```bash
git add index.html
```

**Add multiple specific files:**

```bash
git add index.html style.css script.js
```

**Add all files:**

```bash
git add .
```

**✅ What this does:**

- Prepares files for commit
- Moves files to the "staging area"
- Like putting items in a shopping cart before checkout

---

### Step 6: Commit Your Changes

**Command:**

```bash
git commit -m "message"
```

**Step-by-step example:**

```bash
# 1. Add files
git add index.html

# 2. Commit with a clear message
git commit -m "Add homepage with navigation"
```

**✅ Best practices for commit messages:**

- ✅ "Add user login feature"
- ✅ "Fix bug in payment system"
- ✅ "Update README with installation steps"
- ❌ "changes"
- ❌ "fixed stuff"
- ❌ "asdfgh"

**What this does:**

- Saves your changes permanently in Git history
- Creates a snapshot of your project at this point
- Each commit has a unique ID

---

### Step 7: View Commit History

**Command:**

```bash
git log
```

**Example output:**

```
commit a1b2c3d4e5f6g7h8i9j0 (HEAD -> main)
Author: John Doe <john@example.com>
Date:   Mon Feb 1 10:30:00 2026

    Add homepage with navigation
```

**Better view (one line per commit):**

```bash
git log --oneline
```

**✅ What this shows:**

- All commits in chronological order
- Who made the commit
- When it was made
- The commit message

---

## 🔄 Working with Remote Repositories

### Step 8: Connect to a Remote Repository

**Command:**

```bash
git remote add [name] [url]
```

**Step-by-step example:**

```bash
# Add GitHub as remote (usually named 'origin')
git remote add origin https://github.com/username/my-project.git

# Verify remote connection
git remote -v
```

**✅ What this does:**

- Links your local repository to GitHub/GitLab
- `origin` is the standard name for the main remote
- You can have multiple remotes

---

### Step 9: Push Changes to Remote

**Command:**

```bash
git push
```

**Step-by-step example:**

```bash
# 1. Make sure you've committed changes
git commit -m "Add new feature"

# 2. Push to remote repository
git push origin main
```

**First time push:**

```bash
git push -u origin main
```

_(`-u` sets upstream, so you can just use `git push` next time)_

**✅ What this does:**

- Uploads your commits to GitHub/GitLab
- Makes your changes visible to others
- Backs up your code online

---

### Step 10: Pull Changes from Remote

**Command:**

```bash
git pull
```

**Step-by-step example:**

```bash
# Get latest changes from GitHub
git pull origin main
```

**✅ What this does:**

- Downloads changes made by others
- Merges them into your local branch
- Keeps your code up-to-date

**Alternative (safer method):**

```bash
# 1. Download changes without merging
git fetch origin

# 2. Review changes, then merge
git merge origin/main
```

---

## 🌿 Branching & Merging

### Step 11: Create and Switch Branches

**View all branches:**

```bash
git branch
```

**Create a new branch:**

```bash
git branch feature-login
```

**Switch to a branch:**

```bash
git checkout feature-login
```

**Create and switch in one command:**

```bash
git checkout -b feature-login
```

**Step-by-step example workflow:**

```bash
# 1. Create a new branch for a feature
git checkout -b add-payment-system

# 2. Make changes and commit
git add payment.js
git commit -m "Add payment integration"

# 3. Push the branch to GitHub
git push origin add-payment-system
```

**✅ What this does:**

- Allows you to work on features separately
- Doesn't affect the main code
- You can experiment safely

---

### Step 12: Merge Branches

**Command:**

```bash
git merge [branch]
```

**Step-by-step example:**

```bash
# 1. Switch to the main branch
git checkout main

# 2. Merge your feature branch
git merge feature-login

# 3. Push the updated main branch
git push origin main

# 4. Delete the feature branch (optional)
git branch -d feature-login
```

**✅ What this does:**

- Combines changes from two branches
- Integrates new features into main code

**If there's a merge conflict:**

```bash
# Abort the merge
git merge --abort

# Or manually fix conflicts, then:
git add .
git commit -m "Resolve merge conflicts"
```

---

### Step 13: Rebase (Alternative to Merge)

**Command:**

```bash
git rebase [branch]
```

**Step-by-step example:**

```bash
# 1. Switch to your feature branch
git checkout feature-login

# 2. Rebase onto main
git rebase main

# 3. If conflicts occur, fix them, then:
git add .
git rebase --continue
```

**✅ What this does:**

- Creates a cleaner, linear history
- Moves your commits on top of another branch
- Better than merge for keeping history clean

---

## 🛠️ Advanced Operations

### Step 14: Stash Changes

**Command:**

```bash
git stash
```

**Step-by-step example:**

```bash
# 1. You're working on a feature, but need to switch branches urgently
git stash

# 2. Switch branch and do urgent work
git checkout main
# ... make urgent fixes ...

# 3. Come back to your feature branch
git checkout feature-login

# 4. Restore your stashed changes
git stash pop
```

**View stashed changes:**

```bash
git stash list
```

**✅ What this does:**

- Temporarily saves uncommitted changes
- Lets you switch branches cleanly
- Restores changes later

---

### Step 15: Reset and Clean

**Unstage a file:**

```bash
git reset [file]
```

**Example:**

```bash
# You added a file by mistake
git add secret.txt

# Unstage it
git reset secret.txt
```

**Remove untracked files:**

```bash
git clean -df
```

**✅ What this does:**

- `reset`: Removes files from staging area
- `clean -df`: Deletes untracked files and folders

---

### Step 16: Cherry-Pick Commits

**Command:**

```bash
git cherry-pick [commit]
```

**Step-by-step example:**

```bash
# 1. Find the commit ID you want
git log --oneline

# 2. Switch to the branch where you want it
git checkout main

# 3. Cherry-pick the commit
git cherry-pick a1b2c3d
```

**✅ What this does:**

- Copies a specific commit from one branch to another
- Useful for applying bug fixes across branches

### Step 17: View Differences

**Command:**

```bash
git diff
```

**Step-by-step examples:**

**See unstaged changes:**

```bash
git diff
```

**See staged changes:**

```bash
git diff --staged
```

**Compare two branches:**

```bash
git diff main feature-login
```

**✅ What this does:**

- Shows exactly what changed in your files
- Helps review changes before committing

---

### Step 18: Tags

**Create a tag:**

```bash
git tag v1.0.0
```

**Create annotated tag (with message):**

```bash
git tag -a v1.0.0 -m "First stable release"
```

**Push tags to remote:**

```bash
git push --tags
```

**Step-by-step example:**

```bash
# 1. Create a release tag
git tag -a v1.0.0 -m "Version 1.0.0 - Initial Release"

# 2. Push to GitHub
git push origin v1.0.0

# Or push all tags
git push --tags
```

**✅ What this does:**

- Marks important points in history
- Used for version releases
- Easy to refer to specific versions

---

### Step 19: Remove Files

**Command:**

```bash
git rm [file]
```

**Step-by-step example:**

```bash
# 1. Delete file and stage deletion
git rm old-file.txt

# 2. Commit the deletion
git commit -m "Remove old file"

# 3. Push changes
git push
```

**Remove from Git but keep locally:**

```bash
git rm --cached file.txt
```

**✅ What this does:**

- Deletes file from repository
- Stages the deletion for commit

### Step 20: Fetch and Prune

**Fetch updates:**

```bash
git fetch origin
```

**Remove deleted remote branches:**

```bash
git fetch --prune
```

**Step-by-step example:**

```bash
# 1. Download latest changes
git fetch origin

# 2. Clean up deleted branches
git fetch --prune

# 3. See what branches exist
git branch -a
```

**✅ What this does:**

- `fetch`: Downloads updates without merging
- `prune`: Removes references to deleted remote branches

## 🆘 Troubleshooting

### Common Scenarios

**Scenario 1: I committed to the wrong branch**

```bash
# 1. Don't panic! First, note your commit ID
git log --oneline

# 2. Switch to correct branch
git checkout correct-branch

# 3. Cherry-pick your commit
git cherry-pick [commit-id]

# 4. Go back and remove from wrong branch
git checkout wrong-branch
git reset --hard HEAD~1
```

**Scenario 2: I want to undo my last commit**

```bash
# Keep changes but uncommit
git reset --soft HEAD~1

# Remove changes completely (careful!)
git reset --hard HEAD~1
```

**Scenario 3: Merge conflict occurred**

```bash
# 1. See which files have conflicts
git status

# 2. Open conflicted files and fix them manually
# Look for markers: <<<<<<<, =======, >>>>>>>

# 3. After fixing, add and commit
git add .
git commit -m "Resolve merge conflicts"
```

**Scenario 4: I want to remove a remote**

```bash
git remote remove origin
```

## 📊 Complete Workflow Example

Here's a complete real-world workflow:

```bash
# Day 1: Start a new feature
git checkout -b feature-user-profile
# ... make changes to profile.js ...
git add profile.js
git commit -m "Add user profile page"
git push origin feature-user-profile

# Day 2: Continue work
# ... make more changes ...
git add .
git commit -m "Add profile edit functionality"
git push origin feature-user-profile

# Day 3: Ready to merge
git checkout main
git pull origin main          # Get latest changes
git merge feature-user-profile
git push origin main
git branch -d feature-user-profile  # Delete local branch
git push origin --delete feature-user-profile  # Delete remote branch
```

| Task           | Command                   |
| -------------- | ------------------------- |
| Start new repo | `git init`                |
| Clone repo     | `git clone [url]`         |
| Check status   | `git status`              |
| Stage files    | `git add .`               |
| Commit         | `git commit -m "message"` |
| Push           | `git push origin main`    |
| Pull           | `git pull origin main`    |
| New branch     | `git checkout -b [name]`  |
| Switch branch  | `git checkout [name]`     |
| Merge          | `git merge [branch]`      |
| View history   | `git log --oneline`       |
| Stash changes  | `git stash`               |
| Apply stash    | `git stash pop`           |

## 🙌 Happy Coding!

Remember: **Everyone makes mistakes with Git**. Don't worry, almost everything can be undone! 💪

### 💡 Pro Tip

Create a `.gitignore` file to exclude files you don't want to track:

```
node_modules/
.env
*.log
.DS_Store
```
