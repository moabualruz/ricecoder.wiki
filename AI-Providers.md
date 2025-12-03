# AI Providers Guide

**Status**: ✅ Complete

**Last Updated**: December 3, 2025

---

## Overview

RiceCoder supports multiple AI providers, allowing you to choose the one that best fits your needs. Each provider offers different models, pricing, and capabilities. This guide covers all supported providers, how to set them up, and how to compare them.

## Supported Providers

RiceCoder currently supports the following AI providers:

| Provider | Status | Models | Setup Complexity |
|----------|--------|--------|------------------|
| OpenAI | ✅ Fully Supported | GPT-4, GPT-3.5-turbo | Easy |
| Anthropic | ✅ Fully Supported | Claude 3 Opus, Sonnet, Haiku | Easy |
| GitHub Copilot | ✅ Fully Supported | Copilot (GPT-4 based) | Medium |
| Ollama | ✅ Fully Supported | Local models (Mistral, Llama, etc.) | Medium |
| Azure OpenAI | 🚀 Planned | GPT-4, GPT-3.5-turbo | Medium |
| Google Vertex AI | 📋 Planned | Gemini, PaLM | Medium |

## OpenAI

### Overview

OpenAI provides state-of-the-art language models including GPT-4 and GPT-3.5-turbo. GPT-4 is the most capable model available, while GPT-3.5-turbo offers a good balance of capability and cost.

### Getting an API Key

1. Visit [OpenAI Platform](https://platform.openai.com)
2. Sign up or log in to your account
3. Navigate to **API keys** section
4. Click **Create new secret key**
5. Copy the key (starts with `sk-`)
6. Store it securely (never commit to version control)

### Configuration

#### Basic Setup

```yaml
# ~/.ricecoder/config.yaml
provider: openai
api-key: ${OPENAI_API_KEY}
model: gpt-4
```

#### Using Environment Variable

```bash
export OPENAI_API_KEY=sk-...
rice chat
```

#### Using CLI

```bash
rice config set provider openai
rice config set api-key sk-...
rice config set model gpt-4
```

### Available Models

| Model | Capability | Speed | Cost | Best For |
|-------|-----------|-------|------|----------|
| gpt-4 | Highest | Slower | Higher | Complex tasks, reasoning |
| gpt-4-turbo | Very High | Fast | Medium | Balanced performance |
| gpt-3.5-turbo | High | Very Fast | Lower | Quick responses, simple tasks |

### Features

- **Advanced Reasoning**: GPT-4 excels at complex problem-solving
- **Code Generation**: Excellent code quality and understanding
- **Context Window**: Up to 128K tokens (GPT-4 Turbo)
- **Function Calling**: Structured output and tool use
- **Vision Capabilities**: GPT-4 can analyze images (with vision API)

### Limitations

- **Cost**: More expensive than some alternatives
- **Rate Limits**: Subject to rate limiting based on plan
- **Latency**: Depends on OpenAI's infrastructure
- **Data Privacy**: Data sent to OpenAI servers

### Pricing

Pricing varies by model and usage. Check [OpenAI Pricing](https://openai.com/pricing) for current rates.

**Typical Costs**:
- GPT-4: ~$0.03 per 1K input tokens, ~$0.06 per 1K output tokens
- GPT-3.5-turbo: ~$0.0005 per 1K input tokens, ~$0.0015 per 1K output tokens

### Troubleshooting

#### "Invalid API key"

**Problem**: API key is incorrect or expired

**Solution**:

1. Verify the key is correct:

```bash
rice config get api-key
```

2. Generate a new key from [OpenAI Platform](https://platform.openai.com/api-keys)
3. Update configuration:

```bash
rice config set api-key sk-...
```

#### "Rate limit exceeded"

**Problem**: Too many requests in a short time

**Solution**:

1. Wait a few minutes before retrying
2. Upgrade your OpenAI plan for higher limits
3. Use a cheaper model (GPT-3.5-turbo) for non-critical tasks

#### "Insufficient quota"

**Problem**: Account has no remaining credits

**Solution**:

1. Add a payment method to your OpenAI account
2. Check your usage at [OpenAI Usage](https://platform.openai.com/account/usage/overview)
3. Set spending limits to prevent overages

## Anthropic

### Overview

Anthropic provides Claude, a powerful language model known for safety, accuracy, and long context windows. Claude 3 comes in three sizes: Opus (most capable), Sonnet (balanced), and Haiku (fastest).

### Getting an API Key

1. Visit [Anthropic Console](https://console.anthropic.com)
2. Sign up or log in to your account
3. Navigate to **API keys** section
4. Click **Create Key**
5. Copy the key (starts with `sk-ant-`)
6. Store it securely

### Configuration

#### Basic Setup

```yaml
# ~/.ricecoder/config.yaml
provider: anthropic
api-key: ${ANTHROPIC_API_KEY}
model: claude-3-opus-20240229
```

#### Using Environment Variable

```bash
export ANTHROPIC_API_KEY=sk-ant-...
rice chat
```

#### Using CLI

```bash
rice config set provider anthropic
rice config set api-key sk-ant-...
rice config set model claude-3-opus-20240229
```

### Available Models

| Model | Capability | Speed | Cost | Best For |
|-------|-----------|-------|------|----------|
| claude-3-opus | Highest | Slower | Higher | Complex reasoning, analysis |
| claude-3-sonnet | Very High | Fast | Medium | Balanced performance |
| claude-3-haiku | High | Very Fast | Lower | Quick responses |

### Features

- **Long Context**: 200K token context window
- **Safety**: Built with Constitutional AI for safer outputs
- **Accuracy**: Excellent at following instructions precisely
- **Reasoning**: Strong logical reasoning capabilities
- **Code Quality**: High-quality code generation

### Limitations

- **Availability**: Newer provider with smaller user base
- **Model Variety**: Fewer model options than OpenAI
- **Cost**: Comparable to OpenAI for similar capability
- **Data Privacy**: Data sent to Anthropic servers

### Pricing

Check [Anthropic Pricing](https://www.anthropic.com/pricing) for current rates.

**Typical Costs**:
- Claude 3 Opus: ~$0.015 per 1K input tokens, ~$0.075 per 1K output tokens
- Claude 3 Sonnet: ~$0.003 per 1K input tokens, ~$0.015 per 1K output tokens
- Claude 3 Haiku: ~$0.00025 per 1K input tokens, ~$0.00125 per 1K output tokens

### Troubleshooting

#### "Invalid API key"

**Problem**: API key is incorrect or expired

**Solution**:

1. Generate a new key from [Anthropic Console](https://console.anthropic.com/keys)
2. Update configuration:

```bash
rice config set api-key sk-ant-...
```

#### "Model not found"

**Problem**: Specified model doesn't exist

**Solution**:

1. Check available models in [Anthropic Documentation](https://docs.anthropic.com/claude/reference/getting-started-with-the-api)
2. Update configuration with correct model name:

```bash
rice config set model claude-3-sonnet-20240229
```

## GitHub Copilot

### Overview

GitHub Copilot provides AI-powered code suggestions based on GPT-4. It's integrated with GitHub and offers a seamless experience for GitHub users.

### Getting Access

1. Visit [GitHub Copilot](https://github.com/features/copilot)
2. Sign up for GitHub Copilot subscription
3. Verify your GitHub account
4. Generate a personal access token:
   - Go to [GitHub Settings - Tokens](https://github.com/settings/tokens)
   - Click **Generate new token (classic)**
   - Select `read:user` and `gist` scopes
   - Copy the token

### Configuration

#### Basic Setup

```yaml
# ~/.ricecoder/config.yaml
provider: github-copilot
api-key: ${GITHUB_TOKEN}
```

#### Using Environment Variable

```bash
export GITHUB_TOKEN=ghp_...
rice chat
```

#### Using CLI

```bash
rice config set provider github-copilot
rice config set api-key ghp_...
```

### Available Models

GitHub Copilot uses a single model based on GPT-4.

### Features

- **GitHub Integration**: Seamless integration with GitHub
- **Code Context**: Understands your repository context
- **Suggestions**: Real-time code suggestions
- **Subscription**: Included with GitHub Copilot subscription

### Limitations

- **Subscription Required**: Must have active GitHub Copilot subscription
- **Single Model**: No model selection available
- **GitHub Dependency**: Requires GitHub account
- **Rate Limits**: Subject to GitHub's rate limiting

### Pricing

GitHub Copilot subscription: $10/month or $100/year

### Troubleshooting

#### "Authentication failed"

**Problem**: GitHub token is invalid or expired

**Solution**:

1. Generate a new token from [GitHub Settings](https://github.com/settings/tokens)
2. Update configuration:

```bash
rice config set api-key ghp_...
```

#### "Subscription required"

**Problem**: GitHub Copilot subscription is not active

**Solution**:

1. Visit [GitHub Copilot](https://github.com/features/copilot)
2. Subscribe to GitHub Copilot
3. Wait for activation (usually immediate)

## Ollama (Local Models)

### Overview

Ollama allows you to run large language models locally on your machine. This provides privacy, offline capability, and no API costs. Popular models include Mistral, Llama 2, and others.

### Installation

#### macOS

```bash
# Using Homebrew
brew install ollama

# Or download from https://ollama.ai
```

#### Linux

```bash
# Using curl
curl https://ollama.ai/install.sh | sh

# Or download from https://ollama.ai
```

#### Windows

1. Download from [Ollama Website](https://ollama.ai)
2. Run the installer
3. Follow the installation wizard

### Getting Started

1. Start Ollama:

```bash
ollama serve
```

2. In another terminal, pull a model:

```bash
ollama pull mistral
```

3. Configure RiceCoder:

```yaml
# ~/.ricecoder/config.yaml
provider: ollama
ollama-url: http://localhost:11434
model: mistral
```

### Available Models

Popular models for Ollama:

| Model | Size | Speed | Capability | Best For |
|-------|------|-------|-----------|----------|
| mistral | 7B | Fast | Good | General purpose |
| llama2 | 7B/13B | Medium | Good | General purpose |
| neural-chat | 7B | Fast | Good | Chat |
| dolphin-mixtral | 8x7B | Slower | Excellent | Complex tasks |
| openchat | 7B | Fast | Good | Chat |

### Configuration

#### Basic Setup

```yaml
# ~/.ricecoder/config.yaml
provider: ollama
ollama-url: http://localhost:11434
model: mistral
```

#### Custom Ollama URL

If Ollama is running on a different machine:

```yaml
provider: ollama
ollama-url: http://192.168.1.100:11434
model: mistral
```

#### Using CLI

```bash
rice config set provider ollama
rice config set ollama-url http://localhost:11434
rice config set model mistral
```

### Features

- **Privacy**: All processing happens locally
- **Offline**: Works without internet connection
- **No Costs**: Free to use
- **Customizable**: Can fine-tune models
- **Fast**: No network latency

### Limitations

- **Hardware Requirements**: Requires significant RAM and GPU
- **Model Quality**: Local models are less capable than cloud models
- **Setup Complexity**: Requires installation and model management
- **Performance**: Slower than cloud providers on CPU-only machines

### Pricing

Free (only hardware costs)

### Model Management

#### List Available Models

```bash
ollama list
```

#### Pull a Model

```bash
ollama pull mistral
ollama pull llama2
ollama pull neural-chat
```

#### Remove a Model

```bash
ollama rm mistral
```

#### Run a Model Directly

```bash
ollama run mistral
```

### Performance Optimization

#### Use Smaller Models

For faster responses on limited hardware:

```yaml
provider: ollama
model: neural-chat  # Smaller, faster
```

#### Increase Context Window

For longer conversations:

```bash
# Set environment variable before starting Ollama
export OLLAMA_NUM_THREAD=8
ollama serve
```

#### GPU Acceleration

Ollama automatically uses GPU if available. To verify:

```bash
ollama list
# Look for GPU memory usage
```

### Troubleshooting

#### "Connection refused"

**Problem**: Can't connect to Ollama

**Solution**:

1. Check if Ollama is running:

```bash
curl http://localhost:11434/api/tags
```

2. If not, start Ollama:

```bash
ollama serve
```

3. Verify the URL in configuration:

```bash
rice config get ollama-url
```

#### "Model not found"

**Problem**: Specified model doesn't exist

**Solution**:

1. List available models:

```bash
ollama list
```

2. Pull the model:

```bash
ollama pull mistral
```

3. Update configuration:

```bash
rice config set model mistral
```

#### "Out of memory"

**Problem**: Ollama runs out of memory

**Solution**:

1. Use a smaller model:

```bash
ollama pull neural-chat  # Smaller than mistral
```

2. Increase available memory
3. Close other applications

#### "Slow responses"

**Problem**: Model responses are very slow

**Solution**:

1. Use a smaller model
2. Enable GPU acceleration
3. Increase available system resources
4. Check system load:

```bash
# macOS/Linux
top

# Windows
tasklist
```

## Provider Comparison Matrix

### Capability Comparison

| Feature | OpenAI | Anthropic | GitHub Copilot | Ollama |
|---------|--------|-----------|-----------------|--------|
| Code Generation | Excellent | Excellent | Excellent | Good |
| Reasoning | Excellent | Excellent | Excellent | Good |
| Context Window | 128K | 200K | 128K | Varies |
| Cost | Medium | Medium | $10/mo | Free |
| Privacy | Cloud | Cloud | Cloud | Local |
| Offline | No | No | No | Yes |
| Setup | Easy | Easy | Medium | Medium |

### Performance Comparison

| Metric | OpenAI | Anthropic | GitHub Copilot | Ollama |
|--------|--------|-----------|-----------------|--------|
| Speed | Fast | Fast | Fast | Slow-Medium |
| Latency | Low | Low | Low | Variable |
| Reliability | Very High | Very High | Very High | High |
| Uptime | 99.9% | 99.9% | 99.9% | 100% (local) |

### Cost Comparison

| Provider | Model | Input Cost | Output Cost | Best For |
|----------|-------|-----------|------------|----------|
| OpenAI | GPT-4 | $0.03/1K | $0.06/1K | Complex tasks |
| OpenAI | GPT-3.5 | $0.0005/1K | $0.0015/1K | Quick tasks |
| Anthropic | Claude 3 Opus | $0.015/1K | $0.075/1K | Complex tasks |
| Anthropic | Claude 3 Haiku | $0.00025/1K | $0.00125/1K | Quick tasks |
| GitHub Copilot | Copilot | $10/month | Included | GitHub users |
| Ollama | Local | Free | Free | Privacy-focused |

### Feature Comparison

| Feature | OpenAI | Anthropic | GitHub Copilot | Ollama |
|---------|--------|-----------|-----------------|--------|
| Multiple Models | Yes | Yes | No | Yes |
| Fine-tuning | Yes | No | No | Yes |
| Vision | Yes | No | No | No |
| Function Calling | Yes | No | No | No |
| Streaming | Yes | Yes | Yes | Yes |
| Batch Processing | Yes | No | No | No |

## Choosing a Provider

### For Best Quality

**Recommendation**: OpenAI GPT-4 or Anthropic Claude 3 Opus

- Most capable models
- Excellent code generation
- Strong reasoning abilities
- Best for complex tasks

### For Best Value

**Recommendation**: OpenAI GPT-3.5-turbo or Anthropic Claude 3 Haiku

- Good quality at lower cost
- Fast responses
- Suitable for most tasks
- Good balance of capability and cost

### For Privacy

**Recommendation**: Ollama with local models

- All processing happens locally
- No data sent to external servers
- Works offline
- Free to use

### For GitHub Users

**Recommendation**: GitHub Copilot

- Seamless GitHub integration
- Included with subscription
- Repository context awareness
- $10/month subscription

### For Development Teams

**Recommendation**: Anthropic Claude 3 Opus

- Excellent reasoning for complex tasks
- Long context window (200K tokens)
- Safety-focused design
- Good for code review and analysis

## Switching Providers

### At Runtime

Use environment variables to override configuration:

```bash
# Use Ollama instead of configured provider
RICECODER_PROVIDER=ollama rice chat

# Use specific model
RICECODER_MODEL=gpt-3.5-turbo rice chat
```

### Permanently

Update configuration:

```bash
rice config set provider anthropic
rice config set model claude-3-opus-20240229
```

### Per Project

Create `.agent/config.yaml` in your project:

```yaml
# .agent/config.yaml
provider: ollama
model: mistral
```

## Troubleshooting

### "Provider not supported"

**Problem**: Specified provider is not available

**Solution**:

1. Check supported providers:

```bash
rice config show
```

2. Use a supported provider:

```bash
rice config set provider openai
```

### "Model not available"

**Problem**: Specified model doesn't exist for the provider

**Solution**:

1. Check available models for the provider (see sections above)
2. Update configuration with a valid model:

```bash
rice config set model gpt-4
```

### "Authentication failed"

**Problem**: API key or credentials are invalid

**Solution**:

1. Verify the API key is correct
2. Generate a new key from the provider's console
3. Update configuration:

```bash
rice config set api-key your-new-key
```

### "Rate limit exceeded"

**Problem**: Too many requests to the provider

**Solution**:

1. Wait a few minutes before retrying
2. Upgrade your plan for higher limits
3. Use a different provider
4. Use Ollama for unlimited local requests

## Best Practices

### 1. Use Environment Variables for API Keys

Never hardcode API keys in configuration files:

```yaml
# ✓ Good
api-key: ${OPENAI_API_KEY}

# ✗ Bad
api-key: sk-...
```

### 2. Start with a Cheaper Model

Test with GPT-3.5-turbo or Claude 3 Haiku before upgrading:

```yaml
provider: openai
model: gpt-3.5-turbo
```

### 3. Use Ollama for Development

Save costs during development with local models:

```yaml
# Development
provider: ollama
model: mistral

# Production
provider: openai
model: gpt-4
```

### 4. Monitor Costs

Check your provider's usage dashboard regularly:

- [OpenAI Usage](https://platform.openai.com/account/usage/overview)
- [Anthropic Console](https://console.anthropic.com)

### 5. Set Spending Limits

Prevent unexpected charges:

```yaml
# Set a timeout to prevent long-running requests
timeout: 300
```

## See Also

- [Configuration Guide](./Configuration.md) - Detailed configuration options
- [Local Models Guide](./Local-Models.md) - Using Ollama for local models
- [Quick Start Guide](./Quick-Start.md) - Get started quickly
- [Troubleshooting Guide](./Troubleshooting.md) - Common issues and solutions

---

*Last updated: December 3, 2025*
