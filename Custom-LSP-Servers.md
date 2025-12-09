# Custom LSP Servers Guide

**Status**: ✅ Complete

**Phase**: Phase 4 - Alpha Polishing

**Last Updated**: December 5, 2025

---

## Overview

This guide explains how to add custom LSP servers to ricecoder. The external LSP integration supports **unlimited LSP servers** through configuration-driven output mapping. Any LSP server implementing the Language Server Protocol can be configured, even if it's not in the built-in list.

## Quick Start

### Step 1: Install the LSP Server

First, install the LSP server executable on your system. For example:

```bash
# For a custom language server
npm install -g my-custom-lsp-server
```

Verify the executable is in your PATH:

```bash
which my-custom-lsp-server
```

### Step 2: Create Configuration

Create or edit `~/.ricecoder/lsp-servers.yaml`:

```yaml
servers:
  my-language:
    - language: my-language
      extensions: [".ml"]
      executable: my-custom-lsp-server
      args: []
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000
```

### Step 3: Test

Open a file with the configured extension and ricecoder will automatically spawn the LSP server.

## Configuration Reference

### Basic Configuration

```yaml
servers:
  language-id:
    - language: language-id
      extensions: [".ext"]
      executable: lsp-server-executable
      args: []
      env: {}
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000
```

### Configuration Options

| Option | Type | Required | Description |
|--------|------|----------|-------------|
| `language` | string | Yes | Language identifier (e.g., "ocaml", "haskell") |
| `extensions` | array | Yes | File extensions (e.g., [".ml", ".mli"]) |
| `executable` | string | Yes | Executable path or name |
| `args` | array | No | Command line arguments |
| `env` | object | No | Environment variables |
| `init_options` | object | No | Initialization options |
| `enabled` | boolean | No | Enable/disable server (default: true) |
| `timeout_ms` | integer | No | Request timeout (default: 5000) |
| `max_restarts` | integer | No | Max restart attempts (default: 3) |
| `idle_timeout_ms` | integer | No | Idle shutdown timeout (default: 300000) |
| `output_mapping` | object | No | Response transformation rules |

## Examples

### OCaml (ocamllsp)

```yaml
servers:
  ocaml:
    - language: ocaml
      extensions: [".ml", ".mli", ".mlt"]
      executable: ocamllsp
      args: []
      env: {}
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000
```

**Installation**:
```bash
opam install ocaml-lsp-server
```

### Haskell (haskell-language-server)

```yaml
servers:
  haskell:
    - language: haskell
      extensions: [".hs", ".lhs"]
      executable: haskell-language-server
      args: ["--lsp"]
      env: {}
      enabled: true
      timeout_ms: 10000
      max_restarts: 3
      idle_timeout_ms: 300000
```

**Installation**:
```bash
ghcup install hls
```

### Elixir (elixir-ls)

```yaml
servers:
  elixir:
    - language: elixir
      extensions: [".ex", ".exs"]
      executable: elixir-ls
      args: []
      env: {}
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000
```

**Installation**:
```bash
git clone https://github.com/elixir-lsp/elixir-ls.git
cd elixir-ls
mix escript.build
```

### Lua (lua-language-server)

```yaml
servers:
  lua:
    - language: lua
      extensions: [".lua"]
      executable: lua-language-server
      args: []
      env: {}
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000
```

**Installation**:
```bash
# macOS
brew install lua-language-server

# Linux
git clone https://github.com/LuaLS/lua-language-server
cd lua-language-server
./make.sh
```

### Bash (bash-language-server)

```yaml
servers:
  bash:
    - language: bash
      extensions: [".sh", ".bash"]
      executable: bash-language-server
      args: ["start"]
      env: {}
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000
```

**Installation**:
```bash
npm install -g bash-language-server
```

### YAML (yaml-language-server)

```yaml
servers:
  yaml:
    - language: yaml
      extensions: [".yaml", ".yml"]
      executable: yaml-language-server
      args: ["--stdio"]
      env: {}
      enabled: true
      timeout_ms: 5000
      max_restarts: 3
      idle_timeout_ms: 300000
```

**Installation**:
```bash
npm install -g yaml-language-server
```

## Advanced Configuration

### Command Line Arguments

Some LSP servers require specific arguments:

```yaml
servers:
  haskell:
    - language: haskell
      extensions: [".hs"]
      executable: haskell-language-server
      args: ["--lsp"]  # Required argument
```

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

### Custom Timeouts

Adjust timeouts for slow LSP servers:

```yaml
servers:
  haskell:
    - language: haskell
      extensions: [".hs"]
      executable: haskell-language-server
      timeout_ms: 15000  # 15 seconds for slow server
```

### Idle Timeout

Automatically shutdown idle servers:

```yaml
servers:
  ocaml:
    - language: ocaml
      extensions: [".ml"]
      executable: ocamllsp
      idle_timeout_ms: 600000  # 10 minutes
```

Set to 0 to disable idle shutdown:

```yaml
servers:
  ocaml:
    - language: ocaml
      extensions: [".ml"]
      executable: ocamllsp
      idle_timeout_ms: 0  # Never shutdown
```

## Output Mapping

### Overview

Output mapping transforms LSP server responses to ricecoder models. This is useful for LSP servers with non-standard response formats.

### Basic Mapping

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
```

### JSON Path Expressions

Extract fields from LSP responses using JSON path expressions:

| Expression | Description |
|-----------|-------------|
| `$.field` | Root field |
| `$.field.nested` | Nested field |
| `$[0]` | Array index |
| `$[*].field` | All array items |
| `$.field[0].nested` | Mixed access |

### Completion Mapping

```yaml
output_mapping:
  completion:
    items_path: "$.result.items"
    field_mappings:
      label: "$.label"
      detail: "$.detail"
      kind: "$.kind"
      documentation: "$.documentation"
      insert_text: "$.insertText"
```

### Diagnostics Mapping

```yaml
output_mapping:
  diagnostics:
    items_path: "$.result"
    field_mappings:
      message: "$.message"
      range: "$.range"
      severity: "$.severity"
      code: "$.code"
```

### Hover Mapping

```yaml
output_mapping:
  hover:
    content_path: "$.result.contents"
    field_mappings:
      content: "$.value"
      language: "$.language"
```

### Complete Example with Output Mapping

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

## Troubleshooting

### Executable Not Found

**Problem**: `executable not found` error

**Solutions**:
1. Verify executable is installed: `which my-lsp-server`
2. Check PATH: `echo $PATH`
3. Use full path: `/usr/local/bin/my-lsp-server`
4. Check file permissions: `ls -la /usr/local/bin/my-lsp-server`

### Server Crashes on Startup

**Problem**: LSP server crashes immediately after starting

**Solutions**:
1. Test server manually: `my-lsp-server --version`
2. Check server logs
3. Verify required arguments: Some servers need `--lsp` or `--stdio`
4. Check initialization options: May be incompatible with server

### No Completions Appearing

**Problem**: Completions don't appear from custom LSP server

**Solutions**:
1. Verify server is running: Check process list
2. Check file extension matches configuration
3. Verify language is detected correctly
4. Check output mapping if configured
5. Increase timeout: `timeout_ms: 10000`

### Slow Performance

**Problem**: Custom LSP server is slow

**Solutions**:
1. Check system resources (CPU, memory)
2. Increase timeout: `timeout_ms: 10000`
3. Check LSP server logs
4. Try disabling other processes
5. Consider disabling server: `enabled: false`

### Output Mapping Not Working

**Problem**: Output mapping rules don't transform responses correctly

**Solutions**:
1. Verify JSON path expressions are correct
2. Check field names match LSP server response
3. Test JSON path expressions: Use online JSON path tester
4. Check transformation function name is correct
5. Review LSP server documentation for response format

## Testing Your Configuration

### Manual Testing

1. **Start ricecoder**:
   ```bash
   ricecoder
   ```

2. **Open a file** with the configured extension

3. **Check if LSP server started**:
   - Look for process: `ps aux | grep my-lsp-server`
   - Check logs for errors

4. **Test features**:
   - Trigger completion: Ctrl+Space
   - Hover over symbols
   - Check diagnostics

### Debugging

Enable debug logging to troubleshoot:

```bash
RUST_LOG=debug ricecoder
```

Check logs for LSP server errors and communication details.

## Best Practices

### 1. Test Executable First

Always test the LSP server executable before configuring:

```bash
my-lsp-server --version
my-lsp-server --help
```

### 2. Use Reasonable Timeouts

Set timeouts based on server performance:

```yaml
# Fast servers
timeout_ms: 3000

# Slow servers
timeout_ms: 10000
```

### 3. Configure Environment Variables

Pass necessary environment variables:

```yaml
env:
  PYTHONPATH: "/path/to/project"
  VIRTUAL_ENV: "/path/to/venv"
```

### 4. Document Custom Servers

Add comments to your configuration:

```yaml
servers:
  # Custom OCaml LSP server
  ocaml:
    - language: ocaml
      extensions: [".ml"]
      executable: ocamllsp
      # Requires: opam install ocaml-lsp-server
```

### 5. Test Output Mapping

If using output mapping, test with sample responses:

```bash
# Get sample response from LSP server
echo '{"jsonrpc":"2.0","method":"initialize","params":{}}' | my-lsp-server
```

## See Also

- [External LSP Integration](./External-LSP-Integration.md) - Main feature guide
- [External LSP Configuration](./External-LSP-Configuration.md) - Configuration reference
- [LSP Integration](./LSP-Integration.md) - Internal LSP server documentation
- [Troubleshooting](./Troubleshooting.md) - General troubleshooting

---

*Last updated: December 5, 2025*
