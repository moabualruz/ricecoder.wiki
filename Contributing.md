# Contributing to RiceCoder

Thank you for your interest in contributing to RiceCoder! This guide will help you get started.

## Overview

This guide explains how to contribute to RiceCoder, including setting up your development environment, following code standards, writing tests, and submitting pull requests. Whether you want to fix bugs, add features, or improve documentation, this guide will help you contribute effectively.

## Code of Conduct

Please be respectful and constructive in all interactions. We're building a welcoming community.

## Getting Started

### 1. Fork and Clone

```bash
# Fork the repository on GitHub
# Clone your fork
git clone https://github.com/YOUR_USERNAME/ricecoder.git
cd ricecoder
```

### 2. Set Up Development Environment

```bash
# Install Rust (if not already installed)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Verify installation
rustc --version
cargo --version

# Build the project
cargo build

# Run tests
cargo test --all
```

### 3. Create a Branch

```bash
# Create a feature branch
git checkout -b feature/your-feature-name

# Or a bugfix branch
git checkout -b fix/your-bug-name
```

## Development Workflow

### 1. Make Your Changes

- Follow Rust idioms and conventions
- Write tests for new functionality
- Update documentation as needed
- Keep commits atomic and well-described

### 2. Run Tests

```bash
# Run all tests
cargo test --all

# Run tests for a specific crate
cargo test -p ricecoder-cli

# Run with output
cargo test --all -- --nocapture

# Run property-based tests
cargo test --all -- --test-threads=1
```

### 3. Check Code Quality

```bash
# Format code
cargo fmt --all

# Check formatting
cargo fmt --all -- --check

# Run clippy (linter)
cargo clippy --all -- -D warnings

# Check documentation
cargo doc --no-deps --open
```

### 4. Commit Your Changes

```bash
# Stage changes
git add .

# Commit with descriptive message
git commit -m "feat: add new feature

- Detailed description of changes
- Why this change was needed
- Any breaking changes or notes"
```

### 5. Push and Create PR

```bash
# Push to your fork
git push origin feature/your-feature-name

# Create a Pull Request on GitHub
# - Describe what you changed and why
# - Reference any related issues
# - Include screenshots/examples if applicable
```

## Contribution Guidelines

### Code Style

- Follow Rust naming conventions: `snake_case` for functions/variables, `PascalCase` for types
- Use `rustfmt` for formatting (enforced in CI)
- Use `clippy` for linting (zero warnings required)
- Write clear, descriptive variable and function names

### Testing

- Write tests for all new functionality
- Aim for 80%+ code coverage
- Include both unit and integration tests
- Use property-based tests for core logic
- Test error cases, not just happy paths

### Documentation

- Document all public APIs with doc comments
- Include examples in doc comments
- Update README if adding new features
- Update CHANGELOG with your changes

### Commits

- Keep commits atomic (one logical change per commit)
- Write descriptive commit messages
- Reference issues in commit messages: `Fixes #123`
- Use conventional commit format: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`

### Pull Requests

- Keep PRs focused on a single feature or fix
- Provide clear description of changes
- Include screenshots/examples if applicable
- Reference related issues
- Be responsive to review feedback

## Types of Contributions

### Bug Fixes

1. Create an issue describing the bug
2. Create a branch: `fix/bug-description`
3. Fix the bug with tests
4. Submit a PR with clear description

### Features

1. Check the [Development Roadmap](./Development-Roadmap) to see if it's planned
2. Create an issue to discuss the feature
3. Create a branch: `feature/feature-name`
4. Implement with tests and documentation
5. Submit a PR

### Documentation

1. Create a branch: `docs/documentation-update`
2. Update documentation files
3. Submit a PR

### Tests

1. Create a branch: `test/test-coverage`
2. Add tests for untested code
3. Submit a PR

## Working on Phase 2 Features

If you want to work on Phase 2 features, start here:

1. **Pick a feature** from [Development Roadmap](./Development-Roadmap)
2. **Read the spec** at `.kiro/specs/ricecoder-{feature}/`
3. **Start with requirements** - understand what needs to be built
4. **Review design** - understand how to build it
5. **Follow tasks** - implement step by step
6. **Write tests** - test as you go
7. **Submit PR** - when complete

### Phase 2 Features

- **Code Generation** - `.kiro/specs/ricecoder-generation/`
- **Multi-Agent** - `.kiro/specs/ricecoder-agents/`
- **Workflows** - `.kiro/specs/ricecoder-workflows/`
- **Execution** - `.kiro/specs/ricecoder-execution/`
- **Sessions** - `.kiro/specs/ricecoder-sessions/`
- **Modes** - `.kiro/specs/ricecoder-modes/`

## Review Process

### What Reviewers Look For

- ✅ Code follows style guidelines
- ✅ Tests are comprehensive
- ✅ Documentation is clear
- ✅ No clippy warnings
- ✅ Commits are well-described
- ✅ Changes align with project goals

### Responding to Feedback

- Be open to suggestions
- Ask for clarification if needed
- Make requested changes
- Push updates to your branch
- Respond to comments

## Common Issues

### "Clippy warnings"

```bash
# Fix clippy warnings
cargo clippy --all --fix

# Or manually fix them
cargo clippy --all -- -D warnings
```

### "Test failures"

```bash
# Run failing test with output
cargo test test_name -- --nocapture

# Run all tests
cargo test --all
```

### "Formatting issues"

```bash
# Format all code
cargo fmt --all
```

### "Documentation missing"

```bash
# Check for missing docs
cargo doc --no-deps

# Add doc comments to public items
/// This function does something
pub fn my_function() {
    // implementation
}
```

## Performance Considerations

When contributing, keep performance in mind:

- Avoid unnecessary allocations
- Use references instead of clones when possible
- Cache expensive computations
- Use async/await for I/O operations
- Profile before optimizing

## Security Considerations

- Never hardcode secrets or API keys
- Validate all external input
- Use secure libraries for cryptography
- Follow principle of least privilege
- Report security issues privately

## Questions?

- **GitHub Issues**: [Ask a question](https://github.com/moabualruz/ricecoder/issues)
- **GitHub Discussions**: [General discussion](https://github.com/moabualruz/ricecoder/discussions)
- **Discord**: [Community chat](https://discord.gg/your-invite)

## Recognition

Contributors are recognized in:
- CONTRIBUTORS.md file
- Release notes
- GitHub contributors page

Thank you for contributing to RiceCoder! 🎉

## See Also

- [Development Roadmap](./Development-Roadmap.md) - Feature roadmap and planned work
- [Architecture Overview](./Architecture-Overview.md) - System architecture and design
- [Quick Start Guide](./Quick-Start.md) - Get started with RiceCoder
- [Project Status](./Project-Status.md) - Current project status and metrics

---

*Last updated: December 3, 2025*
