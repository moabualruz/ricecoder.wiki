# Domain-Specific Agents

**Status**: ✅ Complete

**Phase**: Phase 3

**Last Updated**: December 6, 2025

---

## Overview

Domain-Specific Agents are specialized AI agents tailored for different development domains (web, backend, DevOps, and custom domains). Each agent provides expert guidance, best practices, and technology recommendations specific to its domain. The system is fully configuration-driven, enabling users to add new domains without modifying code.

## Key Features

- **Specialized Expertise**: Each agent has deep knowledge of its domain
- **Configuration-Driven**: Define new domains in YAML/JSON files
- **Auto-Discovery**: New domains are automatically discovered and registered
- **Hot-Reload**: Configuration changes take effect without restart
- **No Code Changes**: Add domains without touching the codebase
- **Full Parity**: Custom domains work identically to built-in domains
- **Cross-Domain Coordination**: Agents coordinate to provide full-stack recommendations

## Built-in Domains

### Web Development Agent

Specialized guidance for frontend and web technologies.

**Covers**:
- Frontend framework selection (React, Vue, Angular)
- Styling guidance (CSS, Tailwind, styled-components)
- Build configuration (Vite, Webpack)
- Testing strategies (Jest, Vitest, Playwright)
- Performance optimization
- Deployment patterns

**See**: [Web Development Agent](./Web-Development-Agent.md)

### Backend Development Agent

Specialized guidance for server-side development.

**Covers**:
- API design patterns (REST, GraphQL, gRPC)
- Architecture guidance (microservices, monolithic, serverless)
- Database design (relational, NoSQL, graph)
- Scalability strategies (caching, load balancing)
- Security patterns (auth, authorization, data protection)
- Observability setup (logging, metrics, tracing)

**See**: [Backend Development Agent](./Backend-Development-Agent.md)

### DevOps Agent

Specialized guidance for infrastructure and deployment.

**Covers**:
- CI/CD pipeline setup (GitHub Actions, GitLab CI, Jenkins)
- Infrastructure as Code (Terraform, CloudFormation, Ansible)
- Containerization (Docker, Kubernetes)
- Observability infrastructure (monitoring, logging, alerting)
- Security scanning and compliance
- Auto-scaling configuration

**See**: [DevOps Agent](./DevOps-Agent.md)

## Custom Domains

You can add new domain agents through configuration alone, without modifying code.

**Examples**:
- Mobile Development (React Native, Flutter, Swift, Kotlin)
- Data Science (TensorFlow, PyTorch, Scikit-learn)
- Embedded Systems (Arduino, STM32, ESP32)
- Game Development (Unity, Unreal, Godot)
- DevSecOps (Security-focused infrastructure)

**See**: [Custom Domains Guide](./Custom-Domains.md)

## How It Works

### 1. Request Routing

When you request assistance for a specific domain:

```
User Request: "Help me set up a React project"
    ↓
System identifies domain: "web"
    ↓
Routes to Web Development Agent
    ↓
Agent provides React-specific recommendations
```

### 2. Agent Capabilities

Each agent has specialized capabilities:

```
Web Agent Capabilities:
├── Frontend Framework Selection
├── Styling Guidance
├── Build Configuration
├── Testing Strategy
├── Performance Optimization
└── Deployment Guidance
```

### 3. Knowledge Base

Each agent has a knowledge base with:

- **Best Practices**: Recommended approaches for the domain
- **Technology Recommendations**: Detailed guidance on specific tools
- **Patterns**: Common patterns and solutions
- **Anti-Patterns**: Pitfalls to avoid

### 4. Cross-Domain Coordination

For full-stack requests, agents coordinate:

```
Full-Stack Request: "Set up a web app with backend and deployment"
    ↓
Web Agent: Frontend recommendations
Backend Agent: API and database recommendations
DevOps Agent: Infrastructure and deployment recommendations
    ↓
System coordinates recommendations
    ↓
Detects and reports any conflicts
    ↓
Provides unified full-stack guidance
```

## Quick Start

### Using Built-in Domains

Request assistance for any built-in domain:

```
"Help me choose a frontend framework"
→ Web Agent provides React, Vue, Angular recommendations

"How should I design my API?"
→ Backend Agent provides REST, GraphQL, gRPC guidance

"Set up CI/CD for my project"
→ DevOps Agent provides GitHub Actions, GitLab CI, Jenkins guidance
```

### Adding a Custom Domain

1. Create a configuration file: `config/domains/{domain-name}.yaml`
2. Define capabilities, best practices, and technology recommendations
3. Save the file
4. System automatically discovers and loads your domain
5. Start requesting assistance for your custom domain

**See**: [Custom Domains Guide](./Custom-Domains.md) for detailed instructions

## Configuration

### Domain Configuration Structure

Each domain is defined in a YAML file with:

```yaml
domain: web
name: "Web Development Agent"
description: "Specialized agent for web development"

capabilities:
  - name: "Capability Name"
    description: "What this covers"
    technologies: ["Tech1", "Tech2"]

best_practices:
  - title: "Best Practice"
    description: "Why this matters"
    technologies: ["Tech1"]
    implementation: "How to do it"

technology_recommendations:
  - technology: "Technology"
    use_cases: ["Use case 1"]
    pros: ["Advantage 1"]
    cons: ["Limitation 1"]
    alternatives: ["Alternative 1"]
```

### Configuration Validation

All configurations are validated against `config/schemas/domain.schema.json`:

- ✓ All required fields present
- ✓ Field types correct
- ✓ Technology lists non-empty
- ✓ No duplicate entries

Invalid configurations are rejected with clear error messages.

### Hot-Reload

Configuration changes are automatically detected and applied:

1. Edit your domain configuration file
2. Save the file
3. System detects the change (within 5 seconds)
4. Configuration is validated
5. Agent is recreated with new configuration
6. New requests use updated configuration

## Architecture

### Components

- **DomainRegistry**: Discovers and registers domain agents
- **AgentFactory**: Creates agent instances from configuration
- **KnowledgeBase**: Stores domain expertise and recommendations
- **SharedContextManager**: Manages cross-domain context
- **ConflictDetector**: Detects and reports conflicting recommendations
- **DomainAgentOrchestrator**: Coordinates multi-agent workflows

### Data Flow

```
Configuration Files (YAML/JSON)
    ↓
DomainRegistry (auto-discovery)
    ↓
AgentFactory (creates agents)
    ↓
Domain Agents (web, backend, devops, custom)
    ↓
KnowledgeBase (stores expertise)
    ↓
SharedContextManager (cross-domain coordination)
    ↓
ConflictDetector (detects conflicts)
    ↓
User Recommendations
```

## Examples

### Example 1: Web Development Request

```
User: "I'm building a React app. What build tool should I use?"

Web Agent Response:
- Recommends Vite for modern development
- Explains pros: Fast HMR, optimized build, native ES modules
- Explains cons: Newer tool, less mature than Webpack
- Suggests alternatives: Webpack, Parcel
- Provides best practices for build configuration
```

### Example 2: Full-Stack Request

```
User: "Set up a full-stack web app with backend and deployment"

Web Agent:
- Recommends React for frontend
- Recommends Vite for build tool
- Recommends Jest for testing

Backend Agent:
- Recommends Node.js with Express for API
- Recommends PostgreSQL for database
- Recommends JWT for authentication

DevOps Agent:
- Recommends Docker for containerization
- Recommends GitHub Actions for CI/CD
- Recommends AWS for deployment

System:
- Coordinates recommendations
- Detects any conflicts
- Provides unified guidance
```

### Example 3: Custom Domain Request

```
User: "Help me set up a mobile app"

Mobile Agent (custom domain):
- Recommends React Native for cross-platform
- Recommends Expo for rapid development
- Recommends Jest for testing
- Provides iOS and Android specific guidance
```

## Best Practices

### For Using Domain Agents

1. **Be Specific**: Provide context about your project
2. **Ask Follow-ups**: Get more detailed guidance on specific topics
3. **Consider Trade-offs**: Understand pros and cons of recommendations
4. **Combine Domains**: Use multiple agents for full-stack projects

### For Creating Custom Domains

1. **Be Specific**: Use specific technology names, not generic categories
2. **Provide Actionable Guidance**: Best practices should be specific and actionable
3. **Include Realistic Alternatives**: Suggest realistic options developers might consider
4. **Balance Perspectives**: Provide balanced pros and cons
5. **Document Your Domain**: Add comments explaining your choices

**See**: [Custom Domains Guide](./Custom-Domains.md) for detailed best practices

## Troubleshooting

### Domain Not Discovered

**Problem**: Your custom domain is not being discovered

**Solutions**:
- Check that file is in `config/domains/` directory
- Verify file has `.yaml` extension
- Ensure YAML syntax is valid
- Check that `domain` field is present and non-empty

### Validation Error

**Problem**: You get a validation error when loading a domain

**Solutions**:
- Check that all required fields are present
- Verify technology lists are not empty
- Ensure field types match the schema
- Check for duplicate technology names

### Changes Not Taking Effect

**Problem**: Configuration changes are not being applied

**Solutions**:
- Verify file was saved correctly
- Check that YAML syntax is valid
- Wait up to 5 seconds for hot-reload detection
- Check system logs for validation errors

**See**: [Custom Domains Guide - Troubleshooting](./Custom-Domains.md#troubleshooting) for more solutions

## Advanced Topics

### Extending Built-in Domains

Create new domains that extend built-in domains:

```yaml
domain: web-advanced
name: "Advanced Web Development Agent"
description: "Extended web development with advanced patterns"

capabilities:
  - name: "Advanced Performance"
    technologies: ["React", "Web Workers", "Service Workers"]
```

### Domain Hierarchies

Create domain hierarchies by having domains reference related technologies:

```yaml
domain: full-stack
name: "Full-Stack Development Agent"

capabilities:
  - name: "Frontend"
    technologies: ["React", "Vue", "Angular"]
  - name: "Backend"
    technologies: ["Node.js", "Python", "Java"]
  - name: "Infrastructure"
    technologies: ["Docker", "Kubernetes", "Terraform"]
```

### Multi-Language Domains

Create domains that support multiple programming languages:

```yaml
domain: backend-polyglot
name: "Polyglot Backend Development Agent"

capabilities:
  - name: "API Development"
    technologies: ["Node.js", "Python", "Java", "Go", "Rust"]
```

## See Also

- [Custom Domains Guide](./Custom-Domains.md) - How to add custom domains
- [Web Development Agent](./Web-Development-Agent.md) - Web domain details
- [Backend Development Agent](./Backend-Development-Agent.md) - Backend domain details
- [DevOps Agent](./DevOps-Agent.md) - DevOps domain details
- [Architecture Overview](./Architecture-Overview.md) - System architecture
- [Configuration Guide](./Configuration.md) - Configuration reference
- [Contributing](./Contributing.md) - Contributing guidelines

---

*Last updated: December 6, 2025*
