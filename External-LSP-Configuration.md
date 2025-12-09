# External LSP Configuration Guide

**Status**: ✅ Complete

**Phase**: Phase 4 - Alpha Polishing

**Last Updated**: December 5, 2025

---

## Overview

This guide provides detailed configuration options for external LSP servers in ricecoder. Configuration files use YAML format and support a hierarchy of defaults, user settings, and project-specific overrides.

## Configuration Files

### File Locations

Configuration files are loaded in this order (later overrides earlier):

1. **Built-in Defaults**: Bundled with ricecoder
2. **User Configuration**: `~/.ricecoder/lsp-servers.yaml`
3. **Project Configuration**: `.ricecoder/lsp-servers.yaml`
4. **Runtime Overrides**: CLI flags or API calls

### Creating Configuration Files

Create `~/.ricecoder/lsp-servers.yaml` for user-level configuration:

```bash
mkdir -p ~/.ricecoder
touch ~/.ricecoder/lsp-servers.yaml
```

Or create `.ricecoder/lsp-servers.yaml` in your project root for project-specific configuration.

## Global Settings

### Configuration Structure

```yaml
global:
  max_processes: 5
  default_timeout_ms: 5000
  enable_fallback: true
  health_check_interval_ms: 30000

servers:
  # Language configurations go here
```

### Global Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `max_processes` | integer | 5 | Maximum concurrent LSP server processes |
| `default_timeout_ms` | integer | 5000 | Default request timeout in milliseconds |
| `enable_fallback` | boolean | true | Enable fallback to internal providers |
| `health_check_interval_ms` | integer | 30000 | Health check interval in milliseconds |

### Examples

```yaml
# Conservative settings (low resource usage)
global:
  max_processes: 2
  default_timeout_ms: 3000
  enable_fallback: true
  health_check_interval_ms: 60000

# Aggressive settings (high resource usage)
global:
  max_processes: 10
  default_timeout_ms: 10000
  enable_fallback: true
  health_check_interval_ms: 10000
```

## Server Configuration

### Configuration Structure

```yaml
servers:
  language_id:
    - language: language_id
      extensions: [".ext1", ".ext2"]
      executable: server-executable
      args: []
      env: {}
      init_options: {}
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000
      output_mapping: null
```

### Server Options

| Option | Type | Required | Description |
|--------|------|----------|-------------|
| `language` | string | Yes | Language identifier (e.g., "rust", "typescript") |
| `extensions` | array | Yes | File extensions this server handles (e.g., [".rs"]) |
| `executable` | string | Yes | Executable path (can use $PATH) |
| `args` | array | No | Command line arguments |
| `env` | object | No | Environment variables |
| `init_options` | object | No | Initialization options sent to LSP server |
| `enabled` | boolean | No | Whether this server is enabled (default: true) |
| `timeout_ms` | integer | No | Request timeout in milliseconds |
| `max_restarts` | integer | No | Maximum restart attempts (default: 3) |
| `idle_timeout_ms` | integer | No | Idle timeout before shutdown (0 = never) |
| `output_mapping` | object | No | Output transformation rules |

## Built-in Server Configurations

### Rust (rust-analyzer)

```yaml
servers:
  rust:
    - language: rust
      extensions: [".rs"]
      executable: rust-analyzer
      args: []
      env: {}
      enabled: true
      timeout_ms: 10000
      max_restarts: 3
      idle_timeout_ms: 300000
```

**Installation**:
```bash
rustup component add rust-analyzer
```

**Verification**:
```bash
rust-analyzer --version
```

### TypeScript/JavaScript (typescript-language-server)

```yaml
servers:
  typescript:
    - language: typescript
      extensions: [".ts", ".tsx", ".js", ".jsx"]
      executable: typescript-language-server
      args: ["--stdio"]
      env: {}
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000
```

**Installation**:
```bash
npm install -g typescript-language-server
```

**Verification**:
```bash
typescript-language-server --version
```

### Python (pylsp)

```yaml
servers:
  python:
    - language: python
      extensions: [".py"]
      executable: pylsp
      args: []
      env: {}
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000
```

**Installation**:
```bash
pip install python-lsp-server
```

**Verification**:
```bash
pylsp --version
```

### Go (gopls)

```yaml
servers:
  go:
    - language: go
      extensions: [".go"]
      executable: gopls
      args: ["serve"]
      env: {}
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000
```

**Installation**:
```bash
go install github.com/golang/tools/gopls@latest
```

**Verification**:
```bash
gopls version
```

## Advanced Configuration

### Environment Variables

Pass environment variables to LSP servers:

```yaml
servers:
  python:
    - language: python
      extensions: [".py"]
      executable: pylsp
      env:
        PYTHONPATH: "/path/to/project"
        VIRTUAL_ENV: "/path/to/venv"
```

### Initialization Options

Send initialization options to LSP servers:

```yaml
servers:
  rust:
    - language: rust
      extensions: [".rs"]
      executable: rust-analyzer
      init_options:
        checkOnSave:
          command: "clippy"
        completion:
          postfix:
            enable: true
```

### Multiple Servers per Language

Configure multiple servers for the same language (first available is used):

```yaml
servers:
  typescript:
    # Primary server
    - language: typescript
      extensions: [".ts", ".tsx"]
      executable: typescript-language-server
      enabled: true
    # Fallback server
    - language: typescript
      extensions: [".ts", ".tsx"]
      executable: deno
      args: ["lsp"]
      enabled: true
```

### Disabling Servers

Disable a server without removing configuration:

```yaml
servers:
  rust:
    - language: rust
      extensions: [".rs"]
      executable: rust-analyzer
      enabled: false  # Disabled
```

### Custom Timeouts

Set custom timeouts for specific servers:

```yaml
servers:
  rust:
    - language: rust
      extensions: [".rs"]
      executable: rust-analyzer
      timeout_ms: 15000  # 15 seconds for large projects
```

### Idle Timeout

Automatically shutdown idle LSP servers:

```yaml
servers:
  rust:
    - language: rust
      extensions: [".rs"]
      executable: rust-analyzer
      idle_timeout_ms: 600000  # 10 minutes
```

Set to 0 to disable idle shutdown:

```yaml
servers:
  rust:
    - language: rust
      extensions: [".rs"]
      executable: rust-analyzer
      idle_timeout_ms: 0  # Never shutdown
```

## Output Mapping

### Overview

Output mapping allows transforming LSP server responses to ricecoder models using configuration-driven rules. This enables support for LSP servers with non-standard response formats.

### Configuration Format

```yaml
servers:
  custom-lsp:
    - language: custom
      extensions: [".custom"]
      executable: custom-lsp-server
      output_mapping:
        completion:
          items_path: "$.completions"
          field_mappings:
            label: "$.name"
            detail: "$.description"
            kind: "$.type"
          transform: "custom_completion_transform"
        diagnostics:
          items_path: "$.issues"
          field_mappings:
            message: "$.error_message"
            range: "$.location"
            severity: "$.level"
        hover:
          content_path: "$.info"
          field_mappings:
            content: "$.description"
```

### JSON Path Expressions

JSON path expressions extract fields from LSP responses:

| Expression | Description | Example |
|-----------|-------------|---------|
| `$.field` | Root field | `$.result` |
| `$.field.nested` | Nested field | `$.result.items` |
| `$[0]` | Array index | `$[0].label` |
| `$[*].field` | All array items | `$[*].label` |
| `$.field[0].nested` | Mixed access | `$.items[0].range.start` |

### Mapping Rules

#### Completion Mapping

```yaml
output_mapping:
  completion:
    items_path: "$.result.items"  # Path to completion items array
    field_mappings:
      label: "$.label"            # Map label field
      detail: "$.detail"          # Map detail field
      kind: "$.kind"              # Map kind field
      documentation: "$.documentation"
      insert_text: "$.insertText"
    transform: "completion_transform"  # Optional transformation function
```

#### Diagnostics Mapping

```yaml
output_mapping:
  diagnostics:
    items_path: "$.result"        # Path to diagnostics array
    field_mappings:
      message: "$.message"        # Map message field
      range: "$.range"            # Map range field
      severity: "$.severity"      # Map severity field
      code: "$.code"              # Map code field
    transform: "diagnostics_transform"
```

#### Hover Mapping

```yaml
output_mapping:
  hover:
    content_path: "$.result.contents"  # Path to hover content
    field_mappings:
      content: "$.value"          # Map content field
      language: "$.language"      # Map language field
    transform: "hover_transform"
```

## Configuration Examples

### Minimal Configuration

```yaml
# ~/.ricecoder/lsp-servers.yaml
servers:
  rust:
    - language: rust
      extensions: [".rs"]
      executable: rust-analyzer
```

### Complete Configuration

```yaml
# ~/.ricecoder/lsp-servers.yaml
global:
  max_processes: 5
  default_timeout_ms: 5000
  enable_fallback: true
  health_check_interval_ms: 30000

servers:
  rust:
    - language: rust
      extensions: [".rs"]
      executable: rust-analyzer
      args: []
      env: {}
      init_options:
        checkOnSave:
          command: "clippy"
      enabled: true
      timeout_ms: 10000
      max_restarts: 3
      idle_timeout_ms: 300000

  typescript:
    - language: typescript
      extensions: [".ts", ".tsx", ".js", ".jsx"]
      executable: typescript-language-server
      args: ["--stdio"]
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000

  python:
    - language: python
      extensions: [".py"]
      executable: pylsp
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000
```

### Project-Specific Configuration

```yaml
# .ricecoder/lsp-servers.yaml
servers:
  rust:
    - language: rust
      extensions: [".rs"]
      executable: rust-analyzer
      init_options:
        checkOnSave:
          command: "clippy"
          extraArgs: ["--all-targets", "--all-features"]
      timeout_ms: 15000  # Longer timeout for large project
```

## Troubleshooting

### Configuration Not Loading

**Problem**: Configuration changes don't take effect

**Solutions**:
1. Verify file syntax: `yamllint ~/.ricecoder/lsp-servers.yaml`
2. Check file location: Should be `~/.ricecoder/lsp-servers.yaml`
3. Restart ricecoder: Configuration is loaded on startup
4. Check logs for parsing errors

### Executable Not Found

**Problem**: LSP server executable not found

**Solutions**:
1. Verify executable is installed: `which rust-analyzer`
2. Check PATH: `echo $PATH`
3. Use full path: `/usr/local/bin/rust-analyzer`
4. Check file permissions: `ls -la /usr/local/bin/rust-analyzer`

### Invalid Configuration

**Problem**: Configuration file has syntax errors

**Solutions**:
1. Validate YAML syntax: `yamllint lsp-servers.yaml`
2. Check indentation: YAML is whitespace-sensitive
3. Quote strings with special characters: `"key: value"`
4. Use proper array syntax: `[".rs", ".toml"]`

### Timeout Issues

**Problem**: Requests timeout frequently

**Solutions**:
1. Increase timeout: `timeout_ms: 10000`
2. Check system resources: CPU, memory, disk
3. Check LSP server logs
4. Try disabling other processes

## See Also

- [External LSP Integration](./External-LSP-Integration.md) - Main feature guide
- [Custom LSP Servers Guide](./Custom-LSP-Servers.md) - Guide for custom servers
- [Configuration Guide](./Configuration.md) - General configuration guide
- [Troubleshooting](./Troubleshooting.md) - General troubleshooting

---

*Last updated: December 5, 2025*
