# Refactoring Engine Architecture

**Status**: ✅ Complete

**Last Updated**: December 5, 2025

---

## Overview

The Refactoring Engine follows a language-agnostic, configuration-driven architecture that enables safe, automated code refactoring with comprehensive impact analysis and rollback capabilities.

## Architecture Diagram

### LSP-First Provider Priority Chain

```
┌─────────────────────────────────────────────────────────────┐
│              Provider Registry & Selector                    │
│  - Query ricecoder-lsp for available LSP servers            │
│  - Load configured refactoring rules                        │
│  - Manage built-in language providers                       │
│  - Select provider based on priority chain                  │
└────────────────────────┬────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
    ┌────────┐      ┌──────────┐    ┌─────────┐
    │   LSP  │      │Configured│    │ Built-in│
    │Provider│      │ Provider │    │Provider │
    └────────┘      └──────────┘    └─────────┘
        │                │                │
        └────────────────┼────────────────┘
                         │
                         ▼
            ┌──────────────────────────┐
            │  Generic Text-Based      │
            │  Refactoring (Fallback)  │
            └──────────────────────────┘
```

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│         Language Configuration Loader                        │
│  - Load refactoring rules for detected language             │
│  - Load refactoring transformations                         │
│  - Fallback to generic refactoring if unconfigured          │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│              Storage Integration Layer                       │
│  - StorageManager for path resolution                       │
│  - PathResolver for cross-platform paths                    │
│  - Configuration hierarchy management                       │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│            Refactoring Manager (Language-Agnostic)          │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ Refactoring  │  │   Impact     │  │    Preview       │  │
│  │   Engine     │  │   Analyzer   │  │    Generator     │  │
│  │ (Generic)    │  │ (Generic)    │  │    (Generic)     │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ Language-    │  │   Rollback   │  │    Validation    │  │
│  │ Specific     │  │   Handler    │  │    Engine        │  │
│  │ Provider     │  │              │  │                  │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Refactoring Engine

The core engine that executes refactoring operations.

**Responsibilities:**
- Execute refactoring transformations
- Coordinate with other components
- Manage refactoring lifecycle
- Handle errors and recovery

**Key Methods:**
- `preview()` - Generate preview of changes
- `execute()` - Execute refactoring
- `analyze_impact()` - Analyze impact of changes
- `validate()` - Validate refactoring safety

### 2. Impact Analyzer

Analyzes the scope and risk of refactoring changes.

**Responsibilities:**
- Build dependency graph
- Identify affected files and symbols
- Calculate risk levels
- Estimate effort and complexity

**Key Methods:**
- `analyze()` - Analyze refactoring impact
- `build_dependency_graph()` - Build dependency graph
- `calculate_risk_level()` - Calculate risk level
- `estimate_effort()` - Estimate effort

### 3. Preview Generator

Generates previews of refactoring changes.

**Responsibilities:**
- Generate diffs of changes
- Support multiple diff formats
- Preserve line numbers and positions
- Format output for display

**Key Methods:**
- `generate()` - Generate preview
- `generate_unified_diff()` - Generate unified diff
- `generate_side_by_side_diff()` - Generate side-by-side diff

### 4. Safety Checker

Validates refactoring safety before execution.

**Responsibilities:**
- Validate refactoring before execution
- Check for breaking changes
- Verify code validity after refactoring
- Provide safety recommendations

**Key Methods:**
- `check()` - Check refactoring safety
- `validate_syntax()` - Validate code syntax
- `check_breaking_changes()` - Check for breaking changes

### 5. Rollback Handler

Manages backups and rollback operations.

**Responsibilities:**
- Create automatic backups
- Implement atomic operations
- Restore from backup
- Track backup metadata

**Key Methods:**
- `create_backup()` - Create backup
- `restore()` - Restore from backup
- `cleanup()` - Clean up backups

### 6. Configuration Manager

Manages language-specific refactoring rules.

**Responsibilities:**
- Load configurations from storage
- Manage configuration hierarchy
- Support hot-reload
- Validate configurations

**Key Methods:**
- `load_language_config()` - Load language configuration
- `get_provider()` - Get provider for language
- `reload()` - Reload configuration

### 7. Validation Engine

Validates refactoring results.

**Responsibilities:**
- Validate code syntax
- Validate semantic correctness
- Run automated tests
- Provide validation results

**Key Methods:**
- `validate()` - Validate refactoring
- `validate_syntax()` - Validate syntax
- `run_tests()` - Run tests

### 8. Pattern Store

Manages reusable refactoring patterns.

**Responsibilities:**
- Store patterns
- Retrieve patterns
- Support pattern customization
- Export/import patterns

**Key Methods:**
- `get_pattern()` - Get pattern by name
- `list_patterns()` - List all patterns
- `save_pattern()` - Save pattern
- `export_pattern()` - Export pattern

## Module Organization

```
ricecoder-refactoring/
├── src/
│   ├── lib.rs                    # Re-exports all public types
│   ├── types.rs                  # Core data structures
│   ├── engine.rs                 # Generic refactoring engine
│   ├── providers.rs              # Provider traits
│   ├── error.rs                  # Error types
│   ├── config/
│   │   ├── mod.rs               # Re-exports
│   │   ├── types.rs             # Configuration types
│   │   ├── loader.rs            # Configuration loading
│   │   └── manager.rs           # Configuration manager
│   ├── impact/
│   │   ├── mod.rs               # Re-exports
│   │   ├── analyzer.rs          # Impact analysis
│   │   └── graph.rs             # Dependency graph
│   ├── preview/
│   │   ├── mod.rs               # Re-exports
│   │   └── generator.rs         # Preview generation
│   ├── safety/
│   │   ├── mod.rs               # Re-exports
│   │   ├── checker.rs           # Safety validation
│   │   └── rollback.rs          # Rollback handler
│   ├── patterns/
│   │   ├── mod.rs               # Re-exports
│   │   ├── store.rs             # Pattern storage
│   │   └── validator.rs         # Pattern validation
│   ├── adapters/
│   │   ├── mod.rs               # Re-exports
│   │   ├── generic.rs           # Generic adapter
│   │   ├── rust.rs              # Rust adapter
│   │   ├── typescript.rs        # TypeScript adapter
│   │   └── python.rs            # Python adapter
│   └── validation/
│       ├── mod.rs               # Re-exports
│       └── engine.rs            # Validation engine
└── tests/
    ├── refactoring_engine_properties.rs
    ├── impact_analysis_properties.rs
    ├── safety_and_rollback_properties.rs
    ├── configuration_driven_properties.rs
    └── graceful_degradation_properties.rs
```

## Data Flow

### Refactoring Execution Flow

```
1. User creates Refactoring request
   ↓
2. ConfigManager loads language configuration
   ↓
3. ProviderRegistry selects appropriate provider
   ↓
4. ImpactAnalyzer analyzes impact
   ↓
5. SafetyChecker validates safety
   ↓
6. RollbackHandler creates backup
   ↓
7. RefactoringEngine executes transformation
   ↓
8. ValidationEngine validates result
   ↓
9. Return RefactoringResult
```

### Configuration Loading Flow

```
1. Request language configuration
   ↓
2. Try project-level config
   ↓
3. Try user-level config
   ↓
4. Try built-in config
   ↓
5. Fall back to generic refactoring
   ↓
6. Return configuration
```

## Provider Architecture

### LSP Provider Trait

The system uses LSP providers for external LSP server integration:

```rust
pub trait LspProvider: Send + Sync {
    fn is_available(&self) -> bool;
    fn perform_refactoring(...) -> Result<String>;
    fn validate_refactoring(...) -> Result<ValidationResult>;
    fn on_availability_changed(&self, callback: Box<dyn Fn(bool)>);
}
```

### Refactoring Provider Trait

The system uses pluggable providers for language-specific behavior:

```rust
pub trait RefactoringProvider: Send + Sync {
    fn analyze_refactoring(...) -> Result<RefactoringAnalysis>;
    fn apply_refactoring(...) -> Result<String>;
    fn validate_refactoring(...) -> Result<ValidationResult>;
}
```

### Provider Registry

```rust
pub struct ProviderRegistry {
    lsp_providers: Arc<LspProviderRegistry>,
    providers: HashMap<String, Arc<dyn RefactoringProvider>>,
    generic_provider: Arc<dyn RefactoringProvider>,  // Fallback
}

impl ProviderRegistry {
    pub fn get_provider(&self, language: &str) -> Arc<dyn RefactoringProvider> {
        // Priority 1: Check for LSP provider
        if self.lsp_providers.is_available(language) {
            // Use LSP provider
        }
        
        // Priority 2: Check for configured provider
        if let Some(provider) = self.providers.get(language) {
            return provider.clone();
        }
        
        // Priority 3: Fall back to generic provider
        self.generic_provider.clone()
    }
}
```

### LSP Provider Registry

```rust
pub struct LspProviderRegistry {
    providers: HashMap<String, Arc<dyn LspProvider>>,
}

impl LspProviderRegistry {
    pub fn register(&self, language: String, provider: Arc<dyn LspProvider>) -> Result<()>;
    pub fn get_provider(&self, language: &str) -> Option<Arc<dyn LspProvider>>;
    pub fn is_available(&self, language: &str) -> bool;
}
```

### Graceful Degradation

For unconfigured languages, the system falls back to generic text-based refactoring:

```rust
pub struct GenericRefactoringProvider {
    // Text-based pattern matching and transformation
}
```

### Hot Reload Support

The system supports hot reload of LSP server availability and configuration changes:

```rust
pub struct LspWatcher {
    registry: Arc<LspProviderRegistry>,
    check_interval: Duration,
}

impl LspWatcher {
    pub async fn start(&self) -> Result<()>;
    pub async fn stop(&self) -> Result<()>;
    pub async fn check_availability(&self) -> Result<()>;
    pub async fn check_configuration(&self) -> Result<()>;
}
```

## Configuration Hierarchy

Configurations follow a priority hierarchy:

```
Priority (highest to lowest):
1. Runtime overrides (CLI flags, API calls)
2. Project-level config (./.agent/refactoring/languages/*.yaml)
3. User-level config (~/.ricecoder/refactoring/languages/*.yaml)
4. Built-in config (ricecoder-storage/refactoring/languages/*.yaml)
5. Fallback (generic text-based refactoring)
```

## Storage Integration

The engine integrates with `ricecoder-storage` for:

- Configuration loading
- Path resolution
- Resource discovery
- Configuration hierarchy

## Error Handling

All operations return explicit error types:

```rust
#[derive(Debug, thiserror::Error)]
pub enum RefactoringError {
    #[error("Configuration error: {0}")]
    ConfigError(String),
    
    #[error("Analysis failed: {0}")]
    AnalysisFailed(String),
    
    #[error("Refactoring failed: {0}")]
    RefactoringFailed(String),
    
    // ... more error types
}
```

## Performance Characteristics

- Configuration loading: < 100ms
- Impact analysis: < 2s for typical projects
- Preview generation: < 1s
- Provider lookup: < 50ms

## Thread Safety

All components are thread-safe (`Send + Sync`) and can be used in concurrent contexts.

## See Also

- [Refactoring-Engine.md](./Refactoring-Engine.md) - Main refactoring guide
- [Refactoring-Configuration.md](./Refactoring-Configuration.md) - Configuration guide
- [Refactoring-Patterns.md](./Refactoring-Patterns.md) - Pattern guide
- [Refactoring-LSP-Integration.md](./Refactoring-LSP-Integration.md) - LSP integration guide

---

*Last updated: December 5, 2025*
