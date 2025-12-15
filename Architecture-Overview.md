# Architecture Overview

RiceCoder is built with a clean, modular, layered architecture designed for extensibility and maintainability.

## Overview

This document describes RiceCoder's architecture, including the layered design, crate organization, data flow, key design patterns, and module dependencies. Understanding the architecture helps contributors navigate the codebase and make informed design decisions.

## High-Level Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                    CLI / TUI Layer                          │
│  (ricecoder-cli, ricecoder-tui)                             │
│  - Command routing                                          │
│  - Terminal UI rendering                                   │
│  - Event handling                                           │
└─────────────────────────────────────────────────────────────┘
                             ↓
┌─────────────────────────────────────────────────────────────┐
│                  Application Layer                          │
│  (Commands, Workflows, Sessions, Modes)                     │
│  - Business logic                                           │
│  - Workflow orchestration                                   │
│  - Session management                                       │
└─────────────────────────────────────────────────────────────┘
                             ↓
┌─────────────────────────────────────────────────────────────┐
│                    Domain Layer                             │
│  (Specs, Agents, Providers, Permissions)                    │
│  - Core domain models                                       │
│  - Agent framework                                          │
│  - Provider abstraction                                     │
└─────────────────────────────────────────────────────────────┘
                             ↓
┌─────────────────────────────────────────────────────────────┐
│               Infrastructure Layer                          │
│  (Storage, Files, Config, Research)                         │
│  - File I/O                                                 │
│  - Configuration management                                 │
│  - Project analysis                                         │
└─────────────────────────────────────────────────────────────┘
                             ↓
┌─────────────────────────────────────────────────────────────┐
│                External Services                            │
│  (AI Providers, Git, LSP, Ollama)                           │
│  - OpenAI, Anthropic, etc.                                  │
│  - Git integration                                          │
│  - Language Server Protocol                                 │
└─────────────────────────────────────────────────────────────┘
```

### Dependency Injection Container

RiceCoder uses a centralized dependency injection (DI) container (`ricecoder-di`) to wire services between layers. The DI container acts as the composition root, managing service registration, resolution, and lifecycle.

```text
┌─────────────────────────────────────────────────────────────┐
│                DI Container (ricecoder-di)                 │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Service Registry                                    │    │
│  │  - SessionManager                                    │    │
│  │  - ProviderManager                                   │    │
│  │  - StorageManager (optional)                         │    │
│  │  - ResearchManager (optional)                        │    │
│  │  - WorkflowEngine (optional)                         │    │
│  │  └─ ...                                              │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  Service Lifetimes:                                         │
│  - Singleton: Shared instances (SessionManager)             │
│  - Transient: New instances per request (Use Cases)        │
│  - Scoped: Per-operation instances (Scoped Services)       │
└─────────────────────────────────────────────────────────────┘
                             ↑
                    ┌─────────┼─────────┐
                    │         │         │
            ┌───────▼─────┐ ┌─▼─────┐ ┌─▼─────┐
            │ CLI/TUI     │ │ App   │ │ Infra  │
            │ Layer       │ │ Layer │ │ Layer │
            └─────────────┘ └───────┘ └───────┘
```

#### Service Wiring Between Layers

The DI container enables clean separation of concerns by:

1. **Infrastructure Services** register concrete implementations (FileStorage, GitIntegration)
2. **Domain Services** define interfaces and contracts (Provider trait, SessionStore trait)
3. **Application Services** orchestrate domain logic (Use Cases, Workflows)
4. **Presentation Layer** resolves services for user interaction

Example service wiring:

```rust
// Infrastructure layer registers concrete implementations
container.register(|_| Ok(Arc::new(FileStorage::new("./data"))))?;

// Domain layer defines service contracts
pub trait Storage: Send + Sync {
    async fn save(&self, key: &str, data: &[u8]) -> Result<()>;
}

// Application layer uses services without knowing implementation details
container.register(|container| {
    let storage = container.resolve::<FileStorage>()?;
    Ok(Arc::new(DocumentService::new(storage)))
})?;
```

#### Service Registration Patterns

**Core Services** (always available):
- Session management (SessionManager, SessionStore, ShareService)
- Provider orchestration (ProviderManager)
- Agent use cases (SessionLifecycleUseCase, ProviderSwitchingUseCase, etc.)

**Feature-Gated Services** (optional based on Cargo features):
- Storage services (`storage` feature): FileStorage, MemoryStorage, StorageManager
- Research services (`research` feature): ResearchManager, CodebaseScanner, SemanticIndexer
- Workflow services (`workflows` feature): WorkflowEngine, WorkflowManager
- And many more...

**Conditional Registration**:
Services can be registered conditionally based on configuration or runtime conditions:

```rust
#[cfg(feature = "storage")]
container.register(|_| {
    if config.enable_persistence {
        Ok(Arc::new(FileStorage::new(&config.storage_path)))
    } else {
        Ok(Arc::new(MemoryStorage::new()))
    }
})?;
```

#### Service Resolution and Dependencies

Services resolve dependencies through the container:

```rust
// Service with dependencies
container.register(|container| {
    let session_store = container.resolve::<SessionStore>()?;
    let provider_manager = container.resolve::<ProviderManager>()?;
    Ok(Arc::new(ChatService::new(session_store, provider_manager)))
})?;
```

This creates a dependency graph that's validated at startup to prevent circular dependencies and ensure all required services are available.

## LSP Proxy Layer

RiceCoder includes an LSP proxy layer that manages external Language Server Protocol servers:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                         Ricecoder LSP Proxy                              │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────┐ │
│  │  LSP Server     │  │  Request        │  │  Response               │ │
│  │  Registry       │  │  Router         │  │  Merger                 │ │
│  │  (Config)       │  │  (Language)     │  │  (External + Internal)  │ │
│  └────────┬────────┘  └────────┬────────┘  └────────────┬────────────┘ │
│           │                    │                        │              │
│  ┌────────▼────────────────────▼────────────────────────▼────────────┐ │
│  │                    External LSP Client Pool                        │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │ │
│  │  │ rust-analyzer│  │  tsserver    │  │   pylsp      │  ...        │ │
│  │  │   Client     │  │   Client     │  │   Client     │             │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘             │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    Process Manager                               │   │
│  │  - Spawn/terminate LSP server processes                         │   │
│  │  - Health monitoring and auto-restart                           │   │
│  │  - Resource management (memory, CPU limits)                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    Fallback Provider                             │   │
│  │  - Internal completion (existing ricecoder-completion)          │   │
│  │  - Internal diagnostics (existing ricecoder-lsp)                │   │
│  │  - Used when external LSP unavailable                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

### Key Components

- **LSP Server Registry**: Manages configuration for all external LSP servers
- **Request Router**: Routes requests to appropriate external LSP server based on language
- **Response Merger**: Merges external LSP responses with internal provider results
- **Process Manager**: Spawns, monitors, and manages external LSP server processes
- **Fallback Provider**: Internal providers used when external LSP is unavailable

### Features

- **Unlimited LSP Support**: Configure any LSP server through YAML configuration
- **Graceful Degradation**: Automatically falls back to internal providers on failure
- **Output Mapping**: Transform non-standard LSP responses using configuration rules
- **Health Monitoring**: Automatic health checks and restart on failure
- **Resource Management**: Configurable process limits and idle timeouts

See [External LSP Integration](./External-LSP-Integration.md) for detailed documentation.

## Crate Organization

### Phase 1: Foundation Crates

```text
crates/
├── ricecoder-cli/
│   ├── Command routing with clap
│   ├── init, gen, chat, config commands
│   ├── Shell completion
│   └── Colored output
│
├── ricecoder-tui/
│   ├── Ratatui-based terminal UI
│   ├── Chat interface
│   ├── Message rendering
│   ├── Syntax highlighting
│   ├── Theme system
│   └── Event handling
│
├── ricecoder-providers/
│   ├── Provider trait abstraction
│   ├── OpenAI provider
│   ├── Anthropic provider
│   ├── Token counting
│   ├── Context compaction
│   └── Streaming support
│
├── ricecoder-storage/
│   ├── Global storage manager
│   ├── Project storage
│   ├── Config file parsing
│   ├── Industry file detection
│   ├── Cache management
│   └── Offline mode
│
├── ricecoder-permissions/
│   ├── Permission model
│   ├── Tool access control
│   ├── Permission configuration
│   └── Audit trail
│
├── ricecoder-commands/
│   ├── Custom command definition
│   ├── Command execution
│   ├── Output injection
│   └── Command management
│
├── ricecoder-local-models/
│   ├── Ollama integration
│   ├── Model discovery
│   ├── Model management
│   └── Offline fallback
│
├── ricecoder-specs/
│   ├── Spec file parser
│   ├── Spec validation
│   ├── Steering file loading
│   └── Context building
│
├── ricecoder-files/
│   ├── Safe file operations
│   ├── Atomic writes
│   ├── Backup and rollback
│   ├── Git integration
│   └── Integrity checks
│
├── ricecoder-templates/
│   ├── Template engine
│   ├── Placeholder substitution
│   ├── Boilerplate scaffolding
│   └── Template validation
│
└── ricecoder-research/
    ├── Project analysis
    ├── File tree generation
    ├── Dependency analysis
    ├── Context compaction
    └── Language detection
```

### Phase 2: Enhanced Feature Crates

```text
crates/
├── ricecoder-generation/
│   ├── Code generation engine
│   ├── Multi-language support
│   ├── Code validation
│   └── Preview workflow
│
├── ricecoder-agents/
│   ├── Agent trait
│   ├── Agent registry
│   ├── Orchestrator
│   ├── Code review agent
│   ├── Test agent
│   └── Documentation agent
│
├── ricecoder-workflows/
│   ├── Workflow definition
│   ├── Workflow parser
│   ├── Execution engine
│   ├── State management
│   └── Persistence
│
├── ricecoder-execution/
│   ├── Execution plan generation
│   ├── Risk scoring
│   ├── Validation
│   ├── Tracking
│   └── Logging
│
├── ricecoder-sessions/
│   ├── Session management
│   ├── Session persistence
│   ├── Multi-session support
│   └── Session recovery
│
└── ricecoder-modes/
    ├── Mode system
    ├── Mode switching
    ├── Mode-specific prompts
    ├── Mode-specific tools
    └── Think More mode
```

### Phase 3: Production Ready Crates

```text
crates/
├── ricecoder-lsp/
│   ├── LSP server
│   ├── Semantic analysis
│   ├── Diagnostics
│   └── Code actions
│
├── ricecoder-completion/
│   ├── Completion engine
│   ├── Ghost text
│   ├── Context-aware completions
│   └── Ranking
│
└── ricecoder-hooks/
    ├── Hook registration
    ├── Event triggering
    ├── Hook execution
    └── Configuration
```

## Data Flow

### Chat Flow

```text
User Input
    ↓
CLI/TUI Parser
    ↓
Command Router
    ↓
Chat Handler
    ↓
Research System (analyze project)
    ↓
Provider Selection
    ↓
AI Provider (OpenAI, Anthropic, Ollama)
    ↓
Response Processing
    ↓
TUI Rendering
    ↓
User Display
```

### Code Generation Flow

```text
Specification
    ↓
Spec Parser
    ↓
Requirement Extraction
    ↓
Design Analysis
    ↓
Task Generation
    ↓
Code Generation Engine
    ↓
Code Validation
    ↓
Diff Generation
    ↓
User Approval
    ↓
File Writing (atomic)
    ↓
Git Integration
    ↓
Completion
```

## Key Design Patterns

### 1. Provider Abstraction

All AI providers implement a common trait:

```rust
pub trait Provider: Send + Sync {
    async fn complete(&self, request: CompletionRequest) -> Result<CompletionResponse>;
    async fn stream(&self, request: CompletionRequest) -> Result<Stream<String>>;
}
```

This allows:
- Easy provider switching
- Provider-agnostic code
- Testing with mock providers
- Future provider additions

### 2. Layered Architecture

Clear separation of concerns:

- **CLI/TUI Layer**: User interaction
- **Application Layer**: Business logic
- **Domain Layer**: Core models
- **Infrastructure Layer**: Technical details
- **External Services**: Third-party integrations

Benefits:
- Easy to test each layer independently
- Easy to replace implementations
- Clear dependencies
- Maintainability

### 3. Configuration Hierarchy

Configuration is loaded in priority order:

1. Runtime overrides (CLI flags)
2. Project config (`.agent/config.yaml`)
3. User config (`~/.ricecoder/config.yaml`)
4. Built-in defaults

This allows:
- Global defaults
- Project-specific overrides
- User preferences
- Runtime customization

### 4. Safe File Operations

All file writes are atomic:

```text
1. Write to temp file
2. Verify content
3. Create backup
4. Atomic rename
5. Verify result
```

Benefits:
- No partial writes
- Easy rollback
- Data integrity
- Git integration

### 5. Dependency Injection Pattern

The DI container implements service locator pattern with type-safe registration:

```rust
// Register services
container.register(|_| Ok(Arc::new(SessionManager::new())))?;
container.register(|_| Ok(Arc::new(ProviderManager::new())))?;

// Resolve services
let session_mgr = container.resolve::<SessionManager>()?;
let provider_mgr = container.resolve::<ProviderManager>()?;
```

Benefits:
- Loose coupling between components
- Testable architecture (mock services)
- Centralized service configuration
- Feature-gated optional services
- Lifecycle management (singleton/transient/scoped)

### 6. Property-Based Testing

All core functionality has property-based tests:

```rust
#[test]
fn test_template_substitution_is_deterministic() {
    proptest!(|(name in ".*") {
        let result1 = substitute_template(&template, &name);
        let result2 = substitute_template(&template, &name);
        prop_assert_eq!(result1, result2);
    })));
}
```

Benefits:
- Catches edge cases
- Ensures determinism
- Validates invariants
- Comprehensive coverage

## Module Dependencies

```text
ricecoder-cli
    ├── ricecoder-tui
    ├── ricecoder-providers
    ├── ricecoder-storage
    ├── ricecoder-specs
    ├── ricecoder-files
    ├── ricecoder-research
    └── ricecoder-commands

ricecoder-tui
    ├── ricecoder-providers
    └── ricecoder-storage

ricecoder-providers
    ├── ricecoder-storage
    └── ricecoder-research

ricecoder-storage
    └── (no internal dependencies)

ricecoder-specs
    ├── ricecoder-storage
    └── ricecoder-files

ricecoder-files
    ├── ricecoder-storage
    └── (git integration)

ricecoder-research
    ├── ricecoder-storage
    └── ricecoder-files

ricecoder-templates
    ├── ricecoder-files
    └── ricecoder-research

ricecoder-commands
    ├── ricecoder-storage
    └── ricecoder-files
```

## Error Handling

All errors use explicit types with `thiserror`:

```rust
#[derive(Debug, thiserror::Error)]
pub enum RicecoderError {
    #[error("Provider error: {0}")]
    ProviderError(String),
    
    #[error("File error: {0}")]
    FileError(#[from] std::io::Error),
    
    #[error("Configuration error: {0}")]
    ConfigError(String),
}
```

Benefits:
- Type-safe error handling
- Clear error messages
- Error context preservation
- Easy error propagation

## Testing Strategy

### Unit Tests

Located in `src/` with `#[cfg(test)]`:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_something() {
        // Test implementation
    }
}
```

### Integration Tests

Located in `tests/`:

```text
tests/
├── integration_tests.rs
└── fixtures/
    └── sample_data.rs
```

### Property-Based Tests

Using proptest for universal properties:

```rust
#[test]
fn test_property() {
    proptest!(|(input in ".*") {
        // Property assertion
    }));
}
```

## Performance Considerations

### Caching

- Configuration caching
- Provider response caching
- Project analysis caching
- Template caching

### Streaming

- Streaming AI responses
- Streaming file operations
- Streaming project analysis

### Async/Await

- Non-blocking I/O
- Concurrent operations
- Responsive UI

## Security Considerations

### Input Validation

- All external input validated
- Allowlist-based validation
- Type-based validation

### Secret Management

- API keys in environment variables
- No secrets in logs
- Secure storage for credentials

### File Operations

- Path validation
- Permission checks
- Integrity verification

## Future Extensibility

### Plugin System

Future support for:
- Custom providers
- Custom agents
- Custom commands
- Custom themes

### API Server

Future support for:
- REST API
- WebSocket streaming
- Multi-user support

### IDE Integration

Future support for:
- VS Code extension
- JetBrains plugin
- Vim/Neovim plugin

## See Also

- [DI Container Integration Guide](./DI-Container-Integration-Guide.md) - Using the dependency injection container
- [Service Integration Guide](./Service-Integration-Guide.md) - Adding new services to the DI container
- [External LSP Integration](./External-LSP-Integration.md) - External LSP proxy layer documentation
- [LSP Integration](./LSP-Integration.md) - Internal LSP server documentation
- [Code Completion](./Code-Completion.md) - Code completion feature
- [Development Roadmap](./Development-Roadmap.md) - Feature roadmap and timeline
- [Contributing Guide](./Contributing.md) - How to contribute to RiceCoder
- [Quick Start Guide](./Quick-Start.md) - Get started with RiceCoder
- [Project Status](./Project-Status.md) - Current project status and metrics

---

*Last updated: December 5, 2025*
