# Troubleshooting Guide

**Status**: ✅ Complete

**Last Updated**: December 9, 2025

---

## Overview

This guide helps you resolve common issues with RiceCoder. Issues are organized by category with step-by-step solutions and links to relevant documentation.

## Quick Navigation

- **[Installation Issues](#installation-issues)** - Installation and setup problems
- **[Setup Issues](#setup-issues)** - Platform-specific setup problems
- **[Configuration Issues](#configuration-issues)** - Configuration and API key problems
- **[Usage Issues](#usage-issues)** - Runtime and usage problems
- **[Performance Issues](#performance-issues)** - Speed and resource problems
- **[Integration Issues](#integration-issues)** - IDE and tool integration
- **[Error Messages](#error-messages)** - Common error messages and solutions
- **[Getting Help](#getting-help)** - Support resources

---

## Installation Issues

### Issue: Installation Fails with "Command not found"

**Problem**: After installation, `rice` command is not found in terminal.

**Solution**:

1. **Restart your terminal** - Close and reopen terminal window
2. **Verify installation completed**:
   ```bash
   rice --version
   ```
3. **Check PATH environment variable**:
   - Linux/macOS: `echo $PATH`
   - Windows: `echo %PATH%`
4. **Verify binary location**:
   - Linux/macOS: `which rice`
   - Windows: `where rice`
5. **Reload shell configuration** (if using custom shell):
   - zsh: `source ~/.zshrc`
   - fish: `source ~/.config/fish/config.fish`
   - bash: `source ~/.bashrc`
6. **Reinstall if needed**:
   ```bash
   cargo install ricecoder
   ```

**Related Documentation**: [Installation Setup Guide](./Installation-Setup.md)

---

### Issue: Installation Fails with Permission Errors

**Problem**: Installation fails with "Permission denied" or similar errors.

**Solution**:

1. **Check current permissions**:
   ```bash
   ls -la ~/.cargo/bin/rice
   ```

2. **Fix permissions**:
   ```bash
   chmod +x ~/.cargo/bin/rice
   chmod 755 ~/.cargo/bin/
   ```

3. **For project directory**:
   ```bash
   chmod 755 .agent/
   chmod 644 .agent/config.yaml
   ```

4. **Try installing to home directory**:
   ```bash
   cargo install --root ~/.local ricecoder
   ```

5. **Add to PATH if needed**:
   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

**Related Documentation**: [Installation Setup Guide](./Installation-Setup.md)

---

### Issue: Build Failed (Curl Installation)

**Problem**: Curl installation fails during build process.

**Solution**:

1. **Re-run installation script**:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/moabualruz/ricecoder/main/scripts/install | bash
   ```

2. **Check network connection**:
   ```bash
   ping github.com
   ```

3. **Check available disk space**:
   ```bash
   df -h
   ```

4. **Try alternative installation method**:
   ```bash
   # Use Cargo instead
   cargo install ricecoder
   
   # Or use Docker
   docker pull moabualruz/ricecoder:latest
   
   # Or use npm
   npm install -g ricecoder
   ```

4. **Manually verify checksum**:
   ```bash
   sha256sum ricecoder-linux-x86_64
   cat ricecoder-linux-x86_64.sha256
   ```

5. **Check file integrity**:
   ```bash
   file ricecoder-linux-x86_64
   ```

**Related Documentation**: [Installation Setup Guide](./Installation-Setup.md)

---

### Issue: Docker Image Not Found

**Problem**: Docker can't find or pull RiceCoder image.

**Solution**:

1. **Pull the image**:
   ```bash
   docker pull moabualruz/ricecoder:latest
   ```

2. **Verify Docker is running**:
   ```bash
   docker ps
   ```

3. **Check internet connection**:
   ```bash
   ping docker.io
   ```

4. **List available images**:
   ```bash
   docker images
   ```

5. **Try specific version**:
   ```bash
   docker pull moabualruz/ricecoder:v0.1.6
   ```

6. **Check Docker Hub**:
   - Visit https://hub.docker.com/r/moabualruz/ricecoder

**Related Documentation**: [Docker Setup Guide](./Docker-Setup.md)

---

### Issue: npm Installation Fails

**Problem**: npm installation fails with permission or network errors.

**Solution**:

1. **Verify npm is installed**:
   ```bash
   npm --version
   ```

2. **Update npm**:
   ```bash
   npm install -g npm@latest
   ```

3. **Clear npm cache**:
   ```bash
   npm cache clean --force
   ```

4. **Try installation again**:
   ```bash
   npm install -g ricecoder
   ```

5. **Check npm registry**:
   ```bash
   npm config get registry
   ```

6. **Use sudo if needed** (not recommended):
   ```bash
   sudo npm install -g ricecoder
   ```

**Related Documentation**: [Installation Setup Guide](./Installation-Setup.md)

---

### Issue: Homebrew Installation Fails (macOS)

**Problem**: Homebrew installation fails with errors.

**Solution**:

1. **Verify Homebrew is installed**:
   ```bash
   brew --version
   ```

2. **Update Homebrew**:
   ```bash
   brew update
   ```

3. **Fix permission issues**:
   ```bash
   sudo chown -R $(whoami) /usr/local/Cellar
   ```

4. **For M1/M2 Mac**, ensure ARM64 version:
   ```bash
   uname -m  # Should show arm64
   ```

5. **Try installing from source**:
   ```bash
   cargo install ricecoder
   ```

6. **Check Homebrew formula**:
   ```bash
   brew info ricecoder
   ```

**Related Documentation**: [Installation Setup Guide](./Installation-Setup.md)

---

### Issue: Installation Fails on Windows

**Problem**: Installation fails with path or permission errors on Windows.

**Solution**:

1. **Run as Administrator** - Right-click terminal and select "Run as Administrator"

2. **Disable antivirus temporarily** during installation

3. **Check Windows PATH**:
   - Settings → System → About → Advanced system settings
   - Environment Variables → PATH

4. **Install to directory without spaces**:
   ```bash
   cargo install --root "C:\Program Files\RiceCoder" ricecoder
   ```

5. **If using WSL**, ensure WSL2 is properly configured:
   ```bash
   wsl --list --verbose
   ```

6. **Restart terminal** after installation completes

**Related Documentation**: [Installation Setup Guide](./Installation-Setup.md)

---

### Issue: Installation Fails on Linux

**Problem**: Installation fails with missing dependencies.

**Solution**:

1. **Install required dependencies**:
   ```bash
   # Ubuntu/Debian
   sudo apt-get install build-essential libssl-dev pkg-config

   # Fedora/RHEL
   sudo dnf install gcc openssl-devel

   # Arch
   sudo pacman -S base-devel openssl
   ```

2. **Check available disk space**:
   ```bash
   df -h
   ```

3. **Verify Linux distribution** is supported (Ubuntu 18.04+, Fedora 30+, etc.)

4. **Try installing to home directory**:
   ```bash
   cargo install --root ~/.local ricecoder
   ```

5. **Check for conflicting packages**:
   ```bash
   which rice
   ```

**Related Documentation**: [Installation Setup Guide](./Installation-Setup.md)

---

## Setup Issues

### Issue: Initialization Fails

**Problem**: `rice init` command fails or doesn't create configuration files.

**Solution**:

1. **Check directory permissions**:
   ```bash
   ls -la
   ```

2. **Verify write permissions**:
   ```bash
   touch test.txt && rm test.txt
   ```

3. **Try initialization again**:
   ```bash
   rice init
   ```

4. **Check for existing configuration**:
   ```bash
   ls -la ~/.ricecoder/
   ls -la .agent/
   ```

5. **Reset configuration if corrupted**:
   ```bash
   rice config reset
   ```

**Related Documentation**: [Installation Setup](./Installation-Setup.md)

---

### Issue: Configuration Directory Not Created

**Problem**: `~/.ricecoder/` directory is not created after initialization.

**Solution**:

1. **Create directory manually**:
   ```bash
   mkdir -p ~/.ricecoder/
   ```

2. **Check permissions**:
   ```bash
   chmod 755 ~/.ricecoder/
   ```

3. **Try initialization again**:
   ```bash
   rice init
   ```

4. **Verify directory was created**:
   ```bash
   ls -la ~/.ricecoder/
   ```

**Related Documentation**: [Installation Setup](./Installation-Setup.md)

---

## Configuration Issues

### Issue: Configuration File Not Found

**Problem**: RiceCoder can't find configuration file or uses default settings.

**Solution**:

1. Check configuration file locations:
   - User config: `~/.ricecoder/config.yaml`
   - Project config: `.agent/config.yaml` or `.ricecoder/config.yaml`
2. Verify file exists and is readable: `ls -la ~/.ricecoder/config.yaml`
3. Check file permissions: `chmod 644 ~/.ricecoder/config.yaml`
4. Ensure YAML syntax is valid (no tabs, proper indentation)
5. Create default configuration if missing: `rice config init`
6. Check RICECODER_HOME environment variable if set

**Related Documentation**: [Configuration Guide](./Configuration.md)

---

### Issue: Configuration Changes Not Applied

**Problem**: Changes to configuration file are not reflected in RiceCoder.

**Solution**:

1. Verify you edited the correct configuration file
2. Check configuration file syntax for YAML errors
3. Restart RiceCoder to reload configuration
4. Check configuration hierarchy (runtime → project → user → defaults)
5. Verify environment variables aren't overriding your settings
6. Check file permissions: `chmod 644 config.yaml`
7. Look for error messages: `rice config validate`

**Related Documentation**: [Configuration Guide](./Configuration.md)

---

### Issue: Invalid Configuration Syntax

**Problem**: RiceCoder reports "invalid configuration" or fails to parse config file.

**Solution**:

1. Validate YAML syntax using an online YAML validator
2. Check for common YAML errors:
   - Using tabs instead of spaces (use spaces only)
   - Inconsistent indentation
   - Missing colons after keys
   - Unquoted special characters
3. Use a YAML-aware editor (VS Code with YAML extension)
4. Compare with example configuration: `rice config show --example`
5. Reset to defaults: `rice config reset`
6. Check configuration schema: `rice config schema`

**Related Documentation**: [Configuration Guide](./Configuration.md)

---

### Issue: API Key Not Recognized

**Problem**: RiceCoder doesn't recognize API key for AI provider.

**Solution**:

1. Verify API key is correctly set:
   - Check configuration file: `grep -i "api_key" ~/.ricecoder/config.yaml`
   - Check environment variable: `echo $OPENAI_API_KEY` (or provider-specific variable)
2. Ensure API key is valid and not expired
3. Check for extra whitespace or quotes around API key
4. Verify API key has correct permissions for your provider
5. Test API key directly with provider's CLI or API
6. Regenerate API key from provider's dashboard
7. Check that API key is for the correct provider

**Related Documentation**: [Configuration Guide](./Configuration.md), [AI Providers Guide](./AI-Providers.md)

---

### Issue: Environment Variables Not Working

**Problem**: Environment variables are not being recognized by RiceCoder.

**Solution**:

1. Verify environment variable is set: `echo $VARIABLE_NAME`
2. Check variable name matches RiceCoder's expected names
3. Ensure variable is exported (not just set):
   - Bash: `export VARIABLE_NAME=value`
   - PowerShell: `$env:VARIABLE_NAME = "value"`
4. Restart terminal after setting environment variable
5. Check for typos in variable name
6. Verify variable is set in the correct shell configuration file
7. Use `rice config show` to see which variables are recognized

**Related Documentation**: [Configuration Guide](./Configuration.md)

---

## Usage Issues

### Issue: TUI Interface Not Displaying Correctly

**Problem**: Terminal UI appears corrupted, misaligned, or doesn't render properly.

**Solution**:

1. Verify terminal size is adequate (minimum 80x24 characters)
2. Resize terminal window and try again
3. Check terminal emulator compatibility (use modern terminal: iTerm2, Windows Terminal, GNOME Terminal)
4. Disable terminal transparency or effects
5. Check terminal encoding is UTF-8: `echo $LANG`
6. Try different terminal emulator
7. Update terminal emulator to latest version
8. Check for conflicting terminal multiplexers (tmux, screen)

**Related Documentation**: [TUI Interface Guide](./TUI-Interface.md)

---

### Issue: Keyboard Shortcuts Not Working

**Problem**: Keyboard shortcuts don't work or produce unexpected behavior.

**Solution**:

1. Verify you're using correct keyboard shortcut (check documentation)
2. Check if terminal is capturing the shortcut instead of RiceCoder
3. Disable terminal-level keyboard shortcuts that conflict
4. Try alternative keyboard shortcuts
5. Check keyboard layout (some shortcuts vary by layout)
6. Verify terminal supports the key combination
7. Check if running in SSH or remote terminal (some keys may not transmit)
8. Review keyboard shortcut configuration: `rice config show --shortcuts`

**Related Documentation**: [TUI Interface Guide](./TUI-Interface.md)

---

### Issue: Chat Not Responding

**Problem**: Chat interface is frozen or not responding to input.

**Solution**:

1. Check network connection: `ping api.openai.com` (or your provider)
2. Verify API key is valid and has available quota
3. Check if API provider is experiencing outages
4. Wait for current request to complete (may take time for long responses)
5. Press Ctrl+C to cancel current operation
6. Check system resources (CPU, memory, disk space)
7. Restart RiceCoder
8. Check logs for error messages: `rice info --logs`

**Related Documentation**: [TUI Interface Guide](./TUI-Interface.md), [AI Providers Guide](./AI-Providers.md)

---

### Issue: Code Generation Produces Incorrect Output

**Problem**: Generated code has syntax errors, logic errors, or doesn't match requirements.

**Solution**:

1. Review the spec requirements to ensure they're clear and complete
2. Check that acceptance criteria are specific and testable
3. Provide more detailed context in the spec
4. Try regenerating with different prompt or requirements
5. Review generated code and provide feedback for refinement
6. Check that AI provider has sufficient context window
7. Verify AI model is appropriate for the task
8. Consider using a more capable model if available

**Related Documentation**: [Spec-Driven Development Guide](./Spec-Driven-Development.md)

---

### Issue: Session Not Saving

**Problem**: Chat sessions or work is not being saved between sessions.

**Solution**:

1. Verify session saving is enabled in configuration
2. Check that session directory exists and is writable: `ls -la ~/.ricecoder/sessions/`
3. Ensure you have write permissions: `chmod 755 ~/.ricecoder/sessions/`
4. Check available disk space: `df -h`
5. Verify session file format is correct (JSON or YAML)
6. Check for file corruption: `rice session validate`
7. Try manually saving session: `rice session save --name my-session`
8. Check logs for save errors: `rice info --logs`

**Related Documentation**: [TUI Interface Guide](./TUI-Interface.md)

---

## Performance Issues

### Issue: RiceCoder Running Slowly

**Problem**: RiceCoder is slow to start, respond, or process requests.

**Solution**:

1. Check system resources:
   - CPU usage: `top` (macOS/Linux) or Task Manager (Windows)
   - Memory usage: `free -h` (Linux) or Task Manager (Windows)
   - Disk space: `df -h`
2. Close other applications to free resources
3. Check network latency to API provider: `ping api.openai.com`
4. Reduce number of concurrent operations
5. Disable unnecessary features or plugins
6. Check for background processes consuming resources
7. Upgrade system RAM if consistently low on memory
8. Use local models (Ollama) for faster responses without network latency

**Related Documentation**: [Local Models Guide](./Local-Models.md)

---

### Issue: High Memory Usage

**Problem**: RiceCoder consumes excessive memory or causes system to slow down.

**Solution**:

1. Check current memory usage: `ps aux | grep rice` (macOS/Linux)
2. Reduce chat history size (clear old sessions)
3. Disable streaming responses if enabled
4. Close unused sessions
5. Reduce number of concurrent operations
6. Check for memory leaks in logs: `rice info --logs`
7. Restart RiceCoder to clear memory
8. Consider using local models instead of cloud providers

**Related Documentation**: [Local Models Guide](./Local-Models.md)

---

### Issue: Slow API Responses

**Problem**: Requests to AI provider are slow or timing out.

**Solution**:

1. Check network connection speed: `speedtest-cli` or online speed test
2. Check latency to API provider: `ping api.openai.com`
3. Verify API provider is not experiencing issues
4. Check if API quota is exceeded
5. Try using a different API provider
6. Reduce request complexity or size
7. Use local models (Ollama) for faster responses
8. Check for network proxies or firewalls causing delays

**Related Documentation**: [AI Providers Guide](./AI-Providers.md), [Local Models Guide](./Local-Models.md)

---

### Issue: Disk Space Issues

**Problem**: RiceCoder reports low disk space or fails to save files.

**Solution**:

1. Check available disk space: `df -h`
2. Clean up old sessions: `rice session cleanup --older-than 30d`
3. Clear cache: `rice cache clear`
4. Remove old logs: `rm ~/.ricecoder/logs/*.log`
5. Move session directory to larger disk if needed
6. Compress old session files
7. Check for large files in RiceCoder directory: `du -sh ~/.ricecoder/*`
8. Free up disk space on system

**Related Documentation**: [Configuration Guide](./Configuration.md)

---

## Integration Issues

### Issue: Git Integration Not Working

**Problem**: RiceCoder can't access Git repository or Git commands fail.

**Solution**:

1. Verify Git is installed: `git --version`
2. Check Git configuration: `git config --list`
3. Verify repository exists and is accessible: `git status`
4. Check Git credentials are configured
5. Verify SSH keys are set up if using SSH: `ssh -T git@github.com`
6. Check file permissions on .git directory
7. Verify RiceCoder has permission to access repository
8. Try running Git command directly to isolate issue

**Related Documentation**: [Architecture Overview](./Architecture-Overview.md)

---

### Issue: IDE Integration Not Working

**Problem**: RiceCoder integration with IDE (VS Code, etc.) is not working.

**Solution**:

1. Verify IDE extension is installed and enabled
2. Check extension version is compatible with RiceCoder version
3. Restart IDE after installing/updating extension
4. Check IDE logs for errors
5. Verify RiceCoder server is running: `rice info --status`
6. Check firewall isn't blocking IDE-RiceCoder communication
7. Verify IDE has permission to access RiceCoder
8. Try reinstalling extension

**Related Documentation**: [Architecture Overview](./Architecture-Overview.md)

---

### Issue: LSP (Language Server Protocol) Not Working

**Problem**: Code completion, diagnostics, or other LSP features not working.

**Solution**:

1. Verify LSP is enabled in configuration
2. Check LSP server is running: `rice lsp status`
3. Verify editor supports LSP
4. Check editor LSP configuration
5. Restart editor and LSP server
6. Check LSP logs for errors: `rice lsp logs`
7. Verify language is supported by LSP
8. Try disabling and re-enabling LSP

**Related Documentation**: [Architecture Overview](./Architecture-Overview.md)

---

### Issue: Webhook Integration Failing

**Problem**: Webhooks are not being triggered or received.

**Solution**:

1. Verify webhook is configured correctly
2. Check webhook URL is accessible from internet
3. Verify firewall allows incoming webhook requests
4. Check webhook logs: `rice webhook logs`
5. Test webhook manually: `curl -X POST https://your-webhook-url`
6. Verify webhook secret/token is correct
7. Check webhook payload format matches expectations
8. Verify webhook provider is sending requests

**Related Documentation**: [Architecture Overview](./Architecture-Overview.md)

---

## Error Messages

### Installation Error Messages

#### "Binary not found in PATH"

**Meaning**: The installed binary is not accessible from command line.

**Solution**:
1. Verify installation completed: `rice --version`
2. Check PATH environment variable: `echo $PATH`
3. Verify binary location: `which rice` or `where rice`
4. Add to PATH if needed: `export PATH="$HOME/.cargo/bin:$PATH"`
5. Restart terminal

**Related Documentation**: [Installation Setup](./Installation-Setup.md)

---

#### "Checksum mismatch"

**Meaning**: Downloaded file doesn't match expected checksum (possible corruption or tampering).

**Solution**:
1. Delete corrupted file
2. Re-download from official source
3. Verify checksum matches: `sha256sum -c ricecoder.sha256`
4. Try alternative installation method
5. Check network connection for interruptions

**Related Documentation**: [Installation Setup](./Installation-Setup.md)

---

#### "Insufficient disk space"

**Meaning**: Not enough disk space to complete installation.

**Solution**:
1. Check available disk space: `df -h`
2. Free up disk space (delete old files, clear cache)
3. Try installing to different disk/partition
4. Use Docker for containerized installation (no disk space needed)

**Related Documentation**: [Installation Setup](./Installation-Setup.md)

---

#### "Network error during download"

**Meaning**: Network connection interrupted during download.

**Solution**:
1. Check internet connection: `ping github.com`
2. Try again (may be temporary)
3. Use VPN if ISP blocks downloads
4. Try alternative installation method
5. Check firewall/proxy settings

**Related Documentation**: [Installation Setup](./Installation-Setup.md)

---

### Configuration Error Messages

### "API Key Invalid"

**Meaning**: The API key provided is not valid or has expired.

**Solution**:
1. Verify API key is correct (no extra spaces or characters)
2. Check API key hasn't expired
3. Regenerate API key from provider's dashboard
4. Verify API key is for the correct provider
5. Check API key has necessary permissions

**Related Documentation**: [AI Providers Guide](./AI-Providers.md), [Configuration Guide](./Configuration.md)

---

### "Connection Timeout"

**Meaning**: Request to API provider timed out (took too long to respond).

**Solution**:
1. Check network connection
2. Verify API provider is online
3. Check network latency: `ping api.openai.com`
4. Try again (may be temporary issue)
5. Check if API provider is experiencing outages
6. Increase timeout value in configuration if possible
7. Use local models for faster responses

**Related Documentation**: [AI Providers Guide](./AI-Providers.md), [Local Models Guide](./Local-Models.md)

---

### "Rate Limit Exceeded"

**Meaning**: Too many requests sent to API provider in short time.

**Solution**:
1. Wait before making more requests
2. Check API provider's rate limits
3. Upgrade API plan for higher limits
4. Reduce number of concurrent requests
5. Implement request queuing
6. Use local models to avoid rate limits

**Related Documentation**: [AI Providers Guide](./AI-Providers.md), [Local Models Guide](./Local-Models.md)

---

### "Configuration Error: Invalid YAML"

**Meaning**: Configuration file has invalid YAML syntax.

**Solution**:
1. Check YAML syntax (use online validator)
2. Verify indentation is consistent (spaces, not tabs)
3. Check for missing colons or quotes
4. Compare with example configuration
5. Use YAML-aware editor
6. Reset to defaults: `rice config reset`

**Related Documentation**: [Configuration Guide](./Configuration.md)

---

### "Permission Denied"

**Meaning**: RiceCoder doesn't have permission to access file or directory.

**Solution**:
1. Check file/directory permissions: `ls -la`
2. Change permissions: `chmod 644 file` or `chmod 755 directory`
3. Check file ownership: `chown`
4. Verify running user has access
5. Check parent directory permissions
6. Try running with elevated privileges (use with caution)

**Related Documentation**: [Installation Setup](./Installation-Setup.md)

---

### "File Not Found"

**Meaning**: RiceCoder can't find specified file or directory.

**Solution**:
1. Verify file/directory path is correct
2. Check file exists: `ls -la /path/to/file`
3. Check working directory: `pwd`
4. Use absolute path instead of relative path
5. Check for typos in path
6. Verify file hasn't been moved or deleted

**Related Documentation**: [Configuration Guide](./Configuration.md)

---

### "Out of Memory"

**Meaning**: RiceCoder ran out of available memory.

**Solution**:
1. Close other applications
2. Reduce chat history size
3. Clear cache: `rice cache clear`
4. Restart RiceCoder
5. Check system memory: `free -h`
6. Upgrade system RAM
7. Use local models instead of cloud providers

**Related Documentation**: [Local Models Guide](./Local-Models.md)

---

## Getting Help

### Documentation Resources

- **Installation**: [Installation Setup Guide](./Installation-Setup.md)
- **Configuration**: [Configuration Guide](./Configuration.md)
- **TUI Interface**: [TUI Interface Guide](./TUI-Interface.md)
- **AI Providers**: [AI Providers Guide](./AI-Providers.md)
- **Local Models**: [Local Models Guide](./Local-Models.md)
- **Spec-Driven Development**: [Spec-Driven Development Guide](./Spec-Driven-Development.md)
- **FAQ**: [Frequently Asked Questions](./FAQ.md)

### Getting Support

**GitHub Issues**: Report bugs and request features on [GitHub Issues](https://github.com/moabualruz/ricecoder/issues)

**GitHub Discussions**: Ask questions and discuss RiceCoder on [GitHub Discussions](https://github.com/moabualruz/ricecoder/discussions)

**GitHub Issues**: Report bugs on [GitHub Issues](https://github.com/moabualruz/ricecoder/issues)

**GitHub Security**: Report security issues on [GitHub Security Advisories](https://github.com/moabualruz/ricecoder/security/advisories)

### Collecting Debug Information

When reporting issues, include:

1. RiceCoder version: `rice --version`
2. Operating system and version: `uname -a` (macOS/Linux) or `systeminfo` (Windows)
3. Terminal emulator and version
4. Configuration file (sanitized of sensitive data)
5. Error messages and logs: `rice info --logs`
6. Steps to reproduce the issue
7. Expected vs actual behavior

### Useful Commands for Troubleshooting

```bash
# Check RiceCoder version
rice --version

# Show system information
rice info --system

# Validate configuration
rice config validate

# Show configuration
rice config show

# Check logs
rice info --logs

# Clear cache
rice cache clear

# Reset to defaults
rice config reset

# Check status
rice info --status
```

---

## See Also

- [Installation Setup](./Installation-Setup.md) - Installation and setup guide
- [Configuration Guide](./Configuration.md) - Configuration options and examples
- [TUI Interface Guide](./TUI-Interface.md) - Terminal interface guide
- [AI Providers Guide](./AI-Providers.md) - AI provider setup and configuration
- [Local Models Guide](./Local-Models.md) - Using local models with Ollama
- [FAQ](./FAQ.md) - Frequently asked questions
- [Home](./Home.md) - Wiki home page

---

*Last updated: December 3, 2025*
