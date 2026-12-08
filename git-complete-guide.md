# The Complete Git Guide

_From your first commit to history surgery, with SSH authentication and GitHub pull requests._
_Current as of December 2026 (Git 2.56 is the stable release; see [section 18](#18-version-notes-and-the-road-to-git-30) for what is changing)._

**How to read this guide.** Sections 1 to 6 build on each other; read them in order if you are new. After that, each section stands alone. Commands are shown as you would type them in a terminal. Text in `<angle brackets>` is a placeholder you replace. The default branch is called `main` throughout.

## Table of contents

1. [How Git thinks](#1-how-git-thinks)
2. [Installing and configuring Git](#2-installing-and-configuring-git)
3. [The everyday workflow](#3-the-everyday-workflow)
4. [Undoing things](#4-undoing-things)
5. [Branching and merging](#5-branching-and-merging)
6. [Working with remotes](#6-working-with-remotes)
7. [SSH integration](#7-ssh-integration)
8. [GitHub and pull requests](#8-github-and-pull-requests)
9. [Rewriting history](#9-rewriting-history)
10. [Stashing](#10-stashing)
11. [Tags and releases](#11-tags-and-releases)
12. [Inspecting history and debugging](#12-inspecting-history-and-debugging)
13. [Advanced tools](#13-advanced-tools)
14. [Git internals](#14-git-internals)
15. [Team workflows and conventions](#15-team-workflows-and-conventions)
16. [Recovery recipes](#16-recovery-recipes)
17. [Cheat sheet](#17-cheat-sheet)
18. [Version notes and the road to Git 3.0](#18-version-notes-and-the-road-to-git-30)
19. [Sources and further reading](#19-sources-and-further-reading)

---

## 1. How Git thinks

Git is a **distributed version control system**. Every clone holds the full project history, so almost every operation is local and fast. Five ideas explain nearly all of its behaviour.

### 1.1 Snapshots, not differences

Each commit records the state of the whole project at one moment. Files that did not change are stored once and referenced again, so snapshots are cheap.

### 1.2 Everything is named by its content

Git hashes each file, directory and commit and uses the hash as its name, for example `9fceb02d0ae598e95dc970b74767f19372d61af8`. You can shorten a hash to its first 7 or more characters as long as it stays unique. Changing a single byte changes the hash, so history cannot be altered silently.

### 1.3 A change lives in one of four places

| Place | What it holds |
| --- | --- |
| **Working tree** | The files you see and edit on disk |
| **Index** (staging area) | The exact content that will go into your next commit |
| **Local repository** | All commits, branches and tags, inside the hidden `.git` directory |
| **Remote repository** | A copy on a server such as GitHub, shared with others |

```text
 Working tree      Index (staging)      Local repo         Remote repo
      |                  |                  |                   |
      |---- git add ---->|                  |                   |
      |                  |--- git commit -->|                   |
      |                  |                  |---- git push ---->|
      |                  |                  |<--- git fetch ----|
      |<--------------- git pull (fetch + merge) ---------------|
      |<-- git restore --|                  |                   |
      |<-------------- git switch ----------|                   |
```

### 1.4 A commit is a snapshot plus metadata plus a parent pointer

A commit stores the snapshot, the author, the committer, the date, a message, and the hash of its parent commit. Commits chain backwards and form a graph. A merge commit has two or more parents; the first commit has none.

### 1.5 A branch is a movable name for one commit

Creating a branch writes a tiny file containing one hash. It copies nothing. `HEAD` is the name for "where you are now" and usually points at a branch. A **tag** is a name that never moves.

```text
            HEAD
             |
            main
             |
A <--- B <--- C        each letter is a commit; arrows point to parents
       ^
       |
    feature            a second branch, pointing at an older commit
```

### 1.6 File states

`git status` tells you which state each file is in.

| State | Meaning | Typical next command |
| --- | --- | --- |
| Untracked | Git has never been told about the file | `git add` |
| Modified | Tracked, changed since the last commit, not staged | `git add` |
| Staged | Marked to go into the next commit | `git commit` |
| Committed | Stored in the local repository | `git push` |
| Ignored | Matched by `.gitignore`; Git acts as if it is not there | none |

---

## 2. Installing and configuring Git

### 2.1 Install

| System | Command |
| --- | --- |
| Debian / Ubuntu | `sudo apt install git` |
| Fedora / RHEL | `sudo dnf install git` |
| Arch | `sudo pacman -S git` |
| macOS | `brew install git` (or `xcode-select --install` for Apple's build) |
| Windows | `winget install --id Git.Git -e --source winget`, or the installer from git-scm.com. It includes Git Bash. |

Check the result:

```bash
git --version
```

### 2.2 Tell Git who you are

Every commit records a name and an email. Set them once.

```bash
git config --global user.name  "Maria Rossi"
git config --global user.email "maria@example.com"
```

### 2.3 Configuration levels

| Level | Flag | File | Applies to |
| --- | --- | --- | --- |
| System | `--system` | `/etc/gitconfig` | Every user on the machine |
| Global | `--global` | `~/.gitconfig` | All your repositories |
| Local | `--local` (default) | `.git/config` | One repository |
| Worktree | `--worktree` | `.git/config.worktree` | One worktree |

The most specific level wins. Useful inspection commands:

```bash
git config --list --show-origin     # every setting and the file it comes from
git config user.email               # read one value
git config --global --edit          # open ~/.gitconfig in your editor
git config --global --unset user.signingkey
```

### 2.4 Recommended settings

```bash
git config --global init.defaultBranch main         # name of the first branch in new repos
git config --global core.editor "code --wait"       # or vim, nano, "subl -n -w"
git config --global pull.rebase true                # rebase instead of merge on pull (or: pull.ff only)
git config --global fetch.prune true                # drop remote-tracking branches deleted on the server
git config --global push.autoSetupRemote true       # first push sets the upstream automatically
git config --global rebase.autoStash true           # stash and re-apply local changes around a rebase
git config --global rebase.autoSquash true          # honour fixup!/squash! commits
git config --global merge.conflictStyle zdiff3      # show the common ancestor in conflicts
git config --global rerere.enabled true             # remember how you resolved conflicts
git config --global diff.algorithm histogram        # usually more readable diffs
git config --global commit.verbose true             # show the diff while writing the message
git config --global branch.sort -committerdate      # most recently used branches first
git config --global tag.sort version:refname        # v1.10 sorts after v1.9
git config --global help.autocorrect prompt         # offer to fix typos such as "git stauts"
```

### 2.5 Line endings

Windows uses CRLF, Linux and macOS use LF. Mixed endings create noisy diffs.

```bash
git config --global core.autocrlf true    # Windows: CRLF in the working tree, LF in the repo
git config --global core.autocrlf input   # macOS / Linux: convert CRLF to LF on commit
```

A `.gitattributes` file in the repository is more reliable, because it travels with the project (see [13.9](#139-gitattributes)).

### 2.6 Aliases

```bash
git config --global alias.st  "status -sb"
git config --global alias.co  "switch"
git config --global alias.br  "branch -vv"
git config --global alias.lg  "log --graph --oneline --decorate --all"
git config --global alias.last "log -1 HEAD --stat"
git config --global alias.unstage "restore --staged"
git config --global alias.amend "commit --amend --no-edit"
```

An alias that starts with `!` runs a shell command: `git config --global alias.root '!pwd'`.

### 2.7 Conditional configuration

Use a different identity for work repositories without thinking about it.

```ini
# ~/.gitconfig
[user]
    name  = Maria Rossi
    email = maria@example.com

[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work
```

```ini
# ~/.gitconfig-work
[user]
    email = maria.rossi@company.com
```

### 2.8 Getting help

```bash
git help <command>      # full manual page, same as: git <command> --help
git <command> -h        # short option summary
git help -g             # list of concept guides
git help everyday       # a short tour of common commands
```

---

## 3. The everyday workflow

### 3.1 Create or obtain a repository

```bash
# start a new repository in the current folder
git init

# start one in a new folder
git init my-project

# copy an existing repository, with full history
git clone https://github.com/OWNER/REPO.git
git clone git@github.com:OWNER/REPO.git            # over SSH, see section 7
git clone <url> my-folder                          # choose the folder name
git clone --branch develop <url>                   # check out a branch other than the default
git clone --depth 1 <url>                          # shallow: only the latest commit
```

### 3.2 The basic cycle

```bash
git status                  # what changed?
git add README.md           # stage one file
git add src/                # stage a directory
git commit -m "Add project README"
```

Repeat: edit, `status`, `add`, `commit`.

### 3.3 Staging in detail

| Command | Stages |
| --- | --- |
| `git add <path>` | That file or directory |
| `git add .` | Everything new or changed under the current directory |
| `git add -A` | Everything in the whole repository, including deletions |
| `git add -u` | Changes and deletions to tracked files only; no new files |
| `git add -p` | Chosen hunks, interactively |
| `git add -N <file>` | Marks a new file as "intent to add", so it shows in `git diff` |

`git add -p` asks about each hunk. The main answers are `y` (stage), `n` (skip), `s` (split into smaller hunks), `e` (edit by hand), `q` (quit) and `?` (help). Use it to build small, focused commits from a messy working tree.

### 3.4 Committing

```bash
git commit                       # opens your editor for the message
git commit -m "Subject line"     # message on the command line
git commit -m "Subject" -m "Body paragraph"
git commit -a -m "Fix typo"      # stage all tracked changes, then commit
git commit -v                    # show the diff in the editor
git commit --amend               # replace the last commit (see section 4)
git commit --allow-empty -m "Trigger CI"
```

A good message has a subject of about 50 characters in the imperative mood, a blank line, then a body that explains why. See [section 15](#15-team-workflows-and-conventions).

### 3.5 Seeing what changed

```bash
git status            # full status
git status -sb        # short form with branch info

git diff              # working tree vs index (unstaged changes)
git diff --staged     # index vs last commit (what will be committed)
git diff HEAD         # working tree vs last commit (everything uncommitted)
git diff main feature # tip of one branch vs tip of another
git diff main...feature        # what feature added since it left main
git diff --stat       # summary: files and line counts
git diff --name-only  # file names only
git diff --word-diff  # word-level changes, good for prose
git diff -- path/to/file       # limit to a path
```

Short status codes: `??` untracked, `A` added, `M` modified, `D` deleted, `R` renamed, `UU` conflict. The left column is the index, the right column is the working tree.

### 3.6 Viewing history

```bash
git log                           # full log
git log --oneline                 # one line per commit
git log --oneline --graph --decorate --all   # the whole graph
git log -5                        # last five commits
git log -p                        # with diffs
git log --stat                    # with file summaries
git log -- path/to/file           # commits that touched a path
git show <commit>                 # one commit: message and diff
git show <commit>:path/to/file    # a file as it was in that commit
```

Section 12 covers searching and filtering history.

### 3.7 Removing and renaming files

```bash
git rm file.txt               # delete the file and stage the deletion
git rm --cached file.txt      # stop tracking it, keep it on disk
git rm -r --cached build/     # same, for a directory
git mv old.txt new.txt        # rename and stage the rename
```

Git does not store renames. It detects them by comparing content, so `mv` followed by `git add -A` gives the same result as `git mv`.

### 3.8 Ignoring files

A `.gitignore` file lists patterns for files Git should not track.

```gitignore
# A comment must be on its own line; text after a pattern is NOT a comment.

# a directory anywhere in the tree
node_modules/

# every .log file, except one
*.log
!important.log

# only "build" at the repository root
/build

# PDFs at any depth below docs/
docs/**/*.pdf

.env
.DS_Store
```

Rules to remember:

- `.gitignore` only affects **untracked** files. To ignore a file that is already tracked, run `git rm --cached <file>` and commit.
- A trailing `/` matches directories only. A leading `/` anchors the pattern to the folder of the `.gitignore` file.
- `!` re-includes a file, but not if its parent directory is ignored.

Three places to put ignore rules:

| File | Shared with the team? | Use for |
| --- | --- | --- |
| `.gitignore` (committed) | Yes | Build output, dependencies, secrets files |
| `.git/info/exclude` | No | Personal rules for one repository |
| `~/.config/git/ignore` (or `core.excludesFile`) | No | Editor and OS files on your machine |

Debug a rule with `git check-ignore -v <file>`; it prints the file and line that matched. GitHub maintains ready-made templates at `github.com/github/gitignore`.

Git does not track empty directories. The usual workaround is to add an empty `.gitkeep` file inside.

---

## 4. Undoing things

Choose the command by **where the change is**.

| Situation | Command | Safe? |
| --- | --- | --- |
| Discard unstaged edits to a file | `git restore <file>` | Destroys those edits |
| Unstage a file, keep the edits | `git restore --staged <file>` | Yes |
| Fix the last commit's message or content | `git commit --amend` | Rewrites one commit |
| Undo the last commit, keep changes staged | `git reset --soft HEAD~1` | Yes locally |
| Undo the last commit, keep changes unstaged | `git reset HEAD~1` | Yes locally |
| Throw away the last commit and its changes | `git reset --hard HEAD~1` | Destroys work |
| Undo a commit that is already pushed | `git revert <commit>` | Yes, adds a new commit |
| Delete untracked files | `git clean -fd` | Destroys those files |
| Find a commit you "lost" | `git reflog` | Read-only |

### 4.1 `git restore`

```bash
git restore file.txt                  # working tree <- index (drop unstaged edits)
git restore --staged file.txt         # index <- HEAD (unstage)
git restore --staged --worktree file.txt     # both at once
git restore --source=HEAD~2 file.txt  # take the file from an older commit
git restore -p file.txt               # discard chosen hunks only
git restore .                         # everything under the current directory
```

### 4.2 Amending the last commit

```bash
git commit --amend -m "Better message"     # change the message
git add forgotten.txt
git commit --amend --no-edit               # add a file, keep the message
git commit --amend --reset-author          # fix the author after changing user.email
```

Amending creates a new commit with a new hash. Do not amend a commit others have already pulled, unless you have agreed on it.

### 4.3 `git reset`

`reset` moves the current branch to another commit. The mode decides what happens to the index and the working tree.

| Mode | Branch pointer | Index | Working tree | Use it to |
| --- | --- | --- | --- | --- |
| `--soft` | Moves | Unchanged | Unchanged | Redo a commit; changes stay staged |
| `--mixed` (default) | Moves | Reset | Unchanged | Redo a commit and re-stage from scratch |
| `--hard` | Moves | Reset | Reset | Throw everything away |

```bash
git reset --soft HEAD~1         # undo the commit, keep everything staged
git reset HEAD~3                # undo three commits, keep the changes as edits
git reset --hard origin/main    # make the local branch identical to the remote one
git reset <file>                # older spelling of: git restore --staged <file>
```

`--hard` is the one Git command that routinely destroys uncommitted work. Run `git status` first.

### 4.4 `git revert`

`revert` creates a new commit that applies the opposite of an earlier one. History is not rewritten, so it is safe on shared branches.

```bash
git revert <commit>               # undo one commit
git revert HEAD~3..HEAD           # undo the last three, one revert commit each
git revert --no-commit A..B       # stage the reversal, commit once yourself
git revert -m 1 <merge-commit>    # undo a merge, keeping parent 1 (the branch merged into)
```

### 4.5 `git clean`

```bash
git clean -n        # dry run: list what would be deleted
git clean -f        # delete untracked files
git clean -fd       # ...and untracked directories
git clean -fdx      # ...and ignored files too (build output, node_modules)
git clean -i        # interactive
```

Always run `-n` first. Cleaned files do not go to any recycle bin and are not in the reflog.

### 4.6 The reflog: your safety net

Git records every movement of `HEAD` in the **reflog**, even for commits that no branch points to any more.

```bash
git reflog
# a1b2c3d HEAD@{0}: reset: moving to HEAD~1
# 9f8e7d6 HEAD@{1}: commit: Add payment form
# ...

git reset --hard HEAD@{1}       # go back to where you were one move ago
git switch -c rescue 9f8e7d6    # or put a branch on the lost commit
```

Reflog entries are kept for 90 days by default (30 days for commits that are no longer reachable). Anything you **committed** can almost always be recovered. Uncommitted changes that you discarded cannot.

---

## 5. Branching and merging

### 5.1 Branch basics

```bash
git branch                    # list local branches
git branch -a                 # local and remote-tracking
git branch -vv                # with last commit and upstream
git branch --show-current     # name of the current branch

git switch -c feature/login   # create a branch and switch to it
git switch main               # switch to an existing branch
git switch -                  # back to the previous branch
git switch -c fix v1.2.0      # new branch starting from a tag or commit

git branch -m new-name        # rename the current branch
git branch -d feature/login   # delete; refuses if not merged
git branch -D feature/login   # force delete
git branch --merged main      # branches already merged into main
git branch --no-merged main   # branches with unmerged work
```

`git checkout <branch>` and `git checkout -b <branch>` are the older spellings of `git switch` and `git switch -c`. Both still work. `git checkout -- <file>` is the older spelling of `git restore <file>`.

### 5.2 Detached HEAD

Checking out a commit or tag directly (`git switch --detach v1.0.0`) puts you on no branch. You can look around and even commit, but those commits belong to no branch. To keep them, create one before leaving:

```bash
git switch -c my-experiment
```

### 5.3 Merging

```bash
git switch main
git merge feature/login
```

**Fast-forward merge.** If `main` has no new commits since the branch started, Git only moves the pointer forward. No merge commit is created.

```text
before:  A---B---C  main            after:  A---B---C---D---E  main, feature
                  \
                   D---E  feature
```

**Three-way merge.** If both branches have new commits, Git combines them and records a merge commit with two parents.

```text
before:  A---B---C---F  main        after:  A---B---C---F---M  main
                  \                                   \     /
                   D---E  feature                      D---E  feature
```

Options:

```bash
git merge --no-ff feature      # always create a merge commit, even if fast-forward is possible
git merge --ff-only feature    # refuse unless a fast-forward is possible
git merge --squash feature     # stage the combined changes; you commit once; no merge commit
git merge --abort              # cancel a merge that is in conflict
git merge --no-commit feature  # merge but stop before committing, to inspect
```

### 5.4 Resolving merge conflicts

A conflict happens when both branches changed the same lines, or one deleted a file the other edited. Git stops and marks the file:

```text
<<<<<<< HEAD
const timeout = 30;
||||||| merged common ancestor
const timeout = 10;
=======
const timeout = 60;
>>>>>>> feature/login
```

The top part is your current branch, the bottom part is the branch being merged. The middle part appears with `merge.conflictStyle zdiff3` and shows the original, which makes the right answer much easier to see.

Steps:

1. `git status` lists the files under "Unmerged paths".
2. Edit each file. Keep the correct content and delete all three kinds of marker line.
3. `git add <file>` marks it resolved.
4. `git commit` (or `git merge --continue`) finishes the merge.

Helpers:

```bash
git diff --name-only --diff-filter=U   # list conflicted files
git checkout --ours   <file>           # take the current branch's version wholesale
git checkout --theirs <file>           # take the incoming branch's version wholesale
git mergetool                          # open a visual merge tool
git merge --abort                      # give up and return to the state before the merge
git merge -X ours feature              # auto-resolve conflicting hunks in favour of the current branch
git merge -X theirs feature            # ...or in favour of the incoming branch
```

During a **rebase**, "ours" and "theirs" are swapped: "ours" is the branch you are rebasing onto, "theirs" is your own commit being replayed.

### 5.5 Merge or rebase?

| | Merge | Rebase |
| --- | --- | --- |
| History | True record, with merge commits | Linear, as if work happened in sequence |
| Existing commits | Untouched | Rewritten (new hashes) |
| Safe on shared branches | Yes | Only on branches nobody else builds on |
| Conflicts | Resolved once | Resolved per replayed commit |

A common rule: **rebase your own local work to tidy it up, merge to integrate it into shared branches.** Rebase is covered in [section 9](#9-rewriting-history).

---

## 6. Working with remotes

A **remote** is a named URL of another copy of the repository. `git clone` creates one called `origin`.

### 6.1 Managing remotes

```bash
git remote -v                                   # list remotes and URLs
git remote add origin git@github.com:OWNER/REPO.git
git remote add upstream https://github.com/ORIGINAL/REPO.git
git remote set-url origin git@github.com:OWNER/REPO.git    # switch HTTPS -> SSH
git remote rename origin github
git remote remove upstream
git remote show origin                          # branches, tracking and staleness
```

### 6.2 Remote-tracking branches

`origin/main` is your local, read-only record of where `main` was on `origin` the last time you talked to it. It only updates on `fetch`, `pull` or `push`.

A local branch can have an **upstream**: the remote-tracking branch it pushes to and pulls from.

```bash
git push -u origin feature/login      # push and set the upstream
git branch -u origin/main             # set the upstream of the current branch
git branch -vv                        # shows [origin/main: ahead 2, behind 1]
git switch feature/x                  # if only origin/feature/x exists, creates a tracking branch
```

### 6.3 Fetch, pull, push

```bash
git fetch                    # download new commits from origin; change nothing locally
git fetch --all --prune      # all remotes; delete tracking branches removed on the server
git fetch origin main        # one branch only

git pull                     # fetch, then merge (or rebase) the upstream into the current branch
git pull --rebase            # fetch, then replay your local commits on top
git pull --ff-only           # fetch, then fast-forward or fail

git push                     # upload the current branch to its upstream
git push origin feature      # push a named branch
git push origin HEAD         # push the current branch under the same name
git push origin local:remote # push local branch "local" to remote branch "remote"
git push origin --delete feature      # delete a branch on the server
git push --tags              # push all tags
```

`git pull` is `git fetch` followed by `git merge` (or `git rebase`). When your branch and the remote have diverged, Git refuses to guess and asks you to choose. Set one default and forget about it:

```bash
git config --global pull.rebase true     # linear history; your commits go on top
# or
git config --global pull.ff only         # never create merge commits by accident
```

### 6.4 "Rejected: non-fast-forward"

The server has commits you do not have. Integrate them first:

```bash
git pull --rebase
git push
```

Do not reach for `--force` here. Force pushing is only for branches whose history you rewrote on purpose; see [9.6](#96-force-pushing-safely).

### 6.5 Refspecs

A refspec maps refs on one side to refs on the other: `+<source>:<destination>`. The default fetch refspec for `origin` is:

```ini
[remote "origin"]
    url = git@github.com:OWNER/REPO.git
    fetch = +refs/heads/*:refs/remotes/origin/*
```

It means: copy every branch on the server into `refs/remotes/origin/`, and allow non-fast-forward updates (`+`).

### 6.6 HTTPS authentication

Over HTTPS, GitHub does not accept your account password for Git operations. You use a **personal access token** or sign in through a credential helper.

```bash
git config --global credential.helper manager      # Git Credential Manager (bundled with Git for Windows)
git config --global credential.helper osxkeychain  # macOS keychain
git config --global credential.helper "cache --timeout=3600"   # memory only, one hour
gh auth login                                      # GitHub CLI: sets up credentials for you
```

SSH avoids tokens entirely and is the subject of the next section.

### 6.7 Bare and mirror repositories

```bash
git init --bare project.git        # a repository with no working tree; this is what servers store
git clone --mirror <url>           # exact copy of every ref, for backups and migrations
git push --mirror <new-url>        # push every ref to a new home
git ls-remote origin               # list refs on the server without fetching
```

---

## 7. SSH integration

SSH lets Git authenticate with a **key pair** instead of a password or token. The private key stays on your computer. The public key is uploaded to the server. Anyone holding the private key can act as you, so protect it with a passphrase.

### 7.1 Check for existing keys

```bash
ls -al ~/.ssh
```

Look for pairs such as `id_ed25519` (private) and `id_ed25519.pub` (public). If you have one you trust, skip to 7.3.

### 7.2 Generate a key

```bash
ssh-keygen -t ed25519 -C "maria@example.com"
```

- Press Enter to accept the default path `~/.ssh/id_ed25519`, or type another path if you keep several keys.
- Enter a passphrase. The agent (7.3) remembers it, so you type it rarely.
- On an old system without Ed25519 support, use `ssh-keygen -t rsa -b 4096 -C "maria@example.com"`.
- For a hardware security key (YubiKey and similar), use `ssh-keygen -t ed25519-sk -C "maria@example.com"`. The key must be plugged in when you authenticate.

Ed25519 is the recommended type. GitHub no longer accepts DSA keys.

Correct file permissions matter; SSH refuses keys that others can read.

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

### 7.3 Add the key to the SSH agent

The agent holds your decrypted key in memory so you do not retype the passphrase for every push.

**Linux**

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**macOS**

```bash
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

and make it permanent in `~/.ssh/config`:

```sshconfig
Host github.com
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
```

**Windows** (PowerShell; the first two lines need an administrator window)

```powershell
Get-Service -Name ssh-agent | Set-Service -StartupType Manual
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

If Git for Windows keeps asking for the passphrase, point it at the system OpenSSH:

```powershell
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

Check which keys the agent holds with `ssh-add -l`.

### 7.4 Add the public key to GitHub

Copy the **public** key (the `.pub` file, never the other one):

```bash
cat ~/.ssh/id_ed25519.pub        # then copy the single line that is printed
pbcopy < ~/.ssh/id_ed25519.pub   # macOS: straight to the clipboard
clip < ~/.ssh/id_ed25519.pub     # Windows (Git Bash)
```

In the browser:

1. Click your avatar, then **Settings**.
2. Open **SSH and GPG keys**.
3. Click **New SSH key**.
4. Give it a title that names the machine ("ThinkPad 2026"), keep the type **Authentication Key**, paste the key, and save.

Or with the GitHub CLI:

```bash
gh ssh-key add ~/.ssh/id_ed25519.pub --title "ThinkPad 2026"
```

### 7.5 Test the connection

```bash
ssh -T git@github.com
```

The first time, SSH shows GitHub's host key fingerprint and asks whether to continue. Compare it with the fingerprints GitHub publishes in its documentation ("GitHub's SSH key fingerprints") before typing `yes`. A successful test prints:

```text
Hi maria! You've successfully authenticated, but GitHub does not provide shell access.
```

### 7.6 Use SSH URLs

```bash
git clone git@github.com:OWNER/REPO.git

# switch an existing clone from HTTPS to SSH
git remote set-url origin git@github.com:OWNER/REPO.git
git remote -v
```

| Protocol | URL form |
| --- | --- |
| SSH (short form) | `git@github.com:OWNER/REPO.git` |
| SSH (full form, with port) | `ssh://git@example.com:2222/team/repo.git` |
| HTTPS | `https://github.com/OWNER/REPO.git` |

To make Git rewrite every GitHub HTTPS URL to SSH automatically:

```bash
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

### 7.7 Several keys or several accounts

Give each account its own key and a **host alias** in `~/.ssh/config`.

```sshconfig
# Personal account
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal
  IdentitiesOnly yes

# Work account
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes
```

Use the alias in place of the host name:

```bash
git clone git@github-work:company/project.git
git remote set-url origin git@github-work:company/project.git
ssh -T git@github-work          # confirms which account answers
```

`IdentitiesOnly yes` stops SSH from offering every key in the agent, which would log you in as the wrong account.

An alternative that needs no special URLs: pick the key by directory with conditional configuration ([2.7](#27-conditional-configuration)).

```ini
# ~/.gitconfig-work  (included for repositories under ~/work/)
[user]
    email = maria.rossi@company.com
[core]
    sshCommand = ssh -i ~/.ssh/id_ed25519_work -o IdentitiesOnly=yes
```

### 7.8 SSH through a firewall (port 443)

Some networks block port 22. GitHub also accepts SSH on port 443 at a different host name.

```bash
ssh -T -p 443 git@ssh.github.com      # test
```

```sshconfig
Host github.com
  HostName ssh.github.com
  Port 443
  User git
```

### 7.9 Signing commits with your SSH key

Signing proves that a commit was made by the holder of a key. GitHub shows a **Verified** badge on signed commits.

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true     # sign every commit
git config --global tag.gpgsign true        # sign every annotated tag
```

Then add the same public key to GitHub a second time, choosing the key type **Signing Key**. Authentication and signing are registered separately.

To verify signatures locally, Git needs a list of trusted keys:

```bash
echo "maria@example.com $(cat ~/.ssh/id_ed25519.pub)" >> ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers

git log --show-signature -1
git verify-commit HEAD
```

Sign a single commit or tag by hand with `git commit -S` or `git tag -s v1.0.0`. GPG signing works the same way with `gpg.format openpgp` (the default) and a GPG key ID in `user.signingkey`.

### 7.10 Deploy keys, servers and CI

- A **deploy key** is an SSH key attached to one repository instead of a user account (repository **Settings → Deploy keys**). It is read-only unless you tick "Allow write access". Use it for servers that only need to pull one repository.
- **Agent forwarding** (`ForwardAgent yes` for one trusted host) lets a server use the key on your laptop without storing a copy. Only enable it for hosts you control.
- In CI, prefer the platform's built-in token over personal keys. If you must use a key, store it as a secret and scope it to one repository.
- Organisations that enforce SAML single sign-on require you to **authorize** each SSH key for the organisation: on the SSH keys page, use **Configure SSO** next to the key.

### 7.11 Other hosts and your own server

The steps are the same for GitLab, Bitbucket, Codeberg or a private server: generate a key, upload the public half, use the SSH URL. Any machine you can SSH into can host a repository:

```bash
# on the server
git init --bare /srv/git/project.git

# on your computer
git remote add origin maria@server.example.com:/srv/git/project.git
git push -u origin main
```

### 7.12 Troubleshooting SSH

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Permission denied (publickey)` | Key not offered, or not on your account | `ssh-add -l`; `ssh-add ~/.ssh/id_ed25519`; check the key is listed on GitHub |
| Works in terminal, asks for a password in Git | Remote still uses HTTPS | `git remote -v`, then `git remote set-url origin git@github.com:OWNER/REPO.git` |
| Authenticated as the wrong user | Agent offers another key first | Add `IdentitiesOnly yes` and an explicit `IdentityFile` |
| `Host key verification failed` | Stored host key does not match | Verify the new fingerprint, then `ssh-keygen -R github.com` and reconnect |
| `Bad owner or permissions on ~/.ssh/config` | File is group- or world-writable | `chmod 600 ~/.ssh/config` |
| `Connection timed out` on port 22 | Firewall | Use port 443 (7.8) |
| `ERROR: Repository not found` | No access with this account, or a typo in the URL | Check the URL and which account `ssh -T` reports |
| Passphrase requested every time | Key not in the agent | 7.3; on macOS add `UseKeychain yes` |

The most useful diagnostic is verbose mode. It shows which keys are tried and which one is accepted:

```bash
ssh -vT git@github.com
GIT_SSH_COMMAND="ssh -v" git fetch      # the same, for one Git command
```

---

## 8. GitHub and pull requests

A **pull request** (PR) asks the maintainers of a repository to merge the commits of one branch (the **head**) into another (the **base**, usually `main`). It is also the place where the change is discussed, reviewed and tested before it lands. GitLab calls the same thing a merge request.

### 8.1 The lifecycle

```text
 create branch -> commit -> push -> open PR -> CI runs + review
                                                   |
                              changes requested <--+--> approved
                                    |                      |
                         push more commits               merge
                              (PR updates)                 |
                                                     delete branch
```

A PR tracks a **branch**, not a fixed set of commits. Every push to the head branch updates the PR automatically.

### 8.2 Example A: a pull request inside one repository

You have write access to `acme/webshop` and want to add a search box.

```bash
# 1. start from an up-to-date main
git switch main
git pull

# 2. create a branch
git switch -c feature/search-box

# 3. work and commit
git add src/components/SearchBox.tsx
git commit -m "Add search box component"
git add src/pages/Home.tsx
git commit -m "Show search box on the home page"

# 4. push the branch
git push -u origin feature/search-box
```

The push output contains a link of the form `https://github.com/acme/webshop/pull/new/feature/search-box`. Then, on GitHub:

1. Open the repository. A yellow banner offers **Compare & pull request**. Click it. (Otherwise: **Pull requests → New pull request** and pick the branches.)
2. Check the selectors: **base:** `main`, **compare:** `feature/search-box`.
3. Write a title and a description (see 8.5).
4. In the right sidebar, choose **Reviewers**, **Assignees** and **Labels**.
5. Click **Create pull request**, or use the arrow next to it to **Create draft pull request** if the work is not ready for review.

Now CI checks run, and reviewers comment. When someone asks for a change:

```bash
# still on feature/search-box
git add src/components/SearchBox.tsx
git commit -m "Debounce search input"
git push                      # the PR updates by itself
```

After approval, click **Merge pull request** (8.8 explains the three merge methods), then **Delete branch**. Finally tidy up locally:

```bash
git switch main
git pull
git branch -d feature/search-box
git fetch --prune
```

### 8.3 Example B: contributing through a fork

You have no write access to `octo-org/handy-lib`. You work in your own copy, a **fork**.

1. On the project page, click **Fork**. You now own `maria/handy-lib`.
2. Clone your fork and connect the original as a second remote, conventionally called `upstream`:

```bash
git clone git@github.com:maria/handy-lib.git
cd handy-lib
git remote add upstream git@github.com:octo-org/handy-lib.git
git remote -v
# origin    git@github.com:maria/handy-lib.git     (your fork: you push here)
# upstream  git@github.com:octo-org/handy-lib.git  (the original: you fetch from here)
```

3. Branch from the latest upstream code, work, and push to **your fork**:

```bash
git fetch upstream
git switch -c fix/null-check upstream/main
# ...edit...
git commit -am "Handle null input in parse()"
git push -u origin fix/null-check
```

4. On GitHub, open your fork and click **Compare & pull request**. The form reads **base repository:** `octo-org/handy-lib`, **base:** `main` ← **head repository:** `maria/handy-lib`, **compare:** `fix/null-check`.
5. Leave **Allow edits by maintainers** ticked, so maintainers can push small fixes to your branch.

Keeping your fork current:

```bash
git fetch upstream
git switch main
git merge --ff-only upstream/main     # or: git rebase upstream/main
git push origin main
```

GitHub's **Sync fork** button and `gh repo sync maria/handy-lib` do the same on the server.

If upstream moved while your PR was open and there are conflicts:

```bash
git fetch upstream
git switch fix/null-check
git rebase upstream/main          # resolve conflicts, git add, git rebase --continue
git push --force-with-lease       # the branch history changed, so a plain push is rejected
```

### 8.4 Example C: the whole flow with the GitHub CLI

`gh` is GitHub's official command-line tool. Run `gh auth login` once.

```bash
gh repo clone acme/webshop && cd webshop
git switch -c fix/cart-total
# ...edit and commit...

# open the PR (pushes the branch if needed)
gh pr create \
  --base main \
  --title "Fix cart total rounding" \
  --body "Totals were rounded per line instead of once at the end. Closes #214." \
  --reviewer lucab --label bug

gh pr create --fill          # title and body from your commits
gh pr create --draft         # open as a draft
gh pr create --web           # finish in the browser

gh pr status                 # PRs relevant to you
gh pr list --author "@me"
gh pr view 231               # read a PR in the terminal
gh pr view 231 --web         # open it in the browser
gh pr diff 231
gh pr checks 231 --watch     # follow CI

gh pr checkout 231           # fetch someone's PR and switch to it locally
gh pr review 231 --approve
gh pr review 231 --request-changes --body "Please add a test for negative quantities."
gh pr review 231 --comment --body "Looks good overall, two small notes inline."

gh pr ready 231              # mark a draft as ready for review
gh pr merge 231 --squash --delete-branch
gh pr merge 231 --auto --squash     # merge by itself once checks and reviews pass
gh pr close 231
gh pr reopen 231
```

Without `gh`, you can still fetch any PR by number, because GitHub exposes each one as a ref:

```bash
git fetch origin pull/231/head:pr-231
git switch pr-231
```

### 8.5 Writing a good pull request

A reviewer should understand **what** changed, **why**, and **how to check it** without reading the code first.

```markdown
## What
Round the cart total once, after summing all lines.

## Why
Per-line rounding made totals differ from the invoice by up to a few cents (#214).

## How to test
1. Add three items priced 0.335 to the cart.
2. The total should read 1.01, not 1.02.

## Notes for reviewers
The `Money` helper is new; the rest is call-site changes.

Closes #214
```

Put this structure in `.github/pull_request_template.md` and GitHub pre-fills every new PR with it.

**Linking issues.** A closing keyword followed by an issue number in the PR description closes that issue when the PR merges into the default branch. The keywords are `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves`, `resolved`. Example: `Fixes #214` or, across repositories, `Fixes octo-org/handy-lib#12`.

**Habits that get PRs merged quickly:**

- One purpose per PR. Split refactoring from behaviour changes.
- Keep it small. A few hundred changed lines get a real review; a few thousand get a rubber stamp.
- Review your own diff in the **Files changed** tab before asking anyone else.
- Open a **draft** early if you want feedback on direction.
- Make sure CI is green before requesting review.

### 8.6 Reviewing a pull request

On the PR page, open the **Files changed** tab.

- Hover over a line and click the blue **+** to comment on it. Drag to select several lines.
- Choose **Start a review** to batch your comments, so the author gets one notification instead of ten.
- Click **Review changes** and pick **Comment**, **Approve** or **Request changes**.

A reviewer can propose an exact replacement with a suggestion block. The author applies it with one click, which creates a commit on the branch:

````markdown
```suggestion
const total = round(sum(lines), 2);
```
````

To test a PR on your machine: `gh pr checkout <number>`, or the `git fetch origin pull/<number>/head:<branch>` form shown above.

### 8.7 Responding to review

```bash
# option 1: add commits (simplest; reviewers see exactly what changed)
git commit -am "Address review: validate quantity"
git push

# option 2: fold fixes into the original commits (clean history; see section 9)
git commit --fixup <commit-being-fixed>
git rebase -i --autosquash main
git push --force-with-lease
```

Then reply to each thread, click **Resolve conversation** where done, and use the refresh icon next to a reviewer's name to **re-request review**. If the team squash-merges, option 1 is enough: the extra commits disappear at merge time.

**Updating a PR branch with new changes from `main`:**

```bash
git fetch origin
git merge origin/main            # keeps existing commits; nothing to force push
# or
git rebase origin/main           # linear history; needs: git push --force-with-lease
```

GitHub's **Update branch** button does the merge (or rebase) on the server when there are no conflicts. For conflicts, small ones can be fixed in the web editor (**Resolve conflicts**); do larger ones locally as above.

### 8.8 The three merge methods

The green button has a drop-down with three choices. Repository admins decide which are allowed.

| Method | What lands on `main` | History | Good for |
| --- | --- | --- | --- |
| **Create a merge commit** | All branch commits, plus a merge commit | Shows the branch as a unit; non-linear | Preserving detailed, well-crafted commits |
| **Squash and merge** | One new commit containing the whole PR | Linear, one commit per PR | Most teams; messy branch history disappears |
| **Rebase and merge** | Each branch commit, re-created on top of `main` | Linear, no merge commit | Clean commit series you want to keep individually |

```text
merge commit:     A---B---------M   main          squash:   A---B---S   main
                       \       /                  (S = C+D+E in one commit)
                        C--D--E

rebase and merge: A---B---C'--D'--E'   main       (new hashes, same changes)
```

After a squash or rebase merge, your local branch's commits are not ancestors of `main`, so `git branch -d` complains that the branch is "not fully merged". Use `git branch -D` once you have confirmed the PR merged.

### 8.9 Protecting branches

Under **Settings → Rules → Rulesets** (or the older **Settings → Branches → Branch protection rules**), a repository can require conditions before anything reaches `main`:

- Changes only through pull requests, with a minimum number of approvals.
- Passing status checks (CI) and an up-to-date branch.
- Review from **code owners**.
- Resolved conversations, signed commits, linear history.
- No force pushes and no deletion.

**CODEOWNERS** assigns reviewers by path. The last matching line wins.

```text
# .github/CODEOWNERS
*            @acme/core-team
/docs/       @acme/docs-team
*.sql        @maria
```

**Auto-merge** merges a PR by itself once all requirements are met. A **merge queue** goes further on busy repositories: it tests each PR on top of the ones ahead of it and merges them in order, so `main` never breaks from two PRs that pass alone but fail together.

### 8.10 Checks with GitHub Actions

A minimal workflow that runs tests on every PR:

```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4     # use the current major version of each action
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm test
```

The result appears as a check on the PR. Mark it as required in the ruleset to block merging on failure.

### 8.11 More pull request techniques

- **Reverting a merged PR.** The merged PR page has a **Revert** button that opens a new PR undoing it. Locally: `git revert -m 1 <merge-commit>` for a merge commit, or `git revert <commit>` for a squash commit.
- **Stacked PRs.** For a large feature, open PR 1 against `main`, PR 2 against PR 1's branch, and so on. When PR 1 merges, GitHub retargets PR 2 to `main`. `git rebase --update-refs` keeps the whole stack in step when you rewrite the bottom.
- **Changing the base.** Use **Edit** next to the PR title to pick another base branch.
- **Comparing anything.** `https://github.com/OWNER/REPO/compare/main...feature` shows the diff a PR would contain.
- **Permalinks.** Press `y` on a file page to turn the URL into one pinned to a commit, so the link keeps pointing at the same lines.
- **Draft vs ready.** Drafts cannot be merged and do not notify code owners until marked **Ready for review**.

---

## 9. Rewriting history

Rewriting replaces commits with new ones. It is how you turn "wip", "fix", "really fix" into a history worth reading.

> **The golden rule:** rewrite only commits that nobody else has built on. Your own feature branch is fair game. `main` is not.

### 9.1 Rebase

`git rebase main` takes the commits that are on your branch but not on `main`, and replays them one by one on top of `main`.

```text
before:  A---B---C---F  main        after:  A---B---C---F  main
                  \                                       \
                   D---E  feature                          D'---E'  feature
```

`D'` and `E'` contain the same changes as `D` and `E` but are new commits with new hashes.

```bash
git switch feature
git rebase main                 # replay feature on top of main
git rebase origin/main          # ...on top of the freshly fetched remote main

# when a commit conflicts, Git stops:
#   edit the files, then
git add <file>
git rebase --continue           # go on to the next commit
git rebase --skip               # drop the commit being replayed
git rebase --abort              # return to the state before the rebase
```

**`--onto`** moves a range of commits to a different base. Read `git rebase --onto <new-base> <old-base> <branch>` as "take the commits after `<old-base>` up to `<branch>` and put them on `<new-base>`".

```bash
# feature-b was branched from feature-a, but should stand on main alone
git rebase --onto main feature-a feature-b
```

Other useful flags: `--rebase-merges` keeps merge commits instead of flattening them, `--update-refs` moves any other branches that point into the rebased range, `--autostash` shelves uncommitted changes for the duration.

### 9.2 Interactive rebase

`git rebase -i` opens a to-do list of commits. You edit the list; Git executes it.

```bash
git rebase -i HEAD~4        # edit the last four commits
git rebase -i main          # edit everything on this branch since main
git rebase -i --root        # edit from the very first commit
```

```text
pick a1b2c3d Add search box component
pick d4e5f6a wip
pick 0718293 Fix typo in search box
pick b4c5d6e Add search tests
```

| Command | Short | Effect |
| --- | --- | --- |
| `pick` | `p` | Keep the commit as is |
| `reword` | `r` | Keep the changes, edit the message |
| `edit` | `e` | Stop after this commit so you can amend or split it |
| `squash` | `s` | Combine with the previous commit, merging both messages |
| `fixup` | `f` | Combine with the previous commit, discarding this message |
| `drop` | `d` | Remove the commit (deleting the line does the same) |
| `exec` | `x` | Run a shell command, for example the tests |
| `break` | `b` | Pause here; resume with `git rebase --continue` |

Reorder commits by reordering lines. The example above, cleaned up:

```text
pick a1b2c3d Add search box component
fixup d4e5f6a wip
fixup 0718293 Fix typo in search box
pick b4c5d6e Add search tests
```

**Fixup commits.** Record a fix now and let Git place it later:

```bash
git commit --fixup a1b2c3d            # creates "fixup! Add search box component"
git rebase -i --autosquash main       # the fixup line is already in the right place
```

**Splitting a commit.** Mark it `edit`, then:

```bash
git reset HEAD^             # undo the commit, keep its changes unstaged
git add -p                  # stage the first part
git commit -m "First part"
git add -A
git commit -m "Second part"
git rebase --continue
```

**Testing every commit.** `git rebase -i --exec "npm test" main` runs the tests after each commit and stops at the first failure.

### 9.3 Cherry-pick

`cherry-pick` copies the change of one commit onto your current branch as a new commit.

```bash
git cherry-pick <commit>            # copy one commit
git cherry-pick A^..B               # copy the range A through B inclusive
git cherry-pick -x <commit>         # add "(cherry picked from commit ...)" to the message
git cherry-pick --no-commit <commit>     # apply and stage, do not commit
git cherry-pick -m 1 <merge-commit>      # pick a merge, relative to its first parent
git cherry-pick --continue | --abort | --skip
```

Typical use: backport a bug fix from `main` to a release branch.

### 9.4 Squashing a branch into one commit

```bash
# with interactive rebase: mark all but the first commit as "fixup"
git rebase -i main

# or with reset
git reset --soft $(git merge-base main HEAD)
git commit -m "Add search box"

# or on the target branch
git switch main
git merge --squash feature
git commit -m "Add search box"
```

### 9.5 `git history`: targeted rewrites (experimental)

Recent Git versions ship an experimental `git history` command for single, focused edits that would otherwise need an interactive rebase. It updates every branch that descends from the rewritten commit.

```bash
git history reword <commit>     # change one commit's message          (Git 2.54+)
git history split  <commit>     # split a commit in two, choosing hunks (Git 2.54+)
git history fixup  <commit>     # apply the currently staged changes to that commit (Git 2.55+)
git history drop   <commit>     # remove a commit; descendants move onto its parent (Git 2.56+)
git history squash <range>      # fold a range of commits into one      (Git 2.98, in release candidate)
```

`fixup` is the one-step form of `git commit --fixup=<commit>` followed by `git rebase --autosquash`. Stage the correction, then name the commit it belongs to:

```bash
git add src/cart.ts
git history fixup a1b2c3d              # a1b2c3d now contains the staged change
git history fixup a1b2c3d --dry-run    # show what would be rewritten, change nothing
```

Options shared by the subcommands: `--dry-run` previews the result, and `--update-refs=head` rewrites only the current branch instead of every branch that contains the commit (the default is `branches`). `fixup` also accepts `--reedit-message` to edit the target's message, and `--empty=(drop|keep|abort)` to decide what happens to commits that become empty.

Limits to know:

- It does not replay merge commits; use `git rebase --rebase-merges` for those histories.
- It aborts instead of stopping for conflict resolution. Nothing is changed when that happens.
- It does not run hooks.
- `drop` cannot remove the root commit or a merge commit.
- The command is marked experimental and its interface may still change, so keep `git rebase -i` in your toolbox.

### 9.6 Force pushing safely

After rewriting commits that you had already pushed, a normal push is rejected. You need to overwrite the remote branch.

```bash
git push --force-with-lease                       # overwrite only if the remote is where you last saw it
git push --force-with-lease --force-if-includes   # ...and you have actually integrated what you saw
```

Never use plain `--force` on a branch others might push to: it silently deletes their commits. `--force-with-lease` fails instead if someone pushed in the meantime.

If a colleague force-pushed a branch you have checked out, and you have no local work on it: `git fetch && git reset --hard origin/<branch>`. If you do have local work: `git pull --rebase`.

### 9.7 Removing a file from the entire history

When a secret or a huge file was committed long ago, deleting it in a new commit is not enough; it is still in every old commit. The recommended tool is **git-filter-repo** (a separate install: `pip install git-filter-repo` or your package manager).

```bash
git clone --mirror git@github.com:OWNER/REPO.git      # work on a fresh mirror clone
cd REPO.git
git filter-repo --invert-paths --path config/secrets.yml       # delete a file everywhere
git filter-repo --strip-blobs-bigger-than 50M                  # delete all large blobs
git filter-repo --replace-text ../replacements.txt             # scrub strings
git push --force --mirror
```

Consequences: every commit after the first affected one gets a new hash, everyone must re-clone, and open PRs break. **If the file held a secret, revoke and rotate the secret first.** It was public from the moment it was pushed, and rewritten history does not change that. The older `git filter-branch` is slow and error-prone; the Git project itself advises against it.

---

## 10. Stashing

A stash shelves uncommitted changes so you can switch context with a clean working tree.

```bash
git stash                          # shelve tracked changes (staged and unstaged)
git stash push -m "half-done form validation"
git stash -u                       # include untracked files
git stash -a                       # include ignored files too
git stash push -p                  # choose hunks to stash
git stash push -- src/form.ts      # stash only some paths
git stash --staged                 # stash only what is staged

git stash list                     # stash@{0}: On feature: half-done form validation
git stash show -p stash@{0}        # view the diff
git stash apply                    # re-apply the newest stash, keep it in the list
git stash pop                      # re-apply and remove it
git stash pop stash@{2}            # a specific one
git stash drop stash@{0}           # delete one
git stash clear                    # delete all
git stash branch new-branch        # create a branch from a stash and apply it there
```

Notes:

- `pop` keeps the stash if applying it conflicts. Resolve, then `git stash drop`.
- Stashes are local and are never pushed.
- For anything that will sit longer than an hour, a work-in-progress commit on a branch is safer: `git commit -am "WIP"`, later `git reset HEAD~1`.
- A dropped stash can often be found again with `git fsck --unreachable | grep commit`.

---

## 11. Tags and releases

A tag marks a specific commit, usually a release.

| Type | Created with | Stores |
| --- | --- | --- |
| Lightweight | `git tag v1.0.0` | Only a name pointing at a commit |
| Annotated | `git tag -a v1.0.0 -m "..."` | A full object: tagger, date, message, optional signature |

Use annotated tags for releases.

```bash
git tag                               # list
git tag -l "v1.*"                     # list matching a pattern
git tag -a v1.2.0 -m "Release 1.2.0"  # tag the current commit
git tag -a v1.1.1 9fceb02 -m "Hotfix" # tag an older commit
git tag -s v1.2.0 -m "Release 1.2.0"  # signed tag
git show v1.2.0                       # tag details and the commit

git push origin v1.2.0                # push one tag
git push --tags                       # push all tags
git push --follow-tags                # push commits and the annotated tags that point at them

git tag -d v1.2.0                     # delete locally
git push origin --delete v1.2.0       # delete on the server

git switch --detach v1.2.0            # look at the code of a release
git describe --tags                   # e.g. v1.2.0-14-g2414721: 14 commits after v1.2.0
```

Tags are not pushed by `git push` unless you ask. Moving a published tag confuses everyone who already fetched it; publish a new version number instead.

**Semantic versioning** is the usual naming scheme: `MAJOR.MINOR.PATCH`. Increase MAJOR for incompatible changes, MINOR for new backwards-compatible features, PATCH for fixes.

**GitHub Releases** attach notes and downloadable files to a tag:

```bash
gh release create v1.2.0 --generate-notes
gh release create v1.2.0 dist/app.zip --title "1.2.0" --notes "Bug fixes"
```

`git archive` exports a snapshot without the `.git` directory:

```bash
git archive --format=zip --output=app-1.2.0.zip v1.2.0
git archive --format=tar.gz --prefix=app-1.2.0/ v1.2.0 > app-1.2.0.tar.gz
```

---

## 12. Inspecting history and debugging

### 12.1 Naming commits: revision syntax

| Expression | Meaning |
| --- | --- |
| `HEAD` | The commit you are on |
| `HEAD~1`, `HEAD~3` | First parent, three generations back along first parents |
| `HEAD^`, `HEAD^2` | First parent; second parent (of a merge) |
| `main`, `origin/main`, `v1.2.0`, `9fceb02` | A branch, a remote-tracking branch, a tag, a short hash |
| `@{u}` or `@{upstream}` | The upstream of the current branch |
| `@{-1}` | The branch you were on before |
| `HEAD@{2}` | Where `HEAD` was two moves ago (reflog) |
| `main@{yesterday}`, `main@{2.weeks.ago}` | Where `main` pointed at that time, on this machine |
| `:/fix login` | The newest commit whose message matches |
| `<commit>:<path>` | A file in a commit, e.g. `HEAD~2:README.md` |
| `<commit>^{tree}` | The tree object of a commit |

Ranges:

| Expression | Meaning |
| --- | --- |
| `A..B` | Commits reachable from B but not from A ("what B has that A lacks") |
| `A...B` | Commits reachable from either but not both (symmetric difference) |
| `^A B` | Same as `A..B` |
| `B --not A C` | Reachable from B, excluding anything reachable from A or C |

```bash
git log main..feature            # commits on feature not yet on main
git log origin/main..HEAD        # what you would push
git log HEAD..origin/main        # what you would pull
git log --left-right --oneline main...feature    # both sides, marked < and >
```

In `git diff`, the dots mean something different: `git diff A..B` compares the two tips, and `git diff A...B` compares B with the common ancestor of A and B.

### 12.2 Filtering and formatting the log

```bash
git log --author="Maria"
git log --since="2 weeks ago" --until="2026-11-30"
git log --grep="rounding" -i             # search commit messages
git log -S "calculateTotal"              # commits that added or removed this string ("pickaxe")
git log -G "timeout\s*=\s*\d+"           # commits whose diff matches a regex
git log -L 15,40:src/cart.ts             # history of a line range
git log -L :calculateTotal:src/cart.ts   # history of one function
git log --follow -- src/cart.ts          # follow a file across renames
git log --merges                         # merge commits only
git log --no-merges
git log --first-parent main              # only the mainline, hiding merged branch detail
git log --diff-filter=D --name-only      # commits that deleted files
git log --all -- path/to/deleted-file    # find where a file was removed

git log --pretty=format:"%h %ad %an %s" --date=short
git shortlog -sn                         # commit counts per author
git rev-list --count HEAD                # number of commits
```

Common format placeholders: `%h` short hash, `%H` full hash, `%an` author name, `%ae` author email, `%ad` author date, `%ar` relative date, `%s` subject, `%b` body, `%d` ref names.

### 12.3 Blame

`git blame` shows who last changed each line and in which commit.

```bash
git blame src/cart.ts
git blame -L 20,45 src/cart.ts         # a line range
git blame -w src/cart.ts               # ignore whitespace changes
git blame -C -C src/cart.ts            # detect lines moved or copied from other files
git blame --ignore-rev <commit> src/cart.ts     # skip a formatting commit
```

List bulk-formatting commits in a `.git-blame-ignore-revs` file and run `git config blame.ignoreRevsFile .git-blame-ignore-revs`. GitHub's blame view reads the same file.

### 12.4 Bisect: find the commit that broke something

`bisect` does a binary search through history. With 1,000 candidate commits it needs about 10 tests.

```bash
git bisect start
git bisect bad                 # the current commit is broken
git bisect good v1.4.0         # this older version worked
# Git checks out a commit halfway between. Test it, then say:
git bisect good                # or: git bisect bad
# ...repeat until Git prints "<hash> is the first bad commit"
git bisect reset               # return to where you started
```

Automate it with any command that exits 0 for good and non-zero for bad:

```bash
git bisect start HEAD v1.4.0
git bisect run npm test
git bisect reset
```

`git bisect skip` passes over a commit that cannot be tested, for example one that does not build.

### 12.5 Searching code

```bash
git grep "TODO"                    # search tracked files in the working tree
git grep -n "calculateTotal"       # with line numbers
git grep -c "console.log"          # match counts per file
git grep "apiKey" v1.2.0           # search a past version
git grep -e "foo" --and -e "bar"   # lines that contain both
```

### 12.6 Comparing and patching

```bash
git merge-base main feature           # the common ancestor of two branches
git range-diff main feature@{1} feature     # compare a branch before and after a rebase
git difftool main feature             # open diffs in a visual tool

git format-patch -3                   # write the last three commits as .patch files
git am 0001-fix.patch                 # apply a patch file as a commit, keeping author and message
git diff > changes.patch              # plain diff
git apply changes.patch               # apply a plain diff to the working tree
git apply --check changes.patch       # test whether it would apply
```

`format-patch` and `am` are the email-based workflow that Git itself and the Linux kernel use instead of pull requests.

### 12.7 Tracing what Git is doing

```bash
GIT_TRACE=1 git status                 # trace commands Git runs internally
GIT_CURL_VERBOSE=1 git fetch           # HTTP details
GIT_SSH_COMMAND="ssh -v" git fetch     # SSH details
git rev-parse --show-toplevel          # root directory of the repository
git rev-parse --abbrev-ref HEAD        # current branch name
```

---

## 13. Advanced tools

### 13.1 Worktrees: several branches checked out at once

A worktree is an extra working directory attached to the same repository. You can fix a bug on `main` in one folder while a long build runs on your feature branch in another, with no stashing.

```bash
git worktree add ../webshop-hotfix -b hotfix/crash main    # new folder, new branch from main
git worktree add ../webshop-review feature/search-box      # existing branch
git worktree list
git worktree remove ../webshop-hotfix
git worktree prune                                         # clean up records of deleted folders
```

All worktrees share commits, branches and stashes. One branch can be checked out in only one worktree at a time.

### 13.2 Submodules: a repository inside a repository

A submodule pins another repository at an exact commit inside a subdirectory. The parent repository stores only the URL (in `.gitmodules`) and the commit hash.

```bash
git submodule add git@github.com:acme/ui-kit.git vendor/ui-kit
git commit -m "Add ui-kit submodule"

git clone --recurse-submodules <url>            # clone with submodules
git submodule update --init --recursive         # after a plain clone, or after pulling

git submodule update --remote vendor/ui-kit     # move the submodule to its latest upstream commit
git add vendor/ui-kit
git commit -m "Update ui-kit"

git config --global submodule.recurse true      # make pull, switch etc. update submodules too
git submodule foreach 'git status -sb'          # run a command in each submodule
```

To remove one: `git submodule deinit vendor/ui-kit`, then `git rm vendor/ui-kit` and commit.

Things that trip people up: a submodule checks out in detached HEAD, so create a branch before committing inside it. Push the submodule's commits before pushing the parent, or colleagues get a pointer to a commit that does not exist on the server (`git push --recurse-submodules=on-demand` handles this).

### 13.3 Subtree: vendoring another repository's files

`git subtree` copies another project's files into a subdirectory of your repository and can merge later updates. Collaborators need no special commands, because the files are ordinary files.

```bash
git subtree add  --prefix=vendor/ui-kit git@github.com:acme/ui-kit.git main --squash
git subtree pull --prefix=vendor/ui-kit git@github.com:acme/ui-kit.git main --squash
git subtree push --prefix=vendor/ui-kit git@github.com:acme/ui-kit.git my-fix
```

| | Submodule | Subtree |
| --- | --- | --- |
| What the parent stores | A pointer (URL and commit) | The actual files |
| Clone needs extra steps | Yes | No |
| Repository size | Small | Grows with the vendored code |
| Contributing changes back | Natural | Possible, more awkward |

### 13.4 Large repositories: shallow, partial and sparse

```bash
# shallow clone: limited history
git clone --depth 1 <url>
git fetch --deepen 50              # get 50 more commits
git fetch --unshallow              # get the full history

# single branch
git clone --single-branch --branch main <url>

# partial clone: full history, file contents downloaded on demand
git clone --filter=blob:none <url>     # "blobless": recommended for development
git clone --filter=tree:0 <url>        # "treeless": smaller still, best for CI

# sparse checkout: only some directories appear in the working tree
git clone --filter=blob:none --sparse <url>
cd repo
git sparse-checkout set services/billing libs/common
git sparse-checkout add docs
git sparse-checkout list
git sparse-checkout disable
```

Shallow clones suit CI builds that are thrown away. For daily work on a big repository, a blobless partial clone is the better trade-off: `log` and `blame` still work, and Git fetches file contents as you need them.

Speed-ups for very large repositories:

```bash
git maintenance start                         # schedule background optimisation
git config core.fsmonitor true                # file-system watcher makes status fast
git config core.untrackedCache true
git config fetch.writeCommitGraph true        # faster log --graph and merge-base
scalar clone <url>                            # applies all of the above at clone time
```

### 13.5 Git LFS: large binary files

Git stores every version of every file forever, which works badly for videos, design files and datasets. **Git LFS** (a separate install) replaces such files with small pointer files and keeps the real content on a dedicated server.

```bash
git lfs install                       # once per machine
git lfs track "*.psd" "*.mp4"         # writes patterns to .gitattributes
git add .gitattributes
git add design/mockup.psd
git commit -m "Add mockup"
git push

git lfs ls-files                      # files managed by LFS
git lfs migrate import --include="*.psd"     # convert files already in history (rewrites history)
```

GitHub rejects ordinary files larger than 100 MB, and LFS storage is metered.

### 13.6 Hooks: run scripts on Git events

Hooks are executable scripts in `.git/hooks/`. A hook that exits non-zero aborts the operation.

| Hook | Runs | Typical use |
| --- | --- | --- |
| `pre-commit` | Before a commit is created | Linting, formatting, secret scanning |
| `prepare-commit-msg` | Before the message editor opens | Insert a template or ticket number |
| `commit-msg` | After the message is written | Enforce message format |
| `post-commit` | After a commit | Notifications |
| `pre-rebase` | Before a rebase | Block rebasing protected branches |
| `post-checkout`, `post-merge` | After switching or merging | Reinstall dependencies |
| `pre-push` | Before a push | Run tests |
| `pre-receive`, `update`, `post-receive` | On the server | Enforce policy, trigger deployments |

```bash
#!/bin/sh
# .git/hooks/pre-commit  (make it executable: chmod +x .git/hooks/pre-commit)
if git diff --cached --name-only | grep -q '\.env$'; then
  echo "Refusing to commit a .env file." >&2
  exit 1
fi
npm run lint --silent
```

`.git/hooks` is not versioned. To share hooks, commit them to a folder and point Git at it:

```bash
git config core.hooksPath .githooks
```

Since Git 2.54 hooks can also be declared in configuration, several per event:

```ini
[hook "lint"]
    event = pre-commit
    command = npm run lint --silent
```

`git hook list pre-commit` shows what will run. Tools such as pre-commit, Husky and Lefthook manage hooks for a whole team. Skip client hooks once with `git commit --no-verify`; because of that escape hatch, enforce real rules in CI or on the server.

### 13.7 Rerere: reuse recorded resolutions

With `rerere.enabled` set, Git remembers how you resolved each conflict and applies the same resolution when the identical conflict appears again. This saves real time when you rebase a long-lived branch repeatedly.

```bash
git config --global rerere.enabled true
git rerere status          # files with recorded resolutions in the current conflict
git rerere diff
git rerere forget <path>   # discard a resolution you got wrong
```

### 13.8 Bundles, notes and other utilities

```bash
# bundle: a whole repository (or a range) in one file, for offline transfer
git bundle create repo.bundle --all
git clone repo.bundle my-copy
git bundle create update.bundle v1.2.0..main      # incremental

# notes: attach text to a commit without changing its hash
git notes add -m "Deployed to production 2026-12-01" <commit>
git log --show-notes

# .mailmap: unify names and emails in log and shortlog output
#   Maria Rossi <maria@example.com> <mrossi@old-company.com>

# housekeeping
git gc                          # compress and clean up
git fsck                        # verify the integrity of the object database
git count-objects -vH           # disk usage
git prune                       # delete unreachable objects (gc does this for you)
```

### 13.9 `.gitattributes`

`.gitattributes` assigns settings to paths. It is committed, so everyone gets the same behaviour.

```gitattributes
# Comments must be on their own line.

# normalise line endings for files Git detects as text
*            text=auto

# always LF, even on Windows; always CRLF for batch files
*.sh         text eol=lf
*.bat        text eol=crlf

# never diff or merge as text
*.png        binary

# written by: git lfs track "*.psd"
*.psd        filter=lfs diff=lfs merge=lfs -text

# hide noisy diffs
package-lock.json  -diff

# keep lines from both sides on conflict
CHANGELOG.md merge=union

# leave out of git archive
docs/        export-ignore

# better hunk headers
*.md         diff=markdown
```

After adding line-ending rules to an existing project, run `git add --renormalize .` and commit once.

### 13.10 Pathspecs

Many commands accept patterns that select files.

```bash
git add '*.ts'                           # quoted, so Git expands the pattern at every depth
git diff -- src/ ':!src/generated/'      # everything in src except one directory
git log -- ':(icase)readme*'             # case-insensitive
git grep TODO -- ':(glob)src/**/*.ts'
```

The `--` separates revisions from paths and removes ambiguity when a file and a branch share a name.

### 13.11 Safety and trust settings

```bash
git config --global --add safe.directory /srv/shared/repo   # trust a repo owned by another user
git config --global transfer.fsckObjects true               # verify objects on fetch and push
git config --global protocol.file.allow user                # restrict local-file transport
```

Never run Git commands inside a repository obtained from an untrusted archive without looking first: its `.git/config` and hooks can execute programs.

---

## 14. Git internals

Understanding the storage model makes every command above predictable.

### 14.1 Inside `.git`

| Path | Contents |
| --- | --- |
| `HEAD` | The current branch, e.g. `ref: refs/heads/main`, or a hash when detached |
| `config` | Repository-level configuration |
| `objects/` | The object database: every blob, tree, commit and tag |
| `refs/heads/` | Local branches, one file per branch |
| `refs/remotes/` | Remote-tracking branches |
| `refs/tags/` | Tags |
| `packed-refs` | Many refs packed into one file |
| `index` | The staging area, in binary form |
| `logs/` | The reflogs |
| `hooks/` | Hook scripts |
| `info/exclude` | Personal ignore rules |
| `ORIG_HEAD`, `MERGE_HEAD`, `FETCH_HEAD` | Bookmarks left by reset/rebase, merge and fetch |

### 14.2 The four object types

| Object | Stores | Points to |
| --- | --- | --- |
| **Blob** | The bytes of one file. No name, no permissions. | Nothing |
| **Tree** | One directory: a list of names, modes and hashes | Blobs and other trees |
| **Commit** | Author, committer, dates, message | One tree and zero or more parent commits |
| **Tag** (annotated) | Tagger, date, message, signature | Usually a commit |

```text
commit 9fceb02  -->  tree 7a3f1c2  -->  blob 5d2e8a1   README.md
   |                      |
   | parent               +---------->  tree c41b90e   src/  -->  blob e83c516  cart.ts
   v
commit 4b825dc  -->  ...
```

Two files with identical content share one blob, which is how Git gets deduplication for free.

### 14.3 Looking at objects

```bash
git cat-file -t HEAD                 # type of an object: commit
git cat-file -p HEAD                 # pretty-print: tree, parent, author, committer, message
git cat-file -p HEAD^{tree}          # the root directory listing
git cat-file -p <blob-hash>          # the contents of a file
git ls-tree -r HEAD                  # every file in a commit, recursively
git ls-files --stage                 # what is in the index
git rev-parse HEAD                   # resolve any name to a full hash
git show-ref                         # every ref and its hash
```

### 14.4 Building a commit by hand

The everyday commands are **porcelain**. Underneath are **plumbing** commands that each do one small thing.

```bash
echo 'hello' | git hash-object -w --stdin
# ce013625030ba8dba906f756967f9e9ca394464a        <- a blob was written

git update-index --add --cacheinfo 100644 ce013625030ba8dba906f756967f9e9ca394464a hello.txt
git write-tree                                    # index -> tree object; prints the tree hash
git commit-tree <tree-hash> -m "Handmade commit"  # tree -> commit object; prints the commit hash
git update-ref refs/heads/handmade <commit-hash>  # point a branch at it
```

That is all `git add` and `git commit` do: write blobs, write a tree from the index, write a commit, move a ref.

### 14.5 Refs

A ref is a name for a hash. `refs/heads/main` is the branch `main`; `refs/tags/v1.0.0` is a tag; `refs/remotes/origin/main` is a remote-tracking branch. `HEAD` is a symbolic ref that normally names a branch.

Historically each ref is a small file, with older ones collected in `packed-refs`. The newer **reftable** format stores all refs in compact binary tables, which is faster for repositories with many branches and is planned to become the default in Git 3.0. The `git refs` command gathers the low-level ref operations (create, update, delete, list, verify) in one place.

### 14.6 Packfiles and garbage collection

New objects are written one per file, compressed ("loose objects"). `git gc`, which runs automatically, combines them into **packfiles** in `.git/objects/pack/`. Inside a pack, similar objects are stored as deltas against each other. So Git presents snapshots to you while storing compact differences on disk.

Objects that no ref or reflog entry can reach are **unreachable**. Garbage collection deletes them after a grace period (two weeks by default once they leave the reflog). This is why "deleted" commits remain recoverable for a while.

### 14.7 How merges find their answer

A three-way merge compares each side with the **merge base**, the best common ancestor. For each region of each file: if only one side changed it, that side wins; if both made the same change, it is taken once; if both changed it differently, that is a conflict. The default strategy, `ort`, also detects renames. Other strategies: `-s ours` (record a merge but keep our tree exactly) and `-s octopus` (merge more than two branches at once).

---

## 15. Team workflows and conventions

### 15.1 Branching models

| Model | How it works | Suits |
| --- | --- | --- |
| **GitHub flow** | `main` is always deployable. Short-lived feature branches, a PR each, merge, deploy. | Web apps and services with continuous delivery |
| **Trunk-based development** | Everyone integrates into `main` at least daily, with very short branches or none. Unfinished work hides behind feature flags. | Teams with strong automated testing |
| **Git flow** | Long-lived `main` and `develop`, plus `feature/*`, `release/*` and `hotfix/*` branches. | Software with scheduled, versioned releases |
| **Release branches** | Trunk-based, plus a `release/1.4` branch per supported version. Fixes are cherry-picked onto it. | Products that support several versions at once |
| **Forking workflow** | Contributors push to their own forks and open PRs. | Open source |

Start with GitHub flow. Add structure only when a concrete problem requires it.

### 15.2 Branch names

Use short, lowercase, hyphenated names with a type prefix: `feature/search-box`, `fix/cart-rounding`, `docs/api-auth`, `chore/update-deps`. Include a ticket number if you use a tracker: `fix/214-cart-rounding`.

### 15.3 Commit messages

```text
Round cart total once after summing lines

Totals were rounded per line, so a cart of three items at 0.335
showed 1.02 while the invoice said 1.01. Sum first, then round.

Fixes #214
```

- Subject: about 50 characters, imperative mood ("Add", "Fix", not "Added", "Fixes"), no full stop.
- Blank line, then a body wrapped at about 72 characters.
- The body explains **why**; the diff already shows what.
- Trailers go at the end: `Fixes #214`, `Co-authored-by: Name <email>`, `Signed-off-by: Name <email>` (added by `git commit -s`).

**Conventional Commits** is a widely used format that tools can parse to produce changelogs and version numbers:

```text
<type>(<optional scope>): <description>

feat(cart): add coupon field
fix(api): return 404 for unknown order
docs: explain SSH setup
refactor!: drop support for Node 18        <- "!" marks a breaking change
```

Common types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

### 15.4 Good habits

- **Commit small and often.** One logical change per commit. A commit should build and pass tests on its own, which keeps `bisect` and `revert` useful.
- **Pull before you start, push when you stop.**
- **Never commit secrets.** Use environment variables and a secrets manager; add `.env` to `.gitignore`; enable secret scanning and push protection on GitHub.
- **Do not commit generated files** (build output, dependencies), with lock files as the deliberate exception: commit those.
- **Review your own diff** (`git diff --staged`) before every commit.
- **Do not rewrite shared history.**
- **Delete merged branches.**
- **Tag releases.**

---

## 16. Recovery recipes

**I committed on `main` instead of a new branch (not pushed).**

```bash
git branch feature/my-work        # keep the commits under a new name
git reset --hard origin/main      # put main back
git switch feature/my-work
```

**I committed on the wrong branch.**

```bash
git switch right-branch
git cherry-pick <commit>
git switch wrong-branch
git reset --hard HEAD~1
```

**Undo the last commit but keep my changes.** `git reset --soft HEAD~1`

**Fix the last commit message.** `git commit --amend` (then `git push --force-with-lease` if it was already pushed to your own branch).

**Undo a commit that is already on a shared branch.** `git revert <commit>` and push.

**I ran `git reset --hard` and lost commits.**

```bash
git reflog                         # find the hash from before the reset
git reset --hard <hash>
```

**I deleted a branch.**

```bash
git reflog                         # find its last commit
git branch recovered <hash>
```

**A rebase went wrong.** During it: `git rebase --abort`. After it: `git reset --hard ORIG_HEAD`, or pick the pre-rebase entry from `git reflog`.

**Undo a merge.** Not pushed: `git reset --hard ORIG_HEAD`. Pushed: `git revert -m 1 <merge-commit>`.

**Discard every local change and match the server.**

```bash
git fetch origin
git reset --hard origin/main
git clean -fd
```

**Remove a file from the last commit, keep it on disk.**

```bash
git rm --cached secret.txt
git commit --amend --no-edit
```

**I committed a secret.** Rotate the secret immediately. Then, if it is only in unpushed commits, amend or rebase it out; if it was pushed, see [9.7](#97-removing-a-file-from-the-entire-history).

**Wrong name or email on my commits.**

```bash
git commit --amend --reset-author --no-edit               # last commit
git rebase -r <base> --exec "git commit --amend --reset-author --no-edit"   # several
```

**I made commits in detached HEAD.** `git switch -c keep-this` before leaving. If you already left: `git reflog`, then `git branch keep-this <hash>`.

**`.gitignore` does not ignore a file.** It is already tracked: `git rm --cached <file>`, commit.

**`fatal: refusing to merge unrelated histories`.** The two repositories share no commit, typically a fresh local `git init` and a GitHub repository created with a README. If you really want to join them: `git pull origin main --allow-unrelated-histories`.

**`fatal: not a git repository`.** You are outside any repository. `cd` into the project, or `git init`.

**`error: Your local changes would be overwritten`.** Commit them, stash them (`git stash`), or discard them (`git restore .`), then retry.

**Rename `master` to `main` everywhere.**

```bash
git branch -m master main
git push -u origin main
# on GitHub: Settings -> General -> Default branch -> main
git push origin --delete master
```

Collaborators then run:

```bash
git branch -m master main
git fetch origin
git branch -u origin/main main
git remote set-head origin -a
```

**A push is rejected because a file exceeds 100 MB.** Remove it from the commits (`git rebase -i`, or `git filter-repo` for old history) and track that file type with Git LFS.

**Every line shows as changed.** Line endings. Add a `.gitattributes` with `* text=auto`, run `git add --renormalize .`, commit.

**Find which commit deleted a file, and bring it back.**

```bash
git log --diff-filter=D --oneline -- path/to/file
git restore --source=<that-commit>~1 path/to/file
```

---

## 17. Cheat sheet

| Task | Command |
| --- | --- |
| **Setup** | |
| Identity | `git config --global user.name "N"` · `git config --global user.email "E"` |
| New repository | `git init` |
| Copy a repository | `git clone <url>` |
| **Daily work** | |
| What changed | `git status -sb` · `git diff` · `git diff --staged` |
| Stage | `git add <path>` · `git add -p` · `git add -A` |
| Commit | `git commit -m "Message"` |
| History | `git log --oneline --graph --decorate --all` |
| **Branches** | |
| Create and switch | `git switch -c <name>` |
| Switch | `git switch <name>` · `git switch -` |
| List | `git branch -vv` |
| Merge | `git merge <branch>` |
| Delete | `git branch -d <name>` · `git push origin --delete <name>` |
| **Remotes** | |
| Download | `git fetch --prune` |
| Download and integrate | `git pull --rebase` |
| Upload | `git push` · `git push -u origin <branch>` |
| **Undo** | |
| Discard edits to a file | `git restore <file>` |
| Unstage | `git restore --staged <file>` |
| Redo last commit | `git commit --amend` |
| Undo last commit, keep changes | `git reset --soft HEAD~1` |
| Undo a published commit | `git revert <commit>` |
| Find lost work | `git reflog` |
| **Rewrite** | |
| Tidy the last n commits | `git rebase -i HEAD~n` |
| Replay on updated main | `git rebase origin/main` |
| Copy a commit | `git cherry-pick <commit>` |
| Push rewritten branch | `git push --force-with-lease` |
| **Shelve** | |
| Stash and restore | `git stash -u` · `git stash pop` |
| **Releases** | |
| Tag and publish | `git tag -a v1.0.0 -m "1.0.0"` · `git push origin v1.0.0` |
| **Investigate** | |
| Who changed this line | `git blame -L 10,20 <file>` |
| When did this string appear | `git log -S "text"` |
| Which commit broke it | `git bisect start` · `git bisect bad` · `git bisect good <ref>` |
| **SSH** | |
| New key | `ssh-keygen -t ed25519 -C "email"` |
| Load key | `ssh-add ~/.ssh/id_ed25519` |
| Test | `ssh -T git@github.com` |
| Use SSH for a clone | `git remote set-url origin git@github.com:OWNER/REPO.git` |
| **Pull requests (gh)** | |
| Open | `gh pr create --fill` |
| Check out | `gh pr checkout <number>` |
| Review | `gh pr review <number> --approve` |
| Merge | `gh pr merge <number> --squash --delete-branch` |

---

## 18. Version notes and the road to Git 3.0

Everything in this guide works on any Git released in the last few years, with these exceptions: `git history` needs 2.54 or newer (each subcommand as marked in [9.5](#95-git-history-targeted-rewrites-experimental)), and configuration-based hooks need 2.54.

Where Git stands in December 2026:

- **Git 2.56** (released 28 September 2026) is the current stable version.
- **Git 2.98** is next, scheduled for December 2026 and in release-candidate testing since 30 November. The jump in numbering is deliberate, to signal that a major version is near. Its release candidate adds `git history squash`.
- **Git 2.99 and Git 3.0** are planned to ship together in spring 2027. Git 2.99 is intended as a long-term-support release; 3.0 is the same code with the breaking changes switched on.

Planned changes in Git 3.0 that you may notice:

| Change | What it means for you |
| --- | --- |
| SHA-256 becomes the default hash for **new** repositories | Hashes in new repositories are 64 characters long. Existing SHA-1 repositories keep working. Check that your hosting platform and tools support SHA-256 before creating repositories with it. |
| reftable becomes the default ref storage | Faster with many branches. Tools that read files under `.git/refs/` directly need updating; use `git` commands instead. |
| `main` becomes the default initial branch name | `git init` no longer creates `master`. Setting `init.defaultBranch` already gives you this. |
| Rust is required to build Git | Only matters if you compile Git yourself. |

Check your version with `git --version`, and read `git help -g` or the release notes after upgrading.

---

## 19. Sources and further reading

Sources used for the time-sensitive parts of this guide (retrieved December 2026):

- [GitHub Docs: Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
- [Git manual: git-history](https://git-scm.com/docs/git-history) (subcommands, options and limitations)
- [GitLab Blog: What's new in Git 2.55.0](https://about.gitlab.com/blog/whats-new-in-git-2-55-0/) (`git history fixup`)
- [GitHub Blog: Highlights from Git 2.54](https://github.blog/2026/04/23/highlights-from-git-2-54) (`git history`, config-based hooks)
- [GitHub Blog: Highlights from Git 2.56](https://github.blog/2026-09-28-highlights-from-git-2-56/) (`git history drop`, `git refs`)
- [GitLab Blog: What's new in Git 2.56.0](https://about.gitlab.com/blog/whats-new-in-git-2-56-0/) (Git 3.0 schedule and planned changes)
- [Phoronix: Git 2.98-rc0 released](https://phoronix.com/news/Git-2.98-rc0) (`git history squash`)
- [LWN: Looking forward to Git 2.56 and 3.0](https://lwn.net/Articles/1094575/)

Further reading:

- **Pro Git** by Scott Chacon and Ben Straub, free at git-scm.com/book. The standard reference.
- **Official manual pages:** git-scm.com/docs, or `git help <command>`.
- **GitHub Docs:** docs.github.com, for pull requests, rulesets, Actions and SSH.
- **GitHub CLI manual:** cli.github.com/manual.
- **Conventional Commits:** conventionalcommits.org. **Semantic Versioning:** semver.org.
