# Migration Guide: External LSP Integration

**Status**: Complete

**Date**: December 5, 2025

**Version**: 1.0

---

## Overview

This guide documents the migration from internal-only completion and diagnostics providers to the new external LSP integration architecture. The external LSP integration provides production-quality semantic intelligence while maintaining backward compatibility with existing code.

## What Changed

### Before: Internal-Only Providers

Previously, ricecoder used only internal providers for code completion, diagnostics, and hover information:

- **Completion**: Keyword and pattern-based completions only
- **Diagnostics**: Basic syntax validation and pattern-based warnings
- **Hover**: Limited symbol information from code context
- **Navigation**: Basic text-based definition and reference finding

### After: External LSP with Fallback

Now, ricecoder integrates with external LSP servers while maintaining fallback to internal providers:

- **Completion**: Semantic completions from external LSP (rust-analyzer, tsserver, pylsp, etc.) with fallback to internal providers
- **Diagnostics**: Real compiler/linter errors from external LSP with fallback to internal diagnostics
- **Hover**: Type information and documentation from external LSP with fallback to internal hover
- **Navigation**: Semantic go-to-definition and find-references from external LSP with fallback to internal providers

## Architecture Changes

### Request Flow

**Before**:
```
User Request
    ↓
Internal Provider
    ↓
Result
```

**After**:
```
User Request
    ↓
External LSP Available?
    ├─ Yes → External LSP Server
    │         ↓
    │         Transform Response
    │         ↓
    │         Merge with Internal
    │         ↓
    │         Result
    │
    └─ No → Internal Provider
            ↓
            Result
```

### Completion Merging

When both external and internal completions are available:

1. External completions are prioritized (appear first)
2. Internal completions are added if they don't duplicate external ones
3. All completions are sorted by relevance score
4. Deduplication is based on completion label

### Graceful Degradation

If an external LSP server is unavailable:

- The system automatically falls back to internal providers
- No error is shown to the user
- Users get basic completions instead of semantic ones
- The system continues to function normally

## Configuration

### Default Behavior

By default, ricecoder uses internal providers only. No configuration is required.

### Enabling External LSP

To enable external LSP servers, create or update `lsp-servers.yaml` in your project:

```yaml
# .ricecoder/lsp-servers.yaml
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

### Configuration Hierarchy

Configuration is loaded in this order (first match wins):

1. **Runtime**: Environment variables and CLI flags
2. **Project**: `.ricecoder/lsp-servers.yaml` in project root
3. **User**: `~/.ricecoder/lsp-servers.yaml` in home directory
4. **Built-in**: Default configurations for Tier 1 servers
5. **Fallback**: Internal providers

## Installation

### Tier 1 LSP Servers (Pre-configured)

#### Rust: rust-analyzer

```bash
rustup component add rust-analyzer
```

#### TypeScript/JavaScript: typescript-language-server

```bash
npm install -g typescript-language-server typescript
```

#### Python: pylsp

```bash
pip install python-lsp-server
```

### Tier 2 LSP Servers

#### Go: gopls

```bash
go install github.com/golang/tools/gopls@latest
```

#### Java: jdtls

See: https://github.com/eclipse/eclipse.jdt.ls

#### Kotlin: kotlin-language-server

See: https://github.com/fwcd/kotlin-language-server

#### Dart: dart-language-server

```bash
dart pub global activate dart_language_server
```

### Tier 3 LSP Servers

#### C/C++: clangd

```bash
# macOS
brew install llvm

# Ubuntu
sudo apt-get install clangd

# Windows
# Download from https://github.com/clangd/clangd/releases
```

#### C#: OmniSharp

See: https://github.com/OmniSharp/omnisharp-roslyn

#### Ruby: solargraph

```bash
gem install solargraph
```

#### PHP: intelephense

```bash
npm install -g intelephense
```

## Fallback Behavior

### When Fallback Occurs

Fallback to internal providers happens when:

1. **No External LSP Configured**: Language has no external LSP configured
2. **External LSP Not Installed**: Configured executable is not found
3. **External LSP Failed to Start**: Process spawn failed
4. **External LSP Timeout**: Request timed out
5. **External LSP Crashed**: Process crashed or became unresponsive

### Fallback Limitations

Internal providers have significant limitations:

- **No Type Inference**: Cannot infer or display type information
- **No Semantic Analysis**: Cannot resolve references or perform semantic analysis
- **No Project Context**: Cannot access project configuration or dependencies
- **Keyword-Based Only**: Provide only keyword and pattern-based completions
- **Limited Diagnostics**: Cannot provide compiler errors or type errors

### Recommended Action

If you see basic completions instead of semantic ones:

1. Check if external LSP is installed: `which rust-analyzer` (or equivalent)
2. Check if external LSP is configured in `lsp-servers.yaml`
3. Check ricecoder logs for errors
4. Verify external LSP is working: `rust-analyzer --version` (or equivalent)

## API Compatibility

### Public APIs

All existing public APIs remain unchanged:

- `CompletionEngine::generate_completions()` - Same signature
- `DiagnosticsEngine::generate_diagnostics()` - Same signature
- `HoverProvider::get_hover_info()` - Same signature
- All completion, diagnostic, and hover types - Same structure

### Internal-Only Mode

If no external LSP is configured, the system works exactly as before:

- Internal providers are used for all requests
- No external LSP servers are spawned
- No network communication occurs
- Performance is identical to previous versions

### Backward Compatibility

- Existing code using the completion engine continues to work
- Existing tests continue to pass
- Existing configurations continue to work
- No breaking changes to public APIs

## Testing

### Unit Tests

All existing unit tests pass without modification:

```bash
cargo test --lib ricecoder_completion
cargo test --lib ricecoder_lsp
```

### Integration Tests

Integration tests verify:

- External LSP routing works correctly
- Fallback to internal providers works
- Merging of external and internal results works
- Graceful degradation on LSP failure works

### Manual Testing

To test external LSP integration:

1. Install an external LSP server (e.g., rust-analyzer)
2. Configure it in `lsp-servers.yaml`
3. Open a file in the configured language
4. Request completions - should see semantic completions
5. Stop the LSP server - should see fallback completions

## Performance

### Latency

- **External LSP**: 50-500ms depending on LSP server
- **Internal Providers**: <10ms
- **Fallback**: <10ms

### Resource Usage

- **External LSP**: One process per language (configurable)
- **Internal Providers**: No additional processes
- **Memory**: ~50-200MB per LSP server process

### Optimization

To optimize performance:

1. **Increase Timeout**: If LSP is slow, increase `timeout_ms` in configuration
2. **Reduce Processes**: Decrease `max_processes` to limit concurrent servers
3. **Disable Fallback**: Set `enable_fallback: false` to skip internal providers
4. **Idle Timeout**: Set `idle_timeout_ms` to terminate unused servers

## Troubleshooting

### External LSP Not Working

**Symptom**: Getting basic completions instead of semantic ones

**Solution**:
1. Verify LSP is installed: `which rust-analyzer`
2. Verify LSP is configured in `lsp-servers.yaml`
3. Check ricecoder logs for errors
4. Verify LSP works standalone: `rust-analyzer --version`

### External LSP Crashes

**Symptom**: LSP server keeps crashing

**Solution**:
1. Check LSP version: `rust-analyzer --version`
2. Update LSP: `rustup component add rust-analyzer`
3. Check system resources (disk space, memory)
4. Increase `max_restarts` in configuration

### External LSP Timeout

**Symptom**: Completions are slow or timing out

**Solution**:
1. Increase `timeout_ms` in configuration
2. Check system performance (CPU, memory, disk)
3. Check network latency (if using remote LSP)
4. Reduce project size or complexity

### Configuration Not Loaded

**Symptom**: Configuration changes not taking effect

**Solution**:
1. Verify file path: `.ricecoder/lsp-servers.yaml`
2. Verify YAML syntax: Use YAML validator
3. Restart ricecoder
4. Check configuration hierarchy (later configs override earlier ones)

## FAQ

### Q: Do I need to install external LSP servers?

**A**: No, they are optional. If not installed, ricecoder uses internal providers automatically.

### Q: Will my existing code break?

**A**: No, all existing APIs remain unchanged. The integration is backward compatible.

### Q: Can I use multiple LSP servers for one language?

**A**: Yes, configure multiple servers in `lsp-servers.yaml`. The first available one is used.

### Q: Can I disable external LSP?

**A**: Yes, set `enabled: false` in the server configuration or don't configure any servers.

### Q: What if external LSP is slower than internal providers?

**A**: Increase `timeout_ms` or disable the LSP server. Internal providers are used as fallback.

### Q: Can I use custom LSP servers?

**A**: Yes, configure any LSP server in `lsp-servers.yaml` with custom executable path and arguments.

### Q: How do I know if external LSP is being used?

**A**: Check ricecoder logs or look for LSP server processes: `ps aux | grep rust-analyzer`

## See Also

- [External LSP Integration](./External-LSP-Integration.md) - Main feature guide
- [External LSP Configuration](./External-LSP-Configuration.md) - Configuration reference
- [Code Completion](./Code-Completion.md) - Completion engine documentation
- [Architecture Overview](./Architecture-Overview.md) - System architecture

---

*Last updated: December 5, 2025*
