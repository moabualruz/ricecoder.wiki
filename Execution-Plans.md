# Execution Plans Guide

Execute code changes safely with step-by-step planning, risk assessment, and automatic testing.

**Status**: ✅ Complete

**Phase**: Phase 2 - Alpha Enhanced Features

**Last Updated**: December 4, 2025

---

## Overview

The RiceCoder Execution Plans module provides safe, controlled execution of code changes. Before making any modifications, RiceCoder generates a detailed execution plan showing all proposed steps, estimates complexity and risk, and requires user approval. During execution, you can monitor progress, pause/resume, skip steps, and automatically rollback on failure.

### Key Concepts

- **Execution Plans**: Preview all changes before execution with step-by-step breakdown
- **Risk Scoring**: Automatic assessment of change risk with approval requirements
- **Test Integration**: Auto-detect and run tests to validate changes
- **Approval Gates**: Human approval checkpoints for critical operations
- **Pause & Resume**: Pause execution between steps and resume later
- **Rollback**: Automatic rollback on failure to restore previous state
- **Execution Modes**: Choose between automatic, step-by-step, or dry-run modes

---

## Getting Started

### Basic Execution

Generate and execute a plan:

```bash
# Generate execution plan
rice plan generate --task "Add error handling to main.rs"

# Review the plan (shows steps, risk score, estimated time)
# Plan is displayed in TUI with approval prompt

# Approve and execute
# Press 'y' to approve, 'n' to reject, 'e' to edit

# Monitor execution progress
rice plan status
```

### Viewing Plans

View execution plans:

```bash
# View current plan
rice plan show

# View plan history
rice plan history

# View specific plan
rice plan show --id plan-123
```

### Execution Modes

Choose how to execute:

```bash
# Automatic mode (fastest, minimal approval)
rice plan execute --mode automatic

# Step-by-step mode (approve each step)
rice plan execute --mode step-by-step

# Dry-run mode (preview without changes)
rice plan execute --mode dry-run
```

---

## Execution Plans

### Plan Structure

An execution plan contains:

```
Execution Plan: Add error handling
├── Risk Score: 35/100 (Low)
├── Estimated Duration: 5 minutes
├── Estimated Complexity: Moderate
├── Requires Approval: No
│
├── Step 1: Modify src/main.rs
│   ├── Action: Modify file
│   ├── Risk: Low
│   └── Rollback: Restore from backup
│
├── Step 2: Run tests
│   ├── Action: Run tests
│   ├── Framework: Rust (cargo test)
│   └── Rollback: N/A
│
└── Step 3: Verify changes
    ├── Action: Run command
    ├── Command: cargo build --release
    └── Rollback: N/A
```

### Plan Details

View detailed plan information:

```bash
# View plan details
rice plan show --details

# Output:
# Execution Plan: Add error handling
# ===================================
# 
# ID: plan-123
# Status: Pending Approval
# Created: 2025-12-04 10:30:00
# 
# Risk Assessment:
#   Overall Score: 35/100 (Low)
#   File Count: 1
#   Critical Files: 0
#   Deletions: 0
#   Scope: 1 step
# 
# Estimated Duration: 5 minutes
# Estimated Complexity: Moderate
# 
# Steps:
#   1. Modify src/main.rs (Low risk)
#   2. Run tests (Low risk)
#   3. Verify changes (Low risk)
# 
# Approval Required: No
# Editable: Yes
```

### Editing Plans

Edit plans before execution:

```bash
# Edit plan
rice plan edit --id plan-123

# In editor:
# - Remove steps you don't want
# - Reorder steps
# - Modify step parameters
# - Save and exit

# Verify edited plan
rice plan show --id plan-123
```

---

## Risk Scoring

### Risk Assessment

RiceCoder automatically assesses risk:

```bash
# View risk assessment
rice plan risk-report --id plan-123

# Output:
# Risk Assessment Report
# ====================
# 
# Overall Risk Score: 35/100 (Low)
# 
# Risk Factors:
#   - File Count: 1 file (weight: 0.1)
#   - Critical Files: 0 files (weight: 0.0)
#   - Deletions: 0 files (weight: 0.0)
#   - Scope: 1 step (weight: 0.25)
# 
# Risk Level: Low
# Approval Required: No
# 
# Critical Files Detected: None
# 
# Recommendations:
#   - Safe to execute automatically
#   - No approval required
```

### Risk Levels

Risk levels determine approval requirements:

| Level | Score | Approval | Description |
|-------|-------|----------|-------------|
| **Low** | 0-50 | Optional | Safe changes, no approval needed |
| **Medium** | 50-150 | Recommended | Moderate risk, approval suggested |
| **High** | 150-250 | Required | High risk, approval required |
| **Critical** | 250+ | Required | Critical risk, approval + review required |

### Critical Files

Critical files are weighted higher in risk calculation:

- `Cargo.toml` - Rust project configuration
- `package.json` - Node.js project configuration
- `setup.py` - Python project configuration
- `Dockerfile` - Container configuration
- `.env` - Environment configuration
- `docker-compose.yml` - Docker Compose configuration

Modifying critical files increases risk score significantly.

---

## Execution Modes

### Automatic Mode

Execute all steps without user intervention:

```bash
# Run in automatic mode
rice plan execute --mode automatic

# Characteristics:
# - All steps execute without approval
# - Fastest execution
# - Approval gates skipped (except Critical risk)
# - Best for low-risk, trusted changes
```

### Step-by-Step Mode

Approve each step before execution:

```bash
# Run in step-by-step mode
rice plan execute --mode step-by-step

# For each step:
# - Step details displayed
# - Approve/reject/skip options
# - Can pause between steps
# - Best for high-risk or unfamiliar changes
```

### Dry-Run Mode

Preview changes without applying them:

```bash
# Run in dry-run mode
rice plan execute --mode dry-run

# Output shows:
# - What files would be created
# - What files would be modified
# - What files would be deleted
# - What commands would be run
# - No actual changes made
# - Best for validation before execution
```

### Mode Configuration

Set default execution mode:

```yaml
# .ricecoder/config.yaml
execution:
  default-mode: step-by-step
  
  # Per-task mode override
  task-modes:
    "Add error handling": automatic
    "Refactor database": step-by-step
```

---

## Test Running

### Auto-Detection

RiceCoder auto-detects test frameworks:

```bash
# Rust projects
# Detects: Cargo.toml
# Command: cargo test

# TypeScript/Node.js projects
# Detects: package.json with test script
# Command: npm test or yarn test

# Python projects
# Detects: pytest.ini or setup.py
# Command: pytest
```

### Running Tests

Tests run automatically after changes:

```bash
# View test results
rice plan test-results --id plan-123

# Output:
# Test Results
# ============
# 
# Framework: Rust (cargo test)
# Status: Passed
# 
# Summary:
#   Passed: 42
#   Failed: 0
#   Skipped: 2
#   Total: 44
# 
# Duration: 15 seconds
```

### Test Failures

Handle test failures:

```bash
# View test failures
rice plan test-failures --id plan-123

# Output:
# Test Failures
# =============
# 
# Failed Tests:
#   1. test_error_handling
#      Location: src/main.rs:42
#      Error: assertion failed: result.is_ok()
#      
#   2. test_edge_case
#      Location: src/main.rs:58
#      Error: expected 5, got 4

# Options:
# - Fix code and retry
# - Skip failing tests
# - Reject plan
```

### Custom Test Commands

Configure custom test commands:

```yaml
# .ricecoder/config.yaml
execution:
  test-commands:
    rust: "cargo test --all"
    typescript: "npm run test:ci"
    python: "pytest -v"
```

---

## Approval Gates

### Approval Workflow

High-risk operations require approval:

```bash
# View approval status
rice plan approval-status --id plan-123

# Output:
# Approval Status
# ===============
# 
# Plan: Add error handling
# Risk Level: High
# Approval Required: Yes
# 
# Approval Decisions:
#   - Step 1 (Modify Cargo.toml): Pending
#   - Step 2 (Run tests): Pending
#   - Step 3 (Verify changes): Pending
```

### Approving Plans

Approve or reject plans:

```bash
# Approve plan
rice plan approve --id plan-123

# Reject plan
rice plan reject --id plan-123 --reason "Need to review changes first"

# Approve specific step
rice plan approve-step --id plan-123 --step 1

# Reject specific step
rice plan reject-step --id plan-123 --step 1
```

### Approval History

View approval decisions:

```bash
# View approval history
rice plan approval-history --id plan-123

# Output:
# Approval History
# ================
# 
# Plan: Add error handling
# 
# Decisions:
#   2025-12-04 10:35:00 - Approved by user
#   2025-12-04 10:35:05 - Step 1 approved
#   2025-12-04 10:35:10 - Step 2 approved
#   2025-12-04 10:35:15 - Step 3 approved
```

---

## Pause and Resume

### Pausing Execution

Pause execution between steps:

```bash
# Pause execution
rice plan pause --id plan-123

# Execution pauses after current step completes
# State is saved automatically
```

### Resuming Execution

Resume paused execution:

```bash
# Resume execution
rice plan resume --id plan-123

# Execution resumes from paused step
# Previously completed steps are not re-executed
```

### Execution State

View execution state:

```bash
# View execution state
rice plan state --id plan-123

# Output:
# Execution State
# ===============
# 
# Plan: Add error handling
# Status: Paused
# Current Step: 2 (Run tests)
# Progress: 33% (1/3 steps completed)
# 
# Completed Steps:
#   - Step 1: Modify src/main.rs (5 seconds)
# 
# Pending Steps:
#   - Step 2: Run tests
#   - Step 3: Verify changes
# 
# Paused At: 2025-12-04 10:35:30
# Estimated Remaining: 4 minutes
```

---

## Rollback

### Automatic Rollback

Rollback on failure:

```bash
# Execution fails at step 2
# Automatic rollback triggered

# View rollback status
rice plan rollback-status --id plan-123

# Output:
# Rollback Status
# ===============
# 
# Plan: Add error handling
# Status: Rolled Back
# 
# Rollback Actions:
#   - Restore src/main.rs from backup
#   - Delete temporary files
#   - Restore project state
# 
# Rollback Result: Success
# All changes reverted
```

### Manual Rollback

Manually rollback completed execution:

```bash
# Rollback completed execution
rice plan rollback --id plan-123

# Confirmation prompt:
# Are you sure you want to rollback plan-123?
# This will revert all changes.
# 
# Type 'yes' to confirm: yes
# 
# Rollback in progress...
# Rollback complete!
```

### Rollback Verification

Verify rollback completeness:

```bash
# Verify rollback
rice plan verify-rollback --id plan-123

# Output:
# Rollback Verification
# ====================
# 
# Plan: Add error handling
# 
# Files Checked:
#   - src/main.rs: ✓ Restored
#   - src/lib.rs: ✓ Unchanged
#   - Cargo.toml: ✓ Restored
# 
# Verification Result: Success
# All files verified
```

---

## Progress Tracking

### Real-Time Status

Monitor execution progress:

```bash
# View progress
rice plan progress --id plan-123

# Output:
# Execution Progress
# ==================
# 
# Plan: Add error handling
# Status: Running
# Progress: 66% (2/3 steps completed)
# Current Step: 3 (Verify changes)
# 
# Step Progress:
#   ✓ Step 1: Modify src/main.rs (5 seconds)
#   ✓ Step 2: Run tests (15 seconds)
#   ⟳ Step 3: Verify changes (in progress)
# 
# Estimated Completion: 2025-12-04 10:40:00 (2 minutes remaining)
```

### Activity Log

View execution activity:

```bash
# View activity log
rice plan logs --id plan-123

# Output:
# Activity Log
# ============
# 
# 2025-12-04 10:30:00 [INFO] Plan created
# 2025-12-04 10:30:05 [INFO] Risk assessment: Low (35/100)
# 2025-12-04 10:30:10 [INFO] Plan approved
# 2025-12-04 10:30:15 [INFO] Execution started
# 2025-12-04 10:30:20 [INFO] Step 1 started: Modify src/main.rs
# 2025-12-04 10:30:25 [INFO] Step 1 completed (5 seconds)
# 2025-12-04 10:30:26 [INFO] Step 2 started: Run tests
# 2025-12-04 10:30:41 [INFO] Step 2 completed (15 seconds)
# 2025-12-04 10:30:42 [INFO] Step 3 started: Verify changes
```

### Metrics

View execution metrics:

```bash
# View metrics
rice plan metrics --id plan-123

# Output:
# Execution Metrics
# =================
# 
# Plan: Add error handling
# 
# Timing:
#   Total Duration: 20 seconds
#   Step 1 Duration: 5 seconds
#   Step 2 Duration: 15 seconds
#   Step 3 Duration: 0 seconds (in progress)
# 
# Success Rate: 100%
# Retry Count: 0
# Rollback Count: 0
```

---

## Configuration

### Execution Configuration

Configure execution behavior:

```yaml
# .ricecoder/config.yaml
execution:
  # Default execution mode
  default-mode: step-by-step
  
  # Approval timeout
  approval-timeout: 1h
  
  # Step timeout
  step-timeout: 30m
  
  # Retry configuration
  retry:
    enabled: true
    max-attempts: 3
    delay: 5s
    backoff: exponential
  
  # State persistence
  state:
    enabled: true
    location: ~/.ricecoder/execution/state/
  
  # Logging
  logging:
    enabled: true
    level: info
    location: ~/.ricecoder/execution/logs/
```

### Risk Scoring Configuration

Configure risk assessment:

```yaml
# .ricecoder/config.yaml
risk-scoring:
  enabled: true
  
  # Risk factors
  factors:
    file-count: 0.1
    critical-files: 0.5
    deletions: 0.3
    scope: 0.25
  
  # Approval thresholds
  thresholds:
    low: 50
    medium: 150
    high: 250
  
  # Critical files
  critical-files:
    - Cargo.toml
    - package.json
    - setup.py
    - Dockerfile
    - .env
    - docker-compose.yml
```

### Test Configuration

Configure test running:

```yaml
# .ricecoder/config.yaml
execution:
  test-commands:
    rust: "cargo test --all"
    typescript: "npm run test:ci"
    python: "pytest -v"
  
  # Test timeout
  test-timeout: 10m
  
  # Fail on test failure
  fail-on-test-failure: true
```

---

## Usage Examples

### Example 1: Simple Automatic Execution

Execute a simple change automatically:

```bash
# Generate plan
rice plan generate --task "Add logging to main.rs"

# Plan shows:
# - 1 file modified
# - Risk: Low (20/100)
# - No approval required
# - Estimated time: 2 minutes

# Execute automatically
rice plan execute --mode automatic

# Execution completes
# All changes applied
```

### Example 2: High-Risk Step-by-Step Execution

Execute a high-risk change with approval:

```bash
# Generate plan
rice plan generate --task "Refactor database schema"

# Plan shows:
# - 3 files modified (including Cargo.toml)
# - Risk: High (180/100)
# - Approval required
# - Estimated time: 15 minutes

# Execute step-by-step
rice plan execute --mode step-by-step

# For each step:
# - Review step details
# - Approve or reject
# - Monitor progress

# All steps approved and executed
```

### Example 3: Dry-Run Preview

Preview changes before execution:

```bash
# Generate plan
rice plan generate --task "Add error handling"

# Execute in dry-run mode
rice plan execute --mode dry-run

# Output shows:
# - Files that would be created
# - Files that would be modified
# - Files that would be deleted
# - Commands that would be run

# No actual changes made
# Review output and decide to execute or reject
```

### Example 4: Pause and Resume

Pause execution and resume later:

```bash
# Start execution
rice plan execute --id plan-123

# After step 1 completes, pause
rice plan pause --id plan-123

# Later, resume execution
rice plan resume --id plan-123

# Execution continues from step 2
# Step 1 not re-executed
```

### Example 5: Rollback on Failure

Automatic rollback on test failure:

```bash
# Execute plan
rice plan execute --id plan-123

# Step 1: Modify code - Success
# Step 2: Run tests - Failure (tests fail)
# Automatic rollback triggered

# View rollback status
rice plan rollback-status --id plan-123

# All changes reverted
# Project restored to previous state
```

---

## Troubleshooting

### Issue: Plan approval times out

**Solution**: Increase approval timeout or approve plan:

```bash
# Approve plan
rice plan approve --id plan-123

# Or increase timeout
rice plan execute --id plan-123 --approval-timeout 2h
```

### Issue: Step execution times out

**Solution**: Increase step timeout or skip step:

```bash
# Skip step
rice plan skip-step --id plan-123 --step 2

# Or increase timeout
rice plan execute --id plan-123 --step-timeout 1h
```

### Issue: Tests fail during execution

**Solution**: Review test failures and fix code:

```bash
# View test failures
rice plan test-failures --id plan-123

# Fix code
# Regenerate plan
rice plan generate --task "Fix test failures"

# Execute new plan
rice plan execute
```

### Issue: Rollback failed

**Solution**: Check rollback status and retry:

```bash
# View rollback status
rice plan rollback-status --id plan-123

# Retry rollback
rice plan rollback --id plan-123 --force
```

### Issue: Plan state corrupted

**Solution**: Reset state and restart:

```bash
# Reset plan state
rice plan reset --id plan-123

# Regenerate plan
rice plan generate --task "Your task"

# Execute new plan
rice plan execute
```

### Issue: Execution stuck waiting for approval

**Solution**: Check approval status and approve/reject:

```bash
# View approval status
rice plan approval-status --id plan-123

# Approve plan
rice plan approve --id plan-123

# Or reject
rice plan reject --id plan-123
```

### Issue: Risk score too high

**Solution**: Review risk factors and edit plan:

```bash
# View risk assessment
rice plan risk-report --id plan-123

# Edit plan to reduce risk
rice plan edit --id plan-123

# Remove high-risk steps or split into smaller plans
# Execute edited plan
rice plan execute --id plan-123
```

---

## Best Practices

### 1. Review Plans Before Execution

Always review execution plans:

```bash
# Generate plan
rice plan generate --task "Your task"

# Review plan details
rice plan show --details

# Check risk assessment
rice plan risk-report

# Approve and execute
rice plan execute
```

### 2. Use Dry-Run for Unfamiliar Changes

Preview changes before execution:

```bash
# Execute in dry-run mode
rice plan execute --mode dry-run

# Review output
# Decide to execute or reject
```

### 3. Start with Step-by-Step Mode

Use step-by-step mode for high-risk changes:

```bash
# Execute in step-by-step mode
rice plan execute --mode step-by-step

# Approve each step
# Monitor progress
```

### 4. Monitor Progress

Check execution progress regularly:

```bash
# View progress
rice plan progress --id plan-123

# View activity log
rice plan logs --id plan-123
```

### 5. Handle Failures Gracefully

Review failures and retry:

```bash
# View test failures
rice plan test-failures --id plan-123

# Fix code
# Regenerate plan
rice plan generate --task "Fix failures"

# Execute new plan
rice plan execute
```

### 6. Use Pause/Resume for Long Operations

Pause long-running executions:

```bash
# Pause execution
rice plan pause --id plan-123

# Resume later
rice plan resume --id plan-123
```

### 7. Configure Defaults

Set default execution mode:

```yaml
# .ricecoder/config.yaml
execution:
  default-mode: step-by-step
```

### 8. Review Rollback Capability

Ensure rollback is available:

```bash
# View rollback status
rice plan rollback-status --id plan-123

# Verify rollback capability
rice plan verify-rollback --id plan-123
```

---

## Advanced Usage

### Custom Execution Workflows

Create custom execution workflows:

```bash
# Create custom workflow
rice plan workflow create my-workflow

# Edit workflow
vim .ricecoder/workflows/my-workflow.yaml

# Execute workflow
rice plan workflow run my-workflow
```

### Integration with CI/CD

Run execution plans in CI/CD:

```yaml
# .github/workflows/execution.yml
- name: Generate plan
  run: rice plan generate --task "Run tests"

- name: Execute plan
  run: rice plan execute --mode automatic

- name: Check status
  run: rice plan status
```

### Programmatic Usage

Use execution plans programmatically:

```rust
use ricecoder_execution::{ExecutionManager, ExecutionPlan};

let manager = ExecutionManager::new();
let plan = ExecutionPlan::from_task("Add error handling")?;

let result = manager.execute(&plan).await?;
println!("Status: {:?}", result.status);
```

---

## See Also

- [Quick Start Guide](./Quick-Start.md) - Get started with RiceCoder
- [Workflows & Execution](./Workflows-Execution.md) - Learn about workflows
- [Multi-Agent Framework](./Multi-Agent-Framework.md) - Learn about agents
- [Configuration Guide](./Configuration.md) - Configure RiceCoder
- [CLI Commands](./CLI-Commands.md) - Learn all CLI commands
- [Architecture Overview](./Architecture-Overview.md) - System architecture
- [Troubleshooting Guide](./Troubleshooting.md) - Solve common problems

---

*Last updated: December 4, 2025*
