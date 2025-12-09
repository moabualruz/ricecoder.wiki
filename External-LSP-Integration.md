# External LSP Integration

**Status**: ✅ Complete

**Phase**: Phase 4 - Alpha Polishing

**Last Updated**: December 5, 2025

---

## Overview

External LSP Integration enables ricecoder to leverage external Language Server Protocol (LSP) servers for production-quality semantic intelligence. Instead of relying solely on internal, hardcoded rules, ricecoder can now forward requests to external LSP servers like rust-analyzer, tsserver, and pylsp to provide accurate, project-aware code analysis.

This feature supports **unlimited LSP servers** through a configuration-driven architecture. Any LSP server implementing the Language Server Protocol can be configured, and non-standard response formats can be handled through transformation rules.

## Key Features

- **External LSP Server Support**: Spawn and manage external LSP servers (rust-analyzer, tsserver, pylsp, gopls, etc.)
- **Unlimited Language Support**: Configure any LSP server through YAML configuration files
- **Graceful Degradation**: Falls back to internal providers when external LSP is unavailable
- **Output Mapping**: Transform LSP server responses to ricecoder models using configuration-driven rules
- **Process Management**: Automatic spawning, health checking, and restart with exponential backoff
- **Semantic Completions**: Get accurate, project-aware code completions from external LSP servers
- **Real Diagnostics**: Display actual compiler errors and warnings from external LSP servers
- **Hover & Navigation**: Explore code semantically with hover information and go-to-definition
- **Configuration-Driven**: All behavior defined in YAML configuration files, not hardcoded

## How to Use

### Basic Setup

1. **Install LSP Servers**

   For Rust:
   ```bash
   rustup component add rust-analyzer
   ```

   For TypeScript/JavaScript:
   ```bash
   npm install -g typescript-language-server
   ```

   For Python:
   ```bash
   pip install python-lsp-server
   ```

2. **Configure LSP Servers**

   Create or update `~/.ricecoder/lsp-servers.yaml`:

   ```yaml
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
         enabled: true
         timeout_ms: 10000
         max_restarts: 3
         idle_timeout_ms: 300000
   ```

3. **Start Using**

   Open a Rust file and ricecoder will automatically:
   - Spawn rust-analyzer if not already running
   - Forward completion requests to rust-analyzer
   - Display diagnostics from rust-analyzer
   - Show hover information from rust-analyzer

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Ctrl+Space** | Trigger completion (includes external LSP) |
| **Hover** | Show hover information from external LSP |
| **Ctrl+Click** | Go to definition (external LSP) |
| **Ctrl+Shift+R** | Find references (external LSP) |

## Configuration

### Configuration Hierarchy

LSP server configurations are loaded in this order (later overrides earlier):

1. **Built-in Defaults**: Default configurations for Tier 1 servers
2. **User Configuration**: `~/.ricecoder/lsp-servers.yaml`
3. **Project Configuration**: `.ricecoder/lsp-servers.yaml`
4. **Runtime Overrides**: CLI flags or API calls

### Configuration Format

```yaml
global:
  # Maximum concurrent LSP server processes
  max_processes: 5
  
  # Default request timeout in milliseconds
  default_timeout_ms: 5000
  
  # Enable fallback to internal providers
  enable_fallback: true
  
  # Health check interval in milliseconds
  health_check_interval_ms: 30000

servers:
  # Language identifier
  rust:
    # List of server configurations for this language
    - language: rust
      # File extensions this server handles
      extensions: [".rs"]
      # Executable path (can use $PATH)
      executable: rust-analyzer
      # Command line arguments
      args: []
      # Environment variables
      env: {}
      # Initialization options (sent in initialize request)
      init_options: {}
      # Whether this server is enabled
      enabled: true
      # Timeout for requests in milliseconds
      timeout_ms: 10000
      # Maximum restart attempts
      max_restarts: 3
      # Idle timeout before shutdown (0 = never)
      idle_timeout_ms: 300000
      # Output mapping rules (optional)
      output_mapping: null
```

### Supported LSP Servers

#### Tier 1 (Pre-configured)

| Language | LSP Server | Executable | Status |
|----------|------------|------------|--------|
| Rust | rust-analyzer | `rust-analyzer` | ✅ Fully Supported |
| TypeScript/JavaScript | tsserver | `typescript-language-server` | ✅ Fully Supported |
| Python | pylsp | `pylsp` | ✅ Fully Supported |

#### Tier 2 (Pre-configured)

| Language | LSP Server | Executable | Status |
|----------|------------|------------|--------|
| Go | gopls | `gopls` | ✅ Fully Supported |
| Java | jdtls | `jdtls` | ✅ Fully Supported |
| Kotlin | kotlin-language-server | `kotlin-language-server` | ✅ Fully Supported |
| Dart | dart-language-server | `dart language-server` | ✅ Fully Supported |

#### Tier 3 (Pre-configured)

| Language | LSP Server | Executable | Status |
|----------|------------|------------|--------|
| C/C++ | clangd | `clangd` | ✅ Fully Supported |
| C# | OmniSharp | `OmniSharp` | ✅ Fully Supported |
| Ruby | solargraph | `solargraph` | ✅ Fully Supported |
| PHP | intelephense | `intelephense` | ✅ Fully Supported |

#### Custom LSP Servers

Any LSP server can be configured via `lsp-servers.yaml`. See [Custom LSP Servers Guide](./Custom-LSP-Servers.md) for examples.

## Examples

### Rust Example

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn main() {
    let result = add(1, 2);
    println!("Result: {}", result);
}
```

**Features**:
- **Completion**: Type `add(` and see parameter suggestions from rust-analyzer
- **Diagnostics**: Unused variables are highlighted with warnings
- **Hover**: Hover over `add` to see type signature and documentation
- **Go to Definition**: Ctrl+Click on `add` to jump to definition

### TypeScript Example

```typescript
interface User {
    name: string;
    email: string;
}

function greet(user: User) {
    console.log(`Hello, ${user.name}`);
}
```

**Features**:
- **Completion**: Type `user.` and see available properties
- **Diagnostics**: Missing properties are highlighted as errors
- **Hover**: Hover over `User` to see interface definition
- **Find References**: Ctrl+Shift+R to find all uses of `User`

### Python Example

```python
def process_data(items: list[str]) -> dict[str, int]:
    result = {}
    for item in items:
        result[item] = len(item)
    return result
```

**Features**:
- **Completion**: Type `result.` and see available dict methods
- **Diagnostics**: Type mismatches are highlighted
- **Hover**: Hover over `process_data` to see type hints
- **Go to Definition**: Ctrl+Click on `list` to jump to definition

## Troubleshooting

### LSP Server Not Starting

**Problem**: External LSP server fails to start

**Solutions**:
1. Verify executable is installed: `which rust-analyzer`
2. Check configuration: `ricecoder config lsp list`
3. Check logs for error messages
4. Verify executable is in PATH or provide full path in configuration

### No Completions from External LSP

**Problem**: Completions appear but don't include external LSP suggestions

**Solutions**:
1. Verify external LSP is enabled: Check `enabled: true` in configuration
2. Check LSP server is running: Look for process in task manager
3. Check file extension matches configuration
4. Verify language is configured: `ricecoder config lsp list-languages`
5. Check timeout isn't too short: Increase `timeout_ms` in configuration

### Diagnostics Not Appearing

**Problem**: Diagnostics from external LSP don't appear in editor

**Solutions**:
1. Verify external LSP is enabled
2. Check that file is saved (some LSP servers only analyze saved files)
3. Verify language is configured
4. Check editor LSP client logs
5. Try restarting ricecoder

### Slow Analysis

**Problem**: Code analysis is slow or causes lag

**Solutions**:
1. Check system resources (CPU, memory)
2. Increase timeout: `timeout_ms: 10000`
3. Reduce max processes: `max_processes: 3`
4. Check if LSP server is busy with other files
5. Try disabling external LSP temporarily: `enabled: false`

### LSP Server Crashes

**Problem**: External LSP server crashes frequently

**Solutions**:
1. Check LSP server logs
2. Verify LSP server version is compatible
3. Try updating LSP server: `rustup update` (for rust-analyzer)
4. Check for known issues in LSP server repository
5. Report issue with reproduction steps

## Performance

### Completion Performance

- **External LSP**: 100-500ms (depends on project size)
- **Internal Fallback**: 50-100ms
- **Merged Results**: Displayed within 500ms

### Diagnostics Performance

- **External LSP**: 500ms-2s (depends on file size)
- **Internal Fallback**: 100-500ms
- **Update Frequency**: After each keystroke (debounced)

### Memory Usage

- **Per LSP Server**: 50-200MB (depends on project size)
- **Max Processes**: 5 (configurable)
- **Total Memory**: 250MB-1GB (depends on configuration)

## Graceful Degradation

When external LSP is unavailable, ricecoder automatically falls back to internal providers:

- **Completions**: Internal keyword and pattern-based completions
- **Diagnostics**: Internal syntax checking
- **Hover**: Internal symbol lookup
- **Navigation**: Internal file-based navigation

This ensures ricecoder remains usable even if external LSP servers are not installed or fail.

## Limitations

- **Unsupported Languages**: Gracefully degrade to internal providers
- **Complex Macros**: Rust macros may not be fully analyzed by rust-analyzer
- **Dynamic Types**: TypeScript `any` types limit type inference
- **Type Stubs**: Python type hints required for full analysis
- **Large Projects**: Analysis time increases with project size

## See Also

- [External LSP Configuration Guide](./External-LSP-Configuration.md) - Detailed configuration reference
- [Custom LSP Servers Guide](./Custom-LSP-Servers.md) - Guide for adding custom LSP servers
- [LSP Integration](./LSP-Integration.md) - Internal LSP server documentation
- [Code Completion](./Code-Completion.md) - Code completion feature
- [Architecture Overview](./Architecture-Overview.md) - System architecture

---

*Last updated: December 5, 2025*
