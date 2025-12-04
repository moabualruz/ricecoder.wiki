# LSP Architecture

**Status**: ✅ Complete

**Last Updated**: December 4, 2025

---

## Overview

The RiceCoder LSP Integration provides semantic code analysis through a language-agnostic, configuration-driven architecture. This document describes the system design and key components.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    LSP Client (IDE)                         │
└────────────────────────┬────────────────────────────────────┘
                         │ LSP Protocol (JSON-RPC)
                         │
┌────────────────────────▼────────────────────────────────────┐
│         Language Configuration Loader                        │
│  - Load parser plugins for detected language               │
│  - Load diagnostic rules for detected language             │
│  - Load code action transformations                        │
│  - Fallback to generic analysis if unconfigured            │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│              LSP Server (ricecoder) - Language-Agnostic     │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              LSP Protocol Handler                     │  │
│  │  - Initialize/Shutdown                               │  │
│  │  - Document Synchronization                          │  │
│  │  - Request Routing                                   │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │    Semantic Analysis Engine (Generic + Pluggable)     │  │
│  │  ┌────────────────────┐  ┌────────────────────┐      │  │
│  │  │  Generic AST       │  │  Symbol Index      │      │  │
│  │  │  Parser            │  │  - Lookup          │      │  │
│  │  │  - Fallback        │  │  - References      │      │  │
│  │  │  - Pluggable       │  │  - Definitions     │      │  │
│  │  │    providers       │  │  (Language-        │      │  │
│  │  │    (per lang)      │  │   agnostic)        │      │  │
│  │  └────────────────────┘  └────────────────────┘      │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Diagnostics & Code Actions (Config-Driven)          │  │
│  │  - Generic issue detection                           │  │
│  │  - Language-specific rules (if configured)           │  │
│  │  - Fix suggestions from configuration                │  │
│  │  - Code transformations from configuration           │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Core Components

### LSP Server

**Responsibility**: Handle LSP protocol communication and request routing

**Key Methods**:
- `initialize()`: Initialize server with client capabilities
- `shutdown()`: Graceful shutdown
- `did_open()`: Track opened documents
- `did_change()`: Update document state
- `did_close()`: Clean up document state
- `hover()`: Provide hover information
- `code_action()`: Suggest code actions
- `diagnostics()`: Generate diagnostics

### Semantic Analyzer

**Responsibility**: Analyze code and extract semantic information (language-agnostic with pluggable providers)

**Key Methods**:
- `analyze()`: Parse code and extract semantic information
- `get_symbols()`: Extract symbols from code
- `get_hover_info()`: Get information for hover
- `get_diagnostics()`: Generate diagnostics

**Pluggable Providers**:
- `SemanticAnalyzerProvider`: Language-specific analysis
- `DiagnosticsProvider`: Language-specific diagnostic rules
- `CodeActionProvider`: Language-specific code actions

### Configuration Manager

**Responsibility**: Load and manage language configurations

**Key Methods**:
- `load_defaults()`: Load built-in language configurations
- `load_from_storage()`: Load from storage hierarchy
- `load_from_directory()`: Load from directory
- `get_language_config_paths()`: Get configuration paths

**Configuration Hierarchy**:
1. Runtime (CLI/API)
2. Project-level (.agent/lsp/languages/)
3. User-level (~/.ricecoder/lsp/languages/)
4. Built-in (ricecoder-storage)

### Caching System

**Responsibility**: Cache analysis results for performance

**Caches**:
- **AST Cache**: Parsed abstract syntax trees
- **Symbol Index Cache**: Extracted symbols and references
- **Semantic Cache**: Full semantic analysis results

**Cache Invalidation**: On document change

## Data Flow

### Document Analysis Flow

```
1. Document opened/changed
   ↓
2. Detect language from file extension
   ↓
3. Load language configuration
   ↓
4. Parse code with configured parser
   ↓
5. Extract symbols and build index
   ↓
6. Generate diagnostics using configured rules
   ↓
7. Cache results
   ↓
8. Return diagnostics to client
```

### Hover Information Flow

```
1. Hover request at position
   ↓
2. Find symbol at position
   ↓
3. Look up symbol in index
   ↓
4. Get type information
   ↓
5. Get documentation
   ↓
6. Format and return to client
```

### Code Action Flow

```
1. Code action request for diagnostic
   ↓
2. Find applicable code actions
   ↓
3. Generate transformations
   ↓
4. Return code actions to client
   ↓
5. Apply selected action
   ↓
6. Update document
```

## Configuration-Driven Design

The architecture uses configuration files to define language-specific behavior:

### Parser Configuration

```yaml
parser_plugin: tree-sitter-rust
```

Specifies which parser to use for the language.

### Diagnostic Rules

```yaml
diagnostic_rules:
  - name: unused_imports
    pattern: "use.*;"
    severity: warning
    message: "Unused import"
```

Defines patterns to match and diagnostics to generate.

### Code Actions

```yaml
code_actions:
  - name: remove_unused_import
    title: "Remove unused import"
    kind: quickfix
    transformation: "Delete import line"
```

Defines available code actions and transformations.

## Extensibility

### Adding a New Language

1. Create language configuration file
2. Implement parser plugin (if needed)
3. Define diagnostic rules
4. Define code actions
5. No code changes required!

### Adding a New Diagnostic Rule

1. Update language configuration file
2. Add rule to `diagnostic_rules` section
3. Restart LSP server
4. No code changes required!

### Adding a New Code Action

1. Update language configuration file
2. Add action to `code_actions` section
3. Restart LSP server
4. No code changes required!

## Performance Considerations

### Caching Strategy

- **AST Cache**: Cache parsed trees for unchanged documents
- **Symbol Index Cache**: Cache extracted symbols
- **Semantic Cache**: Cache full analysis results
- **Cache Invalidation**: On document change

### Performance Targets

- Small files (<10KB): <500ms analysis time
- Medium files (<100KB): <2s analysis time
- Large files (>100KB): Incremental analysis with caching

### Optimization Techniques

- Lazy parsing: Only parse when needed
- Incremental analysis: Only re-analyze changed sections
- Parallel processing: Analyze multiple files concurrently
- Memory pooling: Reuse allocated memory

## Error Handling

### Graceful Degradation

- **Unsupported language**: Fall back to basic text analysis
- **Parse error**: Generate syntax error diagnostic
- **Missing configuration**: Use built-in defaults
- **Analysis timeout**: Return cached results

### Error Reporting

- Clear error messages
- Actionable suggestions
- Logging for debugging

## Testing Strategy

### Unit Tests

- Configuration loading and validation
- Parser integration
- Symbol extraction
- Diagnostic generation
- Code action application

### Integration Tests

- End-to-end LSP communication
- Multi-document analysis
- Document change handling
- Performance under load

### Property-Based Tests

- LSP protocol compliance
- Semantic analysis consistency
- Diagnostic accuracy
- Code action applicability
- Hover information accuracy
- Multi-language support

## See Also

- [LSP-Integration.md](./LSP-Integration.md) - LSP Integration guide
- [LSP-Configuration.md](./LSP-Configuration.md) - Configuration guide
- [LSP-Language-Support.md](./LSP-Language-Support.md) - Language support guide
- [Architecture-Overview.md](./Architecture-Overview.md) - RiceCoder architecture

---

*Last updated: December 4, 2025*
