# RiceCoder Crate Index

**Total Crates**: 56  
**Architecture**: Domain-Driven Design (DDD) with clear layer separation

---

## Domain Layer (4 crates)

Core business entities, value objects, and domain rules.

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricecoder-domain` | Core domain entities and business logic | `Project`, `Session`, `CodeFile`, `ProgrammingLanguage`, Repository traits |
| `ricegrep-core` | Search domain aggregates and models | Chunking, Lexical search, Metadata |
| `ricecoder-common` | Shared utilities, traits, and macros | `Validation`, `CacheOperations`, `CollectionAccess`, DI support |
| `ricecoder-beta` | Beta feature management and toggles | `BetaFeatureToggle`, Feature flags |

---

## Application Layer (10 crates)

Use case orchestration, business workflows, and application services.

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricecoder-application` | Application services and use case orchestration | `ProjectService`, `SessionService`, `SpecService`, `CodeService` |
| `ricecoder-agents` | Multi-agent framework for specialized tasks | `AgentOrchestrator`, `AgentRegistry`, `CodeReviewAgent`, `TestingAgent` |
| `ricecoder-workflows` | Declarative workflow execution engine | `WorkflowEngine`, `ApprovalGate`, `DependencyResolver` |
| `ricecoder-sessions` | Session lifecycle and state management | `SessionManager`, `BackgroundAgentManager`, `ShareService` |
| `ricecoder-specs` | Specification parsing and management | `SpecManager`, `AISpecWriter`, `ValidationEngine` |
| `ricecoder-execution` | Command and plan execution | `ExecutionEngine`, `ExecutionPlan` |
| `ricecoder-generation` | AI-driven code generation | `CodeGenerator`, Generation strategies |
| `ricecoder-research` | Project analysis and context building | `ResearchEngine`, Context extraction |
| `ricecoder-orchestration` | Multi-project workspace management | `WorkspaceOrchestrator`, Cross-project operations |
| `ricecoder-domain-agents` | Domain-specific specialized agents | `FrontendAgent`, `BackendAgent`, `DevOpsAgent`, `DataAgent` |

---

## Infrastructure Layer (29 crates)

External integrations, persistence, caching, and I/O operations.

### Storage & Configuration (5 crates)

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricecoder-storage` | Configuration, cache, session persistence | `ConfigLoader`, `SessionManager`, `GlobalStore`, `ProjectStore` |
| `ricecoder-config` | Configuration loading and management | `ConfigManager`, `TuiConfig`, Config validation |
| `ricecoder-cache` | Multi-level caching infrastructure | `CacheManager`, TTL strategies, LRU eviction |
| `ricecoder-persistence` | Database and repository implementations | `PersistenceManager`, Repository patterns |
| `ricecoder-activity-log` | Audit logging and activity tracking | `ActivityLogger`, Event tracking |

### AI & Provider Integration (4 crates)

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricecoder-providers` | AI provider abstraction (OpenAI, Anthropic, etc.) | `ProviderManager`, `AnthropicProvider`, `OpenAiProvider` |
| `ricecoder-mcp` | Model Context Protocol integration | `MCPClient`, `ToolRegistry`, `ConnectionPool` |
| `ricecoder-tools` | Enhanced tools (webfetch, patch, todo, search) | `ProviderRegistry`, `WebfetchTool`, `PatchTool` |
| `ricecoder-local-models` | Local model support via Ollama | `OllamaManager`, Local inference |

### File & Version Control (3 crates)

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricecoder-files` | File operations and management | `FileManager`, Safe writes, Backups |
| `ricecoder-vcs` | Version control system integration | `VcsManager`, Git operations |
| `ricecoder-undo-redo` | Undo/redo state management | `UndoRedoManager`, History tracking |

### Security & Permissions (3 crates)

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricecoder-security` | Security services and encryption | `AccessControl`, `EncryptionService` |
| `ricecoder-permissions` | Fine-grained permission management | `PermissionManager`, Access policies |
| `ricecoder-safety` | Safety monitoring and validation | `SafetyMonitor`, Risk assessment |

### Language & Code Analysis (6 crates)

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricecoder-lsp` | Built-in Language Server Protocol | `LspClient`, Multi-language support |
| `ricecoder-external-lsp` | External LSP server integration | `ExternalLspManager`, rust-analyzer, tsserver |
| `ricecoder-completion` | Code completion engine | `CompletionEngine`, Ghost text |
| `ricecoder-parsers` | AST parsing and analysis | `ParserRegistry`, Tree-sitter integration |
| `ricecoder-refactoring` | Safe code refactoring engine | `RefactoringEngine`, Rename, Extract |
| `ricecoder-patterns` | Code pattern detection and matching | `PatternMatcher`, AST patterns |

### Collaboration & Integration (4 crates)

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricecoder-github` | GitHub API integration | `GitHubClient`, PR/Issue creation |
| `ricecoder-teams` | Team collaboration features | `TeamManager`, Shared workspaces |
| `ricecoder-ide` | IDE plugin integration | `IdePlugin`, VS Code, JetBrains |
| `ricecoder-api` | HTTP/WebSocket API server | `ApiServer`, REST endpoints |

### System & Monitoring (4 crates)

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricecoder-performance` | Performance monitoring and profiling | `PerformanceMonitor`, Metrics collection |
| `ricecoder-benchmark` | Performance benchmarking suite | `BenchmarkRunner`, Test harness |
| `ricecoder-updates` | Auto-update system | `UpdateManager`, Version checking |
| `ricecoder-monitoring` | System health monitoring | Health checks, Alerting |

### Advanced Features (3 crates)

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricecoder-hooks` | Event-driven automation system | `HookManager`, Pre/post hooks |
| `ricecoder-learning` | Pattern learning and recommendations | `LearningSystem`, User preference tracking |
| `ricecoder-industry` | Industry-specific features | `IndustryManager`, Domain templates |

### Search & Tooling (1 crate)

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricegrep` | AI-enhanced code search CLI | Search, Index, Watch, MCP server |

---

## Presentation Layer (6 crates)

User interfaces and interaction handling.

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricecoder-cli` (ricecoder) | Main CLI entry point and binary | `Cli`, `CommandRouter`, `Commands` |
| `ricecoder-tui` | Terminal user interface | `App`, `Component`, `Theme`, `EventLoop` |
| `ricecoder-commands` | Custom command execution | `CommandManager`, Command registry |
| `ricecoder-modes` | Interaction mode management | `ModeManager`, `CodeMode`, `AskMode`, `VibeMode` |
| `ricecoder-api` | HTTP/WebSocket API | `ApiServer`, REST/WebSocket endpoints |
| `ricecoder-ide` | IDE integration layer | `IdePlugin`, Editor bridges |

---

## Support & Cross-Cutting (7 crates)

Shared utilities and cross-cutting concerns.

| Crate | Purpose | Key Exports |
|-------|---------|-------------|
| `ricecoder-di` | Dependency injection container | `DIContainer`, `ServiceLifetime`, Service registry |
| `ricecoder-keybinds` | Keyboard binding management | `KeybindManager`, Custom bindings |
| `ricecoder-themes` | Theme system (6 built-in themes) | `ThemeManager`, Dark, Light, Dracula, Nord |
| `ricecoder-images` | Image support and analysis | `ImageProcessor`, Drag-and-drop, AI analysis |
| `ricecoder-help` | In-app help system | `HelpManager`, Contextual help |
| `ricecoder-undo-redo` | Undo/redo functionality | `UndoRedoManager`, History stack |
| `ricecoder-beta` | Beta feature toggles | `BetaFeatureToggle`, Feature flags |

---

## Layer Dependencies

```
┌─────────────────────────────────────────────────────────────────┐
│                     PRESENTATION LAYER (6)                       │
│  ricecoder-cli → ricecoder-tui → ricecoder-modes                │
└─────────────────────────────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     APPLICATION LAYER (10)                       │
│  ricecoder-application → ricecoder-agents → ricecoder-workflows │
└─────────────────────────────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      DOMAIN LAYER (4)                            │
│  ricecoder-domain ← ricecoder-common (shared utilities)         │
└─────────────────────────────────────────────────────────────────┘
                              ▲
┌─────────────────────────────────────────────────────────────────┐
│                   INFRASTRUCTURE LAYER (29)                      │
│  ricecoder-storage, ricecoder-providers, ricecoder-mcp          │
│  ricecoder-cache, ricecoder-security, ricecoder-lsp             │
└─────────────────────────────────────────────────────────────────┘
```

**Key:**
- **Domain Layer**: Core business logic, no external dependencies
- **Application Layer**: Orchestrates domain logic, defines use cases
- **Infrastructure Layer**: External integrations, I/O, persistence
- **Presentation Layer**: User interfaces (CLI, TUI, API)
- **Support**: Cross-cutting utilities used by all layers

---

## Core Infrastructure Crates

These crates are depended on by many others:

1. **`ricecoder-common`** → All crates (shared utilities, traits, macros)
2. **`ricecoder-storage`** → Most crates (config, sessions, cache)
3. **`ricecoder-domain`** → Application layer (entities, value objects, repository traits)
4. **`ricecoder-di`** → All layers (dependency injection)

---

## Special-Purpose Crates

### RiceGrep Search Tool
- **`ricegrep`** - Standalone AI-enhanced search CLI
- **`ricegrep-core`** - Search domain models and aggregates

### Beta Features
- **`ricecoder-beta`** - Feature flags for experimental features

### Development Tools
- **`ricecoder-benchmark`** - Performance benchmarking
- **`ricecoder-monitoring`** - System health monitoring

---

## See Also

- [Architecture Overview](Architecture-Overview.md) - System architecture and design patterns
- [Quick Start Guide](Quick-Start.md) - Getting started with RiceCoder
- [Contributing Guide](Contributing.md) - Contributing to RiceCoder development
- [API Reference](API-Reference.md) - Detailed API documentation
