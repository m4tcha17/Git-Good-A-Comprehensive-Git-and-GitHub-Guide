# The Complete Git & GitHub Guide

A comprehensive guide covering everything you need to know about Git version control and GitHub collaboration.

## Table of Contents

- [What is Git?](#what-is-git)
- [What is GitHub?](#what-is-github)
- [Installation](#installation)
- [Git Basics](#git-basics)
- [Essential Git Commands](#essential-git-commands)
- [Branching and Merging](#branching-and-merging)
- [Working with Remote Repositories](#working-with-remote-repositories)
- [GitHub Features](#github-features)
- [Collaboration Workflows](#collaboration-workflows)
- [Advanced Git Concepts](#advanced-git-concepts)
- [Best Practices](#best-practices)
- [Common Issues and Solutions](#common-issues-and-solutions)
- [Resources](#resources)

## What is Git?

Git is a distributed version control system that tracks changes in your source code during software development. It allows multiple developers to work together on the same project without overwriting each other's changes.

**Key Features:**
- Distributed architecture (every developer has a full copy of the repository)
- Fast and efficient branching and merging
- Complete history tracking
- Works offline
- Free and open source

## What is GitHub?

GitHub is a web-based hosting service for Git repositories. It provides a graphical interface and additional collaboration features on top of Git.

**Key Features:**
- Cloud-based repository hosting
- Collaboration tools (pull requests, issues, project boards)
- Code review capabilities
- CI/CD integration with GitHub Actions
- Social coding features (stars, follows, forks)
- Documentation hosting with GitHub Pages

## Installation

### Installing Git

**Windows:**
```bash
# Download from https://git-scm.com/download/win
# Or use Chocolatey
choco install git
```

**macOS:**
```bash
# Using Homebrew
brew install git

# Or download from https://git-scm.com/download/mac
```

**Linux (Debian/Ubuntu):**
```bash
sudo apt-get update
sudo apt-get install git
```

**Linux (Fedora):**
```bash
sudo dnf install git
```

### Verify Installation

```bash
git --version
```

### Initial Configuration

```bash
# Set your name
git config --global user.name "Your Name"

# Set your email
git config --global user.email "your.email@example.com"

# Set default branch name to main
git config --global init.defaultBranch main

# View your configuration
git config --list
```

## Git Basics

### The Three States

Git has three main states that your files can be in:

1. **Modified** - You've changed the file but haven't committed it yet
2. **Staged** - You've marked a modified file to go into your next commit
3. **Committed** - The data is safely stored in your local database

### The Basic Git Workflow

1. Modify files in your working directory
2. Stage the files (add snapshots to staging area)
3. Commit the changes (store snapshots permanently to Git directory)

### Creating a Repository

```bash
# Initialize a new Git repository
git init

# Or clone an existing repository
git clone https://github.com/username/repository.git
```

## Essential Git Commands

### Basic Commands

```bash
# Check status of your repository
git status

# Add files to staging area
git add filename.txt          # Add specific file
git add .                     # Add all files
git add *.js                  # Add all JavaScript files

# Commit changes
git commit -m "Your commit message"

# Commit all modified files (skip staging)
git commit -am "Your commit message"

# View commit history
git log
git log --oneline             # Compact view
git log --graph --oneline     # Visual branch graph
git log --author="Name"       # Filter by author

# Show changes
git diff                      # Changes not staged
git diff --staged             # Changes staged for commit
git diff commit1 commit2      # Compare commits

# Unstage files
git reset filename.txt        # Remove from staging
git reset                     # Unstage all files

# Discard changes
git checkout -- filename.txt  # Discard changes in working directory
git restore filename.txt      # Modern alternative

# Remove files
git rm filename.txt           # Delete and stage removal
git rm --cached filename.txt  # Remove from Git but keep locally
```

### Undoing Changes

```bash
# Amend last commit (change message or add files)
git commit --amend -m "New message"

# Undo last commit, keep changes staged
git reset --soft HEAD~1

# Undo last commit, keep changes unstaged
git reset HEAD~1

# Undo last commit, discard changes
git reset --hard HEAD~1

# Revert a commit (creates new commit)
git revert commit-hash
```

## Branching and Merging

### Branch Basics

Branches allow you to develop features, fix bugs, or experiment in isolation from the main codebase.

```bash
# List branches
git branch                    # Local branches
git branch -r                 # Remote branches
git branch -a                 # All branches

# Create new branch
git branch feature-name

# Switch to branch
git checkout feature-name
git switch feature-name       # Modern alternative

# Create and switch in one command
git checkout -b feature-name
git switch -c feature-name    # Modern alternative

# Rename branch
git branch -m old-name new-name

# Delete branch
git branch -d feature-name    # Safe delete
git branch -D feature-name    # Force delete
```

### Merging

```bash
# Merge branch into current branch
git merge feature-name

# Abort merge if conflicts occur
git merge --abort

# Continue merge after resolving conflicts
git merge --continue
```

### Merge Strategies

**Fast-Forward Merge:**
When there's a direct path from current branch to target branch.

**Three-Way Merge:**
When branches have diverged, Git creates a new commit combining both histories.

**Squash Merge:**
```bash
git merge --squash feature-name
```
Combines all commits from the branch into a single commit.

### Handling Merge Conflicts

1. Git marks conflicts in files with conflict markers:
```
<<<<<<< HEAD
Your changes
=======
Changes from merged branch
>>>>>>> feature-name
```

2. Manually edit files to resolve conflicts

3. Stage resolved files:
```bash
git add resolved-file.txt
```

4. Complete the merge:
```bash
git commit
```

## Working with Remote Repositories

### Remote Basics

```bash
# Add remote repository
git remote add origin https://github.com/username/repo.git

# View remotes
git remote -v

# Remove remote
git remote remove origin

# Rename remote
git remote rename old-name new-name
```

### Fetching and Pulling

```bash
# Fetch changes from remote (doesn't merge)
git fetch origin

# Pull changes and merge
git pull origin main

# Pull with rebase instead of merge
git pull --rebase origin main
```

### Pushing

```bash
# Push to remote
git push origin main

# Push and set upstream
git push -u origin main

# Push all branches
git push --all origin

# Push tags
git push --tags

# Force push (use with caution!)
git push --force origin main
git push --force-with-lease origin main  # Safer alternative
```

### Tracking Branches

```bash
# Create tracking branch
git checkout -b local-branch origin/remote-branch

# Set upstream for existing branch
git branch --set-upstream-to=origin/main main
```

## GitHub Features

### Pull Requests

Pull requests let you tell others about changes you've pushed to a GitHub repository. Once opened, you can discuss and review the changes with collaborators.

**Creating a Pull Request:**
1. Push your branch to GitHub
2. Navigate to the repository on GitHub
3. Click "Pull requests" → "New pull request"
4. Select your branch to compare with the base branch
5. Add title and description
6. Click "Create pull request"

**Best Practices:**
- Write clear, descriptive titles
- Provide context in the description
- Reference related issues (use #issue-number)
- Keep PRs focused and reasonably sized
- Respond to review comments promptly

### Issues

Issues are used to track bugs, enhancements, and other requests.

**Creating an Issue:**
- Use descriptive titles
- Provide steps to reproduce (for bugs)
- Include relevant screenshots or code snippets
- Add appropriate labels
- Assign to team members if needed

### Forking

Forking creates a copy of someone else's repository under your account.

```bash
# 1. Fork on GitHub (click Fork button)
# 2. Clone your fork
git clone https://github.com/your-username/forked-repo.git

# 3. Add upstream remote
git remote add upstream https://github.com/original-owner/repo.git

# 4. Keep your fork synced
git fetch upstream
git merge upstream/main
```

### GitHub Actions

Automate workflows directly in your repository.

**Example workflow (.github/workflows/ci.yml):**
```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run tests
        run: npm test
```

### GitHub Pages

Host static websites directly from your repository.

**Setup:**
1. Go to repository Settings → Pages
2. Select source branch (usually `main` or `gh-pages`)
3. Choose folder (`/root` or `/docs`)
4. Save and access your site at `https://username.github.io/repo-name`

## Collaboration Workflows

### Centralized Workflow

Simple workflow where everyone commits to the main branch.

**Best for:** Small teams, simple projects

### Feature Branch Workflow

Each feature is developed in a dedicated branch.

```bash
# 1. Create feature branch
git checkout -b feature/new-feature

# 2. Work on feature
git add .
git commit -m "Add new feature"

# 3. Push branch
git push origin feature/new-feature

# 4. Create pull request on GitHub
# 5. Merge after review
# 6. Delete branch
git branch -d feature/new-feature
```

### Gitflow Workflow

Structured workflow with specific branch types:

- **main** - Production-ready code
- **develop** - Integration branch for features
- **feature/** - New features
- **release/** - Release preparation
- **hotfix/** - Emergency fixes

### Forking Workflow

Common in open source projects.

```bash
# 1. Fork repository on GitHub
# 2. Clone your fork
git clone https://github.com/your-username/repo.git

# 3. Create feature branch
git checkout -b feature/improvement

# 4. Make changes and commit
git add .
git commit -m "Improve feature"

# 5. Push to your fork
git push origin feature/improvement

# 6. Create pull request to original repository
```

## Advanced Git Concepts

### Stashing

Save uncommitted changes temporarily.

```bash
# Stash changes
git stash

# Stash with message
git stash save "Work in progress on feature"

# List stashes
git stash list

# Apply most recent stash
git stash apply

# Apply and remove stash
git stash pop

# Apply specific stash
git stash apply stash@{2}

# Delete stash
git stash drop stash@{0}

# Clear all stashes
git stash clear
```

### Rebasing

Reapply commits on top of another base commit.

```bash
# Rebase current branch onto main
git rebase main

# Interactive rebase (last 3 commits)
git rebase -i HEAD~3

# Continue after resolving conflicts
git rebase --continue

# Abort rebase
git rebase --abort
```

**Interactive Rebase Commands:**
- `pick` - Keep the commit
- `reword` - Change commit message
- `edit` - Amend the commit
- `squash` - Combine with previous commit
- `fixup` - Like squash, but discard commit message
- `drop` - Remove the commit

### Cherry-Picking

Apply specific commits from one branch to another.

```bash
# Cherry-pick a commit
git cherry-pick commit-hash

# Cherry-pick multiple commits
git cherry-pick commit1 commit2

# Cherry-pick without committing
git cherry-pick -n commit-hash
```

### Tags

Mark specific points in history as important.

```bash
# Create lightweight tag
git tag v1.0.0

# Create annotated tag
git tag -a v1.0.0 -m "Version 1.0.0 release"

# List tags
git tag

# Tag specific commit
git tag v1.0.0 commit-hash

# Push tags
git push origin v1.0.0
git push --tags

# Delete tag
git tag -d v1.0.0
git push origin --delete v1.0.0
```

### Submodules

Include other Git repositories within your repository.

```bash
# Add submodule
git submodule add https://github.com/user/repo.git path/to/submodule

# Clone repository with submodules
git clone --recurse-submodules https://github.com/user/repo.git

# Update submodules
git submodule update --init --recursive

# Update to latest commit
git submodule update --remote
```

### Bisect

Find the commit that introduced a bug using binary search.

```bash
# Start bisect
git bisect start

# Mark current commit as bad
git bisect bad

# Mark known good commit
git bisect good commit-hash

# Git will checkout middle commit - test it
# Mark as good or bad
git bisect good
# or
git bisect bad

# Continue until bug is found

# End bisect
git bisect reset
```

## Best Practices

### Commit Messages

**Format:**
```
Short summary (50 characters or less)

More detailed explanation if needed (wrapped at 72 characters).
Explain the problem this commit solves and why you chose
this particular solution.

- Bullet points are okay
- Use imperative mood: "Fix bug" not "Fixed bug"
- Reference issues: Fixes #123
```

**Good commit messages:**
- "Add user authentication feature"
- "Fix memory leak in image processing"
- "Refactor database connection logic"
- "Update dependencies to latest versions"

**Bad commit messages:**
- "Fix stuff"
- "WIP"
- "asdfasdf"
- "Update"

### Branching Strategy

- Use descriptive branch names: `feature/user-login`, `bugfix/header-alignment`, `hotfix/security-patch`
- Keep branches short-lived
- Delete merged branches
- Regularly sync with main branch

### Repository Organization

- Include a comprehensive README.md
- Add a .gitignore file
- Include LICENSE file
- Use CONTRIBUTING.md for contribution guidelines
- Add CODE_OF_CONDUCT.md for community standards

### .gitignore

Specify files Git should ignore:

```gitignore
# Dependencies
node_modules/
vendor/

# Environment variables
.env
.env.local

# Build outputs
dist/
build/
*.log

# IDE files
.vscode/
.idea/
*.swp

# OS files
.DS_Store
Thumbs.db
```

### Security

- Never commit sensitive data (passwords, API keys, tokens)
- Use environment variables for secrets
- Add sensitive files to .gitignore
- Use GitHub's secret scanning
- Review commits before pushing
- Use SSH keys or personal access tokens instead of passwords

## Common Issues and Solutions

### Committed to Wrong Branch

```bash
# Move commits to new branch
git branch new-branch
git reset --hard HEAD~3
git checkout new-branch
```

### Accidentally Committed Sensitive Data

```bash
# Remove file from history
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch path/to/file" \
  --prune-empty --tag-name-filter cat -- --all

# Or use BFG Repo-Cleaner (faster)
bfg --delete-files sensitive-file.txt

# Force push
git push --force --all
```

**Note:** Consider the data compromised and rotate credentials immediately.

### Merge Conflicts

```bash
# Use merge tool
git mergetool

# Or manually resolve and:
git add resolved-file.txt
git commit
```

### Detached HEAD State

```bash
# Create branch from detached HEAD
git checkout -b new-branch-name

# Or return to previous branch
git checkout main
```

### Recover Deleted Branch

```bash
# Find commit hash
git reflog

# Recreate branch
git checkout -b recovered-branch commit-hash
```

### Reset Remote Repository

```bash
# Reset local to remote state
git fetch origin
git reset --hard origin/main
```

## Resources

### Official Documentation

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com)
- [Pro Git Book (Free)](https://git-scm.com/book/en/v2)

### Learning Resources

- [GitHub Learning Lab](https://lab.github.com)
- [Git Branching Interactive Tutorial](https://learngitbranching.js.org)
- [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

### Tools

- [GitHub Desktop](https://desktop.github.com) - GUI for Git
- [GitKraken](https://www.gitkraken.com) - Cross-platform Git client
- [SourceTree](https://www.sourcetreeapp.com) - Free Git GUI
- [Git Extensions](https://gitextensions.github.io) - Windows Git GUI

### Community

- [GitHub Community Forum](https://github.community)
- [Stack Overflow - Git Tag](https://stackoverflow.com/questions/tagged/git)
- [r/git on Reddit](https://www.reddit.com/r/git)

---

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This guide is available under the MIT License. Feel free to use and share!

---

**Last Updated:** February 2026
