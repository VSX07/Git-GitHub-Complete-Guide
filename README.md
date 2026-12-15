# Git & GitHub – Complete Guide

A complete beginner-to-advanced guide to learning Git and GitHub, including concepts, commands, examples, and practical workflows.

---

## 1. Introduction to Git

### What is Git?

Git is a **Version Control System (VCS)** used to track changes in source code and other files during software development.

It allows developers to:
- Track changes made to files.
- Maintain different versions of a project.
- Restore previous versions when needed.
- Work on different features independently using branches.
- Collaborate with other developers.

**Example:**

Suppose you are developing a web application. You complete the login functionality today and the registration functionality tomorrow.

Git helps you maintain a history of these changes so that you can track what was added, modified, or deleted.

### What is a Version Control System (VCS)?

A Version Control System is a tool that manages changes made to files over time.

It helps developers maintain different versions of their projects and track the history of modifications.

---

## 2. Introduction to GitHub

### What is GitHub?

GitHub is a cloud-based platform that hosts Git repositories and provides tools for collaboration and software development.

It allows developers to store their code online, collaborate with other developers, review code, and manage projects.

### Why do we use GitHub?

- To store code in remote repositories.
- To collaborate with other developers.
- To share projects publicly or privately.
- To manage project versions.
- To review code using Pull Requests.
- To report bugs and manage tasks using Issues.

---

## 4. Installing Git on macOS

There are multiple ways to install Git on macOS.

### Method 1: Using Xcode Command Line Tools

Open your Mac Terminal and execute:

```bash
xcode-select --install
```

A pop-up window will appear. Follow the installation instructions.

This installs Apple's Command Line Developer Tools, which include Git.

### Method 2: Using Homebrew

If Homebrew is already installed, execute:

```bash
brew install git
```

If Homebrew is not installed, visit:

https://brew.sh/

Follow the official installation instructions.

### Verify Git Installation

After installation, check the Git version:

```bash
git --version
```

Example output:

```bash
git version 2.x.x
```

The version number may vary depending on your installation.

---

## 5. Configuring Git

After installing Git, configure your username and email address.

Git uses this information to identify the author of commits.

### Set Username

```bash
git config --global user.name "Your Name"
```

Example:

```bash
git config --global user.name "Vivek Singh"
```

### Set Email Address

```bash
git config --global user.email "your-email@example.com"
```

Use the email address associated with your GitHub account if you want your commits to be associated with that account.

### Check Configured Username

```bash
git config user.name
```

### Check Configured Email

```bash
git config user.email
```

---
---

# 13. Working with GitHub Repositories

There are two common ways to work with Git and GitHub:

1. Clone an existing GitHub repository to your local machine.
2. Create a local project and upload it to GitHub.

Let's understand both workflows step by step.

---

# 14. Workflow 1: GitHub to Local (Cloning a Repository)

## What is Git Clone?

`git clone` is a Git command used to create a local copy of an existing remote repository.

It downloads the project files, commit history, branches, and repository configuration to your local machine.

### Step 1: Copy the GitHub Repository URL

1. Open GitHub.
2. Navigate to the repository you want to clone.
3. Click on the **Code** button.
4. Select HTTPS.
5. Copy the repository URL.

Example:

```text
https://github.com/username/project.git
```

### Step 2: Navigate to the Desired Location

Open your terminal and navigate to the directory where you want to save the project.

```bash
cd ~/Desktop
```

**Description:** Moves the terminal to the Desktop directory.

Useful navigation commands:

| Command | Description |
|---|---|
| `pwd` | Displays the current directory path. |
| `ls` | Lists files and folders. |
| `cd folder-name` | Enters a specific folder. |
| `cd ..` | Moves to the parent directory. |
| `cd ~` | Moves to the home directory. |
| `cd .` | Stays in the current directory. |

### Step 3: Clone the Repository

```bash
git clone https://github.com/username/project.git
```

**Description:** Downloads the repository and creates a new local directory named `project`.

You can also specify a custom folder name:

```bash
git clone https://github.com/username/project.git my-project
```

**Description:** Clones the repository into a local folder named `my-project`.

### Step 4: Navigate Inside the Repository

```bash
cd project
```

**Description:** Enters the cloned repository directory.

### Step 5: Open the Project in VS Code

```bash
code .
```

**Description:** Opens the current directory in Visual Studio Code.

### Step 6: Check the Git Repository Status

```bash
git status
```

**Description:** Displays the current state of the repository.

Example output:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

This means:
- You are currently on the `main` branch.
- Your local branch is synchronized with its tracked remote branch.
- There are no uncommitted changes.

### Step 7: Make Changes to Project Files

Create or modify files in your project.

Example:

```bash
touch index.html
```

**Description:** Creates a new file named `index.html`.

### Step 8: Add Changes to the Staging Area

```bash
git add index.html
```

**Description:** Adds the specified file to the staging area.

To stage all changes:

```bash
git add .
```

**Description:** Stages all changes in the current directory and its subdirectories, except ignored files.

### Step 9: Verify Staged Changes

```bash
git status
```

**Description:** Shows which changes are staged and ready to be committed.

### Step 10: Commit Changes

```bash
git commit -m "Added index.html"
```

**Description:** Saves the staged changes as a new commit in the local repository.

### Step 11: Push Changes to GitHub

```bash
git push
```

**Description:** Uploads your local commits to the configured remote tracking branch.

**Important:** You need write permission to push directly to the original GitHub repository.

If you do not have write access, you can use the Fork and Pull Request workflow.

## Complete Workflow: GitHub to Local

```text
        GitHub Repository
                |
                |
          Copy Repository URL
                |
                |
          git clone URL
                |
                v
         Local Repository
                |
                |
             cd project
                |
                |
          code .
                |
                v
          Make Changes
                |
                |
            git status
                |
                |
             git add .
                |
                |
             git commit
                |
                |
             git push
                |
                v
        GitHub Repository
```

---

# 15. Workflow 2: Local to GitHub (Uploading a New Project)

## What is Git Init?

`git init` initializes a new Git repository in an existing or newly created local directory.

It creates a hidden `.git` directory that stores Git metadata, configuration, and version history.

### Step 1: Create a New Project Folder

```bash
mkdir my-project
```

**Description:** Creates a new directory named `my-project`.

### Step 2: Navigate Inside the Project Folder

```bash
cd my-project
```

**Description:** Moves into the newly created project directory.

### Step 3: Initialize Git

```bash
git init
```

**Description:** Initializes an empty Git repository inside the current directory.

Example output:

```text
Initialized empty Git repository in /Users/username/my-project/.git/
```

### Step 4: Create Project Files

```bash
touch README.md
touch index.html
```

**Description:** Creates two new files in the project directory.

### Step 5: Check Repository Status

```bash
git status
```

**Description:** Displays the current repository status and identifies untracked files.

Example output:

```text
On branch main

No commits yet

Untracked files:
  README.md
  index.html
```

**What are untracked files?**

Untracked files are files that exist in your working directory but have not yet been added to Git's tracking system.

### Step 6: Add Files to the Staging Area

```bash
git add .
```

**Description:** Stages all new, modified, and deleted changes in the current directory and its subdirectories, except ignored files.

You can also stage individual files:

```bash
git add README.md
```

### Step 7: Check Git Status Again

```bash
git status
```

Example output:

```text
Changes to be committed:
  new file: README.md
  new file: index.html
```

This means the files are now staged and ready for committing.

### Step 8: Commit Changes

```bash
git commit -m "Initial commit"
```

**Description:** Records the staged changes in the local Git repository.

A commit represents a snapshot of the staged changes.

### Step 9: Create a New Repository on GitHub

1. Log in to GitHub.
2. Click the New Repository option.
3. Enter the repository name.
4. Choose Public or Private visibility.
5. Create the repository.

**Important:** Since you already have a local repository with a commit, create an empty GitHub repository. Do not initialize it with an additional README, .gitignore, or license.

### Step 10: Connect the Local Repository to GitHub

```bash
git remote add origin https://github.com/username/my-project.git
```

**Description:** Connects the local Git repository to the remote GitHub repository.

Understanding the command:

- `git remote`: Manages remote repository connections.
- `add`: Adds a new remote.
- `origin`: The conventional name for the remote repository.
- URL: The address of the GitHub repository.

### Step 11: Verify Remote Connection

```bash
git remote -v
```

**Description:** Displays the configured remote repository URLs.

Example output:

```text
origin  https://github.com/username/my-project.git (fetch)
origin  https://github.com/username/my-project.git (push)
```

### Step 12: Rename the Current Branch to Main

```bash
git branch -M main
```

**Description:** Renames the current branch to `main`.

- `git branch`: Manages branches.
- `-M`: Forcefully renames the branch if necessary.
- `main`: New branch name.

### Step 13: Push the Local Repository to GitHub

```bash
git push -u origin main
```

**Description:** Uploads the local `main` branch and its commits to the remote GitHub repository.

Understanding the command:

- `git push`: Uploads commits.
- `-u`: Sets the upstream tracking relationship.
- `origin`: Remote repository name.
- `main`: Branch being uploaded.

After setting the upstream branch, you can simply use:

```bash
git push
```

### Step 14: Verify the Repository

Open your GitHub repository in the browser.

You should now see your uploaded project files.

## Complete Workflow: Local to GitHub

```text
          Create Local Folder
                  |
                  v
                mkdir
                  |
                  v
                  cd
                  |
                  v
               git init
                  |
                  v
              Create Files
                  |
                  v
              git status
                  |
                  v
                git add .
                  |
                  v
                git status
                  |
                  v
                git commit
                  |
                  v
       Create Empty GitHub Repository
                  |
                  v
          git remote add origin
                  |
                  v
             git remote -v
                  |
                  v
          git branch -M main
                  |
                  v
          git push -u origin main
                  |
                  v
          GitHub Repository
```

---

# 16. Important Git Commands – Quick Reference

| Command | Description |
|---|---|
| `git init` | Initializes a new local repository. |
| `git clone URL` | Clones an existing remote repository. |
| `git status` | Shows the current repository status. |
| `git add filename` | Stages a specific file. |
| `git add .` | Stages all changes in the current directory and subdirectories. |
| `git commit -m "message"` | Records staged changes. |
| `git log` | Displays commit history. |
| `git log --oneline` | Displays compact commit history. |
| `git diff` | Shows unstaged changes in tracked files. |
| `git diff --staged` | Shows staged changes. |
| `git remote -v` | Displays remote repository URLs. |
| `git remote add origin URL` | Adds a remote repository. |
| `git remote remove origin` | Removes a remote connection. |
| `git remote set-url origin URL` | Changes the remote URL. |
| `git push` | Uploads local commits. |
| `git pull` | Fetches and integrates remote changes. |
| `git fetch` | Downloads remote updates without integrating them. |
| `git branch` | Lists local branches. |
| `git branch -M main` | Renames the current branch to main. |

---
---
# Git Stash

## What is Git Stash?

Git stash is used when we want to temporarily save our changes without committing them.

Sometimes we are working on a feature and suddenly we need to switch to another branch for some urgent work. In that situation, we can use `git stash` to save our current changes and get a clean working directory.

Later, we can bring those changes back whenever we want.


## Git Stash Commands

### 1. git stash

```bash
git stash
```

This command temporarily saves our modified tracked files and removes those changes from the working directory.

### 2. git stash list

```bash
git stash list
```

This command shows all the stashes that we have saved.

Example:

```bash
stash@{0}: WIP on main: b78a3f1 update2
```

Here:
- `stash@{0}` means the latest stash.
- `WIP` means Work In Progress.
- `main` is the branch where we created the stash.
- `b78a3f1` is the commit ID.
- `update2` is the commit message.

### 3. git stash pop

```bash
git stash pop
```

This command brings our saved changes back and removes the stash from the stash list if it is successfully applied.

### 4. git stash apply

```bash
git stash apply
```

This command brings our saved changes back but keeps the stash in the stash list.

### 5. git stash show

```bash
git stash show
```

This command shows a summary of changes saved in the stash.

To see the complete changes:

```bash
git stash show -p
```

### 6. git stash drop

```bash
git stash drop
```

This command deletes the latest stash without applying its changes.

To delete a specific stash:

```bash
git stash drop stash@{0}
```

### 7. git stash clear

```bash
git stash clear
```

This command removes all saved stashes.

### 8. git stash -u

```bash
git stash -u
```

This command saves both tracked changes and untracked files.

## Practical Example

Let's understand Git stash with a simple example.

Suppose I am working on a file named `w.txt` and I have made some changes, but I don't want to commit them right now.

**Step 1: Check the current status**

```bash
git status
```

**Step 2: Check what changes I have made**

```bash
git diff
```

**Step 3: Save changes using stash**

```bash
git stash
```

**Step 4: Check whether the working directory is clean**

```bash
git status
```

**Step 5: Check saved stashes**

```bash
git stash list
```

**Step 6: Bring changes back**

```bash
git stash pop
```

**Step 7: Check the status again**

```bash
git status
```

Now my previous changes are back and the stash is removed if the pop was successful.



# 18. Git Branches

## What is a Branch in Git?

A branch in Git is an independent line of development that allows developers to work on different features, bug fixes, or improvements without affecting the main codebase.

Branches help developers work on multiple tasks simultaneously.

### Why Do We Use Branches?

- To develop new features independently.
- To fix bugs without affecting the main branch.
- To work with multiple developers.
- To test changes before merging them into the main branch.
- To keep the main branch stable.

### Example

Suppose you are developing an e-commerce application.

You have a main branch containing the stable application.

Now you want to develop:
- Login functionality.
- Payment functionality.
- User profile functionality.

Instead of directly modifying the main branch, you can create separate branches:

```text
main
 |
 |---- feature-login
 |
 |---- feature-payment
 |
 |---- feature-profile
```

Each developer can work independently on their assigned branch.

---

# 19. Types of Branches

### 1. Main Branch

The `main` branch is generally considered the primary branch of a project.

It usually contains stable and tested code.

### 2. Feature Branch

A feature branch is created to develop a particular feature independently.

Example:

```text
feature-login
feature-payment
feature-registration
```

### 3. Bugfix Branch

A bugfix branch is created to fix an existing issue or bug.

Example:

```text
bugfix-login-error
bugfix-payment-failure
```

### 4. Hotfix Branch

A hotfix branch is used to fix critical problems in a production application.

Example:

```text
hotfix-payment-crash
```

---

# 20. Branch Management Commands

## 20.1 git branch

```bash
git branch
```

**Description:** Displays all local branches in the current repository.

Example output:

```text
* main
  feature-login
  feature-payment
```

The `*` symbol indicates the currently active branch.

## 20.2 Create a New Branch

```bash
git branch feature-login
```

**Description:** Creates a new branch named `feature-login`.

Important: This command creates a branch but does not switch to it.

## 20.3 Switch to Another Branch

```bash
git switch feature-login
```

**Description:** Switches from the current branch to the specified branch.

## 20.4 Create and Switch to a New Branch

```bash
git switch -c feature-login
```

**Description:** Creates a new branch and immediately switches to it.

This is a commonly used command when starting a new feature.

## 20.5 Switch Back to Main Branch

```bash
git switch main
```

**Description:** Switches the current working branch to `main`.

## 20.6 Delete a Branch

```bash
git branch -d feature-login
```

**Description:** Deletes the specified local branch if Git considers it safely merged.

To forcefully delete an unmerged branch:

```bash
git branch -D feature-login
```

**Description:** Forcefully deletes the specified local branch, even if it contains unmerged changes.

Be careful because unmerged work may become difficult to recover.

## 20.7 Rename a Branch

```bash
git branch -m old-name new-name
```

**Description:** Renames a local branch.

To rename the current branch:

```bash
git branch -m new-name
```

## 20.8 List All Local and Remote Branches

```bash
git branch -a
```

**Description:** Displays all local branches and remote-tracking branches.

## 20.9 List Remote Branches

```bash
git branch -r
```

**Description:** Displays remote-tracking branches.


# 22. Working with Branches – Practical Example

Suppose you are working on a project named `my-project`.

You want to create a login feature without modifying the main branch directly.

### Step 1: Check Current Branch

```bash
git branch
```

Example:

```text
* main
```

### Step 2: Create a Feature Branch

```bash
git switch -c feature-login
```

**Description:** Creates a new branch named `feature-login` and switches to it.

### Step 3: Create a New File

```bash
touch login.html
```

### Step 4: Check Repository Status

```bash
git status
```

You will see `login.html` as an untracked file.

### Step 5: Stage the Changes

```bash
git add .
```

### Step 6: Commit the Changes

```bash
git commit -m "Added login feature"
```

### Step 7: Push the Feature Branch to GitHub

```bash
git push -u origin feature-login
```

**Description:** Publishes the feature branch to GitHub and sets its upstream tracking branch.

After this, you can use:

```bash
git push
```

### Step 8: Switch Back to Main

```bash
git switch main
```

Now you are back on the main branch.

Your login feature is still available in the `feature-login` branch but has not yet been merged into `main`.

---

# 23. What is Git Merge?

Git Merge is a command used to combine changes from one branch into another branch.

It allows developers to integrate completed features or bug fixes into the main codebase.

### Why Do We Use Git Merge?

- To combine work from different branches.
- To integrate completed features into main.
- To combine changes made by multiple developers.
- To maintain a unified project history.

### Example

Suppose you have two branches:

```text
main
feature-login
```

You have completed the login functionality in `feature-login`.

Now you want to integrate it into `main`.

### Step 1: Switch to the Target Branch

```bash
git switch main
```

**Description:** Switches to the branch where you want to integrate the changes.

### Step 2: Merge the Feature Branch

```bash
git merge feature-login
```

**Description:** Merges the changes from `feature-login` into the current branch (`main`).

### Step 3: Push the Updated Main Branch

```bash
git push origin main
```

**Description:** Uploads the merged changes to GitHub.

### Step 4: Delete the Feature Branch (Optional)

```bash
git branch -d feature-login
```

**Description:** Deletes the local feature branch after successful merging.

To delete the remote branch:

```bash
git push origin --delete feature-login
```

**Description:** Deletes the feature branch from the remote GitHub repository.

---

# 25. What is a Merge Conflict?

A Merge Conflict occurs when Git cannot automatically combine changes from different branches.

This commonly happens when two branches modify the same part of a file differently.

### Example

Suppose the `main` branch contains:

```javascript
let message = "Hello World";
```

The `feature-login` branch changes it to:

```javascript
let message = "Welcome User";
```

Meanwhile, another branch changes the same line to:

```javascript
let message = "Hello Developer";
```

When you try to merge these changes, Git may not know which version should be kept.

This results in a merge conflict.

### How to Resolve Merge Conflicts

#### Step 1: Switch to the Target Branch

```bash
git switch main
```

#### Step 2: Merge the Feature Branch

```bash
git merge feature-login
```

If Git detects conflicting changes, it will report a merge conflict.

#### Step 3: Check the Conflict

```bash
git status
```

This displays the files that have merge conflicts.

#### Step 4: Open the Conflicting File

Git may mark the conflicting section like this:

```text
<<<<<<< HEAD
let message = "Hello World";
=======
let message = "Welcome User";
>>>>>>> feature-login
```

Understanding the markers:

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Beginning of the current branch's conflicting changes. |
| `=======` | Separates the two conflicting versions. |
| `>>>>>>> feature-login` | End of the incoming branch's conflicting changes. |

#### Step 5: Resolve the Conflict

Choose the correct code or combine both versions.

For example:

```javascript
let message = "Welcome User";
```

Remove all conflict markers.

#### Step 6: Stage the Resolved File

```bash
git add index.js
```

**Description:** Marks the conflict in `index.js` as resolved by staging the corrected file.

#### Step 7: Complete the Merge

```bash
git commit -m "Resolved merge conflict"
```

**Description:** Completes the merge by creating a merge commit when one is required.

#### Step 8: Push Changes to GitHub

```bash
git push origin main
```

**Description:** Uploads the updated main branch to GitHub.

---

# 26. Git Merge vs Git Rebase

Both merge and rebase are used to integrate changes from different branches, but they handle project history differently.

### Git Merge

```bash
git switch main
git merge feature-login
```

**Description:** Combines changes from the feature branch into the current branch while preserving the existing branch history. It may create a merge commit.

### Git Rebase

```bash
git switch feature-login
git rebase main
```

**Description:** Reapplies the feature branch commits on top of the latest main branch commits.

### Difference Between Merge and Rebase

| Git Merge | Git Rebase |
|---|---|
| Combines branch histories. | Reapplies commits onto another base. |
| Preserves existing commit ancestry. | Creates new commits with rewritten history. |
| May create a merge commit. | Usually creates a linear history. |
| Does not rewrite existing commits. | Rewrites the commits being replayed. |

**Important:** Avoid rebasing commits that have already been shared with others unless your team has agreed on that workflow.

---

# 27. Branch Workflow in Real-World Development

In professional software development, developers generally avoid working directly on the main branch for every feature.

Instead, they follow a branch-based workflow.

### Example: Developing a Login Feature

```text
                 main
                  |
                  |
          Create Feature Branch
                  |
                  v
             feature-login
                  |
                  |
             Write Code
                  |
                  |
              git add .
                  |
                  |
               git commit
                  |
                  |
               git push
                  |
                  v
          Create Pull Request
                  |
                  |
             Code Review
                  |
                  |
             PR Approved
                  |
                  |
               Merge
                  |
                  v
                 main
```

### Common Branch Naming Conventions

| Branch Name | Purpose |
|---|---|
| `main` | Primary stable branch. |
| `feature-login` | New login functionality. |
| `feature-payment` | New payment functionality. |
| `bugfix-login` | Fixing a login bug. |
| `hotfix-payment` | Fixing a critical production issue. |
| `refactor-auth` | Improving authentication code. |

---

# 28. Important Branch and Merge Commands – Quick Reference

| Command | Description |
|---|---|
| `git branch` | Lists local branches. |
| `git branch branch-name` | Creates a new branch. |
| `git switch branch-name` | Switches to an existing branch. |
| `git switch -c branch-name` | Creates and switches to a new branch. |
| `git checkout branch-name` | Switches to an existing branch. |
| `git checkout -b branch-name` | Creates and switches to a new branch. |
| `git branch -a` | Lists local and remote-tracking branches. |
| `git branch -r` | Lists remote-tracking branches. |
| `git branch -d branch-name` | Safely deletes a merged local branch. |
| `git branch -D branch-name` | Forcefully deletes a local branch. |
| `git branch -m new-name` | Renames the current branch. |
| `git merge branch-name` | Merges another branch into the current branch. |
| `git merge --abort` | Aborts an in-progress merge. |
| `git rebase branch-name` | Rebases the current branch onto another branch. |
| `git push -u origin branch-name` | Pushes a branch and sets upstream tracking. |
| `git push origin --delete branch-name` | Deletes a remote branch. |
| `git status` | Shows repository status and merge conflicts. |

---

# 29. Key Takeaways

1. A branch allows developers to work independently without directly affecting the main codebase.
2. `git branch` is used to create and list branches.
3. `git switch` is used to switch between branches.
4. `git merge` integrates changes from one branch into another.
5. A merge conflict occurs when Git cannot automatically combine conflicting changes.
6. Merge conflicts must be resolved before completing the merge.
7. Git Rebase helps create a linear project history by replaying commits onto a new base.
8. Feature branches and Pull Requests are commonly used in team development.

---

# Git & GitHub – Part 4: Pull Requests, Forking.
# 1. GitHub Pull Requests (PR)

## What is a Pull Request?

A Pull Request (PR) is a feature of GitHub that allows developers to propose changes from one branch to another branch.

It gives team members an opportunity to review, discuss, and approve code before merging it into the main branch.

### Why Do We Use Pull Requests?

- To submit new features.
- To fix bugs.
- To review code before merging.
- To discuss code changes with team members.
- To maintain code quality.
- To collaborate with other developers.

### Example

Suppose we have a project with the following branches:

```text
main
  |
  |---- feature-login
  |
  |---- feature-signup
```

A developer works on the `feature-login` branch and completes the login functionality.

Now, the developer wants to merge these changes into the `main` branch.

Instead of directly merging the code, the developer creates a Pull Request.

The team reviews the code and approves it.

After approval, the changes are merged into the main branch.

## Steps to Create a Pull Request

### Step 1: Create a New Branch

```bash
git checkout -b feature-login
```

### Step 2: Make Changes to Your Project

Develop the required feature or fix the bug.

### Step 3: Add and Commit Changes

```bash
git add .
git commit -m "Added login functionality"
```

### Step 4: Push Your Branch to GitHub

```bash
git push origin feature-login
```

### Step 5: Create a Pull Request

1. Open your repository on GitHub.
2. Go to the Pull Requests section.
3. Click on New Pull Request or Compare & pull request.
4. Select the base branch (`main`).
5. Select the compare branch (`feature-login`).
6. Add a title and description.
7. Click Create Pull Request.

**Understanding Base and Compare:**

- **Base:** The branch where you want to merge your changes.
- **Compare:** The branch containing your changes.

Example:

```text
Base: main
Compare: feature-login
```

This means you are proposing to merge changes from `feature-login` into `main`.

### Step 6: Review and Merge

After reviewing the code, an authorized team member can approve and merge the Pull Request.

**Important:** Creating a Pull Request does not automatically merge your code. The PR must go through the required review and approval process.

---

# 2. Forking a Repository

## What is Forking?

Forking means creating your own copy of someone else's GitHub repository under your GitHub account.

You can make changes to your fork without affecting the original repository.

### Why Do We Use Forking?

- To contribute to open-source projects.
- To experiment with someone else's code.
- To make changes without direct access to the original repository.
- To propose improvements to another developer's project.

### Example

Suppose a developer has a repository:

**Original Repository:**

```text
github.com/developer/project
```

You want to contribute to this project.

You click the Fork button on GitHub.

GitHub creates a copy under your account:

**Forked Repository:**

```text
github.com/your-username/project
```

Now you can work on your own copy.

## Steps to Fork a Repository

1. Open the original GitHub repository.
2. Click the Fork button.
3. Select your GitHub account.
4. GitHub creates a copy of the repository.
5. Open your forked repository.

### Important Point

Forking is mainly used when you don't have direct write access to the original repository.

---

# 3. Cloning a Forked Repository

## What is Cloning?

Cloning means downloading a complete copy of a remote Git repository to your local computer.

After forking a repository, you generally clone your fork to start working on it.

### Clone Command

```bash
git clone https://github.com/your-username/project.git
```

### Move Into the Project Directory

```bash
cd project
```

### Check the Remote Repository

```bash
git remote -v
```

Example output:

```text
origin  https://github.com/your-username/project.git (fetch)
origin  https://github.com/your-username/project.git (push)
```

Here, `origin` represents your forked repository.

---

# 4. Understanding Upstream Repository

## What is Upstream?

The original repository from which you created your fork is called the Upstream Repository.

There are generally two important remote names when working with forks:

- **origin:** Your forked repository.
- **upstream:** The original repository.

### Example

```text
Original Repository
       |
       | upstream
       |
       v
Your Forked Repository
       |
       | origin
       |
       v
Your Local Computer
```

## Add Upstream Remote

```bash
git remote add upstream https://github.com/original-owner/project.git
```

## Check Remote Repositories

```bash
git remote -v
```

## Fetch Latest Changes from Upstream

```bash
git fetch upstream
```

## Update Your Local Main Branch

```bash
git checkout main
git merge upstream/main
```

## Push Updated Main Branch to Your Fork

```bash
git push origin main
```

Now your fork is updated with the latest changes from the original repository.

---

# 5. Code Reviews

## What is Code Review?

Code Review is the process of checking another developer's code before merging it into the main branch.

It helps identify bugs, improve code quality, and maintain coding standards.

### Why is Code Review Important?

- Finds bugs and errors.
- Improves code quality.
- Maintains coding standards.
- Improves security.
- Helps developers learn from each other.
- Makes code easier to understand and maintain.

## How to Review Code on GitHub?

1. Open the repository.
2. Go to the Pull Requests section.
3. Open the Pull Request you want to review.
4. Click the Files Changed tab.
5. Check the code changes.
6. Add comments wherever improvements are needed.
7. Submit your review.

## Types of Code Review Decisions

### 1. Comment

You provide feedback without approving or rejecting the PR.

### 2. Approve

You approve the proposed code changes.

### 3. Request Changes

You request the developer to fix certain issues before merging.

## Important Git Commands for Reviewing Changes

### git diff

```bash
git diff
```

Shows changes between your working directory and the index.

### git diff --staged

```bash
git diff --staged
```

Shows changes that are staged but not committed.

### git show

```bash
git show
```

Displays details of the latest commit.

---

# 6. Merging Pull Requests

## What is Merging?

Merging means combining changes from one branch into another branch.

For example, merging `feature-login` into `main`.

## Merge Command

```bash
git checkout main
git merge feature-login
```

## Different Merge Methods on GitHub

### 1. Merge Commit

Combines changes and creates a merge commit. It preserves the branch history.

### 2. Squash and Merge

Combines all commits from a Pull Request into a single commit.

### 3. Rebase and Merge

Replays commits from the feature branch on top of the base branch, creating a linear history.

## When to Use Them?

| Merge Method | Purpose |
|---|---|
| Merge Commit | Preserve complete branch history. |
| Squash and Merge | Maintain a clean and simple commit history. |
| Rebase and Merge | Maintain a linear commit history. |

---

# 7. Resolving Merge Conflicts

## What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes from different branches.

It commonly happens when two developers modify the same lines of a file.

### Example

Developer A changes:

```text
Welcome to GitHub
```

Developer B changes the same line:

```text
Welcome to Git and GitHub
```

Git cannot automatically decide which version should be kept.

## How to Resolve Merge Conflicts?

### Step 1: Merge the Branches

```bash
git checkout main
git merge feature-login
```

### Step 2: Check the Conflict

```bash
git status
```

Git marks conflicting sections in the file:

```text
<<<<<<< HEAD
Welcome to GitHub
=======
Welcome to Git and GitHub
>>>>>>> feature-login
```

### Step 3: Open the Conflicting File

Decide which changes to keep, or combine both versions.

Remove the conflict markers.

For example:

```text
Welcome to Git and GitHub
```

### Step 4: Add the Resolved File

```bash
git add .
```

### Step 5: Complete the Merge

```bash
git commit -m "Resolved merge conflict"
```

Now the merge conflict is resolved.

---

# 8. Team Collaboration Workflow

## How Do Developers Work Together Using Git and GitHub?

In a team project, multiple developers work on different features simultaneously.

Git and GitHub help manage their work without directly overwriting each other's code.

## Real-World Team Workflow

```text
              GitHub Repository
                      |
                     main
                      |
          -------------------------
          |           |           |
          v           v           v
      Developer   Developer   Developer
          A           B           C
          |           |           |
        Branch      Branch      Branch
          |           |           |
          v           v           v
          PR          PR          PR
          |           |           |
          -------------------------
                      |
                      v
                 Code Review
                      |
                      v
                   Approval
                      |
                      v
                    Merge
                      |
                      v
               Updated Main Branch
```

## Step-by-Step Team Workflow

### Step 1: Clone the Repository

```bash
git clone https://github.com/company/project.git
cd project
```

### Step 2: Get Latest Changes

```bash
git pull origin main
```

### Step 3: Create Your Feature Branch

```bash
git checkout -b feature-dashboard
```

### Step 4: Make Changes

Work on your assigned feature.

### Step 5: Stage Changes

```bash
git add .
```

### Step 6: Commit Changes

```bash
git commit -m "Added dashboard functionality"
```

### Step 7: Push Your Branch

```bash
git push -u origin feature-dashboard
```

### Step 8: Create a Pull Request

Create a PR from `feature-dashboard` to `main` on GitHub.

### Step 9: Code Review

Other team members review the code and provide feedback.

### Step 10: Make Requested Changes

If changes are requested:

```bash
git add .
git commit -m "Fixed review comments"
git push origin feature-dashboard
```

The existing Pull Request gets updated automatically.

### Step 11: Merge Pull Request

After approval, merge the PR into `main`.

### Step 12: Update Your Local Main Branch

```bash
git checkout main
git pull origin main
```

### Step 13: Delete Your Feature Branch (Optional)

Delete the local branch:

```bash
git branch -d feature-dashboard
```

Delete the remote branch:

```bash
git push origin --delete feature-dashboard
```

---

# 9. Important Git & GitHub Commands Cheat Sheet

| Command | Description |
|---|---|
| `git clone URL` | Clone a repository |
| `git remote -v` | View remote repositories |
| `git remote add upstream URL` | Add original repository |
| `git fetch upstream` | Fetch original repository changes |
| `git pull origin main` | Pull latest changes |
| `git checkout -b branch-name` | Create and switch branch |
| `git switch branch-name` | Switch branch |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Commit changes |
| `git push origin branch-name` | Push branch to GitHub |
| `git merge branch-name` | Merge a branch |
| `git diff` | Compare changes |
| `git status` | Check repository status |
| `git log --oneline` | View commit history |
| `git branch -d branch-name` | Delete local branch |
| `git push origin --delete branch-name` | Delete remote branch |

---

# 10. Git vs GitHub

| Git | GitHub |
|---|---|
| Git is a Version Control System. | GitHub is a cloud-based code hosting platform. |
| Works locally on your computer. | Works online. |
| Tracks code changes. | Hosts Git repositories. |
| Manages branches and commits. | Provides Pull Requests and Code Reviews. |
| Supports local merging. | Provides collaboration features. |

---

# 11. Important Interview Questions

### Q1. What is a Pull Request?

A Pull Request is a way to propose code changes from one branch to another branch for review and merging.

### Q2. What is Forking?

Forking means creating your own copy of someone else's repository on GitHub.

### Q3. What is the difference between Fork and Clone?

Fork creates a copy of a repository on your GitHub account, whereas Clone downloads a repository to your local computer.

### Q4. What is Upstream?

Upstream is the original repository from which a fork was created.

### Q5. What is Code Review?

Code Review is the process of checking code changes before merging them into the main branch.

### Q6. What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes from different branches.

### Q7. What is the difference between Fetch and Pull?

Fetch downloads remote changes without integrating them into your current branch. Pull fetches changes and integrates them into your current branch.

### Q8. What is the difference between Origin and Upstream?

Origin generally refers to your fork, while upstream refers to the original repository.

### Q9. What are the different ways to merge a Pull Request?

- Merge Commit
- Squash and Merge
- Rebase and Merge

### Q10. Why do we use Pull Requests in team projects?

Pull Requests help developers review code, discuss changes, find bugs, and maintain code quality before merging.

---

# Conclusion

Git and GitHub make software development easier by providing version control, branch management, collaboration, and code review features.

By understanding Pull Requests, Forking, Code Reviews, Merge Conflicts, and Team Collaboration, developers can work together efficiently on real-world projects.

## Remember

- Git manages your code history.
- GitHub hosts your repositories.
- Branches help developers work independently.
- Pull Requests help developers propose changes.
- Code Reviews help maintain code quality.
- Merging combines changes.
- Forking helps developers contribute to open-source projects.

---

**Happy Learning! 🚀**

*Git & GitHub – Beginner to Advanced Learning Series*