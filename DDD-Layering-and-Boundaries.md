# DDD Layering and Boundaries

## Overview

RiceCoder follows **Domain-Driven Design (DDD)** with strict layered architecture and clear boundaries between layers. This guide explains the layer definitions, dependency rules, key abstractions, and Interface Segregation Principle (ISP) compliance achieved through trait splitting.

---

## Table of Contents

1. [Layer Definitions](#layer-definitions)
2. [Dependency Rules](#dependency-rules)
3. [Key Abstractions by Layer](#key-abstractions-by-layer)
4. [ISP-Compliant Trait Design](#isp-compliant-trait-design)
5. [Examples of Proper Layering](#examples-of-proper-layering)
6. [Boundary Violations and Fixes](#boundary-violations-and-fixes)

---

## Layer Definitions

RiceCoder's architecture consists of four distinct layers, each with specific responsibilities:

### Presentation Layer (8 crates)

**Purpose**: User interaction, input/output, terminal UI rendering

**Responsibilities**:
- CLI command parsing and execution
- TUI rendering and event handling
- Theme application and visual styling
- User input validation and sanitization
- Help system and documentation display

**Key Crates**:
- `ricecoder-cli` - CLI entry point and command orchestration
- `ricecoder-tui` - Terminal UI components and rendering
- `ricecoder-themes` - Theme management and styling
- `ricecoder-keybinds` - Keyboard shortcut management
- `ricecoder-help` - Help system and documentation
- `ricecoder-images` - Image display in terminal
- `ricegrep` - CLI interface for code search

**Dependencies**: Application layer only (no direct infrastructure or domain access)

---

### Application Layer (15 crates)

**Purpose**: Use case orchestration, workflow coordination, business logic coordination

**Responsibilities**:
- Multi-step workflow execution
- Agent coordination and delegation
- Session lifecycle management
- Command execution and orchestration
- Event publication and handling
- Transaction boundary management

**Key Crates**:
- `ricecoder-application` - Core application services and use cases
- `ricecoder-workflows` - Declarative workflow execution
- `ricecoder-agents` - Multi-agent framework and coordination
- `ricecoder-sessions` - Session persistence and management
- `ricecoder-execution` - Execution planning and step orchestration
- `ricecoder-commands` - Custom command execution
- `ricecoder-specs` - Specification management
- `ricecoder-research` - Code research and analysis
- `ricecoder-modes` - Interaction mode management
- `ricecoder-orchestration` - Multi-project workspace orchestration
- `ricecoder-domain-agents` - Domain-specific agent specialization
- `ricecoder-learning` - User interaction tracking and adaptation
- `ricecoder-refactoring` - Refactoring orchestration

**Dependencies**: Domain layer for entities and contracts, Infrastructure via dependency injection

---

### Domain Layer (3 crates)

**Purpose**: Core business concepts, rules, and contracts

**Responsibilities**:
- Entity and value object definitions
- Business rule validation
- Domain service interfaces (ports)
- Repository trait definitions
- Domain events and invariants

**Key Crates**:
- `ricecoder-domain` - Core entities, value objects, and domain services
- `ricecoder-industry` - Enterprise domain models and compliance patterns
- `ricegrep-core` - Pure domain and application logic for code search

**Dependencies**: **ZERO** external dependencies (except core Rust std)

**Critical Rules**:
- No I/O operations
- No infrastructure imports
- No framework dependencies
- Pure business logic only

---

### Infrastructure Layer (30 crates)

**Purpose**: External integrations, I/O, persistence, protocol implementations

**Responsibilities**:
- Database and file system operations
- External API integrations (AI providers, GitHub, LSP)
- Protocol implementations (MCP, LSP)
- Caching and storage
- Security and encryption
- Monitoring and telemetry

**Key Crates**:

**Core Infrastructure**:
- `ricecoder-storage` - Storage backends and persistence
- `ricecoder-files` - File system operations
- `ricecoder-cache` - Caching layer
- `ricecoder-persistence` - Repository implementations

**External Integrations**:
- `ricecoder-providers` - AI provider integrations
- `ricecoder-github` - GitHub API integration
- `ricecoder-vcs` - Git repository operations
- `ricecoder-external-lsp` - External LSP server integration
- `ricecoder-lsp` - LSP protocol implementation
- `ricecoder-mcp` - Model Context Protocol implementation
- `ricecoder-local-models` - Ollama integration

**Cross-Cutting Concerns**:
- `ricecoder-security` - Encryption and access control
- `ricecoder-monitoring` - Telemetry and observability
- `ricecoder-performance` - Performance profiling
- `ricecoder-safety` - Safety validations
- `ricecoder-permissions` - Permission enforcement
- `ricecoder-hooks` - Event-driven automation

**Dependencies**: Domain layer for interface implementation, Application layer for service integration

---

## Dependency Rules

RiceCoder enforces strict dependency flow following the Dependency Inversion Principle:

```
Presentation → Application → Domain ← Infrastructure
```

### Layer Dependency Matrix

| Layer | Can Depend On | Cannot Depend On |
|-------|---------------|------------------|
| **Presentation** | Application | Domain (direct), Infrastructure |
| **Application** | Domain | Presentation, Infrastructure (direct) |
| **Domain** | **NONE** | All layers |
| **Infrastructure** | Domain (interfaces only) | Presentation, Application |

### Dependency Inversion

**Key Principle**: High-level modules should not depend on low-level modules. Both should depend on abstractions.

**Example**:

```rust
// Domain layer defines the interface (port)
pub trait FileRepository: Send + Sync {
    async fn read(&self, path: &PathBuf) -> DomainResult<Vec<u8>>;
    async fn write(&self, path: &PathBuf, content: &[u8]) -> DomainResult<()>;
}

// Infrastructure layer implements the interface (adapter)
pub struct FileSystemRepository {
    root: PathBuf,
}

impl FileRepository for FileSystemRepository {
    async fn read(&self, path: &PathBuf) -> DomainResult<Vec<u8>> {
        // Implementation using std::fs
    }
    
    async fn write(&self, path: &PathBuf, content: &[u8]) -> DomainResult<()> {
        // Implementation using std::fs
    }
}

// Application layer uses the abstraction
pub struct FileService {
    repository: Arc<dyn FileRepository>,
}

impl FileService {
    pub async fn read_file(&self, path: &PathBuf) -> DomainResult<String> {
        let bytes = self.repository.read(path).await?;
        Ok(String::from_utf8(bytes)?)
    }
}
```

---

## Key Abstractions by Layer

### Domain Layer Abstractions

#### 1. Entities

Entities have identity and lifecycle:

```rust
// ricecoder-domain/src/entities.rs
pub struct Project {
    id: ProjectId,
    name: String,
    language: ProgrammingLanguage,
    root_path: PathBuf,
    metadata: HashMap<String, String>,
    created_at: DateTime<Utc>,
}

impl Project {
    pub fn new(name: String, language: ProgrammingLanguage, root_path: PathBuf) -> DomainResult<Self> {
        Self::validate_name(&name)?;
        Ok(Self {
            id: ProjectId::new(),
            name,
            language,
            root_path,
            metadata: HashMap::new(),
            created_at: Utc::now(),
        })
    }
    
    fn validate_name(name: &str) -> DomainResult<()> {
        if name.is_empty() || name.len() > 100 {
            return Err(DomainError::InvalidProjectName);
        }
        Ok(())
    }
}
```

#### 2. Value Objects

Immutable objects representing business concepts:

```rust
// ricecoder-domain/src/value_objects.rs
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct ProjectId(Uuid);

impl ProjectId {
    pub fn new() -> Self {
        Self(Uuid::new_v4())
    }
    
    pub fn from_string(s: &str) -> DomainResult<Self> {
        Ok(Self(Uuid::parse_str(s)?))
    }
}

#[derive(Debug, Clone, PartialEq)]
pub enum ProgrammingLanguage {
    Rust,
    Python,
    TypeScript,
    JavaScript,
    Go,
}
```

#### 3. Repository Traits (Ports)

Domain defines contracts for persistence:

```rust
// ricecoder-domain/src/repositories.rs
#[async_trait]
pub trait ProjectRepository: Send + Sync {
    async fn save(&self, project: &Project) -> DomainResult<()>;
    async fn find_by_id(&self, id: &ProjectId) -> DomainResult<Option<Project>>;
    async fn find_all(&self) -> DomainResult<Vec<Project>>;
    async fn delete(&self, id: &ProjectId) -> DomainResult<()>;
}

#[async_trait]
pub trait SessionRepository: Send + Sync {
    async fn save(&self, session: &Session) -> DomainResult<()>;
    async fn find_by_id(&self, id: &SessionId) -> DomainResult<Option<Session>>;
    async fn find_active(&self) -> DomainResult<Vec<Session>>;
}
```

---

### Application Layer Abstractions

#### 1. Services

Orchestrate domain operations:

```rust
// ricecoder-application/src/services.rs
pub struct ProjectService {
    repository: Arc<dyn ProjectRepository>,
    event_bus: Arc<EventBus>,
}

impl ProjectService {
    pub async fn create_project(
        &self,
        name: String,
        language: ProgrammingLanguage,
        root_path: PathBuf,
    ) -> ApplicationResult<Project> {
        // 1. Create domain entity
        let project = Project::new(name, language, root_path)?;
        
        // 2. Persist via repository
        self.repository.save(&project).await?;
        
        // 3. Emit application event
        self.event_bus.publish(ApplicationEvent::ProjectCreated {
            id: project.id().clone(),
            name: project.name().to_string(),
        }).await?;
        
        Ok(project)
    }
}
```

#### 2. Use Cases

Encapsulate complete business workflows:

```rust
// ricecoder-workflows/src/execution.rs
pub struct ExecuteWorkflowUseCase {
    workflow_repository: Arc<dyn WorkflowRepository>,
    session_repository: Arc<dyn SessionRepository>,
    agent_coordinator: Arc<AgentCoordinator>,
}

impl ExecuteWorkflowUseCase {
    pub async fn execute(&self, workflow_id: WorkflowId) -> ApplicationResult<WorkflowResult> {
        // 1. Load workflow
        let workflow = self.workflow_repository.find_by_id(&workflow_id).await?
            .ok_or(ApplicationError::WorkflowNotFound)?;
        
        // 2. Create session
        let session = Session::new(workflow.provider(), workflow.model());
        self.session_repository.save(&session).await?;
        
        // 3. Execute steps via agent coordinator
        let result = self.agent_coordinator.execute_workflow(&workflow, &session).await?;
        
        // 4. Update workflow status
        workflow.mark_completed(result.clone());
        self.workflow_repository.save(&workflow).await?;
        
        Ok(result)
    }
}
```

---

### Infrastructure Layer Abstractions

#### 1. Repository Implementations

Concrete persistence implementations:

```rust
// ricecoder-persistence/src/project.rs
pub struct SqliteProjectRepository {
    pool: SqlitePool,
}

#[async_trait]
impl ProjectRepository for SqliteProjectRepository {
    async fn save(&self, project: &Project) -> DomainResult<()> {
        sqlx::query!(
            "INSERT OR REPLACE INTO projects (id, name, language, root_path, created_at) 
             VALUES (?, ?, ?, ?, ?)",
            project.id().to_string(),
            project.name(),
            project.language().to_string(),
            project.root_path().to_str(),
            project.created_at().timestamp()
        )
        .execute(&self.pool)
        .await?;
        
        Ok(())
    }
    
    async fn find_by_id(&self, id: &ProjectId) -> DomainResult<Option<Project>> {
        let row = sqlx::query!(
            "SELECT * FROM projects WHERE id = ?",
            id.to_string()
        )
        .fetch_optional(&self.pool)
        .await?;
        
        Ok(row.map(|r| self.map_row_to_project(r)))
    }
}
```

#### 2. External Service Adapters

Integrate with external APIs:

```rust
// ricecoder-providers/src/openai.rs
pub struct OpenAiProvider {
    client: reqwest::Client,
    api_key: String,
    base_url: String,
}

#[async_trait]
impl AiProviderChat for OpenAiProvider {
    async fn chat(&self, request: ChatRequest) -> ProviderResult<ChatResponse> {
        let response = self.client
            .post(format!("{}/v1/chat/completions", self.base_url))
            .header("Authorization", format!("Bearer {}", self.api_key))
            .json(&self.convert_request(request))
            .send()
            .await?;
        
        let openai_response: OpenAiChatResponse = response.json().await?;
        Ok(self.convert_response(openai_response))
    }
}
```

---

### Presentation Layer Abstractions

#### 1. Views

Render UI components:

```rust
// ricecoder-tui/src/components/mod.rs
pub trait Component: Send + Sync {
    fn id(&self) -> ComponentId;
    fn render(&self, frame: &mut Frame, area: Rect, model: &AppModel);
    fn update(&mut self, message: &AppMessage, model: &AppModel) -> bool;
}

pub struct StatusBar {
    id: ComponentId,
    session_service: Arc<dyn SessionService>,
}

impl Component for StatusBar {
    fn render(&self, frame: &mut Frame, area: Rect, model: &AppModel) {
        let session = self.session_service.get_current_session();
        let text = format!("Session: {} | Model: {}", session.id, session.model);
        frame.render_widget(Paragraph::new(text), area);
    }
}
```

#### 2. Controllers

Handle user input and dispatch to application layer:

```rust
// ricecoder-cli/src/commands/session.rs
pub struct SessionCommand {
    session_service: Arc<SessionService>,
}

impl SessionCommand {
    pub async fn create(&self, provider: String, model: String) -> CliResult<()> {
        // Delegate to application service
        let session = self.session_service.create_session(provider, model).await?;
        
        println!("Created session: {}", session.id());
        Ok(())
    }
    
    pub async fn list(&self) -> CliResult<()> {
        let sessions = self.session_service.list_active_sessions().await?;
        
        for session in sessions {
            println!("{} - {} ({})", session.id(), session.provider(), session.model());
        }
        Ok(())
    }
}
```

---

## ISP-Compliant Trait Design

RiceCoder follows the Interface Segregation Principle (ISP) by splitting large traits into focused, cohesive sub-traits. This allows clients to depend only on the methods they actually use.

### ISP Refactoring Pattern

**Problem**: Monolithic traits force clients to implement/depend on methods they don't need.

**Solution**: Split into focused traits with blanket implementation for backward compatibility.

---

### Example 1: Component Trait (7 Segregated Traits)

**Location**: `ricecoder-tui/src/components/traits.rs`

**Before (Monolithic)**:

```rust
// ❌ Violation: 51 methods in one trait!
pub trait Component: Send + Sync {
    fn id(&self) -> ComponentId;
    fn render(&self, frame: &mut Frame, area: Rect, model: &AppModel);
    fn bounds(&self) -> Rect;
    fn set_bounds(&mut self, bounds: Rect);
    fn update(&mut self, message: &AppMessage, model: &AppModel) -> bool;
    fn handle_focus(&mut self, direction: FocusDirection) -> FocusResult;
    fn is_focused(&self) -> bool;
    fn set_focused(&mut self, focused: bool);
    fn can_focus(&self) -> bool;
    fn tab_order(&self) -> Option<usize>;
    fn set_tab_order(&mut self, order: Option<usize>);
    fn is_visible(&self) -> bool;
    fn set_visible(&mut self, visible: bool);
    fn is_enabled(&self) -> bool;
    fn set_enabled(&mut self, enabled: bool);
    fn z_index(&self) -> i32;
    fn set_z_index(&mut self, z_index: i32);
    fn children(&self) -> Vec<&dyn Component>;
    fn children_mut(&mut self) -> Vec<&mut dyn Component>;
    fn find_child(&self, id: &ComponentId) -> Option<&dyn Component>;
    fn find_child_mut(&mut self, id: &ComponentId) -> Option<&mut dyn Component>;
    fn add_child(&mut self, child: Box<dyn Component>);
    fn remove_child(&mut self, id: &ComponentId) -> Option<Box<dyn Component>>;
    fn validate(&self) -> Result<(), String>;
    fn clone_box(&self) -> Box<dyn Component>;
    // ... many more methods
}
```

**After (ISP-Compliant Split)**:

```rust
/// Core rendering capability - every component must render
pub trait Renderable {
    fn id(&self) -> ComponentId;
    fn render(&self, frame: &mut Frame, area: Rect, model: &AppModel);
    fn bounds(&self) -> Rect;
    fn set_bounds(&mut self, bounds: Rect);
}

/// Interactive capability - components that handle user input
pub trait Interactive {
    fn update(&mut self, message: &AppMessage, model: &AppModel) -> bool;
    fn handle_focus(&mut self, direction: FocusDirection) -> FocusResult;
}

/// Focusable capability - components that can receive focus
pub trait Focusable {
    fn is_focused(&self) -> bool;
    fn set_focused(&mut self, focused: bool);
    fn can_focus(&self) -> bool;
    fn tab_order(&self) -> Option<usize>;
    fn set_tab_order(&mut self, order: Option<usize>);
}

/// Visibility capability - components that can be shown/hidden
pub trait Visible {
    fn is_visible(&self) -> bool;
    fn set_visible(&mut self, visible: bool);
    fn is_enabled(&self) -> bool;
    fn set_enabled(&mut self, enabled: bool);
}

/// Layering capability - components with z-index/depth
pub trait Layered {
    fn z_index(&self) -> i32;
    fn set_z_index(&mut self, z_index: i32);
}

/// Composite capability - components that can contain children
pub trait Composite {
    fn children(&self) -> Vec<&dyn Component>;
    fn children_mut(&mut self) -> Vec<&mut dyn Component>;
    fn find_child(&self, id: &ComponentId) -> Option<&dyn Component>;
    fn find_child_mut(&mut self, id: &ComponentId) -> Option<&mut dyn Component>;
    fn add_child(&mut self, child: Box<dyn Component>);
    fn remove_child(&mut self, id: &ComponentId) -> Option<Box<dyn Component>>;
}

/// Validatable capability - components that can validate their state
pub trait Validatable {
    fn validate(&self) -> Result<(), String>;
}

// Backward compatibility: blanket implementation
#[deprecated(since = "0.1.8", note = "Use segregated traits instead")]
pub trait Component: Renderable + Interactive + Focusable + Visible + Layered + Composite + Validatable {}

impl<T> Component for T
where
    T: Renderable + Interactive + Focusable + Visible + Layered + Composite + Validatable + Clone + Send + Sync + 'static
{}
```

**Benefits**:
- ✅ Simple components only implement `Renderable` (4 methods)
- ✅ Interactive components add `Interactive` (2 methods)
- ✅ Container components add `Composite` (6 methods)
- ✅ Backward compatibility via blanket impl

---

### Example 2: VCS Repository (3 Segregated Traits)

**Location**: `ricecoder-vcs/src/repository.rs`

**After (ISP-Compliant Split)**:

```rust
/// Read-only repository status queries
pub trait RepositoryQuery {
    fn get_status(&self) -> Result<RepositoryStatus>;
    fn get_current_branch(&self) -> Result<Branch>;
    fn get_branches(&self) -> Result<Vec<Branch>>;
    fn is_clean(&self) -> Result<bool>;
    fn count_uncommitted_changes(&self) -> Result<usize>;
    fn get_root_path(&self) -> Result<String>;
}

/// File inspection operations
pub trait RepositoryFileInspection {
    fn get_modified_files(&self) -> Result<Vec<ModifiedFile>>;
    fn get_file_diff(&self, file_path: &Path) -> Result<String>;
}

/// Write operations for repository changes
pub trait RepositoryMutation {
    fn stage_file(&self, file_path: &Path) -> Result<()>;
    fn unstage_file(&self, file_path: &Path) -> Result<()>;
    fn stage_all(&self) -> Result<()>;
    fn reset_all(&self) -> Result<()>;
}

// Backward compatibility
#[deprecated(since = "0.2.0", note = "Use RepositoryQuery, RepositoryFileInspection, or RepositoryMutation")]
pub trait Repository: RepositoryQuery + RepositoryFileInspection + RepositoryMutation {}

impl<T> Repository for T 
where T: RepositoryQuery + RepositoryFileInspection + RepositoryMutation {}
```

**Usage Example**:

```rust
// Read-only client (status display)
fn show_status<R: RepositoryQuery>(repo: &R) {
    let status = repo.get_status()?;
    println!("Branch: {}", status.current_branch.name);
}

// Write client (git operations)
fn stage_changes<R: RepositoryMutation>(repo: &R, path: &Path) {
    repo.stage_file(path)?;
}

// Full access (combines traits)
fn git_workflow<R: RepositoryQuery + RepositoryMutation>(repo: &R) {
    if !repo.is_clean()? {
        repo.stage_all()?;
    }
}
```

---

### Example 3: EnterpriseProvider (6 Segregated Traits)

**Location**: `ricecoder-industry/src/providers.rs`

**After (ISP-Compliant Split)**:

```rust
/// Core provider trait - Required by all providers
pub trait ProviderCore: Send + Sync {
    fn config(&self) -> &EnterpriseProviderConfig;
}

/// Provider monitoring - Observability and health tracking
pub trait ProviderMonitoring: ProviderCore {
    fn health(&self) -> ProviderHealth;
    fn metrics(&self) -> ProviderMetrics;
}

/// Provider connectivity - Health checks and connection testing
#[async_trait]
pub trait ProviderConnectivity: ProviderCore {
    async fn test_connectivity(&self) -> IndustryResult<bool>;
}

/// Provider execution - HTTP operations and request handling
#[async_trait]
pub trait ProviderExecution: ProviderCore {
    async fn make_request(
        &self,
        endpoint: &str,
        method: &str,
        body: Option<serde_json::Value>,
        headers: Option<HashMap<String, String>>,
    ) -> IndustryResult<serde_json::Value>;
}

/// Provider model registry - Model management and discovery
#[async_trait]
pub trait ProviderModelRegistry: ProviderCore {
    fn supports_model(&self, model: &str) -> bool;
    async fn get_available_models(&self) -> IndustryResult<Vec<String>>;
}

/// Provider rate limiting - Rate limit management and status
#[async_trait]
pub trait ProviderRateLimiting: ProviderCore {
    async fn get_rate_limit_status(&self) -> IndustryResult<RateLimitStatus>;
}

// Backward compatibility
#[deprecated(since = "0.2.0", note = "Use specific provider traits")]
pub trait EnterpriseProvider:
    ProviderCore
    + ProviderMonitoring
    + ProviderConnectivity
    + ProviderExecution
    + ProviderModelRegistry
    + ProviderRateLimiting
{}

impl<T> EnterpriseProvider for T 
where T: ProviderCore + ProviderMonitoring + ProviderConnectivity 
      + ProviderExecution + ProviderModelRegistry + ProviderRateLimiting
{}
```

**Benefits**:
- ✅ Monitoring tools only need `ProviderMonitoring`
- ✅ Health checkers only need `ProviderConnectivity`
- ✅ Request executors only need `ProviderExecution`
- ✅ Model browsers only need `ProviderModelRegistry`

---

### Example 4: FileRepository (3 Segregated Traits)

**Location**: `ricecoder-domain/src/ports/file.rs`

**After (ISP-Compliant Split)**:

```rust
/// Read-only file operations (5 methods)
#[async_trait]
pub trait FileReader: Send + Sync {
    async fn read(&self, path: &PathBuf) -> DomainResult<Vec<u8>>;
    async fn read_string(&self, path: &PathBuf) -> DomainResult<String>;
    async fn exists(&self, path: &PathBuf) -> DomainResult<bool>;
    async fn metadata(&self, path: &PathBuf) -> DomainResult<FileMetadata>;
    async fn list_directory(&self, path: &PathBuf) -> DomainResult<Vec<FileMetadata>>;
}

/// Write file operations (3 methods)
#[async_trait]
pub trait FileWriter: Send + Sync {
    async fn write(&self, path: &PathBuf, content: &[u8], create_backup: bool) -> DomainResult<WriteResult>;
    async fn write_string(&self, path: &PathBuf, content: &str, create_backup: bool) -> DomainResult<WriteResult>;
    async fn delete(&self, path: &PathBuf) -> DomainResult<()>;
}

/// File management operations (3 methods)
#[async_trait]
pub trait FileManager: Send + Sync {
    async fn create_directory(&self, path: &PathBuf) -> DomainResult<()>;
    async fn copy(&self, from: &PathBuf, to: &PathBuf) -> DomainResult<u64>;
    async fn rename(&self, from: &PathBuf, to: &PathBuf) -> DomainResult<()>;
}

/// Combined file repository (blanket impl)
pub trait FileRepository: FileReader + FileWriter + FileManager {}

impl<T: FileReader + FileWriter + FileManager> FileRepository for T {}
```

**Usage Example**:

```rust
// Read-only analysis tool
async fn analyze_file<R: FileReader>(repo: &R, path: &PathBuf) -> AnalysisResult {
    let content = repo.read_string(path).await?;
    analyze(content)
}

// Code generator (write-only)
async fn generate_code<W: FileWriter>(repo: &W, path: &PathBuf, code: &str) {
    repo.write_string(path, code, true).await?;
}

// File manager (operations only)
async fn organize_files<M: FileManager>(manager: &M, from: &PathBuf, to: &PathBuf) {
    manager.create_directory(to).await?;
    manager.copy(from, to).await?;
}
```

---

## Examples of Proper Layering

### Example 1: Project Creation Workflow

**Full stack implementation**:

```rust
// ============================================================================
// DOMAIN LAYER (ricecoder-domain)
// ============================================================================

// Entity
pub struct Project {
    id: ProjectId,
    name: String,
    language: ProgrammingLanguage,
    root_path: PathBuf,
}

impl Project {
    pub fn new(name: String, language: ProgrammingLanguage, root_path: PathBuf) -> DomainResult<Self> {
        Self::validate_name(&name)?;
        Self::validate_path(&root_path)?;
        
        Ok(Self {
            id: ProjectId::new(),
            name,
            language,
            root_path,
        })
    }
    
    fn validate_name(name: &str) -> DomainResult<()> {
        if name.is_empty() || name.len() > 100 {
            return Err(DomainError::InvalidProjectName);
        }
        Ok(())
    }
}

// Repository trait (port)
#[async_trait]
pub trait ProjectRepository: Send + Sync {
    async fn save(&self, project: &Project) -> DomainResult<()>;
    async fn find_by_id(&self, id: &ProjectId) -> DomainResult<Option<Project>>;
}

// ============================================================================
// APPLICATION LAYER (ricecoder-application)
// ============================================================================

pub struct ProjectService {
    repository: Arc<dyn ProjectRepository>,
    event_bus: Arc<EventBus>,
}

impl ProjectService {
    pub async fn create_project(
        &self,
        name: String,
        language: ProgrammingLanguage,
        root_path: PathBuf,
    ) -> ApplicationResult<ProjectId> {
        // 1. Create domain entity (business rules enforced)
        let project = Project::new(name, language, root_path)?;
        
        // 2. Persist via repository
        self.repository.save(&project).await?;
        
        // 3. Emit application event
        self.event_bus.publish(ApplicationEvent::ProjectCreated {
            id: project.id().clone(),
            name: project.name().to_string(),
        }).await?;
        
        Ok(project.id().clone())
    }
}

// ============================================================================
// INFRASTRUCTURE LAYER (ricecoder-persistence)
// ============================================================================

pub struct SqliteProjectRepository {
    pool: SqlitePool,
}

#[async_trait]
impl ProjectRepository for SqliteProjectRepository {
    async fn save(&self, project: &Project) -> DomainResult<()> {
        sqlx::query!(
            "INSERT OR REPLACE INTO projects (id, name, language, root_path) 
             VALUES (?, ?, ?, ?)",
            project.id().to_string(),
            project.name(),
            project.language().to_string(),
            project.root_path().to_str()
        )
        .execute(&self.pool)
        .await
        .map_err(|e| DomainError::PersistenceError(e.to_string()))?;
        
        Ok(())
    }
}

// ============================================================================
// PRESENTATION LAYER (ricecoder-cli)
// ============================================================================

pub struct ProjectCommand {
    project_service: Arc<ProjectService>,
}

impl ProjectCommand {
    pub async fn create(
        &self,
        name: String,
        language: String,
        path: PathBuf,
    ) -> CliResult<()> {
        // Parse and validate CLI input
        let lang = ProgrammingLanguage::from_string(&language)
            .ok_or(CliError::InvalidLanguage(language))?;
        
        // Delegate to application service
        let project_id = self.project_service
            .create_project(name.clone(), lang, path)
            .await?;
        
        // Display result to user
        println!("✅ Created project '{}' (ID: {})", name, project_id);
        Ok(())
    }
}
```

---

### Example 2: Session Management

```rust
// ============================================================================
// DOMAIN LAYER
// ============================================================================

pub struct Session {
    id: SessionId,
    provider: String,
    model: String,
    status: SessionStatus,
    created_at: DateTime<Utc>,
}

pub enum SessionStatus {
    Active,
    Paused,
    Ended,
}

impl Session {
    pub fn pause(&mut self) -> DomainResult<()> {
        match self.status {
            SessionStatus::Active => {
                self.status = SessionStatus::Paused;
                Ok(())
            },
            _ => Err(DomainError::InvalidSessionState),
        }
    }
}

#[async_trait]
pub trait SessionRepository: Send + Sync {
    async fn save(&self, session: &Session) -> DomainResult<()>;
    async fn find_active(&self) -> DomainResult<Vec<Session>>;
}

// ============================================================================
// APPLICATION LAYER
// ============================================================================

pub struct SessionService {
    repository: Arc<dyn SessionRepository>,
}

impl SessionService {
    pub async fn pause_session(&self, id: SessionId) -> ApplicationResult<()> {
        let mut session = self.repository.find_by_id(&id).await?
            .ok_or(ApplicationError::SessionNotFound)?;
        
        session.pause()?;
        self.repository.save(&session).await?;
        
        Ok(())
    }
}

// ============================================================================
// INFRASTRUCTURE LAYER
// ============================================================================

pub struct InMemorySessionRepository {
    sessions: RwLock<HashMap<SessionId, Session>>,
}

#[async_trait]
impl SessionRepository for InMemorySessionRepository {
    async fn save(&self, session: &Session) -> DomainResult<()> {
        self.sessions.write().await.insert(session.id().clone(), session.clone());
        Ok(())
    }
}

// ============================================================================
// PRESENTATION LAYER
// ============================================================================

pub struct SessionCommand {
    session_service: Arc<SessionService>,
}

impl SessionCommand {
    pub async fn pause(&self, id: String) -> CliResult<()> {
        let session_id = SessionId::from_string(&id)?;
        self.session_service.pause_session(session_id).await?;
        println!("⏸️  Session paused");
        Ok(())
    }
}
```

---

## Boundary Violations and Fixes

### Violation 1: Presentation Accessing Infrastructure Directly

**❌ Before**:

```rust
// ricecoder-cli/src/commands/file.rs
use ricecoder_files::FileSystemRepository; // ❌ Direct infrastructure access

pub struct FileCommand {
    fs: FileSystemRepository, // ❌ Presentation depends on Infrastructure
}

impl FileCommand {
    pub async fn read(&self, path: PathBuf) -> CliResult<String> {
        let content = self.fs.read(&path).await?; // ❌ Direct I/O
        Ok(String::from_utf8(content)?)
    }
}
```

**✅ After**:

```rust
// ricecoder-cli/src/commands/file.rs
use ricecoder_application::FileService; // ✅ Use Application layer

pub struct FileCommand {
    file_service: Arc<FileService>, // ✅ Presentation depends on Application
}

impl FileCommand {
    pub async fn read(&self, path: PathBuf) -> CliResult<String> {
        let content = self.file_service.read_file(&path).await?;
        Ok(content)
    }
}
```

---

### Violation 2: Domain Depending on Infrastructure

**❌ Before**:

```rust
// ricecoder-domain/src/entities.rs
use ricecoder_storage::Database; // ❌ Domain depends on Infrastructure

pub struct Project {
    db: Database, // ❌ Direct infrastructure dependency
}

impl Project {
    pub async fn save(&self) -> DomainResult<()> {
        self.db.execute("INSERT INTO projects...").await?; // ❌ I/O in domain
        Ok(())
    }
}
```

**✅ After**:

```rust
// ricecoder-domain/src/entities.rs
// ✅ No infrastructure imports

pub struct Project {
    id: ProjectId,
    name: String,
    // No database field
}

// Repository trait defined in domain
#[async_trait]
pub trait ProjectRepository: Send + Sync {
    async fn save(&self, project: &Project) -> DomainResult<()>;
}

// Infrastructure implements the trait
// ricecoder-persistence/src/project.rs
impl ProjectRepository for SqliteProjectRepository {
    async fn save(&self, project: &Project) -> DomainResult<()> {
        sqlx::query!("INSERT INTO projects...").execute(&self.pool).await?;
        Ok(())
    }
}
```

---

### Violation 3: Application Doing Presentation Logic

**❌ Before**:

```rust
// ricecoder-application/src/services.rs
pub struct ProjectService {
    repository: Arc<dyn ProjectRepository>,
}

impl ProjectService {
    pub async fn create_project(&self, name: String) -> ApplicationResult<()> {
        let project = Project::new(name)?;
        self.repository.save(&project).await?;
        
        println!("✅ Project created: {}", project.name()); // ❌ UI logic in application
        Ok(())
    }
}
```

**✅ After**:

```rust
// ricecoder-application/src/services.rs
pub struct ProjectService {
    repository: Arc<dyn ProjectRepository>,
}

impl ProjectService {
    pub async fn create_project(&self, name: String) -> ApplicationResult<Project> {
        let project = Project::new(name)?;
        self.repository.save(&project).await?;
        Ok(project) // ✅ Return data, let presentation handle display
    }
}

// ricecoder-cli/src/commands/project.rs
impl ProjectCommand {
    pub async fn create(&self, name: String) -> CliResult<()> {
        let project = self.project_service.create_project(name).await?;
        println!("✅ Project created: {}", project.name()); // ✅ UI in presentation
        Ok(())
    }
}
```

---

## Summary

### Key Takeaways

1. **Layer Isolation**: Each layer has specific responsibilities and boundaries
2. **Dependency Inversion**: High-level modules depend on abstractions, not implementations
3. **ISP Compliance**: Split large traits into focused, cohesive sub-traits (≤5-7 methods each)
4. **Domain Purity**: Domain layer has ZERO infrastructure dependencies
5. **Application Orchestration**: Application coordinates domain operations without business logic
6. **Infrastructure Adapters**: Infrastructure implements domain interfaces
7. **Presentation Delegation**: Presentation delegates to application, never to infrastructure

### Layer Dependency Flow

```
┌─────────────────┐
│  Presentation   │  → CLI commands, TUI components
└────────┬────────┘
         ↓ depends on
┌─────────────────┐
│   Application   │  → Services, use cases, workflows
└────────┬────────┘
         ↓ depends on
┌─────────────────┐
│     Domain      │  → Entities, value objects, repository traits
└─────────────────┘
         ↑ implemented by
┌─────────────────┐
│ Infrastructure  │  → Providers, storage, VCS, LSP
└─────────────────┘
```

### ISP Best Practices

1. **Split at ≤7 methods**: Traits with > 7 methods should be split
2. **Group by capability**: Split by what clients actually need
3. **Backward compatibility**: Use blanket implementations for deprecated monolithic traits
4. **Clear naming**: Trait names should describe their single responsibility
5. **Compose for full access**: Clients needing multiple capabilities use `T: Trait1 + Trait2`

### Validation Checklist

- [ ] Domain layer has no infrastructure imports
- [ ] Application services use repository traits, not concrete implementations
- [ ] Presentation delegates to application services
- [ ] Infrastructure implements domain-defined ports
- [ ] All traits have ≤7 methods (ISP compliance)
- [ ] Large traits are split with blanket implementations
- [ ] Error types flow from domain → application → presentation

---

## Related Documentation

- [Architecture Overview](Architecture-Overview.md) - Complete architecture documentation
- [DI Container Integration Guide](DI-Container-Integration-Guide.md) - Dependency injection setup
- [Service Integration Guide](Service-Integration-Guide.md) - Adding new services
- [Crate Index](../docs/architecture/Crate-Index.md) - Complete crate catalog by layer

---

**Last Updated**: December 25, 2025  
**Maintained By**: RiceCoder Architecture Team
