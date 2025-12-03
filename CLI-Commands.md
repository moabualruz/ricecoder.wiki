# CLI Commands Reference

**Status**: ✅ Complete

**Last Updated**: December 3, 2025

---

## Overview

RiceCoder provides a comprehensive command-line interface for all major operations. All commands follow the `rice <command> [options]` pattern and support global flags for controlling output verbosity and behavior.

### Global Flags

All commands support these global options:

- `-v, --verbose` - Enable verbose output for detailed information
- `-q, --quiet` - Minimize output, show only essential information
- `--dry-run` - Preview changes without applying them
- `--help` - Show help information for a command
- `--version` - Show RiceCoder version

---

## Project Commands

### rice init

Initialize a new RiceCoder project with default configuration.

**Syntax**:
```bash
rice init [PATH]
```

**Description**:
Creates a new RiceCoder project in the specified directory (or current directory if not specified). Sets up the project structure, configuration files, and default settings.

**Options**:
- `PATH` - Project directory path (optional, defaults to current directory)

**Examples**:

Initialize project in current directory:
```bash
rice init
```

Initialize project in a specific directory:
```bash
rice init ./my-project
```

Initialize with verbose output:
```bash
rice init --verbose
```

**Related Commands**:
- [`rice config`](#rice-config) - Configure project settings
- [`rice tui`](#rice-tui) - Launch the interactive interface

---

## Code Generation Commands

### rice gen

Generate code from a specification file.

**Syntax**:
```bash
rice gen <SPEC> [options]
```

**Description**:
Generates code based on a specification file. The specification can be in YAML or Markdown format and should contain requirements, design, and task definitions.

**Arguments**:
- `SPEC` - Path to specification file (required)

**Options**:
- `-p, --provider <PROVIDER>` - AI provider to use (openai, anthropic, local)
- `-m, --model <MODEL>` - Specific model to use
- `--dry-run` - Preview generated code without writing files

**Examples**:

Generate code from a spec file:
```bash
rice gen ./specs/my-feature.md
```

Generate using a specific provider:
```bash
rice gen ./specs/my-feature.md --provider anthropic
```

Generate using a specific model:
```bash
rice gen ./specs/my-feature.md --model gpt-4
```

Preview generated code without writing:
```bash
rice gen ./specs/my-feature.md --dry-run
```

**Related Commands**:
- [`rice chat`](#rice-chat) - Interactive chat for free-form assistance
- [`rice review`](#rice-review) - Review generated code

---

## Chat Commands

### rice chat

Enter interactive chat mode for free-form coding assistance.

**Syntax**:
```bash
rice chat [MESSAGE] [options]
```

**Description**:
Launches an interactive chat session where you can ask questions, request code generation, and get AI-powered coding assistance. The chat is spec-aware and understands your project context.

**Arguments**:
- `MESSAGE` - Initial message to send (optional)

**Options**:
- `-p, --provider <PROVIDER>` - AI provider to use (openai, anthropic, local)
- `-m, --model <MODEL>` - Specific model to use

**Examples**:

Start interactive chat:
```bash
rice chat
```

Start chat with an initial message:
```bash
rice chat "How do I implement error handling?"
```

Start chat with a specific provider:
```bash
rice chat --provider local
```

Start chat with a specific model:
```bash
rice chat --model claude-3-opus
```

**Related Commands**:
- [`rice gen`](#rice-gen) - Generate code from specifications
- [`rice tui`](#rice-tui) - Launch the full terminal interface

---

## Code Review Commands

### rice review

Review code for improvements and best practices.

**Syntax**:
```bash
rice review <FILE> [options]
```

**Description**:
Analyzes code and provides suggestions for improvements, best practices, and potential issues. Generates a detailed review report with actionable recommendations.

**Arguments**:
- `FILE` - File to review (required)

**Options**:
- `-p, --provider <PROVIDER>` - AI provider to use
- `-m, --model <MODEL>` - Specific model to use

**Examples**:

Review a file:
```bash
rice review src/main.rs
```

Review with verbose output:
```bash
rice review src/main.rs --verbose
```

Review using a specific provider:
```bash
rice review src/main.rs --provider anthropic
```

**Related Commands**:
- [`rice refactor`](#rice-refactor) - Refactor code with AI assistance
- [`rice chat`](#rice-chat) - Discuss code improvements interactively

---

### rice refactor

Refactor existing code using AI assistance.

**Syntax**:
```bash
rice refactor <FILE> [options]
```

**Description**:
Analyzes code and suggests refactoring improvements. Can automatically apply refactoring changes or preview them first.

**Arguments**:
- `FILE` - File to refactor (required)

**Options**:
- `-p, --provider <PROVIDER>` - AI provider to use
- `-m, --model <MODEL>` - Specific model to use
- `--dry-run` - Preview refactoring without applying changes

**Examples**:

Refactor a file:
```bash
rice refactor src/utils.rs
```

Preview refactoring without applying:
```bash
rice refactor src/utils.rs --dry-run
```

Refactor with a specific provider:
```bash
rice refactor src/utils.rs --provider local
```

**Related Commands**:
- [`rice review`](#rice-review) - Review code for improvements
- [`rice chat`](#rice-chat) - Discuss refactoring interactively

---

## Configuration Commands

### rice config

View and manage RiceCoder configuration.

**Syntax**:
```bash
rice config [ACTION] [options]
```

**Description**:
Manage RiceCoder configuration settings. View current settings, get specific values, or set new values.

**Subcommands**:

#### rice config list

Display all configuration settings.

**Syntax**:
```bash
rice config list
```

**Examples**:
```bash
rice config list
rice config list --verbose
```

#### rice config get

Get a specific configuration value.

**Syntax**:
```bash
rice config get <KEY>
```

**Arguments**:
- `KEY` - Configuration key (e.g., `provider.default`, `storage.mode`)

**Examples**:
```bash
rice config get provider.default
rice config get storage.mode
```

#### rice config set

Set a configuration value.

**Syntax**:
```bash
rice config set <KEY> <VALUE>
```

**Arguments**:
- `KEY` - Configuration key
- `VALUE` - Configuration value

**Examples**:
```bash
rice config set provider.default anthropic
rice config set storage.mode local
```

**Related Commands**:
- [`rice init`](#rice-init) - Initialize project with default configuration
- [`rice tui`](#rice-tui) - Configure settings through the UI

---

## Session Commands

### rice sessions

Manage RiceCoder sessions.

**Syntax**:
```bash
rice sessions [ACTION]
```

**Description**:
Create, manage, and switch between sessions. Sessions persist your chat history, context, and settings.

**Subcommands**:

#### rice sessions list

List all sessions.

**Syntax**:
```bash
rice sessions list
```

**Examples**:
```bash
rice sessions list
rice sessions list --verbose
```

#### rice sessions create

Create a new session.

**Syntax**:
```bash
rice sessions create <NAME>
```

**Arguments**:
- `NAME` - Session name

**Examples**:
```bash
rice sessions create my-project
rice sessions create feature-development
```

#### rice sessions delete

Delete a session.

**Syntax**:
```bash
rice sessions delete <ID>
```

**Arguments**:
- `ID` - Session ID

**Examples**:
```bash
rice sessions delete session-123
```

#### rice sessions rename

Rename a session.

**Syntax**:
```bash
rice sessions rename <ID> <NAME>
```

**Arguments**:
- `ID` - Session ID
- `NAME` - New session name

**Examples**:
```bash
rice sessions rename session-123 new-name
```

#### rice sessions switch

Switch to a session.

**Syntax**:
```bash
rice sessions switch <ID>
```

**Arguments**:
- `ID` - Session ID

**Examples**:
```bash
rice sessions switch session-123
```

#### rice sessions info

Show session information.

**Syntax**:
```bash
rice sessions info <ID>
```

**Arguments**:
- `ID` - Session ID

**Examples**:
```bash
rice sessions info session-123
```

**Related Commands**:
- [`rice chat`](#rice-chat) - Start a chat session
- [`rice tui`](#rice-tui) - Manage sessions through the UI

---

## Custom Commands

### rice custom

Manage and execute custom commands.

**Syntax**:
```bash
rice custom [ACTION]
```

**Description**:
Create, manage, and execute custom commands. Custom commands allow you to define reusable workflows and shortcuts.

**Subcommands**:

#### rice custom list

Display all available custom commands.

**Syntax**:
```bash
rice custom list
```

**Examples**:
```bash
rice custom list
rice custom list --verbose
```

#### rice custom info

Show information for a specific custom command.

**Syntax**:
```bash
rice custom info <NAME>
```

**Arguments**:
- `NAME` - Command name

**Examples**:
```bash
rice custom info build-and-test
```

#### rice custom run

Execute a custom command.

**Syntax**:
```bash
rice custom run <NAME> [ARGS...]
```

**Arguments**:
- `NAME` - Command name
- `ARGS` - Arguments to pass to the command (optional)

**Examples**:
```bash
rice custom run build-and-test
rice custom run deploy --environment production
```

#### rice custom load

Load custom commands from a file.

**Syntax**:
```bash
rice custom load <FILE>
```

**Arguments**:
- `FILE` - Path to command definition file (JSON or Markdown)

**Examples**:
```bash
rice custom load ./commands.json
rice custom load ./commands.md
```

#### rice custom search

Search for custom commands by name or description.

**Syntax**:
```bash
rice custom search <QUERY>
```

**Arguments**:
- `QUERY` - Search query

**Examples**:
```bash
rice custom search build
rice custom search test
```

**Related Commands**:
- [`rice config`](#rice-config) - Configure custom command settings
- [`rice chat`](#rice-chat) - Create custom commands interactively

---

## Interface Commands

### rice tui

Launch the terminal user interface.

**Syntax**:
```bash
rice tui [options]
```

**Description**:
Launches the beautiful, interactive terminal user interface. The TUI provides a full-featured chat interface with syntax highlighting, themes, and keyboard shortcuts.

**Options**:
- `-t, --theme <THEME>` - Theme to use (dark, light, monokai, dracula, nord)
- `--vim-mode` - Enable vim keybindings
- `-c, --config <CONFIG>` - Custom config file path
- `-p, --provider <PROVIDER>` - AI provider to use
- `-m, --model <MODEL>` - Specific model to use

**Examples**:

Launch TUI with default settings:
```bash
rice tui
```

Launch TUI with a specific theme:
```bash
rice tui --theme dracula
```

Launch TUI with vim keybindings:
```bash
rice tui --vim-mode
```

Launch TUI with a specific provider:
```bash
rice tui --provider local
```

Launch TUI with custom config:
```bash
rice tui --config ~/.ricecoder/custom-config.yaml
```

**Related Commands**:
- [`rice chat`](#rice-chat) - Start chat from command line
- [`rice config`](#rice-config) - Configure TUI settings

---

## Utility Commands

### rice completions

Generate shell completion scripts.

**Syntax**:
```bash
rice completions <SHELL>
```

**Description**:
Generates shell completion scripts for bash, zsh, fish, or PowerShell. Use these to enable tab completion in your shell.

**Arguments**:
- `SHELL` - Shell to generate completions for (bash, zsh, fish, powershell)

**Examples**:

Generate bash completions:
```bash
rice completions bash
```

Generate zsh completions:
```bash
rice completions zsh
```

Generate fish completions:
```bash
rice completions fish
```

Generate PowerShell completions:
```bash
rice completions powershell
```

Install bash completions:
```bash
rice completions bash | sudo tee /etc/bash_completion.d/rice
```

**Related Commands**:
- [`rice --help`](#overview) - Show general help
- [`rice <command> --help`](#overview) - Show command-specific help

---

## Command Categories

### By Purpose

**Project Setup**:
- [`rice init`](#rice-init) - Initialize a new project

**Code Generation**:
- [`rice gen`](#rice-gen) - Generate code from specifications

**Interactive Development**:
- [`rice chat`](#rice-chat) - Interactive chat mode
- [`rice tui`](#rice-tui) - Terminal user interface

**Code Analysis**:
- [`rice review`](#rice-review) - Review code
- [`rice refactor`](#rice-refactor) - Refactor code

**Configuration**:
- [`rice config`](#rice-config) - Manage configuration
- [`rice sessions`](#rice-sessions) - Manage sessions
- [`rice custom`](#rice-custom) - Manage custom commands

**Utilities**:
- [`rice completions`](#rice-completions) - Generate shell completions

### By Frequency

**Most Common**:
1. `rice chat` - Interactive assistance
2. `rice gen` - Generate code from specs
3. `rice review` - Review code

**Regular Use**:
1. `rice config` - Manage settings
2. `rice sessions` - Manage sessions
3. `rice tui` - Full interface

**Occasional Use**:
1. `rice init` - Project setup
2. `rice refactor` - Code refactoring
3. `rice custom` - Custom commands

---

## Tips and Tricks

### Using Global Flags

Combine global flags with any command:

```bash
# Verbose output for debugging
rice gen ./spec.md --verbose

# Quiet output for scripts
rice config list --quiet

# Preview changes before applying
rice refactor src/main.rs --dry-run
```

### Chaining Commands

Use shell features to chain commands:

```bash
# Generate code and then review it
rice gen ./spec.md && rice review src/generated.rs

# List sessions and switch to one
rice sessions list && rice sessions switch session-123
```

### Using Environment Variables

Set environment variables to configure behavior:

```bash
# Set default provider
export RICECODER_PROVIDER=anthropic

# Set default model
export RICECODER_MODEL=claude-3-opus

# Enable verbose logging
export RICECODER_VERBOSE=1
```

### Shell Completion

Enable shell completion for faster command entry:

```bash
# Bash
eval "$(rice completions bash)"

# Zsh
eval "$(rice completions zsh)"

# Fish
rice completions fish | source
```

---

## Troubleshooting

### Command Not Found

If you get "command not found" error:

1. Verify RiceCoder is installed: `rice --version`
2. Check PATH includes RiceCoder binary location
3. Try full path: `/path/to/rice <command>`

### Permission Denied

If you get permission errors:

1. Check file permissions: `ls -la <file>`
2. Ensure you have read/write access to project directory
3. Try with `--dry-run` first to preview changes

### Provider/Model Not Available

If you get provider or model errors:

1. Check configuration: `rice config list`
2. Verify API keys are set: `rice config get provider.openai.api_key`
3. Check internet connection for cloud providers
4. For local models, verify Ollama is running

### Configuration Issues

If configuration seems wrong:

1. List all settings: `rice config list`
2. Check specific value: `rice config get <key>`
3. Reset to defaults: `rice init --force`
4. Check config file location: `~/.ricecoder/config.yaml`

---

## See Also

- [Configuration Guide](./Configuration.md) - Detailed configuration documentation
- [TUI Interface Guide](./TUI-Interface.md) - Terminal interface documentation
- [AI Providers Guide](./AI-Providers.md) - Provider setup and configuration
- [Quick Start](./Quick-Start.md) - Getting started with RiceCoder
- [FAQ](./FAQ.md) - Frequently asked questions

---

*Last updated: December 3, 2025*
