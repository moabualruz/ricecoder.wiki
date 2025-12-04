# Installation & Setup

Get RiceCoder installed and configured for your system.

## Overview

This guide walks you through installing RiceCoder on your system and configuring it for your first use. It covers system requirements, installation methods for different platforms, post-installation setup, and troubleshooting common installation issues.

## System Requirements

- **OS**: Linux, macOS, or Windows
- **Rust**: 1.75+ (for building from source)
- **Git**: For version control integration
- **Terminal**: Any modern terminal (bash, zsh, fish, PowerShell)

## Installation Methods

### Method 1: From Source (Recommended for Development)

```bash
# Clone the repository
git clone https://github.com/moabualruz/ricecoder.git
cd ricecoder

# Build and install
cargo install --path projects/ricecoder

# Verify installation
rice --version
```

### Method 2: Using Cargo

```bash
cargo install ricecoder
```

### Method 3: Pre-built Binaries

Coming soon! Pre-built binaries for Linux, macOS, and Windows.

## Post-Installation Setup

### 1. Initialize RiceCoder

```bash
rice init
```

This creates:
- `~/.ricecoder/` - Global configuration directory
- `.agent/` - Project-specific configuration (in current directory)

### 2. Configure Your AI Provider

Choose one of the following:

#### Option A: OpenAI

```bash
# Get your API key from https://platform.openai.com/api-keys
export OPENAI_API_KEY="your-api-key"

# Configure RiceCoder
rice config set provider openai
rice config set model gpt-4
```

#### Option B: Anthropic

```bash
# Get your API key from https://console.anthropic.com/
export ANTHROPIC_API_KEY="your-api-key"

# Configure RiceCoder
rice config set provider anthropic
rice config set model claude-3-opus
```

#### Option C: Local Models (Ollama)

```bash
# Install Ollama from https://ollama.ai
# On macOS:
brew install ollama

# On Linux:
curl https://ollama.ai/install.sh | sh

# On Windows:
# Download from https://ollama.ai/download

# Start Ollama service
ollama serve

# In another terminal, pull a model
ollama pull mistral

# Configure RiceCoder
rice config set provider ollama
rice config set model mistral
rice config set ollama-url http://localhost:11434
```

### 3. Verify Configuration

```bash
# Show current configuration
rice config show

# Test connection to provider
rice chat --test
```

## Environment Variables

### Required

- `OPENAI_API_KEY` - For OpenAI provider
- `ANTHROPIC_API_KEY` - For Anthropic provider

### Optional

- `RICECODER_HOME` - Custom location for global config (default: `~/.ricecoder/`)
- `RICECODER_LOG_LEVEL` - Logging level (debug, info, warn, error)
- `RICECODER_OFFLINE` - Enable offline mode (true/false)

### Example

```bash
# Set environment variables
export OPENAI_API_KEY="sk-..."
export RICECODER_HOME="$HOME/.config/ricecoder"
export RICECODER_LOG_LEVEL="debug"

# Start RiceCoder
rice chat
```

## Configuration Files

### Global Configuration

Located at `~/.ricecoder/config.yaml`:

```yaml
# AI Provider Configuration
provider: openai
model: gpt-4
api-key: ${OPENAI_API_KEY}

# UI Configuration
theme: dracula
colors: true

# Behavior Configuration
offline-mode: false
auto-approve: false
```

### Project Configuration

Located at `.agent/config.yaml`:

```yaml
# Project-specific settings
project-name: my-project
language: rust

# Custom commands
commands:
  test:
    command: cargo test
    description: Run tests
  build:
    command: cargo build --release
    description: Build release binary

# Permissions
permissions:
  file-write: ask
  file-delete: deny
  shell-execute: ask
```

### Steering Files

Located at `.kiro/steering/`:

```yaml
# Project-level rules and standards
standards:
  language: rust
  style: idiomatic
  testing: comprehensive

# AI behavior customization
ai:
  model: gpt-4
  temperature: 0.7
  max-tokens: 2000
```

## Troubleshooting

### "Command not found: rice"

Make sure Rust and Cargo are installed:

```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Verify installation
rustc --version
cargo --version

# Try installation again
cargo install ricecoder
```

### "API key not found"

Set your API key as an environment variable:

```bash
# For OpenAI
export OPENAI_API_KEY="your-api-key"

# For Anthropic
export ANTHROPIC_API_KEY="your-api-key"

# Verify
echo $OPENAI_API_KEY
```

### "Connection refused" (Ollama)

Make sure Ollama is running:

```bash
# Start Ollama service
ollama serve

# In another terminal, verify it's running
curl http://localhost:11434/api/tags
```

### "Model not found"

Pull the model first:

```bash
# List available models
ollama list

# Pull a model
ollama pull mistral

# Verify
ollama list
```

### "Permission denied"

Check file permissions:

```bash
# Check .agent directory
ls -la .agent/

# Fix permissions if needed
chmod 755 .agent/
chmod 644 .agent/config.yaml
```

### "Out of memory"

RiceCoder uses more memory with large projects. Try:

```bash
# Reduce context size
rice config set max-context 4000

# Use a smaller model
rice config set model gpt-3.5-turbo

# Use local models (Ollama) for lower memory usage
rice config set provider ollama
```

## Uninstallation

### Remove RiceCoder

```bash
# If installed via cargo
cargo uninstall ricecoder

# If built from source
cd ricecoder
cargo uninstall --path projects/ricecoder
```

### Remove Configuration

```bash
# Remove global configuration
rm -rf ~/.ricecoder/

# Remove project configuration
rm -rf .agent/
```

## Next Steps

1. **[Quick Start Guide](./Quick-Start)** - Your first project
2. **[Configuration Guide](./Configuration)** - Customize RiceCoder
3. **[CLI Commands](./CLI-Commands)** - Learn all commands
4. **[Spec-Driven Development](./Spec-Driven-Development)** - Master specs

## Getting Help

- **Documentation**: [RiceCoder Wiki](./Home)
- **Issues**: [GitHub Issues](https://github.com/moabualruz/ricecoder/issues)
- **Discussions**: [GitHub Discussions](https://github.com/moabualruz/ricecoder/discussions)

## See Also

- [Quick Start Guide](./Quick-Start.md) - Get started in 5 minutes
- [Configuration Guide](./Configuration.md) - Detailed configuration options
- [AI Providers Guide](./AI-Providers.md) - Provider setup and comparison
- [Local Models Guide](./Local-Models.md) - Using Ollama for local models
- [Troubleshooting Guide](./Troubleshooting.md) - Common issues and solutions

---

*Last updated: December 3, 2025*
