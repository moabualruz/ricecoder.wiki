# Glossary

Essential terms and concepts used throughout RiceCoder.

## Overview

This glossary defines key terms and concepts used throughout RiceCoder documentation and codebase. Use this as a reference when you encounter unfamiliar terminology or want to understand domain-specific concepts.

## Core Concepts

### RiceCoder
A terminal-first, spec-driven coding assistant that helps developers write better code through research, analysis, and intelligent code generation.

### Spec (Specification)
A formal document defining what to build (requirements), how to build it (design), and the tasks to execute. Specs are the foundation of spec-driven development.

### Spec-Driven Development
A methodology where development is guided by formal specifications. Phases: Discovery → Requirements → Design → Tasks → Execution.

### Steering
Project-level rules and standards (YAML or Markdown) that guide AI behavior and enforce consistency. Located in `.kiro/steering/`.

### Mode
A configuration profile that customizes agent behavior, tools, and prompts for specific use cases (Code, Ask, Vibe, Think More).

## AI & Providers

### Provider
An AI service provider (OpenAI, Anthropic, GitHub Copilot, Ollama, etc.) that generates code and responses.

### OpenAI
AI provider offering GPT-4, GPT-3.5, and other models. Requires API key.

### Anthropic
AI provider offering Claude models. Requires API key.

### Ollama
Local AI model runner for privacy-first, offline-capable development. Runs on your machine.

### OpenCode Zen
A curated set of AI models tested and verified by the OpenCode team for coding tasks.

### MCP (Model Context Protocol)
A protocol for extending agents with custom tools and services. Enables integration with external systems.

### Token
A unit of text used by AI models. Roughly 4 characters = 1 token. Important for cost and context limits.

### Context
The information provided to an AI model to help it understand your project and generate relevant code. Includes project structure, code samples, specifications, etc.

### Context Compaction
Technique to reduce context size while preserving important information. Enables working with large projects within token limits.

### Streaming
Real-time delivery of AI responses character-by-character, enabling responsive UI and faster perceived performance.

## Development Concepts

### Requirement
A formal statement of what the system must do. Written as user stories with acceptance criteria.

### Acceptance Criteria
Specific, testable conditions that must be met for a requirement to be satisfied. Format: "WHEN [condition] THEN [outcome]"

### Design
Technical specification of how to implement requirements. Includes architecture, data models, algorithms, and integration points.

### Task
A concrete, implementable unit of work. Tasks are hierarchical and build incrementally on previous tasks.

### Property-Based Testing
Testing approach that validates universal properties across many randomly-generated inputs. More comprehensive than example-based testing.

### Unit Test
Test of a single function or component in isolation.

### Integration Test
Test of multiple components working together.

### Code Review
Analysis of code for quality, correctness, security, and adherence to standards.

## File & Storage Concepts

### Global Knowledge Base
User-level reusable resources at `~/.ricecoder/` (customizable via `RICECODER_HOME` environment variable).

### Project Knowledge Base
Project-specific resources at `./.agent/` directory.

### Industry-Standard Files
Common AI agent configuration files that RiceCoder can read:
- `.cursorrules` - Cursor IDE rules
- `CLAUDE.md` - Claude-specific instructions
- `AGENTS.md` - Agent configuration
- `.aider.conf.yml` - Aider configuration

### Boilerplate
A project scaffold with pre-configured structure, dependencies, and conventions. Used to bootstrap new projects.

### Template
A code template with placeholders for variable substitution. Used for code generation.

### Placeholder
A variable in a template that gets substituted with actual values. Examples: `{{Name}}`, `{{name}}`, `{{NAME}}`, `{{name-kebab}}`, `{{name_snake}}`.

### Atomic Write
File write operation that is all-or-nothing. Either the entire file is written successfully, or nothing is written. Prevents partial/corrupted files.

### Backup
Automatic copy of a file before modification. Enables rollback if needed.

### Rollback
Reverting a file to its previous state using a backup.

## Agent & Workflow Concepts

### Agent
A specialized AI assistant with custom prompts, models, and tool access. Examples: Code Review Agent, Test Generation Agent.

### Multi-Agent Framework
System for coordinating multiple specialized agents to work together on complex tasks.

### Workflow
A sequence of steps (agents, tasks, decisions) that automate complex development processes.

### Execution Plan
A detailed plan for executing a workflow, including risk assessment and validation.

### Session
A conversation or work session with RiceCoder. Sessions can be persisted and resumed.

### Custom Command
User-defined shell command with templates and arguments. Can be executed from chat.

## Permission & Security Concepts

### Permission
Fine-grained access control for tools. Values: allow (always), ask (prompt user), deny (never).

### Tool
A capability that RiceCoder can perform. Examples: file-write, file-delete, shell-execute, git-commit.

### Audit Trail
Log of all operations and permission decisions for security and debugging.

## Interface Concepts

### CLI (Command-Line Interface)
Text-based interface for running commands. Examples: `rice init`, `rice chat`, `rice gen`.

### TUI (Terminal User Interface)
Interactive terminal interface with widgets, colors, and mouse support. Used for chat and interactive features.

### LSP (Language Server Protocol)
Protocol for providing language-specific features (completion, diagnostics, etc.) to editors.

### Ghost Text
Inline code suggestion that appears as grayed-out text. User can accept with Tab or dismiss.

### Diff
Visual representation of changes between two versions of a file. Shows additions, deletions, and modifications.

## Quality Concepts

### Code Quality
Measure of code correctness, maintainability, and adherence to standards. Assessed through testing, linting, and review.

### Linting
Automated analysis of code for style violations, potential bugs, and best practice violations.

### Type Safety
Using a language's type system to catch errors at compile-time rather than runtime.

### Test Coverage
Percentage of code that is executed by tests. Higher coverage indicates more thorough testing.

### Deterministic
Producing the same output for the same input, every time. Important for testing and reproducibility.

## Language & Framework Concepts

### Rust
Systems programming language known for memory safety, performance, and strong type system. RiceCoder is written in Rust.

### Ratatui
Rust library for building terminal user interfaces (TUIs).

### Clap
Rust library for building command-line interfaces (CLIs).

### Proptest
Rust library for property-based testing.

### Thiserror
Rust library for defining custom error types.

## Workflow Concepts

### Research-First
Approach of analyzing project context before generating code. Ensures generated code fits the project's style and patterns.

### Spec-Driven
Approach of defining specifications before implementation. Ensures clear requirements and design before coding.

### Approval Workflow
Process of showing changes to user for review and approval before applying them.

### Preview
Showing proposed changes (usually as a diff) before applying them.

## Performance Concepts

### Latency
Time delay between user action and response. Lower is better.

### Throughput
Amount of work completed per unit time. Higher is better.

### Memory Usage
Amount of RAM consumed by the application. Lower is better.

### Token Efficiency
Minimizing tokens used while preserving important context. Important for cost and performance.

## See Also

- [Quick Start Guide](./Quick-Start.md) - Get started with RiceCoder
- [Configuration Guide](./Configuration.md) - Configuration options and setup
- [Architecture Overview](./Architecture-Overview.md) - System architecture and design
- [FAQ](./FAQ.md) - Frequently asked questions

---

*Last updated: December 3, 2025*
