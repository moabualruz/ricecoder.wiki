# LSP Integration

**Status**: ✅ Complete

**Phase**: Phase 3

**Last Updated**: December 4, 2025

---

## Overview

The LSP Integration feature provides semantic code analysis through the Language Server Protocol (LSP). It enables ricecoder to understand code structure, provide diagnostics, suggest fixes, and offer contextual information about code elements across multiple programming languages.

## Key Features

- **Multi-Language Support**: Rust, TypeScript, and Python with extensible architecture for additional languages
- **Semantic Analysis**: Extract symbols, track imports, and build semantic indexes
- **Diagnostics**: Generate language-specific diagnostics with actionable messages
- **Code Actions**: Suggest fixes and refactorings for identified issues
- **Hover Information**: Provide type information and documentation on hover
- **Configuration-Driven**: Language support defined through configuration files, not hardcoded
- **Storage Integration**: Configurations managed through ricecoder-storage with hierarchy support
- **External LSP Support**: Integrate with external LSP servers (rust-analyzer, tsserver, pylsp, etc.) for production-quality semantic intelligence

## External LSP Integration

RiceCoder now supports external Language Server Protocol servers for production-quality semantic intelligence. This enables ricecoder to leverage industry-standard LSP servers like rust-analyzer, tsserver, and pylsp.

### How It Works

1. **Configuration**: Configure external LSP servers in `~/.ricecoder/lsp-servers.yaml`
2. **Process Management**: RiceCoder automatically spawns and manages external LSP server processes
3. **Request Forwarding**: Requests are forwarded to the appropriate external LSP server
4. **Response Merging**: External LSP responses are merged with internal provider results
5. **Graceful Degradation**: Falls back to internal providers if external LSP is unavailable

### Supported External LSP Servers

- **Rust**: rust-analyzer (recommended)
- **TypeScript/JavaScript**: typescript-language-server
- **Python**: pylsp
- **Go**: gopls
- **And many more**: See [External LSP Integration](./External-LSP-Integration.md) for complete list

### Configuration

External LSP servers are configured in `~/.ricecoder/lsp-servers.yaml`. See [External LSP Configuration Guide](./External-LSP-Configuration.md) for detailed configuration options.

### Benefits

- **Production-Quality Analysis**: Leverage industry-standard LSP servers
- **Accurate Completions**: Get project-aware code completions
- **Real Diagnostics**: Display actual compiler errors and warnings
- **Semantic Navigation**: Go-to-definition, find references, and hover information
- **Unlimited Language Support**: Configure any LSP server through configuration

### Fallback Behavior

If external LSP is unavailable, ricecoder automatically falls back to internal providers:

- **Completions**: Internal keyword and pattern-based completions
- **Diagnostics**: Internal syntax checking
- **Hover**: Internal symbol lookup
- **Navigation**: Internal file-based navigation

This ensures ricecoder remains usable even if external LSP servers are not installed or fail.

See [External LSP Integration](./External-LSP-Integration.md) for detailed documentation.

## How to Use

### Starting the LSP Server

```bash
ricecoder lsp start
```

The LSP server will start on stdio and listen for LSP client connections.

### IDE Integration

#### VS Code

1. Install the RiceCoder extension
2. Configure the LSP server path in settings
3. Open a Rust, TypeScript, or Python file
4. Hover over symbols to see type information
5. Use code actions (Ctrl+.) to apply fixes

#### Neovim

Configure in your `init.lua`:

```lua
require('lspconfig').ricecoder_lsp.setup({
  cmd = { 'ricecoder', 'lsp', 'start' },
  filetypes = { 'rust', 'typescript', 'python' },
})
```

#### Other Editors

Any editor supporting LSP can connect to the ricecoder LSP server. Configure the server command as:

```
ricecoder lsp start
```

## Configuration

### Language Configuration Files

Language configurations are loaded from:

1. **Project-level**: `.agent/lsp/languages/`
2. **User-level**: `~/.ricecoder/lsp/languages/`
3. **Built-in**: Bundled with ricecoder-storage

### Configuration Format

Language configurations are YAML files with the following structure:

```yaml
language: rust
file_extensions:
  - rs
  - rs.in

parser_plugin: tree-sitter-rust

diagnostic_rules:
  - name: unused_imports
    pattern: "use.*;"
    severity: warning
    message: "Unused import"
    fix_template: "Remove import"

code_actions:
  - name: add_doc_comment
    title: "Add documentation comment"
    kind: quickfix
    transformation: "Add /// comment above"
```

### Adding Support for New Languages

1. Create a configuration file: `~/.ricecoder/lsp/languages/{language}.yaml`
2. Define parser plugin, diagnostic rules, and code actions
3. Restart the LSP server or reload configuration

See [LSP-Configuration.md](./LSP-Configuration.md) for detailed configuration guide.

## Examples

### Hover Information

Hover over a function to see its type signature and documentation:

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

Hovering over `add` shows:
- Type: `fn(i32, i32) -> i32`
- Definition location
- Documentation (if available)

### Code Actions

Position cursor on an unused import and press Ctrl+. to see available actions:

```rust
use std::collections::HashMap;  // Unused import

fn main() {
    println!("Hello");
}
```

Available actions:
- Remove unused import
- Prefix with underscore

### Diagnostics

Diagnostics are shown as you type:

```typescript
import { unused } from './module';  // Warning: Unused import

function greet(name: string) {
    console.log(`Hello, ${name}`);
}
```

## Troubleshooting

### LSP Server Not Starting

**Problem**: `ricecoder lsp start` fails to start

**Solution**: 
- Check that ricecoder is installed: `ricecoder --version`
- Verify LSP feature is enabled in build
- Check logs for error messages

### No Diagnostics Appearing

**Problem**: Diagnostics are not shown in editor

**Solution**:
- Verify language is configured: `ricecoder lsp config list`
- Check that file extension matches configuration
- Restart LSP server
- Check editor LSP client logs

### Slow Analysis

**Problem**: Code analysis is slow

**Solution**:
- Check file size (analysis time increases with file size)
- Verify no other processes are using CPU
- Check available memory
- Consider disabling some diagnostic rules

See [Troubleshooting.md](./Troubleshooting.md) for more issues.

## Performance

- **Small files** (<10KB): <500ms analysis time
- **Medium files** (<100KB): <2s analysis time
- **Large files** (>100KB): Incremental analysis with caching

## Migration Notes

### What Changed

With the introduction of external LSP support, the architecture has evolved:

- **Before**: Internal providers were the primary source of semantic intelligence
- **After**: External LSP servers are now the primary source; internal providers are fallback

### For Users

1. **No Action Required**: RiceCoder continues to work with internal providers if no external LSP is configured
2. **Optional Setup**: To use external LSP servers, install them and configure in `~/.ricecoder/lsp-servers.yaml`
3. **Automatic Fallback**: If external LSP is unavailable, internal providers are used automatically

### For Developers

1. **Internal Providers**: Marked as "fallback" in code and documentation
2. **Routing Logic**: Requests are routed to external LSP first, then fall back to internal
3. **Backward Compatibility**: All existing APIs remain unchanged
4. **Configuration**: External LSP configuration is optional

### Performance Impact

- **With External LSP**: 100-500ms for completions (depends on project size)
- **Without External LSP**: 50-100ms for completions (internal fallback)
- **Merged Results**: Displayed within 500ms

### Troubleshooting

If you experience issues with external LSP:

1. Check that LSP server is installed: `which rust-analyzer`
2. Verify configuration: `~/.ricecoder/lsp-servers.yaml`
3. Check logs for errors
4. Disable external LSP temporarily: Set `enabled: false` in configuration
5. See [Troubleshooting](./Troubleshooting.md) for more help

## Limitations

- **Unsupported languages**: Gracefully degrade to basic text analysis
- **Complex macros**: Rust macros may not be fully analyzed
- **Dynamic types**: TypeScript `any` types limit type inference
- **Type stubs**: Python type hints required for full analysis

## See Also

- [External LSP Integration](./External-LSP-Integration.md) - External LSP server integration guide
- [External LSP Configuration](./External-LSP-Configuration.md) - External LSP configuration reference
- [Custom LSP Servers Guide](./Custom-LSP-Servers.md) - Guide for adding custom LSP servers
- [LSP-Configuration.md](./LSP-Configuration.md) - Internal LSP configuration guide
- [LSP-Architecture.md](./LSP-Architecture.md) - Architecture documentation
- [LSP-Language-Support.md](./LSP-Language-Support.md) - Language support guide
- [Architecture-Overview.md](./Architecture-Overview.md) - RiceCoder architecture
- [Contributing.md](./Contributing.md) - Contributing guidelines

---

*Last updated: December 5, 2025*
