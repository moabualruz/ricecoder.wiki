# RiceGrep

AI-enhanced code search tool with full ripgrep compatibility.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Command Line Options](#command-line-options)
- [Configuration](#configuration)
- [Advanced Features](#advanced-features)
- [Performance](#performance)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## Overview

RiceGrep is an AI-enhanced code search tool that provides full compatibility with ripgrep while adding powerful intelligent search capabilities. It combines the speed and reliability of ripgrep with AI-powered query understanding, automatic spelling correction, and language-aware search improvements.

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
- **Natural Language Queries**: Search using plain English descriptions
- **Spelling Correction**: Automatic typo detection and correction
- **Language Awareness**: Programming language detection and context-aware ranking
- **Intelligent Reranking**: AI-powered result relevance scoring

### Advanced Functionality
- **Search Indexing**: Build and maintain search indexes for faster queries
- **Watch Mode**: Continuous monitoring with automatic index updates
- **Safe Replace**: Preview and execute find-replace operations safely
- **Interactive TUI**: Terminal user interface for enhanced exploration
- **Multiple Output Formats**: Text, JSON, and colored output options

### Performance & Scalability
- **Memory Mapping**: Efficient handling of large files
- **Parallel Processing**: Multi-core search execution
- **Incremental Indexing**: Fast updates for changed files
- **Configurable Limits**: Memory and performance tuning options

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

```bash
# Search for function definitions
ricegrep 'fn main' src/

# Case-insensitive search
ricegrep --ignore-case 'todo' .

# Search with line numbers
ricegrep --line-number 'error' logs/
```

### AI-Enhanced Search

```bash
# Natural language query
ricegrep --ai-enhanced 'find all database connection functions'

# With spelling correction
ricegrep --ai-enhanced 'find funtions that handle errors'
# Automatically corrects "funtions" to "functions"
```

### Indexing for Performance

```bash
# Build search index for faster queries
ricegrep --index-build .

# Search using the index
ricegrep 'println' .
# Automatically uses index if available
```

### Safe Replace Operations

```bash
# Preview changes before applying
ricegrep 'old_name' --replace 'new_name' --preview file.rs

# Apply the changes
ricegrep 'old_name' --replace 'new_name' --force file.rs
```

## Usage

### Basic Syntax

```bash
ricegrep [OPTIONS] <pattern> [path...]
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

#### Natural Language Queries
```bash
# Describe what you're looking for
ricegrep --ai-enhanced "find all HTTP request handlers"

# Complex queries
ricegrep --ai-enhanced "database models with validation"
```

#### Spelling Correction
```bash
# Automatic correction
ricegrep --ai-enhanced "find funtions"  # Corrects to "functions"

# Manual override
ricegrep --ai-enhanced --no-spelling-correction "funtions"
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

### Output Options

| Option | Description |
|--------|-------------|
| `--color <WHEN>` | When to use colors (never/auto/always) |
| `--no-heading` | Don't group matches by file |
| `-H, --with-filename` | Always show filenames |
| `--no-filename` | Never show filenames |
| `-o, --only-matching` | Show only matching parts |
| `--json` | Output in JSON format |
| `-q, --quiet` | Suppress all output |

### AI Options

| Option | Description |
|--------|-------------|
| `--ai-enhanced` | Enable AI-enhanced search |
| `--natural-language` | Force natural language processing |
| `--no-ai` | Disable AI features |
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
ricegrep --ai-enhanced "find all functions that validate user input"

# Cross-language understanding
ricegrep --ai-enhanced "database connection code in Python"

# Intent recognition
ricegrep --ai-enhanced "error handling patterns"
```

### Language Awareness

Automatic detection and optimization for programming languages:

```bash
# Rust-specific search
ricegrep --ai-enhanced "find async functions"  # Recognizes Rust async syntax

# Multi-language codebases
ricegrep "class" .  # Ranks results by language relevance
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
- Enable AI: `ricegrep --ai-enhanced "query"`
- Check configuration: Ensure `ai_enabled = true`
- Verify network: AI features may require internet for some models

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
- Disable AI temporarily: `ricegrep --no-ai "pattern"`
- Verify AI configuration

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
│   ├── main.rs          # CLI entry point
│   ├── lib.rs           # Library exports
│   ├── args.rs          # Command-line argument parsing
│   ├── search.rs        # Core search engine
│   ├── output.rs        # Result formatting
│   ├── config.rs        # Configuration management
│   ├── ai.rs            # AI integration
│   ├── language.rs      # Language detection
│   ├── spelling.rs      # Spelling correction
│   ├── replace.rs       # Replace operations
│   ├── watch.rs         # Watch mode
│   └── tui.rs           # Terminal UI
├── tests/               # Integration tests
└── README.md           # This documentation
```

### Testing

```bash
# Run all tests
cargo test

# Run specific test
cargo test test_name

# Run performance tests
cargo test --test performance_tests --release

# Run compatibility tests
cargo test --test compatibility_tests --release
```

### Adding Features

1. **CLI Options**: Add to `args.rs`
2. **Core Logic**: Implement in appropriate module
3. **Configuration**: Add to `config.rs`
4. **Tests**: Add unit and integration tests
5. **Documentation**: Update this file

### Performance Guidelines

- Keep startup time under 5 seconds
- Maintain <100ms response times for common operations
- Use memory mapping for files >1MB
- Implement parallel processing where beneficial
- Add appropriate caching layers

### Compatibility Requirements

- Maintain 100% ripgrep CLI compatibility
- Preserve exit codes and output formats
- Support all documented ripgrep features
- Handle edge cases gracefully

---

RiceGrep is developed as part of the RiceCoder project. For more information, see the main project documentation.