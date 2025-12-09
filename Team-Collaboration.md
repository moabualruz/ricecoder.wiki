# Team Collaboration

**Status**: ✅ Complete

**Phase**: Phase 7 - Integration Features

**Last Updated**: December 9, 2025

---

## Overview

The Team Collaboration feature enables teams to work together effectively within RiceCoder. Create team workspaces, share knowledge bases, manage permissions, and collaborate on projects with shared standards and approval workflows. Teams can inherit standards from parent teams, enforce coding guidelines, and maintain shared context across projects.

## Key Features

- **Team Workspaces**: Create and manage team workspaces
- **Shared Knowledge Base**: Share resources and documentation
- **Permission Management**: Fine-grained role-based access control
- **Shared Standards**: Inherit and enforce team standards
- **Approval Workflows**: Require approval for critical operations
- **Team Roles**: Admin, Lead, Developer, Viewer roles
- **Audit Logging**: Track all team activities
- **Team Invitations**: Invite members with role assignment

## Installation & Setup

### Prerequisites

- RiceCoder v0.1.7 or later
- Team admin access
- GitHub or other identity provider (optional)

### Configuration

Configure team collaboration in `.ricecoder/config.yaml`:

```yaml
team:
  # Team name
  name: "My Team"
  
  # Team ID (auto-generated)
  id: "team-12345"
  
  # Team workspace directory
  workspace: ~/.ricecoder/teams/my-team
  
  # Enable shared knowledge base
  shared_kb: true
  
  # Enable approval workflows
  approval_workflows: true
  
  # Default role for new members
  default_role: developer
  
  # Require approval for:
  approval_required:
    - code_generation
    - refactoring
    - deployment
```

## How to Use

### Team Management

Create a new team:

```bash
# Create team
rice team create "My Team"

# Output:
# Team created: My Team
# Team ID: team-12345
# Workspace: ~/.ricecoder/teams/my-team
```

List teams:

```bash
# List all teams
rice team list

# Output:
# Teams:
# 1. My Team (team-12345) - Admin
# 2. Project Team (team-67890) - Developer
```

Switch to a team:

```bash
# Switch to team
rice team switch "My Team"

# Output:
# Switched to team: My Team
```

View team details:

```bash
# Get team information
rice team info

# Output:
# Team: My Team
# ID: team-12345
# Members: 5
# Roles: Admin (1), Lead (2), Developer (2)
# Created: 2025-12-01
# Updated: 2025-12-09
```

### Member Management

Invite team members:

```bash
# Invite member with role
rice team invite user@example.com --role developer

# Invite with specific permissions
rice team invite user@example.com --role lead --permissions code-review,approval

# Invite multiple members
rice team invite-batch members.csv --role developer
```

List team members:

```bash
# List all members
rice team members

# Output:
# Members:
# 1. Alice (alice@example.com) - Admin
# 2. Bob (bob@example.com) - Lead
# 3. Charlie (charlie@example.com) - Developer
# 4. Diana (diana@example.com) - Developer
# 5. Eve (eve@example.com) - Viewer
```

Manage member roles:

```bash
# Change member role
rice team member-role alice@example.com --role lead

# Add permissions to member
rice team member-permissions bob@example.com --add code-review

# Remove permissions from member
rice team member-permissions bob@example.com --remove deployment

# Remove member from team
rice team member-remove eve@example.com
```

### Shared Knowledge Base

Create shared resources:

```bash
# Create shared document
rice team kb create "Architecture Guide"

# Add content to document
rice team kb edit "Architecture Guide"

# List shared documents
rice team kb list

# View document
rice team kb view "Architecture Guide"

# Delete document
rice team kb delete "Architecture Guide"
```

Share code snippets:

```bash
# Share code snippet
rice team kb snippet create "Error Handling Pattern"

# Add snippet content
rice team kb snippet edit "Error Handling Pattern"

# List snippets
rice team kb snippet list

# Use snippet in conversation
rice team kb snippet use "Error Handling Pattern"
```

Share templates:

```bash
# Create shared template
rice team kb template create "PR Template"

# Edit template
rice team kb template edit "PR Template"

# List templates
rice team kb template list

# Use template
rice team kb template use "PR Template"
```

### Shared Standards

Define team standards:

```bash
# Create team standards
rice team standards create

# Interactive prompt:
# Standard name: Rust Code Style
# Description: Team Rust coding standards
# Rules: (edit in editor)

# View standards
rice team standards view

# Apply standards to project
rice team standards apply --project myproject

# Enforce standards
rice team standards enforce --strict
```

Inherit standards from parent team:

```bash
# Set parent team
rice team parent set "Parent Team"

# Inherit standards
rice team standards inherit

# View inherited standards
rice team standards view --inherited

# Override inherited standard
rice team standards override "Rust Code Style"
```

### Approval Workflows

Configure approval requirements:

```bash
# Require approval for code generation
rice team approval require code-generation --approvers 1

# Require approval for refactoring
rice team approval require refactoring --approvers 2

# Require approval for deployment
rice team approval require deployment --approvers 3

# View approval requirements
rice team approval list
```

Request approval:

```bash
# Request approval for code generation
rice team approval request code-generation

# Interactive prompt:
# Title: Generate user authentication module
# Description: (auto-filled from conversation)
# Reviewers: @alice, @bob

# View pending approvals
rice team approval pending

# View approval status
rice team approval status <request-id>
```

Approve requests:

```bash
# Approve request
rice team approval approve <request-id>

# Approve with comment
rice team approval approve <request-id> --comment "Looks good!"

# Reject request
rice team approval reject <request-id> --reason "Needs more testing"

# View approval history
rice team approval history
```

### Audit Logging

View team activity:

```bash
# View recent activity
rice team audit log

# Output:
# Activity Log:
# 2025-12-09 10:30:00 alice@example.com created PR #123
# 2025-12-09 10:25:00 bob@example.com approved PR #122
# 2025-12-09 10:20:00 charlie@example.com generated code
# 2025-12-09 10:15:00 diana@example.com created issue #456

# Filter by user
rice team audit log --user alice@example.com

# Filter by action
rice team audit log --action code-generation

# Filter by date range
rice team audit log --from 2025-12-01 --to 2025-12-09

# Export audit log
rice team audit log --export audit.csv
```

## Advanced Usage

### Team Hierarchies

Create team hierarchies:

```bash
# Create parent team
rice team create "Organization"

# Create child team
rice team create "Frontend Team" --parent "Organization"

# Create nested team
rice team create "React Specialists" --parent "Frontend Team"

# View team hierarchy
rice team hierarchy

# Output:
# Organization
# ├── Frontend Team
# │   ├── React Specialists
# │   └── Vue Specialists
# └── Backend Team
#     ├── Rust Team
#     └── Go Team
```

### Permission Inheritance

Configure permission inheritance:

```bash
# Enable permission inheritance
rice team permissions inherit --enable

# View inherited permissions
rice team permissions view --inherited

# Override inherited permission
rice team permissions override --permission code-review --value allow

# Reset to inherited permissions
rice team permissions reset
```

### Team Policies

Define team policies:

```bash
# Create policy
rice team policy create "Code Review Policy"

# Define policy rules
rice team policy rule add "Require 2 approvals for main branch"
rice team policy rule add "Require tests for all PRs"
rice team policy rule add "Require documentation updates"

# Enforce policy
rice team policy enforce "Code Review Policy"

# View policies
rice team policy list

# View policy details
rice team policy view "Code Review Policy"
```

## Examples

### Example 1: Multi-Team Organization

Set up organization with multiple teams:

```bash
# Create organization team
rice team create "Acme Corp"

# Create department teams
rice team create "Engineering" --parent "Acme Corp"
rice team create "Product" --parent "Acme Corp"

# Create specialized teams
rice team create "Backend" --parent "Engineering"
rice team create "Frontend" --parent "Engineering"

# Invite members
rice team invite alice@acme.com --role admin --team "Acme Corp"
rice team invite bob@acme.com --role lead --team "Engineering"
rice team invite charlie@acme.com --role developer --team "Backend"
```

### Example 2: Shared Standards Enforcement

Enforce team standards:

```bash
# Create team standards
rice team standards create

# Define Rust standards
# - Use snake_case for variables
# - Use PascalCase for types
# - Require documentation for public APIs
# - Use Result<T, E> for error handling

# Apply to all projects
rice team standards apply --all

# Enforce in CI/CD
rice team standards enforce --strict

# Generate code following standards
rice chat --mode code
# Generated code automatically follows team standards
```

### Example 3: Approval Workflow

Implement approval workflow:

```bash
# Configure approval requirements
rice team approval require code-generation --approvers 2
rice team approval require refactoring --approvers 1
rice team approval require deployment --approvers 3

# Generate code
rice gen --spec my-feature

# Request approval
rice team approval request code-generation

# Reviewers approve
rice team approval approve <request-id>

# Code is applied after approval
```

### Example 4: Knowledge Base Sharing

Build shared knowledge base:

```bash
# Create shared documents
rice team kb create "Architecture Guide"
rice team kb create "API Standards"
rice team kb create "Testing Guidelines"

# Share code patterns
rice team kb snippet create "Error Handling"
rice team kb snippet create "Async Patterns"

# Share templates
rice team kb template create "PR Template"
rice team kb template create "Issue Template"

# Team members use shared resources
rice team kb view "Architecture Guide"
rice team kb snippet use "Error Handling"
rice team kb template use "PR Template"
```

## Troubleshooting

### Issue: Cannot create team

**Solution**: Check permissions and team limits:

```bash
# Verify user role
rice team member-info

# Check team limits
rice team quota

# Contact team admin if limit reached
```

### Issue: Member invitation not received

**Solution**: Verify email and resend invitation:

```bash
# Check invitation status
rice team invite-status user@example.com

# Resend invitation
rice team invite-resend user@example.com

# Check spam folder for invitation email
```

### Issue: Approval workflow stuck

**Solution**: Check approval status and escalate if needed:

```bash
# View pending approvals
rice team approval pending

# Check approval status
rice team approval status <request-id>

# Escalate to team admin
rice team approval escalate <request-id>
```

### Issue: Cannot access shared knowledge base

**Solution**: Check permissions and team membership:

```bash
# Verify team membership
rice team members

# Check document permissions
rice team kb permissions "Document Name"

# Request access from team admin
```

## Performance

- **Team Creation**: < 1 second
- **Member Invitation**: < 2 seconds
- **Approval Request**: < 1 second
- **Knowledge Base Search**: < 500ms
- **Audit Log Query**: < 2 seconds

## Limitations

- Maximum 1000 members per team
- Maximum 10 levels of team hierarchy
- Approval workflows limited to 10 approvers
- Knowledge base limited to 1GB per team
- Audit logs retained for 1 year

## Security Considerations

- All team data encrypted at rest
- Role-based access control enforced
- Audit logging for all operations
- Team invitations require email verification
- Permissions inherited from parent teams
- Regular security audits recommended

## See Also

- [GitHub Integration](./GitHub-Integration.md) - GitHub integration
- [Conversation Sharing](./Conversation-Sharing.md) - Share sessions
- [IDE Integration](./IDE-Integration.md) - IDE plugins
- [Architecture Overview](./Architecture-Overview.md) - System architecture
- [Contributing Guide](./Contributing.md) - How to contribute

---

*Last updated: December 9, 2025*
