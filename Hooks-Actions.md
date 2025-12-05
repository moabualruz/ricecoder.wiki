# Hooks Actions Guide

**Status**: ✅ Complete

**Last Updated**: December 5, 2025

---

## Overview

This guide documents all action types that hooks can execute. Actions define what happens when a hook is triggered.

## Action Types

Hooks support four action types:

1. **Command**: Execute shell commands
2. **Tool Call**: Call ricecoder tools with parameter binding
3. **AI Prompt**: Send prompts to AI assistants
4. **Chain**: Execute multiple hooks in sequence

## Command Action

Execute a shell command when a hook is triggered.

### Configuration

```yaml
action:
  type: "command"
  command: "prettier"
  args:
    - "--write"
    - "{{file_path}}"
  timeout_ms: 5000
  capture_output: true
```

### Properties

- **command** (required): Command to execute
- **args** (optional): Command arguments (supports variable substitution)
- **timeout_ms** (optional): Timeout in milliseconds (default: 30000)
- **capture_output** (optional): Capture command output (default: true)

### Examples

#### Example 1: Format Files

```yaml
action:
  type: "command"
  command: "prettier"
  args:
    - "--write"
    - "{{file_path}}"
```

#### Example 2: Run Tests

```yaml
action:
  type: "command"
  command: "npm"
  args:
    - "test"
    - "--"
    - "{{file_path}}"
  timeout_ms: 60000
```

#### Example 3: Git Operations

```yaml
action:
  type: "command"
  command: "git"
  args:
    - "add"
    - "{{file_path}}"
```

### Error Handling

If command execution fails:
- Exit code is captured
- Error message is logged
- Hook status is marked as failed
- Other hooks continue executing

## Tool Call Action

Call ricecoder tools directly with parameter binding from event context.

### Configuration

```yaml
action:
  type: "tool_call"
  tool_name: "code_formatter"
  tool_path: "/usr/local/bin/prettier"
  parameters:
    file_path: "{{file_path}}"
    output_dir: "/tmp/formatted"
    style: "prettier"
  timeout_ms: 10000
```

### Properties

- **tool_name** (required): Name of the tool
- **tool_path** (required): Path to tool executable or handler
- **parameters** (optional): Tool parameters (supports variable substitution)
- **timeout_ms** (optional): Timeout in milliseconds (default: 30000)

### Parameter Binding

Parameters are bound from event context using variable substitution:

```yaml
parameters:
  file_path: "{{file_path}}"           # From event context
  output_dir: "/tmp/formatted"         # Literal value
  style: "prettier"                    # Literal value
  timestamp: "{{timestamp}}"           # From event context
```

### Tool Path Resolution

Tool paths can be:
- **Absolute path**: `/usr/local/bin/prettier`
- **Relative path**: `./tools/formatter`
- **Internal handler**: `ricecoder::tools::formatter`

### Examples

#### Example 1: Code Formatter

```yaml
action:
  type: "tool_call"
  tool_name: "code_formatter"
  tool_path: "/usr/local/bin/prettier"
  parameters:
    file_path: "{{file_path}}"
    style: "prettier"
```

#### Example 2: Linter

```yaml
action:
  type: "tool_call"
  tool_name: "linter"
  tool_path: "./tools/eslint"
  parameters:
    file_path: "{{file_path}}"
    config: ".eslintrc.json"
```

#### Example 3: Custom Tool

```yaml
action:
  type: "tool_call"
  tool_name: "custom_analyzer"
  tool_path: "ricecoder::tools::analyzer"
  parameters:
    file_path: "{{file_path}}"
    analysis_type: "security"
```

### Error Handling

If tool execution fails:
- Error message is captured
- Hook status is marked as failed
- Other hooks continue executing

## AI Prompt Action

Send prompts to an AI assistant with event context variables.

### Configuration

```yaml
action:
  type: "ai_prompt"
  prompt_template: |
    Review this code change:
    File: {{file_path}}
    Old hash: {{old_hash}}
    New hash: {{new_hash}}
    
    Provide feedback on the changes.
  model: "gpt-4"
  temperature: 0.7
  max_tokens: 2000
  stream: true
```

### Properties

- **prompt_template** (required): Prompt template (supports variable substitution)
- **model** (optional): AI model to use (default: configured default)
- **temperature** (optional): Temperature for AI response (0.0-1.0, default: 0.7)
- **max_tokens** (optional): Maximum tokens in response (default: 2000)
- **stream** (optional): Stream response (default: false)

### Variable Substitution

Variables are substituted in the prompt template before sending to AI:

```yaml
prompt_template: |
  Review this code change:
  File: {{file_path}}
  Old hash: {{old_hash}}
  New hash: {{new_hash}}
  
  Provide feedback.
```

### Examples

#### Example 1: Code Review

```yaml
action:
  type: "ai_prompt"
  prompt_template: |
    Review this code change:
    File: {{file_path}}
    Old hash: {{old_hash}}
    New hash: {{new_hash}}
    
    Provide constructive feedback on the changes.
  model: "gpt-4"
  temperature: 0.7
  stream: true
```

#### Example 2: Bug Analysis

```yaml
action:
  type: "ai_prompt"
  prompt_template: |
    Analyze this test failure:
    Test file: {{test_file}}
    Failed tests: {{failed_count}}
    Error: {{error_message}}
    
    Suggest fixes.
  model: "gpt-4"
  temperature: 0.5
```

#### Example 3: Documentation Generation

```yaml
action:
  type: "ai_prompt"
  prompt_template: |
    Generate documentation for this code:
    File: {{file_path}}
    
    Create clear, concise documentation.
  model: "gpt-4"
  temperature: 0.3
  max_tokens: 4000
```

### Streaming Responses

Enable streaming for real-time response display:

```yaml
action:
  type: "ai_prompt"
  prompt_template: "Review this code..."
  stream: true
```

### Error Handling

If AI prompt execution fails:
- Error message is captured
- Hook status is marked as failed
- Other hooks continue executing

## Chain Action

Execute multiple hooks in sequence with optional output passing.

### Configuration

```yaml
action:
  type: "chain"
  hook_ids:
    - "format-hook-id"
    - "lint-hook-id"
    - "test-hook-id"
  pass_output: true
```

### Properties

- **hook_ids** (required): List of hook IDs to execute in sequence
- **pass_output** (optional): Pass previous hook output as context (default: false)

### Execution Flow

Hooks in a chain execute sequentially:

1. Execute first hook
2. Capture output
3. If `pass_output: true`, pass output to next hook as context
4. Execute next hook
5. Repeat until all hooks complete

### Examples

#### Example 1: Format and Lint

```yaml
action:
  type: "chain"
  hook_ids:
    - "format-hook"
    - "lint-hook"
  pass_output: false
```

#### Example 2: Format, Lint, and Test

```yaml
action:
  type: "chain"
  hook_ids:
    - "format-hook"
    - "lint-hook"
    - "test-hook"
  pass_output: true
```

#### Example 3: Analysis Pipeline

```yaml
action:
  type: "chain"
  hook_ids:
    - "security-analysis"
    - "performance-analysis"
    - "code-review"
  pass_output: true
```

### Error Handling

If a hook in the chain fails:
- Error is logged
- Remaining hooks in chain are skipped
- Chain status is marked as failed

## Timeout Handling

All actions support timeouts to prevent long-running operations from blocking:

```yaml
action:
  type: "command"
  command: "long-running-task"
  timeout_ms: 30000  # 30 seconds
```

If an action exceeds its timeout:
- Action is terminated
- Hook status is marked as timeout
- Other hooks continue executing

## Output Capture

Command and tool call actions can capture output:

```yaml
action:
  type: "command"
  command: "echo"
  args:
    - "Hello"
  capture_output: true
```

Captured output is:
- Stored in hook result
- Available to subsequent hooks in chains
- Logged for debugging

## Error Handling

All actions implement graceful error handling:

1. **Execution Error**: Action fails to execute
   - Error message is captured
   - Hook status is marked as failed
   - Other hooks continue

2. **Timeout**: Action exceeds timeout
   - Action is terminated
   - Hook status is marked as timeout
   - Other hooks continue

3. **Invalid Parameters**: Parameters are invalid
   - Error message is captured
   - Hook status is marked as failed
   - Other hooks continue

## Troubleshooting

### Command Not Found

**Problem**: Command action fails with "command not found".

**Solutions**:
1. Verify command is in PATH
2. Use absolute path to command
3. Check command is executable
4. Verify command name is correct

### Tool Call Fails

**Problem**: Tool call action fails.

**Solutions**:
1. Verify tool path is correct
2. Check tool is executable
3. Verify parameters are correct
4. Check tool supports the parameters

### AI Prompt Fails

**Problem**: AI prompt action fails.

**Solutions**:
1. Verify AI model is configured
2. Check API key is valid
3. Verify prompt template is valid
4. Check network connectivity

### Chain Fails

**Problem**: Chain action fails.

**Solutions**:
1. Verify all hook IDs exist
2. Check individual hooks execute correctly
3. Verify hook dependencies are met
4. Check output passing is configured correctly

## See Also

- [Hooks System Guide](./Hooks-System.md) - Main hooks guide
- [Hooks Configuration Guide](./Hooks-Configuration.md) - Configuration options
- [Hooks Events Guide](./Hooks-Events.md) - Available events
- [Hooks Variables Guide](./Hooks-Variables.md) - Variable reference
- [Troubleshooting Guide](./Troubleshooting.md) - General troubleshooting

---

*Last updated: December 5, 2025*
