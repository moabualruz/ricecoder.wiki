# GitHub Integration

**Status**: ✅ Complete

**Phase**: Phase 7 - Integration Features

**Last Updated**: December 9, 2025

---

## Overview

The GitHub Integration feature enables seamless integration with GitHub repositories. Create pull requests and issues directly from RiceCoder conversations, analyze repository structure, and manage GitHub workflows without leaving the terminal. Automate code review workflows, issue tracking, and repository management through RiceCoder's agent framework.

## Key Features

- **PR Creation**: Create pull requests directly from conversations
- **Issue Creation**: Create GitHub issues with context from discussions
- **Repository Analysis**: Analyze repository structure and dependencies
- **Branch Management**: Create and manage branches from RiceCoder
- **Commit Integration**: Create commits with AI-generated messages
- **Workflow Automation**: Trigger GitHub Actions workflows
- **Issue Linking**: Link conversations to GitHub issues
- **PR Review**: Review PRs and suggest changes
- **Webhook Support**: Receive GitHub events in RiceCoder

## Installation & Setup

### Prerequisites

- GitHub account with repository access
- GitHub Personal Access Token (PAT)
- RiceCoder v0.1.7 or later

### Configuration

Configure GitHub integration in `.ricecoder/config.yaml`:

```yaml
github:
  # GitHub API token (use environment variable for security)
  token: ${GITHUB_TOKEN}
  
  # Default repository (owner/repo format)
  default_repo: myorg/myrepo
  
  # Auto-link issues in conversations
  auto_link_issues: true
  
  # Create commits for generated code
  auto_commit: false
  
  # Webhook port for receiving events
  webhook_port: 8080
  
  # Enable PR creation from conversations
  enable_pr_creation: true
  
  # Enable issue creation from conversations
  enable_issue_creation: true
```

Set GitHub token as environment variable:

```bash
export GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

## How to Use

### Basic Usage: Creating Pull Requests

Create a PR from a conversation:

```bash
# In the TUI, press Ctrl+Shift+P to create a PR
# Or use CLI command:
rice github pr create

# Interactive prompt:
# Repository: myorg/myrepo
# Branch: feature/new-feature
# Title: Add new feature
# Description: (auto-filled from conversation)
# Reviewers: @user1, @user2
```

Create PR with custom options:

```bash
# Create PR with specific branch
rice github pr create --branch feature/my-feature

# Create PR with custom title
rice github pr create --title "Custom PR Title"

# Create PR with reviewers
rice github pr create --reviewers user1,user2

# Create PR with labels
rice github pr create --labels enhancement,documentation

# Create PR with milestone
rice github pr create --milestone "v0.2.0"
```

### Creating Issues

Create a GitHub issue from a conversation:

```bash
# In the TUI, press Ctrl+Shift+I to create an issue
# Or use CLI command:
rice github issue create

# Interactive prompt:
# Repository: myorg/myrepo
# Title: Bug: Error handling issue
# Description: (auto-filled from conversation)
# Labels: bug,high-priority
# Assignees: @user1
```

Create issue with custom options:

```bash
# Create issue with specific labels
rice github issue create --labels bug,urgent

# Create issue with assignees
rice github issue create --assignees user1,user2

# Create issue with milestone
rice github issue create --milestone "v0.2.0"

# Create issue with body from file
rice github issue create --body-file issue-template.md
```

### Repository Analysis

Analyze repository structure:

```bash
# Analyze current repository
rice github analyze

# Output:
# Repository: myorg/myrepo
# Language: Rust
# Stars: 1,234
# Forks: 56
# Open Issues: 12
# Open PRs: 3
# Last Updated: 2025-12-09
# 
# Structure:
# - src/ (main source code)
# - tests/ (test files)
# - docs/ (documentation)
# - .github/workflows/ (CI/CD)
```

Get repository information:

```bash
# Get detailed repo info
rice github repo info myorg/myrepo

# Output:
# Name: myrepo
# Description: A Rust CLI tool
# URL: https://github.com/myorg/myrepo
# Language: Rust
# Topics: rust, cli, automation
# License: MIT
# Created: 2024-01-15
# Updated: 2025-12-09
```

### Branch Management

Create and manage branches:

```bash
# Create a new branch
rice github branch create feature/new-feature

# List branches
rice github branch list

# Switch to branch
rice github branch checkout feature/new-feature

# Delete branch
rice github branch delete feature/old-feature
```

### Commit Integration

Create commits with AI-generated messages:

```bash
# Create commit with auto-generated message
rice github commit --auto-message

# Create commit with custom message
rice github commit --message "Add new feature"

# Create commit from staged changes
rice github commit --staged

# Create commit with specific files
rice github commit --files src/main.rs,src/lib.rs
```

### Workflow Automation

Trigger GitHub Actions workflows:

```bash
# List available workflows
rice github workflow list

# Trigger a workflow
rice github workflow run build

# Trigger workflow with inputs
rice github workflow run deploy --input environment=production

# View workflow runs
rice github workflow runs build

# View workflow run details
rice github workflow run-details <run-id>
```

### Issue Linking

Link conversations to GitHub issues:

```bash
# Link current conversation to issue
rice github link-issue #123

# Link to issue in specific repository
rice github link-issue myorg/myrepo#456

# View linked issues
rice github linked-issues

# Unlink issue
rice github unlink-issue #123
```

### PR Review

Review pull requests:

```bash
# List open PRs
rice github pr list

# View PR details
rice github pr view #789

# Add review comment
rice github pr review #789 --comment "Looks good!"

# Approve PR
rice github pr approve #789

# Request changes
rice github pr request-changes #789 --comment "Please fix this"

# Merge PR
rice github pr merge #789
```

## Advanced Usage

### Webhook Integration

Receive GitHub events in RiceCoder:

```bash
# Start webhook listener
rice github webhook start

# Configure webhook in GitHub:
# 1. Go to repository settings
# 2. Webhooks > Add webhook
# 3. Payload URL: http://your-server:8080/webhook
# 4. Events: Push, Pull request, Issues
# 5. Save

# Events are displayed in RiceCoder:
# [GitHub] Push to main by user1
# [GitHub] PR #123 opened by user2
# [GitHub] Issue #456 created by user3
```

### Automated Workflows

Create automated workflows:

```yaml
# .ricecoder/github-workflows.yaml
workflows:
  - name: auto-review
    trigger: pull_request
    actions:
      - review: code-review-agent
      - comment: "Automated review complete"
  
  - name: auto-issue
    trigger: error
    actions:
      - create-issue: "Error: {{error_message}}"
      - assign: @oncall
```

### Batch Operations

Perform batch operations:

```bash
# Create multiple PRs from branches
rice github pr create-batch --branches feature/*

# Close multiple issues
rice github issue close-batch --labels wontfix

# Add labels to multiple PRs
rice github pr label-batch --labels reviewed --state open
```

## Examples

### Example 1: Code Review Workflow

Automate code review:

```bash
# Create PR from conversation
rice github pr create --title "Add new feature"

# Automatically trigger code review
rice github workflow run code-review

# Review results appear in conversation
# Agent suggests improvements
# Create follow-up PR with fixes
```

### Example 2: Issue Tracking

Track issues from conversations:

```bash
# Create issue from bug discussion
rice github issue create --labels bug,urgent

# Link to conversation
rice github link-issue #123

# Track issue status
rice github issue status #123

# Close issue when fixed
rice github issue close #123
```

### Example 3: Release Management

Manage releases:

```bash
# Create release branch
rice github branch create release/v0.2.0

# Create PR for release
rice github pr create --title "Release v0.2.0"

# Merge PR
rice github pr merge #789

# Create release tag
rice github release create v0.2.0 --notes "Release notes"
```

### Example 4: Automated Deployment

Automate deployment:

```bash
# Create PR with deployment changes
rice github pr create --title "Deploy to production"

# Trigger deployment workflow
rice github workflow run deploy --input environment=production

# Monitor deployment
rice github workflow runs deploy

# Verify deployment success
rice github workflow run-details <run-id>
```

## Troubleshooting

### Issue: GitHub token not found

**Solution**: Set GitHub token as environment variable:

```bash
export GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Or configure in `.ricecoder/config.yaml`:

```yaml
github:
  token: ${GITHUB_TOKEN}
```

### Issue: PR creation fails

**Solution**: Check repository access and permissions:

```bash
# Verify token has repo access
rice github auth verify

# Check repository access
rice github repo info myorg/myrepo

# Ensure branch exists
rice github branch list
```

### Issue: Webhook not receiving events

**Solution**: Verify webhook configuration:

```bash
# Check webhook status
rice github webhook status

# View webhook logs
rice github webhook logs

# Restart webhook listener
rice github webhook restart
```

### Issue: Workflow not triggering

**Solution**: Check workflow configuration:

```bash
# List available workflows
rice github workflow list

# View workflow details
rice github workflow info <workflow-name>

# Check workflow runs
rice github workflow runs <workflow-name>
```

## Performance

- **PR Creation**: < 2 seconds
- **Issue Creation**: < 2 seconds
- **Repository Analysis**: < 5 seconds
- **Branch Operations**: < 1 second
- **Workflow Trigger**: < 3 seconds

## Limitations

- Requires GitHub Personal Access Token
- Limited to GitHub (not GitLab, Gitea, etc.)
- Webhook requires public URL or port forwarding
- Rate limited by GitHub API (60 requests/hour for unauthenticated, 5000/hour for authenticated)

## Security Considerations

- Store GitHub token in environment variable, not in config file
- Use fine-grained personal access tokens with minimal permissions
- Webhook URLs should use HTTPS in production
- Rotate tokens regularly
- Never commit tokens to version control

## See Also

- [Conversation Sharing](./Conversation-Sharing.md) - Share sessions with team
- [Team Collaboration](./Team-Collaboration.md) - Team features
- [IDE Integration](./IDE-Integration.md) - IDE plugins
- [Architecture Overview](./Architecture-Overview.md) - System architecture
- [Contributing Guide](./Contributing.md) - How to contribute

---

*Last updated: December 9, 2025*
