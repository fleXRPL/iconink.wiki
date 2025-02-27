# Git Workflow

## Overview

This document outlines the Git workflow and source code management practices for the IconInk iOS application. All team members should follow these guidelines to maintain a clean, organized, and traceable project history.

## Repository Structure

IconInk's source code is hosted on GitHub with the following organization:

```
https://github.com/yourusername/iconink
```

### Repository Features

- **GitHub Issues**: Used for task and bug tracking
- **GitHub Projects**: Kanban board for sprint planning
- **GitHub Wiki**: Project documentation (this wiki)
- **GitHub Actions**: CI/CD workflows
- **Dependabot**: Security scanning and dependency updates
- **SonarQube Cloud**: Code quality analysis

## Branching Strategy

IconInk follows a simplified GitFlow branching strategy that supports our MVP development approach.

```mermaid
gitGraph
   commit
   branch develop
   checkout develop
   commit
   branch feature/id-scanner
   checkout feature/id-scanner
   commit
   commit
   checkout develop
   merge feature/id-scanner
   branch feature/consent-form
   checkout feature/consent-form
   commit
   commit
   checkout develop
   merge feature/consent-form
   checkout main
   merge develop tag: "v1.0.0"
   checkout develop
   branch hotfix/scanner-crash
   checkout hotfix/scanner-crash
   commit
   checkout main
   merge hotfix/scanner-crash tag: "v1.0.1"
   checkout develop
   merge hotfix/scanner-crash
```

### Primary Branches

- **`main`**: Production-ready code. Every commit to main represents a release.
- **`develop`**: Integration branch for features. This is where features are combined and tested before release.

### Supporting Branches

- **Feature Branches**: `feature/feature-name` - Used for new feature development.
- **Bugfix Branches**: `bugfix/bug-description` - Used for fixing bugs in the develop branch.
- **Hotfix Branches**: `hotfix/issue-description` - Used for critical fixes to production code.
- **Release Branches**: `release/version-number` - Used to prepare for a new production release.

## Workflow Steps

### Starting a New Feature

1. Ensure you have the latest `develop` branch:

   ```bash
   git checkout develop
   git pull origin develop
   ```

2. Create a new feature branch:

   ```bash
   git checkout -b feature/feature-name
   ```

3. Implement your feature, making regular commits:

   ```bash
   git add .
   git commit -m "Meaningful commit message"
   ```

4. Push your branch to GitHub:

   ```bash
   git push -u origin feature/feature-name
   ```

5. Create a Pull Request (PR) targeting the `develop` branch

### Fixing a Bug in Development

1. Create a bugfix branch from `develop`:

   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b bugfix/bug-description
   ```

2. Implement the bug fix and push to GitHub:

   ```bash
   git push -u origin bugfix/bug-description
   ```

3. Create a PR targeting the `develop` branch

### Fixing a Production Issue (Hotfix)

1. Create a hotfix branch from `main`:

   ```bash
   git checkout main
   git pull origin main
   git checkout -b hotfix/issue-description
   ```

2. Implement the fix and push to GitHub:

   ```bash
   git push -u origin hotfix/issue-description
   ```

3. Create a PR targeting `main`
4. After merging to `main`, also merge the hotfix to `develop`:
   ```bash
   git checkout develop
   git pull origin develop
   git merge origin/hotfix/issue-description
   git push origin develop
   ```

### Preparing a Release

1. Create a release branch from `develop`:

   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b release/1.0.0
   ```

2. Make release-specific changes (version number updates, etc.)
3. Test thoroughly
4. Create a PR targeting `main`
5. After merging to `main`, tag the release:

   ```bash
   git checkout main
   git pull origin main
   git tag -a v1.0.0 -m "Version 1.0.0"
   git push origin v1.0.0
   ```

6. Merge release branch back to `develop`:
   ```bash
   git checkout develop
   git pull origin develop
   git merge origin/release/1.0.0
   git push origin develop
   ```

## Commit Guidelines

### Commit Messages

IconInk follows a structured commit message format:

```
<type>: <short summary>

<optional detailed description>

<optional footer>
```

### Commit Types

- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Formatting, missing semicolons, etc; no code change
- **refactor**: Code refactoring
- **test**: Adding tests, refactoring tests
- **chore**: Updating build tasks, package manager configs, etc.

### Examples

```
feat: add ID scanning functionality

Implement camera capture and OCR processing for state IDs. The feature:
- Adds camera permission handling
- Implements Vision framework integration
- Creates models for ID information

Implements #42
```

```
fix: correct date validation in age verification

The date validation was not accounting for leap years, which caused
verification failures for users born on leap days.

Fixes #57
```

### Commit Best Practices

1. Commit early and often with logical units of change
2. Write descriptive commit messages that explain why, not what
3. Reference issue numbers in commits where applicable
4. Keep commits focused on a single task or fix

## Pull Request Process

### PR Guidelines

1. Include a descriptive title and detailed description
2. Link related issues using GitHub keywords (Fixes #123, Resolves #456)
3. Ensure code meets all coding standards and passes all tests
4. Include screenshots or GIFs for UI changes
5. Assign appropriate reviewers
6. Add relevant labels

### PR Template

IconInk uses a standardized PR template:

```markdown
## Description

Briefly describe the changes in this PR

## Related Issues

- Fixes #123
- Relates to #456

## Type of Change

- [ ] New feature
- [ ] Bug fix
- [ ] Performance improvement
- [ ] Refactoring
- [ ] Documentation update
- [ ] Other (please describe)

## How Has This Been Tested?

- [ ] Unit tests
- [ ] UI tests
- [ ] Manual testing (please describe)

## Screenshots (if appropriate)

## Checklist

- [ ] My code follows the project's coding guidelines
- [ ] I have added tests that prove my fix/feature works
- [ ] All new and existing tests pass
- [ ] I have updated the documentation accordingly
- [ ] My changes don't introduce new warnings or errors
```

### Code Review Process

1. At least one approval is required to merge any PR
2. Comments must be resolved before merging
3. All automated checks must pass
4. The PR author is responsible for merging after approval

## Using GitHub Actions

IconInk implements CI/CD using GitHub Actions:

### Automated Workflows

1. **Build and Test**: Triggered on every push and PR

   - Builds the app
   - Runs unit tests
   - Runs UI tests
   - Performs code linting

2. **Release**: Triggered when a tag is pushed
   - Builds a production version
   - Uploads to TestFlight
   - Generates release notes

### Using the Workflows

Workflows run automatically, but you can monitor them:

1. Push your changes
2. Go to the GitHub repository
3. Click the "Actions" tab
4. Find your workflow run
5. Check the results and logs

## Git Best Practices

1. **Pull before pushing**: Always pull the latest changes before pushing
2. **Rebase feature branches**: Use rebase to keep feature branches up to date

   ```bash
   git checkout feature/my-feature
   git rebase develop
   ```

3. **Use SSH keys**: Set up SSH keys for secure GitHub authentication
4. **Keep branches short-lived**: Complete and merge feature branches quickly
5. **Delete merged branches**: Clean up branches after they're merged

## Common Git Operations

### Stashing Changes

Temporarily store changes to switch branches:

```bash
git stash
git checkout other-branch
# ... do work ...
git checkout feature-branch
git stash pop
```

### Amending Last Commit

Fix a mistake in the last commit:

```bash
# Make changes
git add .
git commit --amend
```

### Resolving Merge Conflicts

When conflicts occur during merge or rebase:

1. Open conflicting files and resolve the conflicts
2. Stage the resolved files:
   ```bash
   git add path/to/resolved/file
   ```
3. Continue the operation:

   ```bash
   # If merging
   git merge --continue

   # If rebasing
   git rebase --continue
   ```

### Squashing Commits

Clean up history by combining multiple commits:

```bash
# Squash last 3 commits
git rebase -i HEAD~3

# In the editor, keep the first as 'pick' and change others to 'squash' or 's'
```

## GitHub Issue Tracking

### Issue Categories

IconInk organizes issues into categories:

- **Bug**: Something isn't working as expected
- **Feature**: New functionality request
- **Enhancement**: Improvement to existing functionality
- **Documentation**: Documentation updates
- **Task**: General development task
- **Question**: Further information is requested

### Issue Template

```markdown
## Description

[Clear description of the issue or request]

## Current Behavior

[What currently happens]

## Expected Behavior

[What should happen]

## Steps to Reproduce (for bugs)

1. [First Step]
2. [Second Step]
3. [and so on...]

## Screenshots (if applicable)

## Device Information

- iOS Version:
- Device Model:
- App Version:

## Additional Context

[Any other information that might be relevant]
```

## GitHub Project Board

IconInk uses a GitHub Project Board to track work with the following columns:

1. **Backlog**: Work that is not yet scheduled
2. **To Do**: Work scheduled for the current sprint
3. **In Progress**: Work currently being implemented
4. **Review**: Work ready for code review
5. **Done**: Completed work

## Resources

- [Pro Git Book](https://git-scm.com/book/en/v2)
- [GitHub Documentation](https://docs.github.com/en)
- [GitHub CLI](https://cli.github.com/)
- [GitHub Flow Guide](https://guides.github.com/introduction/flow/)
- [Conventional Commits](https://www.conventionalcommits.org/)
