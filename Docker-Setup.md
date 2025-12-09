# Docker Setup Guide

**Status**: ✅ Complete

**Last Updated**: December 9, 2025

---

## Overview

RiceCoder can be run in Docker containers for isolated, reproducible environments. This guide covers building, running, and configuring RiceCoder in Docker.

## Quick Start

### Build the Docker Image

```bash
# Clone the repository
git clone https://github.com/moabualruz/ricecoder.git
cd ricecoder

# Build the Docker image
docker build -t ricecoder:latest .

# Verify the image was built
docker images | grep ricecoder
```

### Run Basic Commands

```bash
# Display version
docker run --rm ricecoder:latest --version

# Display help
docker run --rm ricecoder:latest --help

# Initialize configuration
docker run --rm ricecoder:latest init
```

## Docker Image Details

### Image Specifications

- **Base Image**: Alpine Linux 3.18 (minimal, ~5 MB)
- **Binary**: Statically linked (MUSL), no external dependencies
- **Size**: ~50-100 MB (including Rust build artifacts)
- **User**: Non-root user (ricecoder:1000) for security
- **Entrypoint**: tini (proper signal handling)

### Multi-Stage Build

The Dockerfile uses a multi-stage build for efficiency:

1. **Builder Stage**: Rust 1.75 with build tools
   - Installs dependencies (pkg-config, libssl-dev, musl-tools)
   - Compiles with static linking (MUSL)
   - Produces statically linked binary

2. **Runtime Stage**: Alpine Linux 3.18
   - Minimal base image
   - Only runtime dependencies (ca-certificates, tini)
   - Non-root user for security
   - Final image size: ~50-100 MB

## Running RiceCoder in Docker

### Basic Usage

```bash
# Run with default help command
docker run ricecoder:latest

# Run specific command
docker run ricecoder:latest --version
docker run ricecoder:latest --help
```

### Interactive Mode

```bash
# Run interactive chat
docker run -it ricecoder:latest chat

# Run with TTY allocation
docker run -it --rm ricecoder:latest chat
```

### Volume Mounting

Mount your workspace directory to access files:

```bash
# Mount current directory as /workspace
docker run -it -v $(pwd):/workspace ricecoder:latest chat

# Mount specific directory
docker run -it -v /path/to/project:/workspace ricecoder:latest chat

# Mount with read-only access
docker run -it -v $(pwd):/workspace:ro ricecoder:latest chat
```

### Environment Variables

Pass environment variables to the container:

```bash
# Set OpenAI API key
docker run -e OPENAI_API_KEY="sk-..." ricecoder:latest chat

# Set multiple variables
docker run \
  -e OPENAI_API_KEY="sk-..." \
  -e RICECODER_LOG_LEVEL="debug" \
  ricecoder:latest chat

# Load from .env file
docker run --env-file .env ricecoder:latest chat
```

### Configuration Files

Mount configuration files into the container:

```bash
# Mount global config
docker run -v ~/.ricecoder:/home/ricecoder/.ricecoder ricecoder:latest chat

# Mount project config
docker run -v $(pwd)/.agent:/workspace/.agent ricecoder:latest chat

# Mount both
docker run \
  -v ~/.ricecoder:/home/ricecoder/.ricecoder \
  -v $(pwd)/.agent:/workspace/.agent \
  -v $(pwd):/workspace \
  ricecoder:latest chat
```

## Advanced Usage

### Custom Image Tags

```bash
# Build with version tag
docker build -t ricecoder:v0.1.6 .

# Build with multiple tags
docker build -t ricecoder:latest -t ricecoder:v0.1.6 .

# Tag existing image
docker tag ricecoder:latest ricecoder:v0.1.6
```

### Running as Daemon

```bash
# Run in background
docker run -d --name ricecoder-daemon ricecoder:latest

# View logs
docker logs ricecoder-daemon

# Stop container
docker stop ricecoder-daemon

# Remove container
docker rm ricecoder-daemon
```

### Docker Compose

Create a `docker-compose.yml` file:

```yaml
version: '3.8'

services:
  ricecoder:
    build: .
    image: ricecoder:latest
    container_name: ricecoder
    stdin_open: true
    tty: true
    volumes:
      - .:/workspace
      - ~/.ricecoder:/home/ricecoder/.ricecoder
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - RICECODER_LOG_LEVEL=info
    working_dir: /workspace
    command: chat
```

Run with Docker Compose:

```bash
# Start container
docker-compose up

# Run command
docker-compose run ricecoder --version

# Stop container
docker-compose down
```

### Network Access

```bash
# Expose port for services
docker run -p 8080:8080 ricecoder:latest

# Connect to host network
docker run --network host ricecoder:latest

# Create custom network
docker network create ricecoder-net
docker run --network ricecoder-net ricecoder:latest
```

## Configuration

### Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `OPENAI_API_KEY` | OpenAI API key | `sk-...` |
| `ANTHROPIC_API_KEY` | Anthropic API key | `sk-ant-...` |
| `RICECODER_HOME` | Config directory | `/home/ricecoder/.ricecoder` |
| `RICECODER_LOG_LEVEL` | Log level | `debug`, `info`, `warn`, `error` |
| `RICECODER_OFFLINE` | Offline mode | `true`, `false` |

### Configuration Files

Mount configuration files:

```bash
# Global config (~/.ricecoder/config.yaml)
docker run -v ~/.ricecoder:/home/ricecoder/.ricecoder ricecoder:latest

# Project config (.agent/config.yaml)
docker run -v $(pwd)/.agent:/workspace/.agent ricecoder:latest

# Steering files (.kiro/steering/)
docker run -v $(pwd)/.kiro:/workspace/.kiro ricecoder:latest
```

## Troubleshooting

### "Cannot connect to Docker daemon"

Make sure Docker is running:

```bash
# Start Docker (macOS)
open -a Docker

# Start Docker (Linux)
sudo systemctl start docker

# Check Docker status
docker ps
```

### "Permission denied while trying to connect to Docker daemon"

Add your user to the docker group:

```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Apply group changes
newgrp docker

# Verify
docker ps
```

### "Image build failed"

Check build logs:

```bash
# Build with verbose output
docker build --progress=plain -t ricecoder:latest .

# Check Dockerfile syntax
docker build --no-cache -t ricecoder:latest .
```

### "Container exits immediately"

Check container logs:

```bash
# View logs
docker logs <container-id>

# Run with interactive terminal
docker run -it ricecoder:latest /bin/sh

# Check entrypoint
docker inspect ricecoder:latest | grep -A 5 Entrypoint
```

### "Volume mount not working"

Verify mount paths:

```bash
# Check mounted volumes
docker inspect <container-id> | grep -A 10 Mounts

# List files in container
docker run -v $(pwd):/workspace ricecoder:latest ls -la /workspace

# Check permissions
ls -la $(pwd)
```

### "Out of memory"

Increase Docker memory limit:

```bash
# Set memory limit
docker run -m 4g ricecoder:latest chat

# Check current limits
docker stats
```

## Performance

### Image Size

- **Builder stage**: ~2 GB (Rust toolchain)
- **Runtime stage**: ~50-100 MB (Alpine + binary)
- **Compressed**: ~20-30 MB (when pushed to registry)

### Build Time

- **First build**: ~10-15 minutes (downloads Rust toolchain)
- **Subsequent builds**: ~2-5 minutes (uses cache)
- **With `--no-cache`**: ~10-15 minutes

### Runtime Performance

- **Startup time**: <2 seconds
- **Memory usage**: ~50-100 MB (base)
- **CPU usage**: Minimal when idle

## Security

### Non-Root User

The container runs as non-root user (ricecoder:1000) for security:

```bash
# Check user
docker run ricecoder:latest whoami

# Run as root (not recommended)
docker run --user root ricecoder:latest whoami
```

### Read-Only Filesystem

Run with read-only filesystem:

```bash
docker run --read-only ricecoder:latest --version
```

### Resource Limits

Set resource limits:

```bash
# Limit CPU and memory
docker run \
  --cpus 2 \
  --memory 2g \
  ricecoder:latest chat
```

### Secrets Management

Use Docker secrets for sensitive data:

```bash
# Create secret
echo "sk-..." | docker secret create openai_key -

# Use in compose
docker-compose config
```

## Publishing to Registry

### Docker Hub

```bash
# Login to Docker Hub
docker login

# Tag image
docker tag ricecoder:latest moabualruz/ricecoder:latest
docker tag ricecoder:latest moabualruz/ricecoder:v0.1.6

# Push to Docker Hub
docker push moabualruz/ricecoder:latest
docker push moabualruz/ricecoder:v0.1.6

# Pull from Docker Hub
docker pull moabualruz/ricecoder:latest
```

### Private Registry

```bash
# Tag for private registry
docker tag ricecoder:latest registry.example.com/ricecoder:latest

# Push to private registry
docker push registry.example.com/ricecoder:latest

# Pull from private registry
docker pull registry.example.com/ricecoder:latest
```

## Examples

### Example 1: Basic Chat Session

```bash
# Run interactive chat
docker run -it \
  -v $(pwd):/workspace \
  -e OPENAI_API_KEY="sk-..." \
  ricecoder:latest chat
```

### Example 2: Code Review

```bash
# Review code in container
docker run -it \
  -v $(pwd):/workspace \
  -e OPENAI_API_KEY="sk-..." \
  ricecoder:latest review src/main.rs
```

### Example 3: Generate Code from Spec

```bash
# Generate code from spec
docker run -it \
  -v $(pwd):/workspace \
  -e OPENAI_API_KEY="sk-..." \
  ricecoder:latest gen --spec my-feature
```

### Example 4: Development Workflow

```bash
# Create docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: '3.8'
services:
  ricecoder:
    build: .
    volumes:
      - .:/workspace
      - ~/.ricecoder:/home/ricecoder/.ricecoder
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    working_dir: /workspace
    stdin_open: true
    tty: true
EOF

# Start development environment
docker-compose up -d

# Run commands
docker-compose exec ricecoder chat
docker-compose exec ricecoder review src/main.rs

# Stop when done
docker-compose down
```

## See Also

- [Installation Setup](./Installation-Setup.md) - Installation methods
- [Configuration Guide](./Configuration.md) - Configuration options
- [Quick Start Guide](./Quick-Start.md) - Get started quickly
- [Troubleshooting Guide](./Troubleshooting.md) - Common issues

---

*Last updated: December 9, 2025*
