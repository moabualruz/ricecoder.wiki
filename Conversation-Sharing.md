# Conversation Sharing

**Status**: ✅ Complete

**Phase**: Phase 2 - Alpha Enhanced

**Last Updated**: December 8, 2025

---

## Overview

The Conversation Sharing feature enables developers to share sessions with team members via shareable links with read-only access and permission-based data filtering. Share sessions to collaborate, get feedback, or document decisions without allowing modifications. Each share link is unique, secure, and can be configured with expiration times and permission controls.

## Key Features

- **Shareable Links**: Generate unique, secure links for sharing sessions
- **Read-Only Access**: Viewers cannot modify shared sessions
- **Permission Control**: Configure what data is shared (history, context)
- **Expiration Management**: Optional time-based expiration for shares
- **Share Management**: List, revoke, and manage all active shares
- **Session Metadata**: Display session information and sharing details
- **Automatic Cleanup**: Expired shares are automatically removed
- **Session Deletion**: All shares invalidated when session is deleted

## Installation & Setup

Conversation Sharing is built into RiceCoder and enabled by default. No additional installation is required.

### Configuration

Configure sharing in `.ricecoder/config.yaml`:

```yaml
sharing:
  # Default expiration time in seconds (0 = no expiration)
  default_expiration: 86400  # 24 hours
  
  # Maximum expiration time in seconds
  max_expiration: 604800  # 7 days
  
  # Include history by default
  include_history_default: true
  
  # Include context by default
  include_context_default: true
  
  # Cleanup interval for expired shares (seconds)
  cleanup_interval: 3600  # 1 hour
```

## How to Use

### Basic Usage: Creating and Sharing Sessions

Generate a shareable link:

```bash
# In the TUI, press Ctrl+Shift+S to share the active session
# Or use CLI command:
rice share

# Output: Share link: 550e8400-e29b-41d4-a716-446655440000
```

Share with default permissions:

```bash
# Generate link with default settings
rice share

# Link includes:
# - Full conversation history
# - Project context and files
# - No expiration (permanent)
```

Share with custom permissions:

```bash
# Generate link with custom expiration (1 hour)
rice share --expires-in 3600

# Generate link without history
rice share --no-history

# Generate link without context
rice share --no-context

# Combine options
rice share --expires-in 3600 --no-history --no-context
```

### Advanced Usage: Share Management

List all active shares:

```bash
# View all shares for current user
rice share list

# Output:
# Share ID                              Session ID  Created At           Expires At           Permissions
# 550e8400-e29b-41d4-a716-446655440000 session-1   2025-12-08 10:30:00  2025-12-09 10:30:00  History: Yes, Context: Yes
# 6ba7b810-9dad-11d1-80b4-00c04fd430c8 session-2   2025-12-08 11:00:00  Never                History: No, Context: Yes
```

View share details:

```bash
# Get detailed information about a share
rice share info 550e8400-e29b-41d4-a716-446655440000

# Output:
# Share ID: 550e8400-e29b-41d4-a716-446655440000
# Session ID: session-1
# Session Name: Project Review
# Created At: 2025-12-08 10:30:00
# Expires At: 2025-12-09 10:30:00
# Permissions:
#   - Read-Only: Yes
#   - History: Yes
#   - Context: Yes
# Messages: 42
# Context Files: 5
```

Revoke a share:

```bash
# Immediately invalidate a share
rice share revoke 550e8400-e29b-41d4-a716-446655440000

# Output: Share 550e8400-e29b-41d4-a716-446655440000 revoked successfully
```

### Accessing Shared Sessions

View a shared session:

```bash
# Access a shared session via link
rice share view 550e8400-e29b-41d4-a716-446655440000

# Display:
# Shared Session: Project Review
# [Read-Only] [History: Yes] [Context: Yes]
# Created: 2025-12-08 10:30:00
# Expires: 2025-12-09 10:30:00
#
# Messages (42 total):
# [1/42] User: What's the best approach for error handling?
# [2/42] Assistant: Consider using Result types with custom error types...
# ...
```

Navigate through long sessions:

```bash
# In the TUI, use arrow keys or Page Up/Down to navigate
# Display shows: Message 1-10 of 42
# Press 'n' for next page, 'p' for previous page
# Press 'g' to go to specific message number
```

Import a shared session:

```bash
# Create a local copy of a shared session
rice share view 550e8400-e29b-41d4-a716-446655440000 --import

# Output: Session imported as "Project Review (shared)"
# New session created with shared content
# Can now be edited and modified locally
```

## Permission Flags

### History Permission

Controls whether conversation history is included in the share:

```bash
# Include history (default)
rice share --include-history

# Exclude history
rice share --no-history

# When excluded, viewers see:
# "History excluded from this share"
```

### Context Permission

Controls whether project context and files are included:

```bash
# Include context (default)
rice share --include-context

# Exclude context
rice share --no-context

# When excluded, viewers see:
# "Context excluded from this share"
```

### Read-Only Permission

Always enforced for shared sessions:

```bash
# Shared sessions are always read-only
# Viewers cannot:
# - Edit messages
# - Execute commands
# - Add context files
# - Modify session settings

# Attempting modifications shows:
# "Error: Cannot modify read-only session"
```

## Expiration

### Setting Expiration

Configure expiration time when creating a share:

```bash
# No expiration (permanent)
rice share

# 1 hour expiration
rice share --expires-in 3600

# 24 hours expiration
rice share --expires-in 86400

# 7 days expiration
rice share --expires-in 604800
```

### Expiration Behavior

Expired shares are automatically cleaned up:

```bash
# Accessing an expired share shows:
# "Error: Share has expired"

# Expired shares are removed from the list:
rice share list
# (expired shares not shown)

# Cleanup runs automatically every hour
# Can be triggered manually:
rice share cleanup
```

## Examples

### Example 1: Code Review Sharing

Share a session for code review:

```bash
# Create a session with code review discussion
rice chat

# Generate shareable link
rice share --expires-in 86400  # 24 hours

# Share link with team
# Team members access the link
# View code and discussion history
# Provide feedback in comments (if enabled)
```

### Example 2: Decision Documentation

Share a session documenting architectural decisions:

```bash
# Create session with decision discussion
rice chat

# Generate permanent link (no expiration)
rice share

# Add to project documentation
# Team members can reference the decision
# View the reasoning and discussion
```

### Example 3: Onboarding New Team Members

Share sessions to help onboard new developers:

```bash
# Create session with project setup discussion
rice chat

# Generate link without context (just history)
rice share --no-context --expires-in 604800  # 7 days

# Share with new team member
# They see the discussion and decisions
# Can import to create local copy
```

### Example 4: Temporary Collaboration

Share a session for temporary collaboration:

```bash
# Create session for pair programming
rice chat

# Generate link with short expiration
rice share --expires-in 1800  # 30 minutes

# Share with collaborator
# They view the session in real-time
# Link expires after 30 minutes
```

### Example 5: Privacy-Conscious Sharing

Share only conversation history without context:

```bash
# Create session with sensitive context
rice chat

# Generate link without context files
rice share --no-context --expires-in 3600

# Share with external reviewer
# They see discussion but not sensitive files
# Link expires after 1 hour
```

## Troubleshooting

### Issue: Share link not working

**Solution**: Check if the share has expired or been revoked:

```bash
# Verify share exists
rice share list

# Check share details
rice share info <share-id>

# If expired, generate a new share
rice share
```

### Issue: Cannot access shared session

**Solution**: Ensure you have the correct share ID:

```bash
# Verify share ID format (should be UUID)
# Example: 550e8400-e29b-41d4-a716-446655440000

# Try accessing again
rice share view <share-id>

# If still failing, check error message
# May indicate share is revoked or session deleted
```

### Issue: Shared session shows "History excluded"

**Solution**: Generate a new share with history included:

```bash
# Current share was created with --no-history
# Generate new share with history
rice share --include-history

# Share the new link instead
```

### Issue: Shared session shows "Context excluded"

**Solution**: Generate a new share with context included:

```bash
# Current share was created with --no-context
# Generate new share with context
rice share --include-context

# Share the new link instead
```

### Issue: Share link expired

**Solution**: Generate a new share with longer expiration:

```bash
# Previous share expired
# Generate new share with longer expiration
rice share --expires-in 604800  # 7 days

# Share the new link
```

### Issue: Too many active shares

**Solution**: Revoke old shares to clean up:

```bash
# List all shares
rice share list

# Revoke old shares
rice share revoke <old-share-id>

# Create new share
rice share
```

## Performance

- **Link Generation**: < 100ms
- **Share Lookup**: < 50ms
- **Session Filtering**: < 500ms for typical session
- **Share List**: < 200ms
- **Automatic Cleanup**: Runs every hour, < 1 second

## Limitations

- Shared sessions are always read-only (no modifications allowed)
- Share links are unlisted (only accessible via direct link)
- Maximum expiration time: 7 days (configurable)
- Shared sessions cannot be edited or deleted by viewers
- Share links are not password-protected (rely on link secrecy)

## Security Considerations

- Share IDs are UUIDs (cryptographically random, unpredictable)
- Read-only enforcement prevents modifications
- Expiration prevents indefinite access
- Revocation provides immediate access control
- Session deletion invalidates all shares
- No authentication required for viewing (shares are unlisted)

## See Also

- [Sessions](./Sessions.md) - Session management and persistence
- [Multi-Agent Framework](./Multi-Agent-Framework.md) - Agent execution and composition
- [TUI Interface](./TUI-Interface.md) - Terminal user interface guide
- [Configuration](./Configuration.md) - RiceCoder configuration
- [Architecture Overview](./Architecture-Overview.md) - System architecture
- [Contributing Guide](./Contributing.md) - How to contribute

---

*Last updated: December 8, 2025*
