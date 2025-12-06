# Enhanced Tools

**Status**: ✅ Complete

**Phase**: Phase 5 Foundation

**Last Updated**: December 6, 2025

---

## Overview

Enhanced Tools provides a comprehensive set of utilities for agents to interact with the web, apply code patches, manage task lists, and search information. These tools follow a hybrid architecture where built-in implementations provide default functionality, while optional MCP servers can override or extend behavior for advanced use cases.

The tools are designed to be zero-configuration out-of-the-box while supporting advanced customization through MCP servers and configuration files.

## Key Features

- **Webfetch Tool** - Fetch and process web content from URLs with automatic truncation and timeout handling
- **Patch Tool** - Apply unified diff patches to files safely with conflict detection
- **Todo Tools** - Create, read, and update task lists with persistent storage
- **Web Search Tool** - Search the web using free APIs or local search engines
- **Hybrid Architecture** - Built-in implementations with optional MCP server overrides
- **Graceful Fallback** - Works without configuration; advanced features available with MCP servers
- **Error Handling** - Comprehensive error reporting with actionable suggestions

---

## Installation

Enhanced Tools are included with RiceCoder. No additional installation is required.

```bash
# Verify installation
rice tools list
```

---

## Webfetch Tool

### Overview

The webfetch tool fetches and processes web content from URLs. It automatically handles timeouts, truncates large content, and provides detailed error reporting.

### Basic Usage

```bash
# Fetch content from a URL
rice webfetch https://example.com

# Fetch with size limit
rice webfetch https://example.com --max-size 100000
```

### Features

- **URL Validation** - Validates URLs and prevents SSRF attacks
- **Timeout Handling** - 10-second timeout for all operations
- **Content Truncation** - Automatically truncates content >50KB with indicator
- **Error Reporting** - Detailed error messages with suggestions
- **MCP Integration** - Optional MCP server override for custom implementations

### Configuration

Configure webfetch behavior in `.ricecoder/tools.yaml`:

```yaml
tools:
  webfetch:
    timeout_ms: 10000
    max_size_bytes: 51200
    follow_redirects: true
    max_redirects: 5
```

### Examples

#### Fetch a web page

```bash
rice webfetch https://www.rust-lang.org
```

**Output**:
```
Content: [HTML content truncated at 50KB]
Metadata:
  - Size: 51200 bytes
  - Truncated: true
  - Duration: 245ms
  - Provider: builtin
```

#### Fetch with MCP server

If you have a custom webfetch MCP server configured:

```bash
rice webfetch https://api.example.com/data
```

**Output**:
```
Content: [Custom MCP response]
Metadata:
  - Size: 12345 bytes
  - Truncated: false
  - Duration: 156ms
  - Provider: mcp
```

### Error Handling

**Invalid URL**:
```
Error: INVALID_URL
Message: URL must use http or https scheme
Suggestion: Use a valid URL starting with http:// or https://
```

**Timeout**:
```
Error: TIMEOUT
Message: Request exceeded 10 second timeout
Suggestion: Try a different URL or increase timeout in configuration
```

**Network Error**:
```
Error: NETWORK_ERROR
Message: Failed to connect to host
Details: Connection refused
Suggestion: Check your internet connection and URL
```

### Troubleshooting

**Q: Content is truncated**
A: Content larger than 50KB is automatically truncated. Configure `max_size_bytes` in `.ricecoder/tools.yaml` to change the limit.

**Q: Requests are timing out**
A: The default timeout is 10 seconds. Configure `timeout_ms` in `.ricecoder/tools.yaml` to increase it.

**Q: Getting SSRF prevention errors**
A: Webfetch prevents fetching from private IP addresses and localhost for security. Use a public URL or configure an MCP server for custom behavior.

---

## Patch Tool

### Overview

The patch tool applies unified diff patches to files safely. It detects conflicts, reports failed hunks, and preserves files on failure.

### Basic Usage

```bash
# Apply a patch
rice patch src/main.rs < changes.patch

# Apply with conflict detection
rice patch src/main.rs --strict < changes.patch
```

### Features

- **Unified Diff Support** - Parses standard unified diff format
- **Conflict Detection** - Identifies and reports conflicting hunks
- **Atomic Application** - All-or-nothing per hunk
- **File Preservation** - Original file unchanged on failure
- **Detailed Reporting** - Line numbers and context for failed hunks
- **MCP Integration** - Optional MCP server override for custom implementations

### Configuration

Configure patch behavior in `.ricecoder/tools.yaml`:

```yaml
tools:
  patch:
    timeout_ms: 1000
    strict_mode: false
    preserve_permissions: true
```

### Examples

#### Apply a simple patch

**File: src/main.rs**
```rust
fn main() {
    println!("Hello, world!");
}
```

**Patch: changes.patch**
```diff
--- src/main.rs
+++ src/main.rs
@@ -1,3 +1,3 @@
 fn main() {
-    println!("Hello, world!");
+    println!("Hello, RiceCoder!");
 }
```

**Command**:
```bash
rice patch src/main.rs < changes.patch
```

**Output**:
```
Patch applied successfully
Applied hunks: 1
Failed hunks: 0
Duration: 45ms
```

#### Detect conflicts

**Patch with conflicts**:
```diff
--- src/main.rs
+++ src/main.rs
@@ -1,3 +1,3 @@
 fn main() {
-    println!("Hello, world!");
+    println!("Hello, RiceCoder!");
 }
@@ -10,3 +10,3 @@
 fn helper() {
-    println!("Helper");
+    println!("Helper function");
 }
```

**Command**:
```bash
rice patch src/main.rs --strict < changes.patch
```

**Output**:
```
Patch application failed
Applied hunks: 1
Failed hunks: 1
Failed hunk details:
  - Hunk 2: Line 10 - Context mismatch
    Expected: "fn helper() {"
    Found: "fn other_fn() {"
Suggestion: Review the file and reapply the patch manually
```

### Error Handling

**Invalid Patch Format**:
```
Error: INVALID_PATCH
Message: Patch format is invalid
Details: Line 5: Invalid hunk header
Suggestion: Ensure patch is in unified diff format
```

**File Not Found**:
```
Error: FILE_NOT_FOUND
Message: Target file does not exist
Details: src/main.rs
Suggestion: Check the file path and try again
```

**Conflict Detected**:
```
Error: CONFLICT_DETECTED
Message: Patch could not be applied due to conflicting content
Details: Failed hunks: 2, 5, 7
Suggestion: Review the file changes and reapply the patch manually
```

### Troubleshooting

**Q: Patch fails with "Context mismatch"**
A: The file content doesn't match the patch context. Ensure the file hasn't been modified since the patch was created.

**Q: Getting "Permission denied" errors**
A: Ensure you have write permissions to the target file and directory.

**Q: Patch is slow**
A: Large patches may take longer. Configure `timeout_ms` in `.ricecoder/tools.yaml` if needed.

---

## Todo Tools

### Overview

Todo tools manage task lists with persistent storage. Create, read, and update todos across sessions.

### Basic Usage

```bash
# Create todos
rice todowrite --title "Task 1" --description "Do something"

# Read todos
rice todoread

# Read with filter
rice todoread --status pending
```

### Features

- **Persistent Storage** - Todos persist across sessions
- **Filtering** - Filter by status or priority
- **Structured Format** - Todos with title, description, status, priority
- **Immediate Persistence** - Changes saved immediately
- **MCP Integration** - Optional MCP server override for custom implementations

### Configuration

Configure todo storage in `.ricecoder/tools.yaml`:

```yaml
tools:
  todo:
    storage_path: ~/.ricecoder/todos.json
    timeout_ms: 500
```

### Examples

#### Create a todo

```bash
rice todowrite \
  --title "Implement webfetch" \
  --description "Add webfetch tool to ricecoder" \
  --status pending \
  --priority high
```

**Output**:
```
Todo created successfully
ID: 1
Title: Implement webfetch
Status: pending
Priority: high
```

#### Read all todos

```bash
rice todoread
```

**Output**:
```
Todos (3 total):
1. [pending] Implement webfetch (high)
   Description: Add webfetch tool to ricecoder
2. [completed] Write tests (high)
   Description: Write unit and property tests
3. [pending] Update documentation (medium)
   Description: Update wiki with examples
```

#### Read with filter

```bash
rice todoread --status pending
```

**Output**:
```
Pending todos (2 total):
1. [pending] Implement webfetch (high)
   Description: Add webfetch tool to ricecoder
3. [pending] Update documentation (medium)
   Description: Update wiki with examples
```

#### Update a todo

```bash
rice todowrite \
  --id 1 \
  --status completed
```

**Output**:
```
Todo updated successfully
ID: 1
Title: Implement webfetch
Status: completed
Priority: high
```

### Error Handling

**Storage Error**:
```
Error: STORAGE_ERROR
Message: Failed to read todos from storage
Details: Permission denied
Suggestion: Check file permissions at ~/.ricecoder/todos.json
```

**Invalid Todo**:
```
Error: INVALID_TODO
Message: Todo is missing required fields
Details: Missing field: title
Suggestion: Provide a title for the todo
```

### Troubleshooting

**Q: Todos not persisting**
A: Check that `~/.ricecoder/todos.json` exists and is writable. Configure `storage_path` in `.ricecoder/tools.yaml` if needed.

**Q: Getting "Permission denied" errors**
A: Ensure you have write permissions to the storage directory.

**Q: Todos are slow to load**
A: Large todo lists may take longer. Consider archiving completed todos.

---

## Web Search Tool

### Overview

The web search tool searches the web using free APIs or local search engines. Results are ranked by relevance and support pagination.

### Basic Usage

```bash
# Search the web
rice websearch "rust programming"

# Search with limit
rice websearch "rust programming" --limit 10

# Search with pagination
rice websearch "rust programming" --limit 10 --offset 20
```

### Features

- **Free Search** - Uses free, rate-limit-free APIs by default (no authentication)
- **Relevance Ranking** - Results ranked by relevance
- **Pagination** - Support for limit and offset
- **Timeout Handling** - 10-second timeout for all operations
- **Query Validation** - Prevents injection attacks
- **MCP Integration** - Optional MCP server for local search engines (Meilisearch, Typesense)

### Configuration

Configure web search in `.ricecoder/tools.yaml`:

```yaml
tools:
  websearch:
    timeout_ms: 10000
    default_limit: 10
    max_limit: 100
    use_mcp: false
```

### Examples

#### Basic search

```bash
rice websearch "rust programming"
```

**Output**:
```
Search results (1-10 of 1,234):
1. The Rust Programming Language
   URL: https://www.rust-lang.org/
   Snippet: The Rust Programming Language is a systems programming language...
   Rank: 1

2. Rust by Example
   URL: https://doc.rust-lang.org/rust-by-example/
   Snippet: Rust by Example is a collection of runnable examples...
   Rank: 2

3. The Rustonomicon
   URL: https://doc.rust-lang.org/nomicon/
   Snippet: The Rustonomicon is the dark arts of advanced and unsafe Rust...
   Rank: 3
```

#### Search with pagination

```bash
rice websearch "rust programming" --limit 5 --offset 10
```

**Output**:
```
Search results (11-15 of 1,234):
11. Rust Design Patterns
    URL: https://rust-lang.github.io/api-guidelines/
    Snippet: Rust API Guidelines...
    Rank: 11

12. Rust Book
    URL: https://doc.rust-lang.org/book/
    Snippet: The Rust Programming Language book...
    Rank: 12

[... more results ...]
```

#### Search with MCP server

If you have a local search engine configured via MCP:

```bash
rice websearch "rust programming" --use-mcp
```

**Output**:
```
Search results (1-10 of 5,432):
[Results from local search engine]
Duration: 234ms
Provider: mcp
```

### Error Handling

**Invalid Query**:
```
Error: INVALID_QUERY
Message: Search query contains invalid characters
Details: Query contains SQL injection attempt
Suggestion: Use a simple search query without special characters
```

**Timeout**:
```
Error: TIMEOUT
Message: Search exceeded 10 second timeout
Suggestion: Try a simpler query or increase timeout in configuration
```

**Service Unavailable**:
```
Error: SERVICE_UNAVAILABLE
Message: Search service is temporarily unavailable
Suggestion: Try again in a few moments
```

### Troubleshooting

**Q: Getting "rate limited" errors**
A: The free search API has rate limits. Wait a few moments and try again, or configure an MCP server for unlimited local search.

**Q: Search results are not relevant**
A: Try a more specific search query. Results are ranked by relevance from the search engine.

**Q: Search is slow**
A: The default timeout is 10 seconds. Configure `timeout_ms` in `.ricecoder/tools.yaml` to increase it.

---

## MCP Integration

### Overview

Enhanced Tools support optional MCP (Model Context Protocol) servers for advanced customization. MCP servers can override or extend built-in tool behavior.

### Supported MCP Servers

- **Webfetch MCP** - Custom webfetch implementations
- **Patch MCP** - Custom patch implementations
- **Todo MCP** - Custom todo storage backends
- **Search MCP** - Local search engines (Meilisearch, Typesense)

### Configuration

Configure MCP servers in `.ricecoder/mcp.json`:

```json
{
  "mcpServers": {
    "webfetch-custom": {
      "command": "python",
      "args": ["./mcp_servers/webfetch.py"],
      "disabled": false
    },
    "search-meilisearch": {
      "command": "python",
      "args": ["./mcp_servers/meilisearch.py"],
      "disabled": false
    }
  }
}
```

### Provider Priority

Tools use this provider priority chain:

1. **MCP Server** (if configured and available)
2. **Built-in Implementation** (fallback)
3. **Error** (if both unavailable)

### Hot Reload

MCP server availability is checked periodically (every 5 seconds). If an MCP server becomes available or unavailable, tools automatically switch providers without restart.

### Examples

#### Configure custom webfetch

Create `mcp_servers/webfetch.py`:

```python
#!/usr/bin/env python3
import json
import sys

def handle_webfetch(url, max_size=None):
    # Custom webfetch implementation
    # Fetch from URL with custom logic
    return {
        "content": "...",
        "metadata": {
            "size": 1234,
            "truncated": False,
            "provider": "mcp"
        }
    }

# Read request from stdin
request = json.loads(sys.stdin.read())
result = handle_webfetch(request["url"], request.get("max_size"))
print(json.dumps(result))
```

Configure in `.ricecoder/mcp.json`:

```json
{
  "mcpServers": {
    "webfetch-custom": {
      "command": "python",
      "args": ["./mcp_servers/webfetch.py"],
      "disabled": false
    }
  }
}
```

#### Configure local search

Create `mcp_servers/meilisearch.py`:

```python
#!/usr/bin/env python3
import json
import sys
from meilisearch import Client

client = Client("http://localhost:7700")

def handle_search(query, limit=10, offset=0):
    # Search using Meilisearch
    results = client.index("documents").search(query, {
        "limit": limit,
        "offset": offset
    })
    return {
        "results": results["hits"],
        "total_count": results["estimatedTotalHits"],
        "provider": "mcp"
    }

# Read request from stdin
request = json.loads(sys.stdin.read())
result = handle_search(request["query"], request.get("limit", 10), request.get("offset", 0))
print(json.dumps(result))
```

Configure in `.ricecoder/mcp.json`:

```json
{
  "mcpServers": {
    "search-meilisearch": {
      "command": "python",
      "args": ["./mcp_servers/meilisearch.py"],
      "disabled": false
    }
  }
}
```

### Troubleshooting

**Q: MCP server not being used**
A: Check that the MCP server is configured in `.ricecoder/mcp.json` and not disabled. Verify the server is running and responding.

**Q: Getting "MCP server failed" errors**
A: Check the MCP server logs for errors. Ensure the server is properly configured and has all required dependencies.

**Q: MCP server changes not taking effect**
A: MCP availability is checked every 5 seconds. Wait a moment and try again, or restart RiceCoder.

---

## Performance

### Benchmarks

| Tool | Operation | Time | Provider |
|------|-----------|------|----------|
| Webfetch | Fetch 10KB | 150ms | builtin |
| Webfetch | Fetch 50KB | 245ms | builtin |
| Patch | Apply 10 hunks | 45ms | builtin |
| Patch | Apply 100 hunks | 350ms | builtin |
| Todo | Create todo | 5ms | builtin |
| Todo | Read 100 todos | 25ms | builtin |
| Search | Search query | 500ms | builtin |
| Search | Search with MCP | 200ms | mcp |

### Optimization Tips

- **Webfetch**: Use `--max-size` to limit content size
- **Patch**: Apply patches in batches for better performance
- **Todo**: Archive completed todos to improve read performance
- **Search**: Use MCP servers for faster local search

---

## Limitations

- **Webfetch**: Content >50KB is truncated by default
- **Patch**: Only supports unified diff format
- **Todo**: Storage limited to local filesystem
- **Search**: Free API has rate limits; use MCP for unlimited search

---

## See Also

- [MCP Integration Guide](./MCP-Integration.md) - Configure MCP servers
- [Configuration Guide](./Configuration.md) - Configure RiceCoder
- [Troubleshooting Guide](./Troubleshooting.md) - Common issues and solutions
- [API Reference](./API-Reference.md) - Complete API documentation

---

*Last updated: December 6, 2025*
