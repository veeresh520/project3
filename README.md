# Git Lab Experiments

## Setup on a college computer

### 1. Log out the old account

```bash
git config --global --unset-all user.name
git config --global --unset-all user.email
printf "protocol=https\nhost=github.com\n\n" | git credential reject
```

No output is normal. If the old account still shows up, open Control Panel > Credential Manager > Windows Credentials and remove `git:https://github.com`. In the browser, sign out of github.com.

### 2. Add my details

```bash
git config --global user.name "veeresh520"
git config --global user.email "167700794+veeresh520@users.noreply.github.com"
git config --global --list
```

### 3. Before leaving

Run step 1 again and sign out of github.com.

## Index

- [Experiment 1](#experiment-1): Initialize a repo, add and commit a file
- [Experiment 2](#experiment-2): Create files, branch and merge
- [Experiment 3](#experiment-3): Stash changes, switch branches, apply the stash
- [Experiment 4](#experiment-4): Clone a remote repository
- [Experiment 5](#experiment-5): Fetch and rebase onto the remote branch
- [Experiment 6](#experiment-6): Merge feature-branch into master with a custom message
- [Experiment 7](#experiment-7): Create a lightweight tag v1.0
- [Experiment 8](#experiment-8): Cherry-pick a range of commits
- [Experiment 9](#experiment-9): View details of a commit by its ID
- [Experiment 10](#experiment-10): List commits by author "user" between two dates
- [Experiment 11](#experiment-11): Display the last five commits
- [Experiment 12](#experiment-12): Undo the changes of a commit

## Experiment 1

**Initialize a repo, add and commit a file**

```bash
cd ~
mkdir exp1 && cd exp1
git init
echo "hello git" > lab1.txt
git status
git add lab1.txt
git commit -m "add lab1.txt"
git --no-pager log
```

## Experiment 2

**Create files, branch and merge**

```bash
cd ~
mkdir exp2 && cd exp2
git init
echo "hello" > file.txt
git add .
git commit -m "first commit"
git branch -M main
git branch b1
git branch b2
git branch
git checkout b1
echo "in branch b1" > b1.txt
git add .
git commit -m "commit in b1"
git checkout b2
echo "in branch b2" > b2.txt
git add .
git commit -m "commit in b2"
git checkout main
git merge b1 --no-edit
git merge b2 --no-edit
git branch -d b1
git branch -d b2
git status
git --no-pager log --oneline --graph
```

## Experiment 3

**Stash changes, switch branches, apply the stash**

```bash
cd ~
mkdir exp3 && cd exp3
git init
echo "hello" > file.txt
git add .
git commit -m "first commit"
git branch -M main
git checkout -b feature
echo "work in progress" >> file.txt
git stash
git stash list
git checkout main
git checkout feature
git stash pop
git status
```

## Experiment 4

**Clone a remote repository**

```bash
cd ~
mkdir exp4 && cd exp4
git clone https://github.com/octocat/Hello-World.git
cd Hello-World
ls
git remote -v
```

## Experiment 5

**Fetch and rebase onto the remote branch**

```bash
cd ~
mkdir exp5 && cd exp5
# a local folder acts as the remote, so no token is needed
git init --bare remote.git
git clone remote.git mine
cd mine
echo "hello" > file.txt
git add .
git commit -m "first commit"
git branch -M main
git push -u origin main
cd ..
git clone -b main remote.git friend
cd friend
echo "friend change" > friend.txt
git add .
git commit -m "friend commit"
git push origin main
cd ../mine
echo "my change" > mine.txt
git add .
git commit -m "my commit"
git fetch origin
git rebase origin/main
git --no-pager log --oneline
```

## Experiment 6

**Merge feature-branch into master with a custom message**

```bash
cd ~
mkdir exp6 && cd exp6
git init
echo "hello" > file.txt
git add .
git commit -m "first commit"
git branch -M master
git checkout -b feature-branch
echo "in feature branch" > feature.txt
git add .
git commit -m "feature work"
git checkout master
git merge --no-ff feature-branch -m "Merged feature-branch into master"
git --no-pager log --oneline --graph
```

## Experiment 7

**Create a lightweight tag v1.0**

```bash
cd ~
mkdir exp7 && cd exp7
git init
echo "hello" > file.txt
git add .
git commit -m "first commit"
git branch -M main
git tag v1.0
git tag
git --no-pager show v1.0
```

## Experiment 8

**Cherry-pick a range of commits**

```bash
cd ~
mkdir exp8 && cd exp8
git init
echo "hello" > file.txt
git add .
git commit -m "first commit"
git branch -M main
git checkout -b source-branch
echo "A" > a.txt
git add .
git commit -m "commit A"
echo "B" > b.txt
git add .
git commit -m "commit B"
echo "C" > c.txt
git add .
git commit -m "commit C"
git checkout main
# picks B and C (the last 2 commits)
git cherry-pick source-branch~2..source-branch
git --no-pager log --oneline
```

## Experiment 9

**View details of a commit by its ID**

```bash
cd ~
mkdir exp9 && cd exp9
git init
echo "hello" > file.txt
git add .
git commit -m "first commit"
git branch -M main
git --no-pager log --oneline
# HEAD = latest commit; you can use any commit ID instead
git --no-pager show HEAD
```

## Experiment 10

**List commits by author "user" between two dates**

```bash
cd ~
mkdir exp10 && cd exp10
git init
echo "test" > a.txt
git add .
# sample commit dated inside the range
GIT_COMMITTER_DATE="2024-01-15T10:00:00" git commit -m "january commit" --author="user <user@example.com>" --date="2024-01-15T10:00:00"
git --no-pager log --author="user" --since="2024-01-01 00:00:00" --until="2024-02-07 23:59:59"
```

## Experiment 11

**Display the last five commits**

```bash
cd ~
mkdir exp11 && cd exp11
git init
echo "file 1" > f1.txt
git add .
git commit -m "commit 1"
echo "file 2" > f2.txt
git add .
git commit -m "commit 2"
echo "file 3" > f3.txt
git add .
git commit -m "commit 3"
echo "file 4" > f4.txt
git add .
git commit -m "commit 4"
echo "file 5" > f5.txt
git add .
git commit -m "commit 5"
echo "file 6" > f6.txt
git add .
git commit -m "commit 6"
git --no-pager log -n 5
```

## Experiment 12

**Undo the changes of a commit**

```bash
cd ~
mkdir exp12 && cd exp12
git init
echo "hello" > file.txt
git add .
git commit -m "first commit"
git branch -M main
echo "mistake" > bad.txt
git add .
git commit -m "bad commit"
# HEAD = latest commit; for a given ID use: git revert abc123
git revert HEAD --no-edit
ls
git --no-pager log --oneline
```
