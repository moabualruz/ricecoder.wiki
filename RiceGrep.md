# RiceGrep

RiceGrep is the modern evolution of an AI-enhanced ripgrep-style search engine. It combines deterministic search, natural-language understanding, and an observability-first production surface so teams can run it safely at scale.

## Overview

- **Ripgrep-compatible fallbacks** keep scripts and automation functioning while the modern subcommand architecture drives new capabilities.
- **AI-aware search** layers heuristic reranking, answer generation, and spelling correction on top of the deterministic core, ensuring consistent results with optional assistant assistance.
- **Production observability & operations** expose `/metrics`, `/alerts`, `/health`, `/metrics/history`, `/admin/command`, and `/benchmarks/run`, all wired into the vector telemetry, alerting, admin, and benchmarking stacks implemented in the RiceGrep crate.

## Key Capabilities

| Area | Highlights |
|------|------------|
| Search | Regex/literal matching, context lines, file filtering, indexing, watch mode, safe replace, and progress indicators built on the `ricegrep` CLI entry point (`projects/ricecoder/crates/ricegrep/src/bin/ricegrep.rs`) and search coordinator (`projects/ricecoder/crates/ricegrep/src/search/coordinator.rs`). |
| AI Features | Natural language queries, deterministic fallback, answer generation, spelling correction, and integration hooks for Claude Code, OpenCode, Codex, and Factory Droid (`projects/ricecoder/crates/ricegrep/src/ai.rs`, `language.rs`). |
| Observability | Prometheus metrics, 90-day retention history, alert summaries with acknowledgements/resolutions, and Grafana dashboard templates (`projects/ricecoder/crates/ricegrep/src/vector/observability.rs`, `vector/alerting.rs`, `api/http.rs`). |
| Administration | `/admin/command` covers reindexing, optimization, cache clearing, and config overrides plus telemetry capture through `AdminToolset` (`projects/ricecoder/crates/ricegrep/src/admin.rs`). |
| Benchmarking | `BenchmarkHarness`, `BenchmarkCoordinator`, and `RegressionDetector` persist results, update baselines, and fire alerts; `run_performance_benchmarks.*` scripts and `ricegrep_bench` binary gate CI on Recall@K/MRR quality (`projects/ricecoder/crates/ricegrep/src/benchmarking.rs`, `performance.rs`). |

## Installation

1. Clone the workspace and build the binary:
   ```bash
   git clone https://github.com/moabualruz/ricecoder.git
   cd ricecoder
   cargo build --bin ricegrep
   ```
2. Optionally install integrations:
   ```bash
   ricegrep install claude-code
   ricegrep install opencode
   ricegrep install codex
   ```

## CLI Usage

### Global Options

All commands support these global options:

- `--endpoint <URL>`: Base URL for the RiceGrep gateway API (default: `http://localhost:3000`)
- `--json`: Output results as JSON
- `--quiet` / `-q`: Suppress progress output

### Search Commands

#### `ricegrep search [OPTIONS] <query> [PATH]...`

Search for patterns using the RiceGrep gateway with advanced indexing.

**Options:**
- `--max-count <N>` / `-m <N>`: Maximum number of results
- `--repository-id <ID>`: Filter by repository ID
- `--language <LANG>` / `-t <LANG>`: Filter by language
- `--file-path-pattern <PATTERN>` / `-g <PATTERN>`: Filter by file path pattern
- `--json`: Output as JSON
- Plus all search flags (see below)

**Examples:**
```bash
ricegrep search "fn main" src/
ricegrep search --language rust "async fn" --max-count 10
```

#### `ricegrep ripgrep` / `ricegrep rg` [OPTIONS] <query> [PATH]...

Ripgrep-compatible alias for search command. Supports all ripgrep flags.

**Examples:**
```bash
ricegrep rg "fn main" src/
ricegrep ripgrep --case-sensitive "Main" src/
```

### File Operations

#### `ricegrep files <pattern> [PATH]...`

Search file and folder names using glob patterns.

**Options:**
- `--full-path`: Match on full path instead of file name
- `--include-dirs`: Include directories in results
- `--ignore-case` / `-i`: Case-insensitive matching

**Examples:**
```bash
ricegrep files "*.rs"
ricegrep files "test_*" --include-dirs
ricegrep files "*.md" docs/ --full-path
```

#### `ricegrep replace <old> <new> <file>`

Replace text in a file with safety checks.

**Options:**
- `--preview`: Show what would change without modifying
- `--dry-run`: Show changes without writing
- `--force`: Apply changes without confirmation

**Examples:**
```bash
ricegrep replace "old_fn" "new_fn" src/main.rs --preview
ricegrep replace "TODO" "FIXME" src/lib.rs --dry-run
```

### Indexing and Watching

#### `ricegrep watch [OPTIONS] [PATH]...`

Watch filesystem for changes and trigger reindexing.

**Options:**
- `--timeout <SECONDS>`: Watch timeout
- `--debounce-secs <SECONDS>`: Debounce window (default: 2)
- `--clear-screen`: Clear screen between updates
- `--no-watch`: Disable auto-watch in MCP mode

**Examples:**
```bash
ricegrep watch src/
ricegrep watch --timeout 300 .
```

#### `ricegrep index <subcommand> [PATH]...`

Manage search indexes.

**Subcommands:**
- `build`: Build a new search index
- `update`: Update existing index
- `clear`: Clear cached index data
- `status`: Show index status

**Examples:**
```bash
ricegrep index build .
ricegrep index status
ricegrep index update src/
```

### Assistant Integration

#### `ricegrep install <assistant[@tag]>`

Install assistant integration with version pinning.

**Options:**
- `--dry-run`: Show what would be done
- `--force`: Force installation
- `--quiet`: Suppress output

**Examples:**
```bash
ricegrep install claude-code
ricegrep install opencode@v1.0
ricegrep install codex --dry-run
```

#### `ricegrep uninstall <assistant>`

Uninstall assistant integration.

**Options:**
- `--dry-run`: Show what would be done
- `--force`: Force uninstallation
- `--quiet`: Suppress output

**Examples:**
```bash
ricegrep uninstall claude-code
ricegrep uninstall opencode --dry-run
```

### MCP and Skills

#### `ricegrep mcp [OPTIONS]`

Start MCP stdio server for AI assistant integration.

**Options:**
- `--no-watch`: Disable auto-watch

**MCP Tools Available:**
- `grep`: Search file contents
- `nl_search`: Natural-language search
- `glob`: Find files by pattern
- `list`: List directory contents
- `read`: Read file contents
- `edit`: Edit files safely

**Examples:**
```bash
ricegrep mcp
ricegrep mcp --no-watch
```

#### `ricegrep export-skills [--format json|yaml]`

Export skill definitions for assistant integration.

**Examples:**
```bash
ricegrep export-skills --format json
ricegrep export-skills --format yaml
```

### Health and Diagnostics

#### `ricegrep health`

Check RiceGrep gateway health status.

**Examples:**
```bash
ricegrep health
ricegrep health --json
```

### Search Flags

All search commands support these flags (ripgrep-compatible):

- `-i` / `--ignore-case`: Case-insensitive search
- `--case-sensitive`: Force case-sensitive
- `-w` / `--word-regexp`: Match whole words
- `-F` / `--fixed-strings`: Treat pattern as literal
- `-n` / `--line-number`: Print line numbers
- `--no-line-number`: Don't print line numbers
- `-c` / `--count`: Count matches per file
- `-l` / `--files-with-matches`: Show files with matches
- `-L` / `--files-without-match`: Show files without matches
- `-B <N>` / `--before-context <N>`: Lines before match
- `-A <N>` / `--after-context <N>`: Lines after match
- `-C <N>` / `--context <N>`: Lines before and after

### Legacy Ripgrep Mode

For backward compatibility, you can use ripgrep-style syntax:

```bash
ricegrep [OPTIONS] <pattern> [path...]
```

This automatically routes to the search command with appropriate flags.

## Advanced Usage

### Custom Gateway Configuration

For production deployments, configure the gateway endpoint:

```bash
export RICEGREP_ENDPOINT="https://my-gateway.example.com"
ricegrep search "pattern"
```

### JSON Output Processing

Use JSON output for scripting:

```bash
ricegrep search "fn main" --json | jq '.results[0].file_path'
```

### Batch Operations

Combine commands for complex workflows:

```bash
# Find files, then search within them
ricegrep files "*.rs" | xargs ricegrep search "TODO"
```

### MCP Integration Examples

For AI assistants, RiceGrep provides seamless integration:

- **Claude Code**: `ricegrep install claude-code` enables MCP tools
- **OpenCode**: `ricegrep install opencode` provides search capabilities
- **Codex**: `ricegrep install codex` adds code intelligence

### Performance Tuning

- Use `--max-count` to limit results for faster searches
- Enable `--quiet` for CI/CD pipelines
- Configure gateway timeouts for large repositories

## Troubleshooting

### Gateway Connection Issues

**Problem:** Commands fail with "failed to reach RiceGrep gateway"

**Solutions:**
- Check gateway is running: `ricegrep health`
- Verify endpoint: `ricegrep --endpoint http://localhost:3000 health`
- Update config: Set `RICEGREP_ENDPOINT` environment variable

### No Search Results

**Problem:** Search returns empty results

**Solutions:**
- Check index status: `ricegrep index status`
- Rebuild index: `ricegrep index build .`
- Verify query syntax and file patterns

### MCP Tool Errors

**Problem:** MCP tools return errors

**Solutions:**
- Ensure gateway is accessible from MCP client
- Check tool parameters match schema
- Verify file permissions for read/edit operations

### Installation Issues

**Problem:** Assistant installation fails

**Solutions:**
- Use `--dry-run` to preview changes
- Check write permissions for hook directories
- Use `--force` to overwrite existing installations

### Observability & Ops Commands
```
curl http://localhost:3000/metrics
curl http://localhost:3000/metrics/history?minutes=120
curl http://localhost:3000/alerts
curl -X POST http://localhost:3000/alerts/HighCpuUsage/ack -d '{"actor":"ops"}'
curl -X POST http://localhost:3000/admin/command -d '{"action":"reindex","repository_path":"./repo"}'
curl -X POST http://localhost:3000/benchmarks/run -d '{"run_suite":true}'
```

## Observability & Operations

- `/metrics` refreshes `SystemResourceSampler`, updates `VectorMetrics`, and serves Prometheus text; `/metrics/history` returns aggregated buckets while `MetricsStorage` enforces the 90-day retention policy.
- `/alerts`, `/alerts/{name}/ack`, `/alerts/{name}/resolve`, and `/health` surface `AlertSummary` metadata (state, severity, actor notes, resolutions) as implemented in `vector/alerting.rs`.
- Grafana dashboard templates under `projects/ricecoder/crates/ricegrep/dashboards/` visualize the `ricegrep_vector_*` metrics emitted by the telemetry stack.
- `/admin/command` routes admin actions through `AdminToolset`, hooking chunking/ingestion telemetry so reindex/optimize/clear cache/update config actions appear in the same observability pipeline.
- `/benchmarks/run`, `BenchmarkCoordinator`, and `BenchmarkHarness` persist results, update baselines, and trigger regression alerts via `RegressionDetector` and `AlertManager`. Load testing writes `LoadTestRecord` artifacts for dashboards.

## Configuration

RiceGrep uses a cascade of configuration sources (command-line overrides take precedence):

1. Built-in defaults
2. `.ricegrep.toml` (project-local)
3. Environment variables (`RICEGREP_*`)
4. Command-line flags

### Configuration File

Create `.ricegrep.toml` in your project root or home directory:

```toml
# Gateway endpoint
endpoint = "http://localhost:3000"

# Output format
json = false

# Suppress output
quiet = false
```

### Environment Variables

- `RICEGREP_ENDPOINT`: Gateway URL
- `RICEGREP_JSON`: Enable JSON output (true/false)
- `RICEGREP_QUIET`: Suppress output (true/false)

### Configuration Cascade Details

- **Project config**: `./.ricegrep.toml` (highest priority for project-specific settings)
- **Global config**: `~/Documents/.ricecoder/.ricegrep.toml` (user-wide defaults)
- **Environment**: Overrides config files
- **CLI flags**: Override everything

The cascade ensures local project settings can override global defaults while CLI flags provide per-command control.

Additional configuration keys are planned but not yet implemented (including GPU acceleration support).

## Future Features

RiceGrep is designed for continuous evolution. Planned enhancements include:

### Hardware Acceleration
- **GPU Support**: Planned GPU acceleration for vector operations and embeddings to improve performance on large codebases. Currently deferred pending hardware availability and optimization research.
- **Status**: Not implemented; tracked in active spec as deferred feature.
- **Timeline**: Future release when performance benefits justify complexity.

### Advanced AI Features
- **Answer Generation**: Enhanced natural language responses beyond current match-only results.
- **Semantic Reranking**: Improved result ordering using advanced ML models.
- **Multi-Language Support**: Expanded language parsing and indexing.

### Enterprise Features
- **Distributed Indexing**: Multi-node indexing for very large repositories.
- **Advanced Observability**: Integration with enterprise monitoring stacks.
- **Audit Logging**: Comprehensive operation logging for compliance.

All future features follow the RiceGrep development process: requirements → design → implementation → testing → documentation.

## Troubleshooting

- Build indexes, limit threads, or restrict file sets when searches slow down.
- Use `--no-ai` or `--no-rerank` for deterministic results when AI features misbehave.
- Check `/metrics` and `/alerts` to understand resource usage and alert states.
- Re-run `/admin/command` with `clear_cache` or `reindex` when ingest refresh is needed.

## Contribution & Support

- Refer to the local `LICENSE.md` and `CONTRIBUTING.md` for legal and contribution policies.
- The RiceCoder issue tracker and community discussion channels host questions and requests about operations, monitoring, and benchmarking.
- Trace the implemented milestones via `.kiro/specs/ricecode-ricegrep-ultrafast-hybrid-search/` for requirements, designs, and task status.

## Overview

RiceGrep is an AI-enhanced code search tool that provides full compatibility with ripgrep while adding powerful intelligent search capabilities. It combines the speed and reliability of ripgrep with **heuristic-based AI processing**, AI-powered query understanding, automatic spelling correction, language-aware search improvements, and modern CLI architecture.

RiceGrep is an AI-enhanced code search tool that provides full compatibility with ripgrep while adding powerful intelligent search capabilities. It combines the speed and reliability of ripgrep with AI-powered query understanding, automatic spelling correction, language-aware search improvements, and modern CLI architecture.

**Key Benefits:**
- **Drop-in Replacement**: Use RiceGrep exactly like ripgrep with identical CLI options
- **AI Intelligence**: Natural language queries, automatic corrections, smart result ranking, content display, and answer generation
- **Modern CLI**: Subcommand architecture with comprehensive help and completion
- **Deterministic Fallback**: Always works, even without AI dependencies
- **Performance**: Fast startup and search with optional indexing for large codebases
- **Developer Friendly**: Enhanced output formats, progress indicators, and helpful error messages

### Key Benefits

- **Drop-in Replacement**: Use RiceGrep exactly like ripgrep with identical CLI options
- **AI Intelligence**: Natural language queries, automatic corrections, and smart result ranking
- **Performance**: Fast startup and search with optional indexing for large codebases
- **Developer Friendly**: Enhanced output formats, progress indicators, and helpful error messages

## Features

### Core Search Capabilities
- **Regex Search**: Full regular expression support with ripgrep-compatible syntax
- **Literal String Search**: Fast exact string matching
- **Case Sensitivity**: Configurable case-sensitive/insensitive matching
- **Word Boundaries**: Match whole words only
- **Context Lines**: Show lines before/after matches
- **File Filtering**: Search specific file types or exclude patterns

### AI-Enhanced Features
- **Natural Language Queries**: Search using plain English descriptions (heuristic-based processing)
- **Content Display**: Show full file contents instead of just matching lines
- **Answer Generation**: AI-powered answer synthesis from search results
- **Spelling Correction**: Automatic typo detection and correction
- **Language Awareness**: Programming language detection and context-aware ranking
- **Intelligent Reranking**: Heuristic-based result relevance scoring
- **Deterministic Fallback**: Consistent results without external AI dependencies

### Advanced Functionality
- **Search Indexing**: Build and maintain search indexes for faster queries with progress indication
- **Watch Mode**: Continuous monitoring with automatic index updates
- **Safe Replace**: Preview and execute find-replace operations safely with dry-run support
- **Custom Ignore Files**: Support for .ricegrepignore files with .gitignore-style patterns
- **Progress Indication**: Visual progress bars and spinners for long-running operations
- **Dry Run Support**: Preview operations without making changes (--dry-run flag)
- **File Size Management**: Configurable limits on file sizes for search and indexing
- **Interactive TUI**: Terminal user interface for enhanced exploration
- **Multiple Output Formats**: Text, JSON, and colored output options
- **Modern CLI**: Subcommand architecture with comprehensive help
- **Plugin Ecosystem**: Automated installation for AI assistants (Claude Code, OpenCode, Codex, Factory Droid)

### Performance & Scalability
- **Memory Mapping**: Efficient handling of large files
- **Parallel Processing**: Multi-core search execution
- **Incremental Indexing**: Fast updates for changed files
- **Configurable Limits**: Memory and performance tuning options
- **Graceful Degradation**: Automatic fallback when features are unavailable

## Installation

### From Source

```bash
# Clone the repository
git clone https://github.com/your-org/ricecoder.git
cd ricecoder

# Build the ricegrep binary
cargo build --release --bin ricegrep

# The binary will be available at target/release/ricegrep
```

### System Installation

```bash
# Install via cargo
cargo install --git https://github.com/your-org/ricecoder.git ricegrep

# Or download pre-built binaries from releases
```

### Requirements

- Rust 1.70+ (for building from source)
- Linux, macOS, or Windows
- Optional: AI models for enhanced features

## Quick Start

### Basic Search

#### Legacy Mode
```bash
# Search for function definitions
ricegrep 'fn main' src/

# Case-insensitive search
ricegrep --ignore-case 'todo' .

# Search with line numbers
ricegrep --line-number 'error' logs/
```

#### Modern Subcommands
```bash
# Search for function definitions
ricegrep search 'fn main' src/

# Case-insensitive search
ricegrep search --ignore-case 'todo' .

# Search with line numbers
ricegrep search --line-number 'error' logs/

# Custom ignore file
ricegrep search --ignore-file .ricegrepignore 'password' src/

# Limit file size for performance
ricegrep search --max-file-size 1048576 'pattern' large-dir/

# Suppress progress output
ricegrep search --quiet 'pattern' .
```

### AI-Enhanced Features

```bash
# Content display - show full files containing matches
ricegrep search --content 'database' src/

# Answer generation - AI-powered answers from results
ricegrep search --answer 'how does authentication work' .

# Deterministic results - disable AI reranking
ricegrep search --no-rerank 'function' .

# Natural language query (ripgrep mode)
ricegrep --ai-enhanced 'find all database connection functions'

# With spelling correction
ricegrep --ai-enhanced 'find funtions that handle errors'
# Automatically corrects "funtions" to "functions"
```

### Indexing for Performance

```bash
# Build search index for faster queries (ripgrep mode)
ricegrep --index-build .

# Search using the index
ricegrep search 'println' .
# Automatically uses index if available
```

### Safe Replace Operations

```bash
# Preview changes (dry-run)
ricegrep search 'old_name' --replace 'new_name' --dry-run file.rs

# Preview changes (ripgrep --preview flag)
ricegrep search 'old_name' --replace 'new_name' --preview file.rs

# Apply the changes
ricegrep search 'old_name' --replace 'new_name' --force file.rs
```

## Modern CLI Architecture

RiceGrep uses a modern subcommand architecture for better organization and discoverability:

```bash
ricegrep search [OPTIONS] [PATTERN] [PATH]...    # Search for patterns
ricegrep watch [OPTIONS] [PATH]...               # Watch mode for continuous monitoring
ricegrep mcp [OPTIONS]                           # MCP server integration
ricegrep install [OPTIONS] [PLUGIN]              # Install plugins
ricegrep uninstall [OPTIONS] [PLUGIN]            # Uninstall plugins
ricegrep --help                                  # Show help
ricegrep --version                               # Show version
```

### Usage

#### Legacy Mode (ripgrep-compatible)
```bash
ricegrep [OPTIONS] <pattern> [path...]
```

#### Modern Subcommands
```bash
ricegrep search [OPTIONS] [PATTERN] [PATH]...
```

### Common Patterns

#### Search Patterns
```bash
# Literal strings
ricegrep "function" src/

# Regular expressions
ricegrep "fn \w+\(" src/
ricegrep "\bclass\s+\w+" src/

# Word boundaries
ricegrep --word-regexp "error" .

# Case insensitive
ricegrep --ignore-case "important" .
```

#### File Selection
```bash
# Search specific files
ricegrep "pattern" *.rs

# Search directories
ricegrep "pattern" src/ tests/

# Exclude files
ricegrep "pattern" --glob '!*.min.js' .

# Search hidden files
ricegrep --hidden "pattern" .
```

#### Output Control
```bash
# Show line numbers
ricegrep --line-number "pattern" .

# Count matches
ricegrep --count "pattern" .

# Show only filenames
ricegrep --files "pattern" .

# Invert match (show non-matching lines)
ricegrep --invert-match "pattern" .
```

### AI Features

#### Content Display
Show full file contents instead of just matching lines:
```bash
ricegrep search --content 'function' src/
ricegrep search --content --line-number 'class' .  # With line numbers
```

#### Answer Generation
Generate AI-powered answers from search results:
```bash
ricegrep search --answer 'explain the authentication flow' .
ricegrep search --answer 'how does error handling work in this codebase' .
```

#### Deterministic Fallback
Ensure consistent results without AI variability:
```bash
ricegrep search --no-rerank 'query' .  # Disable AI reranking
```

#### Natural Language Queries
```bash
# Describe what you're looking for
ricegrep search --ai-enhanced "find all HTTP request handlers"

# Complex queries
ricegrep search --ai-enhanced "database models with validation"
```

#### Spelling Correction
```bash
# Automatic correction
ricegrep search --ai-enhanced "find funtions"  # Corrects to "functions"

# Manual override
ricegrep search --ai-enhanced --no-spelling-correction "funtions"
```

### Advanced Operations

#### Indexing
```bash
# Build index
ricegrep --index-build /path/to/project

# Update existing index
ricegrep --index-update /path/to/project

# Check index status
ricegrep --index-status

# Watch for changes
ricegrep --index-watch /path/to/project
```

#### Replace Operations
```bash
# Preview mode (recommended)
ricegrep "old_text" --replace "new_text" --preview files/

# Force execution
ricegrep "old_text" --replace "new_text" --force files/

# With regex
ricegrep "fn (\w+)" --replace "function $1" --preview *.js
```

#### Interactive Mode
```bash
# Launch TUI
ricegrep --tui

# Commands in TUI:
/search pattern
/ai find all functions
/fuzzy approximat
/quit
```

## Command Line Options

### Search Options

| Option | Description |
|--------|-------------|
| `-i, --ignore-case` | Case insensitive search |
| `-s, --case-sensitive` | Case sensitive search (overrides ignore-case) |
| `-w, --word-regexp` | Match whole words only |
| `-F, --fixed-strings` | Treat pattern as literal string |
| `-n, --line-number` | Show line numbers |
| `--no-line-number` | Suppress line numbers |
| `-v, --invert-match` | Invert match (show non-matching lines) |
| `-c, --count` | Count matches per file |
| `-l, --files` | Only show filenames |
| `--files-with-matches` | Only show filenames with matches |
| `--files-without-match` | Only show filenames without matches |
| `-m, --max-count <NUM>` | Maximum matches per file |
| `-A, --after-context <NUM>` | Lines after match |
| `-B, --before-context <NUM>` | Lines before match |
| `-C, --context <NUM>` | Lines before and after match |

### File Selection

| Option | Description |
|--------|-------------|
| `--glob <PATTERN>` | Include files matching glob pattern |
| `--iglob <PATTERN>` | Exclude files matching glob pattern |
| `-t, --type <TYPE>` | Search files of specific type |
| `-T, --type-not <TYPE>` | Exclude files of specific type |
| `--hidden` | Search hidden files and directories |
| `-L, --follow` | Follow symbolic links |
| `--no-ignore` | Don't respect .gitignore files |
| `--ignore-file <FILE>` | Specify custom ignore file (.ricegrepignore) |
| `--max-file-size <BYTES>` | Maximum file size in bytes to search/index |
| `--max-files <COUNT>` | Maximum number of files to process |
| `--max-matches <COUNT>` | Maximum number of matches to return |

### Output Options

| Option | Description |
|--------|-------------|
| `--color <WHEN>` | When to use colors (never/auto/always) |
| `--no-heading` | Don't group matches by file |
| `-H, --with-filename` | Always show filenames |
| `--no-filename` | Never show filenames |
| `-o, --only-matching` | Show only matching parts |
| `--json` | Output in JSON format |
| `-q, --quiet` | Suppress progress output and spinners |
| `--dry-run` | Show what would be done without making changes |
| `--max-file-size <BYTES>` | Maximum file size in bytes to search/index |
| `--ignore-file <FILE>` | Specify custom ignore file (.ricegrepignore) |

### AI Options

| Option | Description |
|--------|-------------|
| `--ai-enhanced` | Enable AI-enhanced search |
| `--natural-language` | Force natural language processing |
| `--no-ai` | Disable AI features |
| `--no-rerank` | Disable AI reranking for deterministic results |
| `--content` | Show full file contents instead of matches |
| `--answer` | Generate AI-powered answers from results |
| `--no-spelling-correction` | Disable automatic spelling correction |

### Index Options

| Option | Description |
|--------|-------------|
| `--index-build` | Build search index |
| `--index-update` | Update existing index |
| `--index-status` | Show index status |
| `--index-watch` | Watch for file changes |

### Replace Options

| Option | Description |
|--------|-------------|
| `-r, --replace <PATTERN>` | Replacement pattern |
| `--preview` | Preview replace operations |
| `--dry-run` | Show what would be done without making changes |
| `--force` | Execute replace operations |

### Other Options

| Option | Description |
|--------|-------------|
| `--tui` | Launch interactive TUI |
| `-j, --threads <NUM>` | Number of threads |
| `--watch` | Watch for file changes |
| `--watch-timeout <SECS>` | Watch timeout |
| `--watch-clear` | Clear screen on watch updates |
| `-h, --help` | Show help |
| `-V, --version` | Show version |

## Configuration

RiceGrep supports multiple configuration methods with this precedence (highest to lowest):

1. Command-line arguments
2. Environment variables (`RICEGREP_*`)
3. Configuration file (`.ricegrep.toml`)
4. Built-in defaults

### Configuration File

Create `.ricegrep.toml` in your project root or home directory:

```toml
# AI settings
ai_enabled = true
spelling_correction = true

# Search defaults
case_insensitive = false
line_number = true
hidden = false

# Performance
max_threads = 8
index_enabled = true

# Output
color = "auto"
json_output = false
```

### Environment Variables

```bash
# Enable AI features
export RICEGREP_AI_ENABLED=true

# Set default search options
export RICEGREP_LINE_NUMBER=true
export RICEGREP_HIDDEN=false

# Performance tuning
export RICEGREP_MAX_THREADS=8
```

## Advanced Features

### AI-Powered Search

RiceGrep uses AI to understand natural language queries and improve search results:

```bash
# Complex queries
ricegrep search --ai-enhanced "find all functions that validate user input"

# Cross-language understanding
ricegrep search --ai-enhanced "database connection code in Python"

# Intent recognition
ricegrep search --ai-enhanced "error handling patterns"
```

### Content Display

Show full file contents for comprehensive code exploration:

```bash
# Display complete files containing matches
ricegrep search --content 'database' src/

# With line numbers for easy navigation
ricegrep search --content --line-number 'function' .

# JSON output for tooling integration
ricegrep search --content --json 'class' . | jq '.[] | select(.content | contains("extends"))'
```

### Answer Generation

Generate intelligent answers from search results:

```bash
# Get explanations of code patterns
ricegrep search --answer 'how does authentication work' .

# Understand complex codebases
ricegrep search --answer 'explain the data flow in this application' .

# Code analysis and insights
ricegrep search --answer 'what are the main error handling patterns' .
```

### Deterministic Fallback

Ensure consistent, reproducible results:

```bash
# Disable AI variability for consistent results
ricegrep search --no-rerank 'query' .

# Useful for automated scripts and testing
ricegrep search --no-rerank --json 'pattern' . > results.json
```

### Language Awareness

Automatic detection and optimization for programming languages:

```bash
# Rust-specific search
ricegrep search --ai-enhanced "find async functions"  # Recognizes Rust async syntax

# Multi-language codebases
ricegrep search "class" .  # Ranks results by language relevance
```

### Search Indexing

For large codebases, indexing provides significant performance improvements:

```bash
# Initial index build
ricegrep --index-build .

# Index is automatically used for subsequent searches
ricegrep "pattern" .

# Monitor for changes
ricegrep --index-watch .
```

### Safe Replace Operations

Preview and safely execute bulk replacements:

```bash
# Always preview first
ricegrep "oldName" --replace "newName" --preview src/

# Review the changes, then apply
ricegrep "oldName" --replace "newName" --force src/

# With regex capture groups
ricegrep "fn (\w+)" --replace "function $1" --preview *.js
```

### Interactive TUI

Enhanced terminal interface for complex searches:

```bash
ricegrep --tui
```

Commands:
- `/search <pattern>` - Regular search
- `/ai <query>` - AI-enhanced search
- `/fuzzy <pattern>` - Fuzzy search
- `/quit` - Exit

### JSON Output

Machine-readable output for tooling integration:

```bash
ricegrep --json "pattern" . | jq '.matches[] | select(.score > 0.8)'
```

## Performance

### Benchmarks

| Operation | Time | Notes |
|-----------|------|-------|
| Startup | <5s | Cold start with AI loading |
| Simple search | <100ms | Regex matching |
| Indexed search | <50ms | With pre-built index |
| Index build | <10s | For 1000+ files |
| AI query | <2s | Natural language processing |

### Optimization Tips

#### For Large Codebases

```bash
# Build index for faster searches
ricegrep --index-build .

# Use specific file types
ricegrep --type rust "pattern" .

# Limit results
ricegrep --max-count 100 "pattern" .
```

#### Memory Usage

```bash
# For large files, RiceGrep uses memory mapping
# No configuration needed - automatic

# Limit concurrent operations
ricegrep --threads 4 "pattern" large_codebase/
```

#### Network/Remote Searches

```bash
# Disable AI for faster remote searches
ricegrep --no-ai "pattern" remote_path/

# Use indexing for repeated remote searches
ricegrep --index-build remote_path/
```

## Observability & Operations

RiceGrep embeds the observability requirements defined in `.kiro/specs/ricecode-ricegrep-ultrafast-hybrid-search/milestones/v1.2-operations-and-observability/` so production deployments surface metrics, alerts, and automations.

- **Metrics pipeline**: `/metrics` refreshes `SystemResourceSampler` and records standardized Prometheus families via `VectorMetrics` (see `projects/ricecoder/crates/ricegrep/src/vector/observability.rs`). Snapshots persist through `MetricsStorage` before `/metrics/history` returns aggregated buckets with 90-day retention and configurable bucket minutes.
- **Alerting**: `/alerts`, `/alerts/{name}/ack`, `/alerts/{name}/resolve`, and `/health` call `AlertManager` (vector/alerting.rs) where `AlertRule` evaluations rely on `VectorTelemetrySnapshot`. Alerts carry severity, actor notes, and trigger `Notifier`/`RemediationHandler` flows for critical/warning events.
- **Administration**: `/admin/command` routes `AdminAction` requests to `AdminToolset`, which wires chunking, BM25 ingestion, telemetry updates, and configuration overrides (see `projects/ricecoder/crates/ricegrep/src/admin.rs`). Responses supply optional `LexicalIngestStats` so automation can surface reindex metrics.
- **Benchmarking & regression detection**: `/benchmarks/run` (and the `run_performance_benchmarks.*` scripts) leverage `BenchmarkCoordinator`, `BenchmarkStorage`, `RegressionDetector`, and `BenchmarkHarness` to persist `BenchmarkResult` artifacts, compare against baselines, and fire alerts when hybrid/fallback deltas miss the targets outlined in the spec.

All observability endpoints are documented in `projects/ricecoder/crates/ricegrep/src/api/http.rs` and linked from the new `RiceGrep-Operations.md` wiki page.

## Troubleshooting


### Common Issues

#### Slow Searches
**Problem**: Searches taking longer than expected
**Solutions**:
- Build a search index: `ricegrep --index-build .`
- Use specific file types: `ricegrep --type rust "pattern"`
- Limit results: `ricegrep --max-count 50 "pattern"`

#### AI Features Not Working
**Problem**: AI queries return regular results
**Solutions**:
- Enable AI: `ricegrep search --ai-enhanced "query"`
- Check configuration: Ensure `ai_enabled = true`
- Verify network: AI features may require internet for some models
- Use modern syntax: `ricegrep search --ai-enhanced "query"`

#### Content Display Issues
**Problem**: Content display not showing full files
**Solutions**:
- Use modern syntax: `ricegrep search --content "pattern" .`
- Check file permissions: Ensure read access to files
- Large files: Content display works with files of any size

#### Answer Generation Problems
**Problem**: Answer generation returns basic results
**Solutions**:
- Use modern syntax: `ricegrep search --answer "question" .`
- Check AI availability: Answer generation requires AI processor
- Provide specific questions: "How does X work?" works better than "Find X"

#### Deterministic Results Not Working
**Problem**: Results still vary between runs
**Solutions**:
- Use --no-rerank: `ricegrep search --no-rerank "pattern" .`
- Check AI settings: Ensure AI reranking is actually disabled

#### Index Issues
**Problem**: Index not building or searching incorrectly
**Solutions**:
- Rebuild index: `ricegrep --index-build .`
- Check permissions: Ensure write access to index directory
- Clear cache: Remove `.ricegrep` directory

#### Memory Issues
**Problem**: Out of memory errors
**Solutions**:
- Reduce threads: `ricegrep --threads 2 "pattern"`
- Use streaming: Avoid loading all results at once
- File size limits: Large files are handled automatically

### Error Messages

#### "No search pattern specified"
- Provide a search pattern as the first argument
- Use quotes for patterns with spaces: `ricegrep "my pattern"`

#### "Index not found"
- Build the index first: `ricegrep --index-build .`
- Check if index directory exists: `.ricegrep/`

#### "AI processing failed"
- Check network connectivity
- Disable AI temporarily: `ricegrep search --no-ai "pattern"`
- Verify AI configuration
- Use deterministic fallback: `ricegrep search --no-rerank "pattern" .`

#### "Degradation mode active"
- This is normal: RiceGrep automatically falls back to deterministic search
- Some AI features may be unavailable
- Performance may be slightly different but results are still accurate

#### "Content display not supported in ripgrep mode"
- Use modern syntax: `ricegrep search --content "pattern" .`
- Legacy mode maintains ripgrep compatibility but lacks new features

### Getting Help

```bash
# Show help
ricegrep --help

# Show version
ricegrep --version

# Verbose output
RICEGREP_LOG=debug ricegrep "pattern" .
```

## Contributing

### Development Setup

```bash
# Clone repository
git clone https://github.com/your-org/ricecoder.git
cd ricecoder

# Build in development mode
cargo build

# Run tests
cargo test

# Build documentation
cargo doc --open
```

### Code Structure

```
ricegrep/
├── src/
│   ├── main.rs          # CLI entry point with subcommand dispatch
│   ├── lib.rs           # Library exports
│   ├── args.rs          # Command-line argument parsing (ripgrep + modern)
│   ├── search.rs        # Core search engine with AI integration
│   ├── output.rs        # Result formatting (text/JSON/content)
│   ├── config.rs        # Configuration management
│   ├── ai.rs            # AI integration (queries, answers, reranking)
│   ├── language.rs      # Language detection and ranking
│   ├── spelling.rs      # Spelling correction
│   ├── replace.rs       # Safe replace operations
│   ├── watch.rs         # Watch mode with indexing
│   ├── index.rs         # Search indexing system
│   ├── error.rs         # Comprehensive error handling
│   └── tui.rs           # Terminal UI
├── tests/               # Integration tests (12 test cases)
│   ├── integration_tests.rs  # CLI and feature testing
│   ├── compatibility_tests.rs # ripgrep compatibility
│   └── performance_tests.rs   # Performance validation
└── README.md           # This documentation
```

### Testing

```bash
# Run all tests
cargo test

# Run integration tests (12 comprehensive test cases)
cargo test --test integration_tests

# Run specific test
cargo test test_cli_basic_search

# Run performance tests
cargo test --test performance_tests --release

# Run compatibility tests
cargo test --test compatibility_tests --release

# Test specific features
cargo test --test integration_tests test_cli_content_display
cargo test --test integration_tests test_cli_answer_generation
```

### Adding Features

1. **CLI Options**: Add to `args.rs` (both ripgrep and modern subcommand support)
2. **Core Logic**: Implement in appropriate module with error handling
3. **Configuration**: Add to `config.rs` with cascading support
4. **Tests**: Add comprehensive integration tests in `tests/integration_tests.rs`
5. **Documentation**: Update README.md and this wiki page
6. **Backward Compatibility**: Ensure ripgrep mode still works

### Architecture Guidelines

- **Subcommand First**: Design new features for the modern subcommand architecture
- **Legacy Support**: Maintain backward compatibility with ripgrep-style usage
- **Error Handling**: Use Result types and provide meaningful error messages
- **Graceful Degradation**: Features should degrade gracefully when dependencies unavailable
- **Testing**: Every feature needs integration tests covering success and failure cases

### Performance Guidelines

- Keep startup time under 5 seconds
- Maintain <100ms response times for common operations
- Use memory mapping for files >1MB
- Implement parallel processing where beneficial
- Add appropriate caching layers

### Compatibility Requirements

- Maintain 100% ripgrep CLI compatibility in ripgrep mode
- Preserve exit codes and output formats
- Support all documented ripgrep features
- Handle edge cases gracefully with meaningful errors
- Provide modern subcommand interface for new features
- Ensure deterministic fallback when AI features unavailable

## AI Assistant Integration

RiceGrep provides seamless integration with popular AI coding assistants, enabling them to use RiceGrep's advanced search capabilities through standardized interfaces and skill definitions.

### Supported Assistants

RiceGrep supports integration with the following AI assistants:

#### Claude Code
- **Integration Method**: Plugin marketplace with skill definitions
- **Features**: Full search capabilities, content display, answer generation
- **Installation**: `ricegrep install claude-code`

#### OpenCode
- **Integration Method**: Tool definitions and MCP configuration
- **Features**: Search operations, MCP server integration, skill templates
- **Installation**: `ricegrep install opencode`

#### Codex
- **Integration Method**: AGENTS.md skill files and MCP server
- **Features**: Background process management, skill discovery
- **Installation**: `ricegrep install codex`

#### Factory Droid
- **Integration Method**: Python hooks in .factory/ directory
- **Features**: Lifecycle management, background indexing, settings integration
- **Installation**: `ricegrep install droid`

### Installation Commands

```bash
# Install specific assistant
ricegrep install claude-code
ricegrep install opencode
ricegrep install codex
ricegrep install droid

# Uninstall plugins
ricegrep uninstall claude-code
ricegrep uninstall opencode
ricegrep uninstall codex
ricegrep uninstall droid
```

### What Gets Installed

Each installation command sets up:

1. **Skill Templates**: YAML/JSON skill definitions for the assistant
2. **Configuration Files**: Assistant-specific configuration and setup
3. **Plugin Files**: Integration hooks and lifecycle management
4. **Documentation**: Usage guides and examples

### Usage Examples

```bash
# After installing Claude Code integration
# Claude can now use RiceGrep skills:
# /plugin ricegrep search "find all database functions"
# /plugin ricegrep content "show authentication code"
# /plugin ricegrep answer "explain the error handling"

# After installing OpenCode integration
# OpenCode can trigger RiceGrep operations via hooks
# Automatic indexing on project open
# Search results in OpenCode interface
```

## MCP Server

RiceGrep includes a Model Context Protocol (MCP) server for standardized AI assistant integration.

### Starting the MCP Server

```bash
# Start MCP server in stdio mode
ricegrep mcp

# Start with specific configuration
ricegrep mcp --config mcp-config.json
```

### Available Tools

The MCP server provides the following tools:

#### search
Search for patterns in codebases with AI enhancement.

**Parameters:**
- `pattern`: Search pattern (string or regex)
- `path`: Search path (optional, defaults to current directory)
- `options`: Additional search options (JSON object)

**Example:**
```json
{
  "pattern": "function",
  "path": "src/",
  "options": {
    "ai_enhanced": true,
    "content": false
  }
}
```

#### replace_symbol
Perform safe find-and-replace operations.

**Parameters:**
- `pattern`: Pattern to replace
- `replacement`: Replacement text
- `path`: Target path
- `options`: Replace options (preview, force, etc.)

**Example:**
```json
{
  "pattern": "oldName",
  "replacement": "newName",
  "path": "src/",
  "options": {
    "preview": true
  }
}
```

### MCP Configuration

Create `mcp-config.json`:

```json
{
  "server": {
    "name": "ricegrep",
    "version": "1.0.0"
  },
  "tools": {
    "search": {
      "enabled": true,
      "default_options": {
        "ai_enhanced": true
      }
    },
    "replace_symbol": {
      "enabled": true,
      "safety_checks": true
    }
  }
}
```

### Integration with AI Assistants

The MCP server enables RiceGrep integration with any MCP-compatible assistant:

- **Claude Code**: Direct MCP protocol support
- **Cursor**: Extension API with MCP bridge
- **Windsurf**: Native MCP integration
- **Custom Assistants**: Standard MCP client libraries

## Skill Definitions

RiceGrep uses structured skill definitions to describe its capabilities to AI assistants.

### Skill Template Format

Skills are defined in YAML or JSON format:

```yaml
name: "ricegrep_search"
description: "Search for patterns in codebases with AI enhancement"
version: "1.0.0"
author: "RiceCoder Team"

parameters:
  - name: "pattern"
    type: "string"
    description: "Search pattern (regex or literal)"
    required: true

  - name: "path"
    type: "string"
    description: "Search path"
    default: "."

  - name: "ai_enhanced"
    type: "boolean"
    description: "Enable AI-enhanced search"
    default: false

usage:
  examples:
    - "Search for all function definitions: pattern='fn \w+\('"
    - "Find database code: pattern='database', ai_enhanced=true"

  do:
    - Use specific patterns for better results
    - Enable AI enhancement for natural language queries
    - Specify file paths when searching large codebases

  dont:
    - Use overly broad patterns without path restrictions
    - Disable AI when natural language understanding is needed
    - Search without considering performance impact
```

### Parameter Schema

Parameters support the following types:
- `string`: Text values
- `boolean`: True/false values
- `number`: Numeric values
- `array`: Lists of values
- `object`: Complex nested structures

### Skill Categories

#### Search Skills
- `ricegrep_search`: Basic pattern search
- `ricegrep_search_ai`: AI-enhanced search
- `ricegrep_search_content`: Content display search
- `ricegrep_search_answer`: Answer generation search

#### Index Skills
- `ricegrep_index_build`: Build search index
- `ricegrep_index_status`: Check index status
- `ricegrep_index_watch`: Start watch mode

#### Replace Skills
- `ricegrep_replace`: Safe find-and-replace
- `ricegrep_replace_preview`: Preview replacements
- `ricegrep_replace_force`: Execute replacements

### Skill Discovery

AI assistants can discover RiceGrep skills through:

1. **Plugin Marketplace**: Centralized skill registry
2. **Local Skill Files**: Project-specific skill definitions
3. **MCP Server**: Dynamic tool enumeration
4. **Assistant Integration**: Pre-configured skill sets

### Custom Skill Development

Developers can create custom skills:

```yaml
name: "my_custom_search"
description: "Custom search with project-specific logic"
extends: "ricegrep_search"

parameters:
  - name: "project_type"
    type: "string"
    enum: ["web", "mobile", "desktop"]
    description: "Type of project for optimized search"

custom_logic:
  web_project:
    patterns: ["component", "route", "api"]
  mobile_project:
    patterns: ["view", "model", "controller"]
```

## Background Process Management

RiceGrep supports background processes for continuous indexing and monitoring.

### Watch Mode

Monitor file changes and automatically update search indexes with comprehensive file filtering:

```bash
# Start watch mode
ricegrep watch

# Watch specific directory
ricegrep watch src/

# Watch with timeout
ricegrep watch --timeout 3600 src/

# Clear screen on updates
ricegrep watch --clear
```

### Index Management

Manage search indexes directly:

```bash
# Build search index
ricegrep index --build .

# Update existing index
ricegrep index --update src/

# Check index status
ricegrep index --status

# Clear all indexes
ricegrep index --clear
```

### Background Indexing

Automatic index rebuilding when files change (integrated with MCP server):

```bash
# MCP server auto-starts background watch
ricegrep mcp

# Manual watch mode
ricegrep watch .
```

### Process Lifecycle

RiceGrep manages background processes with proper lifecycle:

```bash
# Start background processes
ricegrep watch --daemon

# Check process status
ricegrep process status

# Stop all background processes
ricegrep process stop

# Restart processes
ricegrep process restart
```

### Resource Management

Background processes include resource controls:

- **Memory Limits**: Configurable RAM usage limits
- **CPU Limits**: Background processing priority
- **File Monitoring**: Efficient file system watching
- **Process Isolation**: Separate process groups for safety

### Integration with AI Assistants

Background processes enable AI assistant integration:

- **Factory Droid**: Lifecycle hooks for process management
- **Codex**: Background indexing for agent operations
- **OpenCode**: Event-driven process triggers

## Installation and Setup Automation

RiceGrep provides automated installation and setup for AI assistant integrations.

### Automated Installation

Each assistant has a dedicated installation command:

```bash
# Install all supported assistants
ricegrep install all

# Install specific assistant
ricegrep install claude-code

# Dry run installation
ricegrep install --dry-run claude-code
```

### What Gets Configured

Installation sets up:

1. **Skill Files**: YAML/JSON skill definitions
2. **Configuration**: Assistant-specific settings
3. **Hooks**: Lifecycle management scripts
4. **Documentation**: Integration guides

### Directory Structure

After installation, the following structure is created:

```
.project/
├── .ricegrep/
│   ├── skills/
│   │   ├── claude-code.yaml
│   │   ├── opencode.yaml
│   │   └── ...
│   ├── config/
│   │   ├── assistants.json
│   │   └── mcp.json
│   └── hooks/
│       ├── pre-search.sh
│       └── post-index.sh
└── .factory/          # Factory Droid hooks
└── AGENTS.md          # Codex skill files
```

### Configuration Management

RiceGrep manages assistant configurations:

```bash
# Show installed assistants
ricegrep install list

# Update assistant configurations
ricegrep install update claude-code

# Remove assistant integration
ricegrep uninstall claude-code
```

### Cross-Platform Support

Installation works across platforms:

- **Linux/macOS**: Native script execution
- **Windows**: PowerShell/Batch script support
- **Containerized**: Docker integration support

### Troubleshooting Installation

Common installation issues:

```bash
# Check installation status
ricegrep install status

# Reinstall with verbose output
ricegrep install --verbose claude-code

# Clean installation
ricegrep uninstall claude-code
ricegrep install claude-code
```

---

## Enterprise Features

RiceGrep includes comprehensive enterprise-grade capabilities for production deployment and team collaboration:

### Heuristic AI Processing
- **Query Understanding**: Advanced natural language processing without external models
- **Context Analysis**: Programming language detection and semantic ranking
- **Spelling Correction**: Automatic typo detection and correction
- **Result Reranking**: Intelligent relevance scoring based on heuristics
- **Offline Processing**: All AI features work without internet connectivity
- **Deterministic Results**: Consistent behavior without external dependencies

### Database Storage (Optional)
- **Search History**: Persistent storage of search queries, results, and user feedback (when enabled)
- **User Preferences**: Configurable settings and AI preferences with persistence (when enabled)
- **Index Metadata**: Performance tracking and rebuild history for search indexes (when enabled)
- **Migration System**: Versioned schema updates with backward compatibility
- **Default Behavior**: Database disabled by default for privacy and simplicity

### Process Management
- **Background Operations**: Reliable background indexing and watch mode processes
- **Lifecycle Control**: Start/stop/restart capabilities with graceful shutdown
- **Resource Monitoring**: CPU and memory usage tracking with configurable limits
- **Health Checks**: Automatic failure detection and recovery mechanisms

### Monitoring & Telemetry
- **Performance Metrics**: Query latency, AI processing time, and index performance tracking
- **Usage Analytics**: Search patterns, feature adoption, and error rate monitoring
- **Health Monitoring**: System status monitoring and degradation detection
- **Benchmarking**: Automated performance testing and regression detection

### MCP Ecosystem
- **Client Libraries**: Complete MCP client implementation with session management
- **Server Support**: Enhanced MCP server with multiple concurrent tools
- **Protocol Compliance**: Full Model Context Protocol support for AI assistants
- **Error Handling**: Robust error recovery and connection management

### Security & Authentication
- **Credential Management**: Secure API key and token storage with encryption
- **Access Controls**: Fine-grained permission system and audit logging
- **Authentication**: Support for enterprise identity providers and OAuth2 flows
- **Security Audit**: Comprehensive vulnerability assessment and hardening

### Production Deployment
- **Containerization**: Docker and orchestration support for production deployment
- **Rollback Procedures**: Automated deployment and rollback capabilities
- **Monitoring Integration**: Production health checks and alerting systems
- **Performance Benchmarking**: Automated testing for production environments

### Integration Testing
- **AI Assistant Compatibility**: Comprehensive testing for all supported AI assistants
- **Cross-Platform Validation**: Multi-platform integration and dependency testing
- **External Tool Integration**: Compatibility validation for external tools and services
- **Automated Testing**: CI/CD integration for continuous compatibility validation

---

RiceGrep is developed as part of the RiceCoder project. For more information, see the main project documentation.