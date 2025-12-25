# Architecture Overview

**Status**: ✅ Complete  
**Last Updated**: December 25, 2025

---

## Table of Contents

- [Overview](#overview)
- [High-Level Architecture](#high-level-architecture)
- [DDD Layer Architecture](#ddd-layer-architecture)
- [Crate Organization](#crate-organization)
- [Key Design Patterns](#key-design-patterns)
- [Data Flow](#data-flow)
- [Performance Characteristics](#performance-characteristics)
- [See Also](#see-also)

---

## Overview

RiceCoder is a terminal-first, spec-driven coding assistant built with **Domain-Driven Design (DDD)** principles. The system is modular, with 56 crates organized into clear architectural layers with strict dependency rules enforcing separation of concerns.

**Core Principles**:
- **Offline-first**: Local models via Ollama, no required cloud dependency
- **Spec-driven**: Systematic development from specifications
- **Multi-agent**: Specialized agents for different tasks
- **Research-first**: Analyze before generating code
- **DDD architecture**: Domain, Application, Infrastructure, Presentation layers

---

## High-Level Architecture

```
┌───────────────────────────────────────────────────────────────────┐
│                      Presentation Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐            │
│  │ ricecoder-   │  │ ricecoder-   │  │ ricecoder-   │            │
│  │ cli          │  │ tui          │  │ api          │            │
│  └──────────────┘  └──────────────┘  └──────────────┘            │
└───────────────────────────────────────────────────────────────────┘
                             ▲
                             │
┌───────────────────────────────────────────────────────────────────┐
│                      Application Layer                            │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │ ricecoder-application                                     │    │
│  │ - Use case orchestration                                  │    │
│  │ - Transaction boundaries                                  │    │
│  │ - DTO mapping                                             │    │
│  │ - Application events                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────────────┘
                             ▲
                             │
┌───────────────────────────────────────────────────────────────────┐
│                        Domain Layer                               │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │ ricecoder-domain                                          │    │
│  │ - Entities & Aggregates                                   │    │
│  │ - Value Objects                                           │    │
│  │ - Domain Services                                         │    │
│  │ - Repository Interfaces                                   │    │
│  │ - Business Rules                                          │    │
│  └──────────────────────────────────────────────────────────┘    │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │ ricecoder-domain-agents                                   │    │
│  │ - Agent domain logic                                      │    │
│  └──────────────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────────────┘
                             ▲
                             │
┌───────────────────────────────────────────────────────────────────┐
│                     Infrastructure Layer                          │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐     │
│  │ Storage   │  │ Providers │  │ Persist-  │  │ External  │     │
│  │ - storage │  │ - provider│  │ ence      │  │ - lsp     │     │
│  │ - cache   │  │ - local-  │  │ - persist-│  │ - github  │     │
│  │ - files   │  │   models  │  │   ence    │  │ - mcp     │     │
│  └───────────┘  └───────────┘  └───────────┘  └───────────┘     │
└───────────────────────────────────────────────────────────────────┘
                             ▲
                             │
┌───────────────────────────────────────────────────────────────────┐
│                      Cross-Cutting Concerns                       │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐     │
│  │ DI        │  │ Security  │  │ Monitor-  │  │ Common    │     │
│  │ Container │  │ - security│  │ ing       │  │ - common  │     │
│  │ - di      │  │ - safety  │  │ - monitor-│  │ - config  │     │
│  │           │  │ - perms   │  │   ing     │  │           │     │
│  └───────────┘  └───────────┘  └───────────┘  └───────────┘     │
└───────────────────────────────────────────────────────────────────┘
```

---

## DDD Layer Architecture

### Domain Layer

**Purpose**: Encapsulate core business logic and rules.

**Crates**:
- `ricecoder-domain` - Core entities, value objects, business rules
- `ricecoder-domain-agents` - Agent-specific domain logic

**Key Components**:
- **Entities**: `Project`, `Session`, `CodeFile`, `AnalysisResult`, `Provider`
- **Value Objects**: `ProjectId`, `SessionId`, `ProgrammingLanguage`, `SemanticVersion`
- **Repository Interfaces**: `ProjectRepository`, `SessionRepository`, `AnalysisRepository`
- **Domain Services**: `ProjectService`, `SessionService`, `AnalysisService`

**Dependency Rule**: Domain has **no dependencies** on other RiceCoder layers.

---

### Application Layer

**Purpose**: Orchestrate domain aggregates for use cases.

**Crates**:
- `ricecoder-application` - Use case orchestration, DTOs, application services

**Key Components**:
- **Use Case Services**: `ProjectService`, `SessionService`, `SpecificationService`, `CodeService`
- **DTOs**: `CreateProjectCommand`, `ProjectDto`, `SessionDto`, `SpecificationDto`
- **Ports**: `UnitOfWork`, `EventPublisher`
- **Application Events**: `ProjectCreated`, `SessionStarted`, `SpecificationCompleted`

**Dependency Rule**: Depends **only** on `ricecoder-domain`.

---

### Infrastructure Layer

**Purpose**: Implement repositories, external integrations, persistence.

**Crates** (organized by subdomain):

| Category | Crates | Purpose |
|----------|--------|---------|
| **Storage** | `ricecoder-storage`, `ricecoder-persistence`, `ricecoder-cache`, `ricecoder-files` | Data persistence, caching, file operations |
| **Providers** | `ricecoder-providers`, `ricecoder-local-models` | AI provider integrations (OpenAI, Anthropic, Ollama) |
| **External** | `ricecoder-external-lsp`, `ricecoder-lsp`, `ricecoder-github`, `ricecoder-mcp` | External tool integrations |
| **Workflows** | `ricecoder-workflows`, `ricecoder-execution`, `ricecoder-orchestration` | Workflow execution, task orchestration |
| **Features** | `ricecoder-specs`, `ricecoder-sessions`, `ricecoder-agents`, `ricecoder-generation`, `ricecoder-research`, `ricecoder-refactoring`, `ricecoder-learning`, `ricecoder-tools`, `ricecoder-hooks`, `ricecoder-vcs` | Feature implementations |

**Dependency Rule**: Depends on `ricecoder-domain` and `ricecoder-application`.

---

### Presentation Layer

**Purpose**: User interfaces and external APIs.

**Crates**:
- `ricecoder-cli` - Command-line interface
- `ricecoder-tui` - Terminal UI (ratatui-based)
- `ricecoder-api` - GraphQL/REST API
- `ricecoder-commands` - Command registry and execution
- `ricecoder-keybinds` - Keybinding management
- `ricecoder-modes` - Interaction modes (Code/Ask/Vibe)
- `ricecoder-help` - Help system
- `ricecoder-themes` - Theme management
- `ricecoder-images` - Image handling and display

**Dependency Rule**: Depends on `ricecoder-application` and infrastructure crates.

---

### Cross-Cutting Concerns

**Crates**:
- `ricecoder-di` - Dependency injection container
- `ricecoder-common` - Shared types and utilities
- `ricecoder-config` - Configuration management
- `ricecoder-security` - Access control, encryption
- `ricecoder-safety` - Safety monitoring, risk assessment
- `ricecoder-permissions` - Permission management
- `ricecoder-monitoring` - Performance tracking, telemetry
- `ricecoder-performance` - Performance optimization
- `ricecoder-activity-log` - Audit logging
- `ricecoder-updates` - Update management
- `ricecoder-beta` - Beta features
- `ricecoder-benchmark` - Performance benchmarking
- `ricecoder-parsers` - Code parsing utilities
- `ricecoder-patterns` - Design patterns
- `ricecoder-completion` - Code completion engine
- `ricecoder-undo-redo` - Undo/redo management
- `ricecoder-teams` - Team collaboration
- `ricecoder-industry` - Industry-specific features

**Dependency Rule**: Can be used by any layer.

---

## Crate Organization

RiceCoder uses a **56-crate modular architecture** for:
- **Isolation**: Each crate has clear responsibilities
- **Reusability**: Crates can be used independently
- **Testing**: Unit tests per crate, integration tests at workspace level
- **Compilation**: Parallel builds, incremental compilation

### Core Search: RiceGrep

**Crate**: `ricegrep`, `ricegrep-core`

AI-enhanced code search with:
- Full ripgrep compatibility
- Heuristic-based AI processing (offline)
- Natural language queries
- Index management and watch mode
- MCP server for AI assistant integration

---

## Key Design Patterns

### 1. Factory-Return Dependency Injection

**Pattern**: Services return `Arc<dyn Trait>` from factory functions.

**Example**:
```rust
// ricecoder-di registration
container.register(|container| {
    let storage = container.resolve::<StorageManager>()?;
    let provider = container.resolve::<ProviderManager>()?;
    Ok(Arc::new(SessionService::new(storage, provider)))
}).unwrap();

// Usage
let session_service = container.resolve::<SessionService>().unwrap();
```

**Benefits**:
- Type-safe resolution
- Lazy initialization
- Lifetime management (Singleton, Scoped, Transient)
- Thread-safe via `Arc`

**See**: [DI Container Integration Guide](./DI-Container-Integration-Guide.md)

---

### 2. Repository Pattern

**Pattern**: Domain defines repository interfaces; infrastructure implements them.

**Example**:
```rust
// Domain layer (ricecoder-domain)
#[async_trait]
pub trait ProjectRepository: Send + Sync {
    async fn find_by_id(&self, id: &ProjectId) -> DomainResult<Option<Project>>;
    async fn save(&self, project: &Project) -> DomainResult<()>;
}

// Infrastructure layer (ricecoder-storage)
pub struct SqliteProjectRepository { /* ... */ }

#[async_trait]
impl ProjectRepository for SqliteProjectRepository {
    async fn find_by_id(&self, id: &ProjectId) -> DomainResult<Option<Project>> {
        // Implementation
    }
}
```

**Benefits**:
- Domain remains independent of persistence details
- Testability via mock repositories
- Swappable implementations (SQLite, PostgreSQL, in-memory)

---

### 3. ISP-Compliant Traits

**Pattern**: Small, focused traits instead of large interfaces.

**Example**:
```rust
// Instead of one large trait:
// trait ProviderService: Send + Sync {
//     fn get_model(&self) -> Model;
//     fn list_models(&self) -> Vec<Model>;
//     fn chat(&self, prompt: &str) -> Response;
//     fn stream(&self, prompt: &str) -> Stream;
// }

// Split into focused traits:
trait ModelDiscovery: Send + Sync {
    fn list_models(&self) -> Vec<Model>;
}

trait ChatProvider: Send + Sync {
    fn chat(&self, prompt: &str) -> Response;
}

trait StreamProvider: Send + Sync {
    fn stream(&self, prompt: &str) -> Stream;
}
```

**Benefits**:
- Clients depend only on methods they use
- Easier to mock and test
- Clearer contracts

---

### 4. Builder Pattern

**Pattern**: Fluent API for complex object construction.

**Example**:
```rust
let container = DIContainerBuilder::new()
    .register_infrastructure_services()?
    .register_use_cases()?
    .register_workflow_services()?
    .build()?;
```

---

### 5. Strategy Pattern

**Pattern**: Interchangeable algorithms at runtime.

**Example**: AI providers (OpenAI, Anthropic, Ollama) implement `ChatProvider` trait.

---

## Data Flow

### User Request Flow

```
1. User Input (CLI/TUI)
        │
        ▼
2. Presentation Layer (ricecoder-cli/tui)
   - Parse command
   - Validate input
        │
        ▼
3. Application Layer (ricecoder-application)
   - Orchestrate use case
   - Create DTOs
   - Start transaction
        │
        ▼
4. Domain Layer (ricecoder-domain)
   - Execute business logic
   - Validate rules
   - Create domain events
        │
        ▼
5. Infrastructure Layer (ricecoder-storage, ricecoder-providers)
   - Persist data
   - Call external APIs
        │
        ▼
6. Response
   - Map domain objects to DTOs
   - Return to presentation
   - Render to user
```

---

### Spec Execution Flow

```
1. Spec File (.spec.md/.spec.yaml)
        │
        ▼
2. ricecoder-specs
   - Parse spec
   - Validate requirements/tasks
        │
        ▼
3. ricecoder-research
   - Analyze codebase
   - Build context
        │
        ▼
4. ricecoder-agents (multi-agent)
   - CodeAgent: Generate code
   - ReviewAgent: Review code
   - TestAgent: Generate tests
   - DocAgent: Generate docs
        │
        ▼
5. ricecoder-execution
   - Execute tasks
   - Track progress
        │
        ▼
6. ricecoder-workflows
   - Orchestrate workflow
   - Approval gates
   - Rollback if needed
        │
        ▼
7. ricecoder-storage
   - Save results
   - Update session
```

---

### AI Provider Request Flow

```
1. User Prompt
        │
        ▼
2. ricecoder-sessions
   - Create/retrieve session
   - Build context
        │
        ▼
3. ricecoder-providers
   - Select provider (OpenAI/Anthropic/Ollama)
   - Format request
        │
        ▼
4. Provider API / Local Model
   - Process request
   - Generate response
        │
        ▼
5. ricecoder-sessions
   - Save to session history
   - Track tokens
        │
        ▼
6. Response to User
```

---

## Performance Characteristics

### Startup Performance
- **Cold start**: < 3 seconds
- **Warm start**: < 500ms
- **Memory footprint**: < 300MB (typical)

### Concurrency
- **Multi-session**: 10+ parallel sessions supported
- **Multi-agent**: Background agents run concurrently
- **Thread-safe**: All services use `Arc<RwLock<T>>` or `DashMap` for shared state

### Scalability
- **Large projects**: 500+ crates, 50K+ lines supported
- **Incremental analysis**: Avoid full re-scans
- **Caching**: AI responses, analysis results, embeddings cached

### Optimization Techniques
- **Lazy initialization**: Services created on-demand
- **Memory mapping**: Large file operations use `memmap2`
- **Parallel processing**: `rayon` for CPU-bound tasks
- **Async I/O**: `tokio` for I/O-bound tasks

**See**: [Performance Validation](../scripts/run-performance-validation.sh)

---

## See Also

- [DI Container Integration Guide](./DI-Container-Integration-Guide.md) - Detailed DI usage
- [Developer Guide](./Developer-Guide.md) - Contributing and development workflow
- [Configuration Guide](./Configuration.md) - System configuration
- [Quick Start Guide](./Quick-Start.md) - Getting started with RiceCoder
- [Development Roadmap](./Development-Roadmap.md) - Feature roadmap and timeline

---

*Last updated: December 25, 2025*
