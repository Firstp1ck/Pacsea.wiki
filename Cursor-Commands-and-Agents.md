# Cursor Commands and Agents Guide

This page documents the Cursor IDE commands available in the Pacsea project and explains how to use the `AGENTS.md` file for AI-assisted development.

## Overview

The Pacsea project includes custom Cursor commands located in `.cursor/commands/` that help automate common development tasks. Additionally, the `AGENTS.md` file provides guidelines for AI agents working on the codebase.

## Cursor Commands

Cursor commands are custom instructions that can be invoked in the Cursor IDE chat interface using the `/` prefix. These commands help streamline development workflows.

### Available Commands

#### `/announce-branch`

**Purpose**: Create an announcement for the current branch.

**When to use**:
- After completing a feature branch with significant changes
- When preparing to merge a branch that introduces new functionality
- Before creating a release or major update

**How to use**:
1. Type `/announce-branch` in the Cursor chat
2. The command will analyze the current branch changes
3. An announcement file will be created at `dev/ANNOUNCEMENTS/branch_announcement_content.md`

**Output format**:
- User-friendly announcement (max 800 characters)
- Structured with sections: Features, Fixes, Improvements, Chores, Refactors
- Short and to the point

**Example use case**: You've just finished implementing a new search feature and want to create an announcement for users.

---

#### `/announce-version`

**Purpose**: Create an announcement for a specific version release.

**When to use**:
- When preparing a new version release
- Before tagging a version in git
- When creating release notes for GitHub releases

**How to use**:
1. Type `/announce-version` in the Cursor chat
2. Provide the version number when prompted
3. The command will create an announcement at `dev/ANNOUNCEMENTS/version_announcement_content.md`
4. Run `python3 dev/scripts/update_version_announcement.py` to update the announcement

**Output format**:
- User-friendly announcement (max 800 characters)
- Structured with sections: Features, Fixes, Improvements, Chores, Refactors
- Short and to the point

**Example use case**: You're releasing version 1.2.0 and need release notes.

---

#### `/git-staged-msg`

**Purpose**: Generate commit messages for staged files.

**When to use**:
- Before committing changes
- When you have staged files and need a proper commit message
- To ensure consistent commit message formatting

**How to use**:
1. Stage your files using `git add`
2. Type `/git-staged-msg` in the Cursor chat
3. The command will analyze staged changes and create/update a commit message file in `dev/COMMIT/`

**Output format**:
- Follows conventional commit format with prefixes: `fix:`, `feat:`, `change:`, `perf:`, `test:`, `chore:`, `refactor:`, `docs:`, `style:`, `build:`, `ci:`, `revert:`
- Short summary line followed by bullet points
- Each point categorized by type

**Example use case**: You've fixed a bug and added a test, and need a properly formatted commit message.

---

#### `/pr`

**Purpose**: Create a pull request description.

**When to use**:
- When opening a new pull request
- Before pushing your branch to GitHub
- When you need a structured PR description

**How to use**:
1. Type `/pr` in the Cursor chat
2. The command will analyze your branch changes
3. A PR file will be created at `dev/PR/<branch-name>.md` using the template from `.github/PULL_REQUEST_TEMPLATE.md`

**Output format**:
- Follows the pull request template structure
- Includes all relevant sections from the template
- Documents changes clearly and concisely

**Example use case**: You've completed a feature branch and want to create a PR description before opening the pull request.

---

#### `/pr-update`

**Purpose**: Update an existing PR file with recent changes.

**When to use**:
- After making additional commits to a branch with an existing PR
- When you've made changes since creating the PR file
- To keep PR documentation synchronized with code changes

**How to use**:
1. Type `/pr-update` in the Cursor chat
2. The command will check commits and recent code changes compared to main branch
3. Updates the PR file in `dev/PR/` with any missing changes

**Output format**:
- Adds only new changes not already documented
- Keeps additions short, concise, and clear
- Maintains consistency with existing PR documentation

**Example use case**: You've made additional fixes after creating the initial PR and need to update the PR description.

---

#### `/readme-update`

**Purpose**: Update the README.md file with branch changes.

**When to use**:
- When branch changes affect user-facing features documented in README
- After adding significant new functionality
- When installation or usage instructions change

**How to use**:
1. Type `/readme-update` in the Cursor chat
2. The command will analyze branch changes
3. Updates `README.md` with relevant changes

**Output format**:
- User-friendly updates
- Short and to the point
- Natural integration into existing README structure
- No dedicated sections for minor changes

**Example use case**: You've added a new command-line flag that users should know about.

---

#### `/release-new`

**Purpose**: Create a new release file and generate release notes.

**When to use**:
- When preparing a new version release
- Before creating a GitHub release
- When you need comprehensive release notes

**How to use**:
1. Type `/release-new` in the Cursor chat
2. Provide the version number when prompted
3. The command will create a release file and automatically generate release notes

**Output format**:
- User-friendly release notes
- Short, concise, and clear
- Automatically checks for changes from the last release

**Example use case**: You're preparing version 1.3.0 and need release notes comparing to version 1.2.0.

---

#### `/wiki-update`

**Purpose**: Update wiki pages with branch changes.

**When to use**:
- When branch changes affect documentation
- After adding new features that need documentation
- When configuration or usage changes

**How to use**:
1. Type `/wiki-update` in the Cursor chat
2. The command will analyze branch changes
3. Updates relevant wiki pages extensively

**Output format**:
- User-friendly, clear, concise, and complete
- Adds dedicated sections if necessary
- Otherwise integrates naturally into existing sections

**Example use case**: You've added a new configuration option that needs to be documented in the Configuration wiki page.

---

## AGENTS.md File

The `AGENTS.md` file contains comprehensive guidelines for AI agents working on the Pacsea codebase. It ensures consistent code quality, testing practices, and development standards.

### Purpose

`AGENTS.md` serves as a rulebook for AI-assisted development, ensuring that:
- Code quality standards are maintained
- Testing practices are followed
- Documentation requirements are met
- Complexity thresholds are respected
- Platform-specific behaviors are handled correctly

### Key Sections

#### Code Creation Guidelines
- Complexity checks (cyclomatic < 25, data flow < 25)
- Documentation requirements (Rust docs with What, Inputs, Output, Details)
- Testing requirements (unit and integration tests)

#### Bug Fixing Workflow
1. Deeply understand the issue
2. Create failing tests first
3. Run tests to verify they fail
4. Fix the issue
5. Verify tests pass

#### Pre-commit Checklist
Before completing any task:
1. Format code: `cargo fmt --all`
2. Lint with Clippy: `cargo clippy --all-targets --all-features -- -D warnings`
3. Check compilation: `cargo check`
4. Run tests: `cargo test -- --test-threads=1`
5. Verify complexity thresholds

#### Code Documentation Requirements
All new code must include Rust documentation comments with:
- **What**: Brief description
- **Inputs**: Parameter descriptions
- **Output**: Return value or side effects
- **Details**: Additional context and edge cases

#### Testing Requirements
- **Bug fixes**: Create failing tests first, then fix
- **New features**: Add unit and integration tests
- Tests must be deterministic and use `--dry-run` when modifying the system
- Run with `--test-threads=1` to avoid race conditions

#### Platform Behavior Requirements
- All commands must respect `--dry-run` flag
- Graceful degradation if system tools are unavailable
- Clear, actionable error messages

#### Pull Request File Management
- PR files stored in `dev/PR/` directory
- Use `.github/PULL_REQUEST_TEMPLATE.md` as template
- Always update PR files when code changes
- Document only changes relative to main branch

### When to Reference AGENTS.md

**For AI agents**:
- Before starting any development task
- When creating new code
- When fixing bugs
- When unsure about code quality standards

**For human developers**:
- To understand project standards
- To ensure consistency with AI-generated code
- To verify code quality requirements
- To understand testing expectations

### How It Works

The `AGENTS.md` file is automatically loaded as workspace rules in Cursor IDE. When you work with AI assistance in Cursor, the AI agent will follow these guidelines automatically. You don't need to manually reference it, but understanding its contents helps you know what to expect from AI-generated code.

---

## Best Practices

### Command Usage Workflow

1. **During Development**:
   - Use `/git-staged-msg` regularly as you commit changes
   - Use `/pr-update` when making incremental changes to a branch

2. **Before Opening PR**:
   - Use `/pr` to create the initial PR description
   - Use `/readme-update` if user-facing changes were made
   - Use `/wiki-update` if documentation changes are needed

3. **Before Release**:
   - Use `/announce-version` to create version announcement
   - Use `/release-new` to generate comprehensive release notes
   - Use `/announce-branch` if announcing a major feature branch

### Command Combinations

- **New Feature Branch**: `/pr` → `/readme-update` → `/wiki-update`
- **Bug Fix Branch**: `/pr` → `/pr-update` (as you fix more issues)
- **Release Preparation**: `/release-new` → `/announce-version`

---

## Troubleshooting

### Commands Not Working

- Ensure you're in the Cursor IDE chat interface
- Commands must start with `/`
- Some commands require staged files or specific git states

### Generated Content Issues

- Commands analyze git history and code changes
- Ensure your changes are committed or staged appropriately
- For PR commands, ensure you're on a feature branch

### AGENTS.md Not Being Followed

- The file is automatically loaded as workspace rules
- If AI-generated code doesn't follow guidelines, explicitly reference `AGENTS.md` in your request
- Check that the file exists at the project root

---

## Summary

Cursor commands automate common development tasks and ensure consistency. The `AGENTS.md` file provides comprehensive guidelines for AI-assisted development. Together, they help maintain code quality and streamline the development workflow.

**Quick Reference**:
- **Documentation**: `/readme-update`, `/wiki-update`
- **Versioning**: `/announce-version`, `/release-new`, `/announce-branch`
- **Git Workflow**: `/git-staged-msg`, `/pr`, `/pr-update`
- **AI Guidelines**: See `AGENTS.md` for development standards

