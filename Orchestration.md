# Multi-Project Orchestration

**Status**: ✅ Complete

**Phase**: Phase 6

**Last Updated**: December 6, 2025

---

## Overview

Multi-Project Orchestration enables you to manage and coordinate operations across multiple projects as a unified workspace. Instead of running commands in each project individually, you can create a workspace, add projects, and execute operations across all of them in parallel or sequentially.

**Key Benefit**: Manage complex multi-project systems (monorepos, microservices, full-stack apps) with a single command.

---

## Key Features

- **Workspace Management**: Create and manage multi-project workspaces
- **Cross-Project Operations**: Execute operations across multiple projects
- **Parallel Execution**: Run operations in parallel for faster builds
- **Dependency Management**: Track and resolve project dependencies
- **Batch Operations**: Build, test, and generate code for multiple projects
- **Project Discovery**: Automatic detection and indexing of projects
- **Aggregated Results**: Unified reporting across all projects
- **Real-Time Monitoring**: Monitor progress across projects

---

## Quick Start

### Create a Workspace

```bash
# Create a new workspace
ricecoder workspace create my-workspace

# Add projects to workspace
ricecoder workspace add-project ./frontend ./backend ./devops

# List projects in workspace
ricecoder workspace list-projects my-workspace
```

### Run Operations

```bash
# Build all projects in parallel
ricecoder orchestrate build --workspace my-workspace --parallel

# Run tests across all projects
ricecoder orchestrate test --workspace my-workspace

# Generate code for all projects
ricecoder orchestrate generate --workspace my-workspace --spec ./spec.md

# Analyze dependencies between projects
ricecoder orchestrate analyze-deps --workspace my-workspace
```

### View Results

```bash
# Get aggregated results
ricecoder orchestrate results --workspace my-workspace

# View detailed logs for specific project
ricecoder orchestrate logs --workspace my-workspace --project frontend

# Export results to file
ricecoder orchestrate results --workspace my-workspace --export json > results.json
```

---

## Workspace Management

### Creating Workspaces

```bash
# Create workspace with default settings
ricecoder workspace create my-workspace

# Create workspace with custom settings
ricecoder workspace create my-workspace \
  --parallel-jobs 8 \
  --timeout 600000 \
  --description "My multi-project workspace"
```

### Adding Projects

```bash
# Add single project
ricecoder workspace add-project ./project1

# Add multiple projects
ricecoder workspace add-project ./frontend ./backend ./devops

# Add projects with custom names
ricecoder workspace add-project ./frontend --name web
ricecoder workspace add-project ./backend --name api
```

### Managing Workspaces

```bash
# List all workspaces
ricecoder workspace list

# Show workspace details
ricecoder workspace show my-workspace

# List projects in workspace
ricecoder workspace list-projects my-workspace

# Remove project from workspace
ricecoder workspace remove-project my-workspace ./frontend

# Delete workspace
ricecoder workspace delete my-workspace
```

---

## Cross-Project Operations

### Build Operations

```bash
# Build all projects sequentially
ricecoder orchestrate build --workspace my-workspace

# Build all projects in parallel
ricecoder orchestrate build --workspace my-workspace --parallel

# Build specific projects
ricecoder orchestrate build --workspace my-workspace --projects frontend backend

# Build with custom build command
ricecoder orchestrate build --workspace my-workspace --command "cargo build --release"
```

### Test Operations

```bash
# Run tests across all projects
ricecoder orchestrate test --workspace my-workspace

# Run tests in parallel
ricecoder orchestrate test --workspace my-workspace --parallel

# Run specific test suite
ricecoder orchestrate test --workspace my-workspace --suite unit

# Run tests with coverage
ricecoder orchestrate test --workspace my-workspace --coverage
```

### Code Generation

```bash
# Generate code for all projects
ricecoder orchestrate generate --workspace my-workspace --spec ./spec.md

# Generate for specific projects
ricecoder orchestrate generate --workspace my-workspace \
  --projects frontend backend \
  --spec ./spec.md

# Generate with custom template
ricecoder orchestrate generate --workspace my-workspace \
  --spec ./spec.md \
  --template ./custom-template.hbs
```

### Refactoring

```bash
# Refactor across all projects
ricecoder orchestrate refactor --workspace my-workspace --pattern microservices

# Refactor specific projects
ricecoder orchestrate refactor --workspace my-workspace \
  --projects backend \
  --pattern microservices

# Preview refactoring changes
ricecoder orchestrate refactor --workspace my-workspace \
  --pattern microservices \
  --dry-run
```

---

## Dependency Management

### Analyzing Dependencies

```bash
# Analyze all dependencies
ricecoder orchestrate analyze-deps --workspace my-workspace

# Show dependency graph
ricecoder orchestrate analyze-deps --workspace my-workspace --graph

# Export dependency graph
ricecoder orchestrate analyze-deps --workspace my-workspace \
  --export dot > deps.dot
```

### Understanding Dependencies

```
Project Dependencies:
├── frontend
│   └── depends on: backend
├── backend
│   ├── depends on: database
│   └── depends on: cache
├── database
│   └── no dependencies
└── cache
    └── no dependencies
```

### Detecting Issues

```bash
# Detect circular dependencies
ricecoder orchestrate analyze-deps --workspace my-workspace --check-cycles

# Detect missing dependencies
ricecoder orchestrate analyze-deps --workspace my-workspace --check-missing

# Suggest dependency resolution
ricecoder orchestrate analyze-deps --workspace my-workspace --suggest-fixes
```

---

## Batch Operations

### Sequential Execution

```bash
# Execute operations in order
ricecoder orchestrate build --workspace my-workspace
ricecoder orchestrate test --workspace my-workspace
ricecoder orchestrate generate --workspace my-workspace --spec ./spec.md
```

### Parallel Execution

```bash
# Execute operations in parallel
ricecoder orchestrate build --workspace my-workspace --parallel
ricecoder orchestrate test --workspace my-workspace --parallel

# Control parallelism
ricecoder orchestrate build --workspace my-workspace --parallel --jobs 4
```

### Conditional Execution

```bash
# Run tests only if build succeeds
ricecoder orchestrate build --workspace my-workspace && \
ricecoder orchestrate test --workspace my-workspace

# Run generation only for specific projects
ricecoder orchestrate generate --workspace my-workspace \
  --projects frontend \
  --if-changed
```

---

## Configuration

### Workspace Configuration

Create `.ricecoder/workspace.yaml`:

```yaml
workspace:
  name: my-workspace
  description: "My multi-project workspace"
  
  # Parallel execution settings
  parallel:
    enabled: true
    max_jobs: 4
    timeout_ms: 300000
  
  # Project settings
  projects:
    - path: ./frontend
      name: web
      type: frontend
    - path: ./backend
      name: api
      type: backend
    - path: ./devops
      name: infra
      type: devops
  
  # Dependency settings
  dependencies:
    - from: frontend
      to: backend
    - from: backend
      to: database
  
  # Operation settings
  operations:
    build:
      command: "cargo build --release"
      timeout_ms: 600000
    test:
      command: "cargo test --all"
      timeout_ms: 300000
```

### Project Configuration

Each project can have its own configuration in `.agent/project.yaml`:

```yaml
project:
  name: frontend
  type: frontend
  
  # Build configuration
  build:
    command: "npm run build"
    output_dir: "dist"
  
  # Test configuration
  test:
    command: "npm test"
    coverage_threshold: 80
  
  # Dependencies
  dependencies:
    - ../backend
```

---

## Monitoring and Reporting

### Real-Time Monitoring

```bash
# Monitor orchestration progress
ricecoder orchestrate monitor --workspace my-workspace

# Watch specific operation
ricecoder orchestrate monitor --workspace my-workspace --operation build
```

### Viewing Results

```bash
# Show aggregated results
ricecoder orchestrate results --workspace my-workspace

# Show results for specific project
ricecoder orchestrate results --workspace my-workspace --project frontend

# Show results with details
ricecoder orchestrate results --workspace my-workspace --verbose
```

### Exporting Results

```bash
# Export to JSON
ricecoder orchestrate results --workspace my-workspace --export json > results.json

# Export to CSV
ricecoder orchestrate results --workspace my-workspace --export csv > results.csv

# Export to HTML report
ricecoder orchestrate results --workspace my-workspace --export html > report.html
```

---

## Common Workflows

### Workflow 1: Full-Stack Development

```bash
# Create workspace for full-stack app
ricecoder workspace create my-app
ricecoder workspace add-project ./frontend ./backend ./database

# Build all components
ricecoder orchestrate build --workspace my-app --parallel

# Run tests
ricecoder orchestrate test --workspace my-app --parallel

# Generate code from spec
ricecoder orchestrate generate --workspace my-app --spec ./spec.md

# View results
ricecoder orchestrate results --workspace my-app
```

### Workflow 2: Microservices Development

```bash
# Create workspace for microservices
ricecoder workspace create microservices
ricecoder workspace add-project ./auth-service ./api-service ./worker-service

# Analyze dependencies
ricecoder orchestrate analyze-deps --workspace microservices

# Build all services
ricecoder orchestrate build --workspace microservices --parallel

# Run tests
ricecoder orchestrate test --workspace microservices --parallel

# Deploy all services
ricecoder orchestrate deploy --workspace microservices
```

### Workflow 3: Monorepo Management

```bash
# Create workspace for monorepo
ricecoder workspace create monorepo
ricecoder workspace add-project ./packages/* ./apps/*

# Build all packages and apps
ricecoder orchestrate build --workspace monorepo --parallel

# Run tests with coverage
ricecoder orchestrate test --workspace monorepo --parallel --coverage

# Generate documentation
ricecoder orchestrate generate --workspace monorepo --spec ./docs.md
```

---

## Performance Optimization

### Parallel Execution

```bash
# Use all available CPU cores
ricecoder orchestrate build --workspace my-workspace --parallel

# Limit parallelism
ricecoder orchestrate build --workspace my-workspace --parallel --jobs 4

# Disable parallelism
ricecoder orchestrate build --workspace my-workspace --sequential
```

### Caching

```bash
# Enable build caching
ricecoder orchestrate build --workspace my-workspace --cache

# Clear cache
ricecoder orchestrate cache clear --workspace my-workspace

# Show cache statistics
ricecoder orchestrate cache stats --workspace my-workspace
```

### Resource Management

```bash
# Monitor resource usage
ricecoder orchestrate monitor --workspace my-workspace --resources

# Set memory limit
ricecoder orchestrate build --workspace my-workspace --memory-limit 4GB

# Set CPU limit
ricecoder orchestrate build --workspace my-workspace --cpu-limit 4
```

---

## Troubleshooting

### Project Not Found

**Problem**: Project not found in workspace

**Solutions**:
- Verify project path is correct: `ricecoder workspace list-projects my-workspace`
- Add project if missing: `ricecoder workspace add-project ./path`
- Check project exists: `ls -la ./path`

### Build Failures

**Problem**: Build fails for some projects

**Solutions**:
- View detailed logs: `ricecoder orchestrate logs --workspace my-workspace --project <name>`
- Run project build individually: `cd ./project && cargo build`
- Check project configuration: `cat .agent/project.yaml`

### Dependency Conflicts

**Problem**: Circular or missing dependencies detected

**Solutions**:
- Analyze dependencies: `ricecoder orchestrate analyze-deps --workspace my-workspace`
- Get suggestions: `ricecoder orchestrate analyze-deps --workspace my-workspace --suggest-fixes`
- Fix dependencies manually in configuration

### Timeout Issues

**Problem**: Operations timeout

**Solutions**:
- Increase timeout: `ricecoder orchestrate build --workspace my-workspace --timeout 600000`
- Run sequentially: `ricecoder orchestrate build --workspace my-workspace --sequential`
- Check resource usage: `ricecoder orchestrate monitor --workspace my-workspace --resources`

---

## Best Practices

### Workspace Organization

1. **Use Descriptive Names**: Name workspaces clearly (e.g., `my-app`, `microservices`)
2. **Group Related Projects**: Keep related projects in same workspace
3. **Document Dependencies**: Document project dependencies in configuration
4. **Version Control**: Commit workspace configuration to git

### Operation Execution

1. **Start with Sequential**: Use sequential execution first, then optimize with parallel
2. **Monitor Progress**: Use `monitor` command to watch long-running operations
3. **Check Results**: Always review results after operations
4. **Export Reports**: Export results for documentation and analysis

### Performance

1. **Use Parallel Execution**: Enable parallelism for independent projects
2. **Enable Caching**: Use caching to speed up repeated builds
3. **Limit Resources**: Set appropriate resource limits
4. **Monitor Performance**: Track performance metrics over time

---

## Advanced Topics

### Custom Operations

Create custom operations in workspace configuration:

```yaml
operations:
  custom-build:
    command: "cargo build --release && npm run build"
    timeout_ms: 600000
  
  custom-test:
    command: "cargo test && npm test"
    timeout_ms: 300000
```

### Conditional Execution

Execute operations conditionally:

```bash
# Run tests only if build succeeds
ricecoder orchestrate build --workspace my-workspace && \
ricecoder orchestrate test --workspace my-workspace

# Run generation only if tests pass
ricecoder orchestrate test --workspace my-workspace && \
ricecoder orchestrate generate --workspace my-workspace --spec ./spec.md
```

### Integration with CI/CD

Use orchestration in CI/CD pipelines:

```yaml
# GitHub Actions example
- name: Build all projects
  run: ricecoder orchestrate build --workspace my-workspace --parallel

- name: Run tests
  run: ricecoder orchestrate test --workspace my-workspace --parallel

- name: Generate code
  run: ricecoder orchestrate generate --workspace my-workspace --spec ./spec.md
```

---

## See Also

- [Domain-Specific Agents](./Domain-Agents.md) - Specialized agents for different domains
- [Learning System](./Learning-System.md) - System learns from your usage
- [Architecture Overview](./Architecture-Overview.md) - System architecture
- [Configuration Guide](./Configuration.md) - Configuration reference
- [CLI Commands](./CLI-Commands.md) - Command reference

---

*Last updated: December 6, 2025*
