# MCP Tool Permissions

**Status**: ✅ Complete

**Last Updated**: December 6, 2025

---

## Overview

Tool permissions control which tools agents can access. Permissions are evaluated in order; the first matching rule is applied. This guide covers configuring permissions with granular control and wildcard patterns.

## Configuration File

**Location**: `.ricecoder/permissions.yaml`

**Format**: YAML

## Configuration Structure

```yaml
permissions:
  - pattern: <tool-id-pattern>
    level: <allow|ask|deny>
    agent_id: <agent-id>  # Optional: per-agent override
```

## Field Reference

### pattern (required)

Tool ID pattern to match. Supports wildcards:
- `*` matches any characters
- `?` matches single character
- Exact match for specific tool ID

**Examples**:
- `database-*` - All tools starting with "database-"
- `*-read` - All tools ending with "-read"
- `*` - All tools
- `database-query` - Exact match

### level (required)

Permission level for matching tools.

**Options**:
- `allow` - Execute without asking
- `ask` - Prompt user before executing
- `deny` - Reject execution

### agent_id (optional)

Agent ID for per-agent permission override. Omit for global permissions.

**Format**: Agent identifier

**Example**: `code-analyzer`, `code-generator`

## Permission Levels

### allow

Tool executes immediately without user confirmation.

**Use case**: Safe, frequently-used tools

**Example**:
```yaml
- pattern: "database-read-*"
  level: allow
```

### ask

System prompts user before executing the tool.

**Use case**: Potentially risky operations that need confirmation

**Example**:
```yaml
- pattern: "database-write-*"
  level: ask
```

### deny

Tool execution is rejected; agent cannot use the tool.

**Use case**: Dangerous operations that should never be automated

**Example**:
```yaml
- pattern: "system-shutdown"
  level: deny
```

## Wildcard Patterns

### Asterisk (*)

Matches any characters.

**Examples**:
- `database-*` - Matches: database-query, database-insert, database-delete
- `*-read` - Matches: database-read, api-read, file-read
- `*` - Matches all tools

### Question Mark (?)

Matches single character.

**Examples**:
- `database-?uery` - Matches: database-query, database-query
- `api-v?` - Matches: api-v1, api-v2

### Exact Match

No wildcards for exact tool ID match.

**Examples**:
- `database-query` - Matches only: database-query
- `calculate-sum` - Matches only: calculate-sum

## Rule Evaluation

Rules are evaluated in order; the first matching rule is applied.

**Example**:
```yaml
permissions:
  # Rule 1: Deny all dangerous operations
  - pattern: "dangerous-*"
    level: deny
  
  # Rule 2: Allow database reads
  - pattern: "database-read-*"
    level: allow
  
  # Rule 3: Ask for database writes
  - pattern: "database-write-*"
    level: ask
  
  # Rule 4: Deny everything else
  - pattern: "*"
    level: deny
```

When executing `database-read-users`:
1. Check rule 1: `dangerous-*` - No match
2. Check rule 2: `database-read-*` - Match! → `allow`

## Per-Agent Permissions

Override global permissions for specific agents.

**Example**:
```yaml
permissions:
  # Global: Ask for database writes
  - pattern: "database-write-*"
    level: ask
  
  # Per-agent: Allow for code-generator
  - pattern: "database-write-*"
    level: allow
    agent_id: code-generator
  
  # Per-agent: Deny for code-analyzer
  - pattern: "database-write-*"
    level: deny
    agent_id: code-analyzer
```

When `code-generator` executes `database-write-users`:
1. Check per-agent rules first
2. Find: `database-write-*` with `agent_id: code-generator` → `allow`

When `code-analyzer` executes `database-write-users`:
1. Check per-agent rules first
2. Find: `database-write-*` with `agent_id: code-analyzer` → `deny`

## Examples

### Example 1: Basic Permissions

```yaml
permissions:
  # Allow all database reads
  - pattern: "database-read-*"
    level: allow
  
  # Ask for database writes
  - pattern: "database-write-*"
    level: ask
  
  # Deny dangerous operations
  - pattern: "dangerous-*"
    level: deny
  
  # Deny everything else
  - pattern: "*"
    level: deny
```

### Example 2: API Permissions

```yaml
permissions:
  # Allow safe API calls
  - pattern: "api-get-*"
    level: allow
  
  - pattern: "api-list-*"
    level: allow
  
  # Ask for API modifications
  - pattern: "api-post-*"
    level: ask
  
  - pattern: "api-put-*"
    level: ask
  
  - pattern: "api-delete-*"
    level: ask
  
  # Deny everything else
  - pattern: "*"
    level: deny
```

### Example 3: Per-Agent Permissions

```yaml
permissions:
  # Global: Ask for file operations
  - pattern: "file-*"
    level: ask
  
  # Code generator can write files
  - pattern: "file-write-*"
    level: allow
    agent_id: code-generator
  
  # Code analyzer can only read files
  - pattern: "file-write-*"
    level: deny
    agent_id: code-analyzer
  
  # Allow file reads for all
  - pattern: "file-read-*"
    level: allow
```

### Example 4: Complex Permissions

```yaml
permissions:
  # Tier 1: Deny dangerous operations
  - pattern: "system-*"
    level: deny
  
  - pattern: "admin-*"
    level: deny
  
  # Tier 2: Allow safe operations
  - pattern: "database-read-*"
    level: allow
  
  - pattern: "api-get-*"
    level: allow
  
  - pattern: "file-read-*"
    level: allow
  
  # Tier 3: Ask for modifications
  - pattern: "database-write-*"
    level: ask
  
  - pattern: "api-post-*"
    level: ask
  
  - pattern: "api-put-*"
    level: ask
  
  - pattern: "api-delete-*"
    level: ask
  
  - pattern: "file-write-*"
    level: ask
  
  # Tier 4: Per-agent overrides
  - pattern: "database-write-*"
    level: allow
    agent_id: data-processor
  
  - pattern: "file-write-*"
    level: allow
    agent_id: code-generator
  
  # Tier 5: Deny everything else
  - pattern: "*"
    level: deny
```

### Example 5: Category-Based Permissions

```yaml
permissions:
  # Math tools: Allow all
  - pattern: "math-*"
    level: allow
  
  # Validation tools: Allow all
  - pattern: "validation-*"
    level: allow
  
  # Database tools: Ask for writes
  - pattern: "database-read-*"
    level: allow
  
  - pattern: "database-write-*"
    level: ask
  
  # API tools: Ask for modifications
  - pattern: "api-get-*"
    level: allow
  
  - pattern: "api-post-*"
    level: ask
  
  - pattern: "api-put-*"
    level: ask
  
  - pattern: "api-delete-*"
    level: ask
  
  # File tools: Ask for writes
  - pattern: "file-read-*"
    level: allow
  
  - pattern: "file-write-*"
    level: ask
  
  # Deny everything else
  - pattern: "*"
    level: deny
```

## Configuration Loading

Configurations are loaded from multiple sources in priority order:

1. **Project-level**: `.ricecoder/permissions.yaml`
2. **User-level**: `~/.ricecoder/permissions.yaml`
3. **Built-in defaults**: Allow all tools

Later configurations override earlier ones.

## Hot-Reload

Configuration changes are automatically detected and applied:

```bash
# Edit configuration
nano .ricecoder/permissions.yaml

# Changes are automatically applied
# Or manually trigger reload
ricecoder config reload
```

## Validation

Configuration is validated on load:

```bash
# Validate configuration
ricecoder config validate

# Output:
# ✓ Configuration is valid
# ✓ All patterns are valid
# ✓ All agent IDs are recognized
```

## Checking Permissions

### Check Tool Permission

```bash
ricecoder tools info database-query
```

Output:
```
Tool: database-query
Server: database-server
Description: Execute database queries
Category: database

Permissions: allow (global)
```

### Check All Permissions

```bash
ricecoder permissions list
```

Output:
```
Global Permissions:
  database-read-*: allow
  database-write-*: ask
  dangerous-*: deny
  *: deny

Per-Agent Permissions:
  code-generator:
    database-write-*: allow
    file-write-*: allow
  
  code-analyzer:
    database-write-*: deny
    file-write-*: deny
```

### Test Permission

```bash
ricecoder tools invoke database-query --dry-run
```

Output:
```
Tool: database-query
Permission: allow
Status: Would execute without confirmation
```

## Troubleshooting

### Permission Denied

**Error**: `Permission denied for tool 'database-write-users'`

**Checklist**:
- [ ] Check permission configuration
- [ ] Verify wildcard patterns match tool ID
- [ ] Check per-agent permissions
- [ ] Verify permission level is not "deny"

**Debug**:
```bash
# Check tool permissions
ricecoder tools info database-write-users

# Check permission configuration
cat .ricecoder/permissions.yaml

# Test permission
ricecoder tools invoke database-write-users --dry-run
```

### Unexpected Permission Level

**Problem**: Tool has unexpected permission level

**Checklist**:
- [ ] Check rule order (first match wins)
- [ ] Verify wildcard patterns
- [ ] Check per-agent permissions override global
- [ ] Verify configuration is loaded

**Debug**:
```bash
# List all permissions
ricecoder permissions list

# Check specific tool
ricecoder tools info <tool-id>

# Reload configuration
ricecoder config reload
```

### Wildcard Pattern Not Matching

**Problem**: Wildcard pattern doesn't match expected tools

**Checklist**:
- [ ] Verify pattern syntax
- [ ] Check tool IDs match pattern
- [ ] Test pattern with examples
- [ ] Verify no typos in pattern

**Debug**:
```bash
# List tools matching pattern
ricecoder tools search --pattern "database-*"

# Test pattern
ricecoder permissions test --pattern "database-*" --tool "database-query"
```

## Best Practices

### 1. Deny by Default

Start with denying everything, then explicitly allow safe operations:

```yaml
permissions:
  # Allow safe operations
  - pattern: "database-read-*"
    level: allow
  
  - pattern: "api-get-*"
    level: allow
  
  # Deny everything else
  - pattern: "*"
    level: deny
```

### 2. Use Specific Patterns

Use specific patterns instead of broad wildcards:

```yaml
# Good: Specific patterns
- pattern: "database-read-*"
  level: allow

- pattern: "database-write-*"
  level: ask

# Bad: Too broad
- pattern: "database-*"
  level: allow
```

### 3. Organize by Category

Group permissions by tool category:

```yaml
# Database tools
- pattern: "database-read-*"
  level: allow

- pattern: "database-write-*"
  level: ask

# API tools
- pattern: "api-get-*"
  level: allow

- pattern: "api-post-*"
  level: ask
```

### 4. Use Per-Agent Permissions

Override global permissions for specific agents:

```yaml
# Global: Ask for writes
- pattern: "database-write-*"
  level: ask

# Per-agent: Allow for data processor
- pattern: "database-write-*"
  level: allow
  agent_id: data-processor
```

### 5. Document Permissions

Add comments explaining permission rules:

```yaml
permissions:
  # Tier 1: Deny dangerous operations
  - pattern: "system-*"
    level: deny
  
  # Tier 2: Allow safe reads
  - pattern: "database-read-*"
    level: allow
  
  # Tier 3: Ask for modifications
  - pattern: "database-write-*"
    level: ask
  
  # Tier 4: Deny everything else
  - pattern: "*"
    level: deny
```

## See Also

- [MCP Integration](./MCP-Integration.md)
- [MCP Server Configuration](./MCP-Server-Configuration.md)
- [Custom Tool Definition](./MCP-Custom-Tools.md)
- [Configuration Guide](./Configuration.md)

---

*Last updated: December 6, 2025*
