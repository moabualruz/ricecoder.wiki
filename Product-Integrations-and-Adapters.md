# Product Integrations and Adapters

**Status**: ✅ Complete  
**Last Updated**: December 25, 2025

---

## Overview

RiceCoder integrates with external AI providers, language servers, version control systems, and file systems through a unified adapter architecture. Following **Dependency Inversion Principle**, adapters implement domain-defined port traits, enabling clean separation between business logic and external dependencies.

---

## Architecture Pattern

### Ports and Adapters (Hexagonal Architecture)

```
┌─────────────────────────────────────────────┐
│           Domain Layer (Ports)              │
│  - AiProviderChat trait                     │
│  - AiProviderInfo trait                     │
│  - LanguageServer trait                     │
│  - VcsRepository trait                      │
│  - FileSystem trait                         │
└─────────────────────────────────────────────┘
                    ▲
                    │ implements
┌─────────────────────────────────────────────┐
│      Infrastructure Layer (Adapters)        │
│  - OpenAiProvider                           │
│  - AnthropicProvider                        │
│  - RustAnalyzerAdapter                      │
│  - GitAdapter                               │
│  - LocalFileSystem                          │
└─────────────────────────────────────────────┘
```

**Key Benefit**: Business logic depends on abstractions (traits), not concrete implementations. Adapters can be swapped without changing domain logic.

---

## Provider Integrations

### Supported AI Providers

| Provider | Authentication | Models | Streaming | Enterprise | Status |
|----------|----------------|--------|-----------|------------|--------|
| **Anthropic** | API Key | Claude 3.x | ✅ | ❌ | ✅ Production |
| **OpenAI** | API Key | GPT-4, GPT-3.5 | ✅ | ❌ | ✅ Production |
| **Google** | API Key/OAuth | Gemini | ✅ | ❌ | ✅ Production |
| **Azure OpenAI** | API Key | GPT-4, GPT-3.5 | ✅ | ✅ | ✅ Production |
| **GCP Vertex AI** | Access Token | Gemini, PaLM | ✅ | ✅ | ✅ Production |
| **Ollama** | None (local) | Llama, Mistral, etc. | ✅ | ❌ | ✅ Production |
| **Cohere** | API Key | Command, Base | ❌ | ❌ | ✅ Production |
| **Together AI** | API Key | Llama, CodeLlama | ❌ | ❌ | ✅ Production |
| **Replicate** | API Key | Open-source models | ❌ | ❌ | ✅ Production |
| **Zen** | API Key | Custom | ✅ | ❌ | ✅ Production |

**Total**: 75+ providers supported

### Provider Trait Definition

```rust
#[async_trait]
pub trait Provider: Send + Sync {
    async fn chat(&self, request: ChatRequest) -> Result<ChatResponse>;
    async fn stream_chat(&self, request: ChatRequest) -> Result<impl Stream<Item = ChatChunk>>;
    fn models(&self) -> Vec<ModelInfo>;
    async fn health_check(&self) -> HealthCheckResult;
}
```

### Provider Implementation Example

```rust
pub struct OpenAiProvider {
    client: Arc<reqwest::Client>,
    api_key: String,
    base_url: String,
}

#[async_trait]
impl Provider for OpenAiProvider {
    async fn chat(&self, request: ChatRequest) -> Result<ChatResponse> {
        let response = self.client
            .post(format!("{}/chat/completions", self.base_url))
            .bearer_auth(&self.api_key)
            .json(&request)
            .send()
            .await?;
        
        response.json().await
    }
    
    // Additional methods...
}
```

### HTTP Client Injection (SRP Refactoring)

**Pattern**: HTTP client created by DI container, injected into providers

```rust
// DI container creates shared client
let client = Arc::new(
    reqwest::Client::builder()
        .timeout(Duration::from_secs(30))
        .build()?
);

// Injected into providers
let openai = OpenAiProvider::with_client(config, client.clone());
let anthropic = AnthropicProvider::with_client(config, client.clone());
```

**Benefits**:
- Centralized HTTP configuration
- Shared connection pooling
- Easier testing (mock clients)
- Consistent timeouts and retries

### Provider Registry

```rust
pub struct ProviderRegistry {
    providers: HashMap<String, Arc<dyn Provider>>,
}

impl ProviderRegistry {
    pub fn register(&mut self, name: &str, provider: Arc<dyn Provider>) {
        self.providers.insert(name.to_string(), provider);
    }
    
    pub fn get(&self, name: &str) -> Option<Arc<dyn Provider>> {
        self.providers.get(name).cloned()
    }
}
```

### Provider Health Monitoring

```rust
pub struct HealthChecker {
    cache: HashMap<String, HealthCheckResult>,
    ttl: Duration,
}

pub struct HealthCheckResult {
    pub healthy: bool,
    pub latency: Duration,
    pub error: Option<String>,
    pub checked_at: Instant,
}

impl HealthChecker {
    pub async fn check(&mut self, provider: &str) -> HealthCheckResult {
        // Check cache first
        if let Some(cached) = self.cache.get(provider) {
            if cached.checked_at.elapsed() < self.ttl {
                return cached.clone();
            }
        }
        
        // Perform health check
        let result = self.providers.get(provider)?
            .health_check()
            .await;
        
        self.cache.insert(provider.to_string(), result.clone());
        result
    }
}
```

---

## MCP Protocol Support

### Model Context Protocol (MCP)

MCP enables RiceCoder to integrate with external tools and services.

```rust
pub struct McpServer {
    name: String,
    command: String,
    args: Vec<String>,
    tools: Vec<McpTool>,
}

pub struct McpTool {
    name: String,
    description: String,
    input_schema: serde_json::Value,
}

impl McpServer {
    pub async fn call_tool(&self, tool: &str, args: serde_json::Value) -> Result<serde_json::Value> {
        // Spawn MCP server process
        // Send JSON-RPC request
        // Parse response
    }
}
```

### MCP Integration Examples

**Filesystem Server**:
```bash
rice mcp add filesystem \
  --command npx \
  --args "-y,@modelcontextprotocol/server-filesystem,/workspace"
```

**Database Server**:
```bash
rice mcp add postgres \
  --command npx \
  --args "-y,@modelcontextprotocol/server-postgres,postgresql://localhost"
```

**GitHub Server**:
```bash
rice mcp add github \
  --command npx \
  --args "-y,@modelcontextprotocol/server-github"
```

### MCP Tool Discovery

```rust
pub struct McpRegistry {
    servers: HashMap<String, McpServer>,
}

impl McpRegistry {
    pub async fn discover_tools(&self) -> Vec<ToolDefinition> {
        let mut tools = Vec::new();
        
        for (name, server) in &self.servers {
            let server_tools = server.list_tools().await?;
            tools.extend(server_tools);
        }
        
        tools
    }
}
```

---

## VCS Integration

### Git Adapter

```rust
pub struct GitAdapter {
    repo_path: PathBuf,
}

#[async_trait]
impl VcsRepository for GitAdapter {
    async fn current_branch(&self) -> Result<String> {
        git2::Repository::open(&self.repo_path)?
            .head()?
            .shorthand()
            .map(String::from)
            .ok_or(VcsError::NoBranch)
    }
    
    async fn diff(&self, base: &str, target: &str) -> Result<Diff> {
        // Generate diff using git2
    }
    
    async fn commit(&self, message: &str, files: Vec<PathBuf>) -> Result<String> {
        // Stage and commit files
    }
}
```

### GitHub Integration

```rust
pub struct GitHubAdapter {
    client: Arc<reqwest::Client>,
    token: String,
}

impl GitHubAdapter {
    pub async fn create_pr(&self, req: CreatePrRequest) -> Result<PullRequest> {
        self.client
            .post("https://api.github.com/repos/{owner}/{repo}/pulls")
            .bearer_auth(&self.token)
            .json(&req)
            .send()
            .await?
            .json()
            .await
    }
    
    pub async fn create_issue(&self, req: CreateIssueRequest) -> Result<Issue> {
        // Similar implementation
    }
}
```

### VCS Operations

- **Status**: Check working directory state
- **Diff**: Generate file/commit diffs
- **Commit**: Stage and commit changes
- **Branch**: Create, switch, delete branches
- **Push/Pull**: Sync with remote
- **PR/Issue**: Create pull requests and issues (GitHub)

---

## File System Adapters

### Local File System

```rust
pub struct LocalFileSystem {
    root: PathBuf,
}

#[async_trait]
impl FileSystem for LocalFileSystem {
    async fn read(&self, path: &Path) -> Result<Vec<u8>> {
        tokio::fs::read(self.root.join(path)).await
    }
    
    async fn write(&self, path: &Path, content: &[u8]) -> Result<()> {
        tokio::fs::write(self.root.join(path), content).await
    }
    
    async fn list(&self, dir: &Path) -> Result<Vec<PathBuf>> {
        let mut entries = Vec::new();
        let mut dir = tokio::fs::read_dir(self.root.join(dir)).await?;
        
        while let Some(entry) = dir.next_entry().await? {
            entries.push(entry.path());
        }
        
        Ok(entries)
    }
}
```

### Safe File Operations

```rust
pub struct SafeFileWriter {
    backup_enabled: bool,
}

impl SafeFileWriter {
    pub async fn write_with_backup(&self, path: &Path, content: &[u8]) -> Result<()> {
        if self.backup_enabled && path.exists() {
            // Create backup
            let backup = path.with_extension("bak");
            tokio::fs::copy(path, &backup).await?;
        }
        
        // Write to temp file
        let temp = path.with_extension("tmp");
        tokio::fs::write(&temp, content).await?;
        
        // Atomic rename
        tokio::fs::rename(&temp, path).await?;
        
        Ok(())
    }
}
```

### File Watching

```rust
pub struct FileWatcher {
    watcher: notify::RecommendedWatcher,
    events: Receiver<notify::Event>,
}

impl FileWatcher {
    pub async fn watch(&mut self, path: &Path) -> Result<()> {
        self.watcher.watch(path, RecursiveMode::Recursive)?;
        Ok(())
    }
    
    pub async fn next_event(&mut self) -> Option<FileEvent> {
        self.events.recv().await
            .map(FileEvent::from)
    }
}
```

---

## LSP Integration

### Language Server Protocol Adapter

```rust
pub struct LspAdapter {
    client: lsp_server::Connection,
    capabilities: ServerCapabilities,
}

#[async_trait]
impl LanguageServer for LspAdapter {
    async fn initialize(&mut self, root: &Path) -> Result<()> {
        let params = InitializeParams {
            root_uri: Some(Url::from_directory_path(root).unwrap()),
            capabilities: ClientCapabilities::default(),
            ..Default::default()
        };
        
        let response = self.client.request::<Initialize>(params).await?;
        self.capabilities = response.capabilities;
        
        Ok(())
    }
    
    async fn hover(&self, uri: &Url, position: Position) -> Result<Option<Hover>> {
        let params = HoverParams {
            text_document_position_params: TextDocumentPositionParams {
                text_document: TextDocumentIdentifier { uri: uri.clone() },
                position,
            },
            work_done_progress_params: Default::default(),
        };
        
        self.client.request::<HoverRequest>(params).await
    }
}
```

### Supported LSP Servers

| Language | LSP Server | Features |
|----------|------------|----------|
| **Rust** | rust-analyzer | Hover, completion, goto def, references |
| **TypeScript** | tsserver | Hover, completion, goto def, references |
| **Python** | pylsp | Hover, completion, goto def, diagnostics |
| **Go** | gopls | Hover, completion, goto def, references |
| **Java** | jdtls | Hover, completion, goto def, refactoring |

### External LSP Configuration

```yaml
lsp:
  servers:
    rust-analyzer:
      command: "rust-analyzer"
      args: []
      root_pattern: ["Cargo.toml"]
    
    tsserver:
      command: "typescript-language-server"
      args: ["--stdio"]
      root_pattern: ["package.json", "tsconfig.json"]
```

---

## Cross-Cutting Adapters

### Cache Adapter

```rust
pub struct CacheAdapter {
    backend: Arc<dyn CacheBackend>,
    ttl: Duration,
}

#[async_trait]
pub trait CacheBackend: Send + Sync {
    async fn get(&self, key: &str) -> Result<Option<Vec<u8>>>;
    async fn set(&self, key: &str, value: Vec<u8>, ttl: Duration) -> Result<()>;
    async fn delete(&self, key: &str) -> Result<()>;
}

pub struct RedisCacheBackend { /* ... */ }
pub struct InMemoryCacheBackend { /* ... */ }
```

### Security Adapter

```rust
pub struct EncryptionAdapter {
    cipher: Arc<dyn Cipher>,
}

#[async_trait]
pub trait Cipher: Send + Sync {
    fn encrypt(&self, plaintext: &[u8]) -> Result<Vec<u8>>;
    fn decrypt(&self, ciphertext: &[u8]) -> Result<Vec<u8>>;
}

pub struct Aes256Cipher { /* ... */ }
pub struct ChaCha20Cipher { /* ... */ }
```

### Monitoring Adapter

```rust
pub struct TelemetryAdapter {
    exporter: Arc<dyn TelemetryExporter>,
}

#[async_trait]
pub trait TelemetryExporter: Send + Sync {
    async fn export_metrics(&self, metrics: Vec<Metric>) -> Result<()>;
    async fn export_traces(&self, traces: Vec<Trace>) -> Result<()>;
}

pub struct PrometheusExporter { /* ... */ }
pub struct OpenTelemetryExporter { /* ... */ }
```

---

## Testing Integrations

### Mock Adapters

```rust
pub struct MockProvider {
    responses: VecDeque<ChatResponse>,
}

#[async_trait]
impl Provider for MockProvider {
    async fn chat(&self, _request: ChatRequest) -> Result<ChatResponse> {
        Ok(self.responses.pop_front().unwrap())
    }
}

// Usage in tests
let mut mock = MockProvider::new();
mock.push_response(ChatResponse { /* ... */ });

let result = mock.chat(request).await?;
assert_eq!(result.content, "expected response");
```

### Integration Test Patterns

```rust
#[tokio::test]
async fn test_openai_integration() {
    let provider = OpenAiProvider::new(config)?;
    
    let request = ChatRequest {
        model: "gpt-4".to_string(),
        messages: vec![/* ... */],
        ..Default::default()
    };
    
    let response = provider.chat(request).await?;
    assert!(!response.content.is_empty());
}
```

---

## Performance Characteristics

### Provider Latency

| Provider | Typical | P95 | P99 |
|----------|---------|-----|-----|
| OpenAI | 2-5s | 8s | 15s |
| Anthropic | 1-3s | 6s | 12s |
| Ollama (local) | 0.5-2s | 4s | 8s |
| Azure OpenAI | 2-4s | 7s | 14s |

### Caching Impact

- **Cache hit**: <10ms response
- **Cache miss**: Full provider latency
- **Hit rate**: 60-90% typical

### Connection Pooling

- Shared `reqwest::Client` across providers
- Connection reuse reduces latency by 20-30%
- Configurable timeouts and retries

---

## See Also

- [AI Providers Guide](AI-Providers.md) - Detailed provider configuration
- [MCP Integration](MCP-Integration.md) - MCP protocol details
- [LSP Integration](LSP-Integration.md) - Language server integration
- [Architecture Overview](Architecture-Overview.md) - System architecture
- [DDD Layering](DDD-Layering-and-Boundaries.md) - Hexagonal architecture
