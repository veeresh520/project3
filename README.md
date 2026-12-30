# Git Lab 2: Creating Files, Branching and Merging

## Commands

```bash
# Setup
mkdir git-lab
cd git-lab
git init
echo "hello" > main.txt
git add .
git status
git commit -m "first commit"
git branch -M main

# Create branches
git branch b1
git branch b2

# Work on b1
git checkout b1
echo "from b1" > b1.txt
git add .
git commit -m "b1 file"

# Work on b2
git checkout b2
echo "from b2" > b2.txt
git add .
git commit -m "b2 file"

# Merge into main
git checkout main
git merge b1
git merge b2 --no-edit

# Delete merged branches
git branch -d b1
git branch -d b2

# Check
git status
git log --oneline --graph --all
```

## What each command does

| Command | Use |
|---|---|
| `git init` | Creates a new repository |
| `git add .` | Stages all files |
| `git commit -m "msg"` | Saves the staged changes |
| `git status` | Shows the state of files |
| `git branch b1` | Creates branch b1 |
| `git checkout b1` | Switches to branch b1 |
| `git merge b1` | Merges b1 into the current branch |
| `git branch -d b1` | Deletes the merged branch b1 |
| `git log` | Shows commit history |
