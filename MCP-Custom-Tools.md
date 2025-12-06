# Custom Tool Definition

**Status**: ✅ Complete

**Last Updated**: December 6, 2025

---

## Overview

Custom tools allow you to define simple tools in configuration without creating an MCP server. Define tools in JSON or Markdown format and they'll be automatically registered with RiceCoder.

## Configuration Files

### JSON Format

**Location**: `.ricecoder/custom-tools.json`

**Format**: JSON

### Markdown Format

**Location**: `.ricecoder/custom-tools.md`

**Format**: Markdown with YAML frontmatter

## JSON Format

### Structure

```json
{
  "tools": [
    {
      "id": "tool-id",
      "name": "Tool Name",
      "description": "Tool description",
      "category": "category",
      "parameters": [
        {
          "name": "param-name",
          "type": "string",
          "description": "Parameter description",
          "required": true,
          "default": "default-value"
        }
      ],
      "return_type": "string",
      "handler": "handler-name"
    }
  ]
}
```

### Field Reference

#### id (required)

Unique identifier for the tool. Used in tool invocation and permissions.

**Format**: `kebab-case`

**Example**: `calculate-sum`, `format-code`, `validate-json`

#### name (required)

Display name for the tool.

**Format**: Any string

**Example**: `Calculate Sum`, `Format Code`, `Validate JSON`

#### description (required)

Tool description. Displayed in help and documentation.

**Format**: Any string

**Example**: `Add two numbers together`

#### category (required)

Tool category for organization and discovery.

**Format**: `kebab-case`

**Example**: `math`, `code`, `validation`

#### parameters (optional)

Array of parameter definitions.

**Fields**:
- `name` (required): Parameter name
- `type` (required): Parameter type (string, number, boolean, object, array)
- `description` (required): Parameter description
- `required` (optional): Whether parameter is required (default: false)
- `default` (optional): Default value if not provided

**Example**:
```json
"parameters": [
  {
    "name": "a",
    "type": "number",
    "description": "First number",
    "required": true
  },
  {
    "name": "b",
    "type": "number",
    "description": "Second number",
    "required": true
  },
  {
    "name": "precision",
    "type": "number",
    "description": "Decimal precision",
    "required": false,
    "default": 2
  }
]
```

#### return_type (required)

Return type of the tool.

**Format**: Type name (string, number, boolean, object, array)

**Example**: `number`, `string`, `object`

#### handler (required)

Function name or script path for the tool implementation.

**Format**: Function name or path

**Example**: `math::sum`, `./handlers/format.js`

### Example

```json
{
  "tools": [
    {
      "id": "calculate-sum",
      "name": "Calculate Sum",
      "description": "Add two numbers together",
      "category": "math",
      "parameters": [
        {
          "name": "a",
          "type": "number",
          "description": "First number",
          "required": true
        },
        {
          "name": "b",
          "type": "number",
          "description": "Second number",
          "required": true
        }
      ],
      "return_type": "number",
      "handler": "math::sum"
    },
    {
      "id": "format-json",
      "name": "Format JSON",
      "description": "Format and validate JSON",
      "category": "validation",
      "parameters": [
        {
          "name": "json",
          "type": "string",
          "description": "JSON string to format",
          "required": true
        },
        {
          "name": "indent",
          "type": "number",
          "description": "Indentation spaces",
          "required": false,
          "default": 2
        }
      ],
      "return_type": "string",
      "handler": "validation::format_json"
    }
  ]
}
```

## Markdown Format

### Structure

```markdown
# Custom Tools

## Tool Name

- **ID**: tool-id
- **Category**: category
- **Description**: Tool description

### Parameters

- **param-name** (type, required/optional): Parameter description

### Returns

return-type
```

### Example

```markdown
# Custom Tools

## Calculate Sum

- **ID**: calculate-sum
- **Category**: math
- **Description**: Add two numbers together

### Parameters

- **a** (number, required): First number
- **b** (number, required): Second number

### Returns

number

---

## Format JSON

- **ID**: format-json
- **Category**: validation
- **Description**: Format and validate JSON

### Parameters

- **json** (string, required): JSON string to format
- **indent** (number, optional): Indentation spaces (default: 2)

### Returns

string
```

## Parameter Types

### string

Text parameter.

**Example**:
```json
{
  "name": "query",
  "type": "string",
  "description": "Search query",
  "required": true
}
```

### number

Numeric parameter (integer or float).

**Example**:
```json
{
  "name": "count",
  "type": "number",
  "description": "Number of results",
  "required": false,
  "default": 10
}
```

### boolean

Boolean parameter (true/false).

**Example**:
```json
{
  "name": "verbose",
  "type": "boolean",
  "description": "Enable verbose output",
  "required": false,
  "default": false
}
```

### object

Complex object parameter.

**Example**:
```json
{
  "name": "config",
  "type": "object",
  "description": "Configuration object",
  "required": false
}
```

### array

Array parameter.

**Example**:
```json
{
  "name": "items",
  "type": "array",
  "description": "List of items",
  "required": true
}
```

## Configuration Loading

Configurations are loaded from multiple sources in priority order:

1. **Project-level**: `.ricecoder/custom-tools.json` or `.ricecoder/custom-tools.md`
2. **User-level**: `~/.ricecoder/custom-tools.json` or `~/.ricecoder/custom-tools.md`
3. **Built-in defaults**: None

Later configurations override earlier ones.

## Hot-Reload

Configuration changes are automatically detected and applied:

```bash
# Edit configuration
nano .ricecoder/custom-tools.json

# Changes are automatically applied
# Or manually trigger reload
ricecoder config reload
```

## Validation

Configuration is validated on load:

```bash
# Validate configuration
ricecoder config validate

# Output:
# ✓ Configuration is valid
# ✓ All tools are registered
# ✓ All handlers are available
```

## Examples

### Example 1: Math Tools

```json
{
  "tools": [
    {
      "id": "calculate-sum",
      "name": "Calculate Sum",
      "description": "Add two numbers",
      "category": "math",
      "parameters": [
        {
          "name": "a",
          "type": "number",
          "description": "First number",
          "required": true
        },
        {
          "name": "b",
          "type": "number",
          "description": "Second number",
          "required": true
        }
      ],
      "return_type": "number",
      "handler": "math::sum"
    },
    {
      "id": "calculate-product",
      "name": "Calculate Product",
      "description": "Multiply two numbers",
      "category": "math",
      "parameters": [
        {
          "name": "a",
          "type": "number",
          "description": "First number",
          "required": true
        },
        {
          "name": "b",
          "type": "number",
          "description": "Second number",
          "required": true
        }
      ],
      "return_type": "number",
      "handler": "math::product"
    }
  ]
}
```

### Example 2: Validation Tools

```json
{
  "tools": [
    {
      "id": "validate-json",
      "name": "Validate JSON",
      "description": "Validate JSON string",
      "category": "validation",
      "parameters": [
        {
          "name": "json",
          "type": "string",
          "description": "JSON string to validate",
          "required": true
        }
      ],
      "return_type": "object",
      "handler": "validation::validate_json"
    },
    {
      "id": "validate-email",
      "name": "Validate Email",
      "description": "Validate email address",
      "category": "validation",
      "parameters": [
        {
          "name": "email",
          "type": "string",
          "description": "Email address to validate",
          "required": true
        }
      ],
      "return_type": "boolean",
      "handler": "validation::validate_email"
    }
  ]
}
```

### Example 3: Text Tools

```json
{
  "tools": [
    {
      "id": "uppercase",
      "name": "Uppercase",
      "description": "Convert text to uppercase",
      "category": "text",
      "parameters": [
        {
          "name": "text",
          "type": "string",
          "description": "Text to convert",
          "required": true
        }
      ],
      "return_type": "string",
      "handler": "text::uppercase"
    },
    {
      "id": "reverse",
      "name": "Reverse",
      "description": "Reverse text",
      "category": "text",
      "parameters": [
        {
          "name": "text",
          "type": "string",
          "description": "Text to reverse",
          "required": true
        }
      ],
      "return_type": "string",
      "handler": "text::reverse"
    }
  ]
}
```

## Troubleshooting

### Tool Not Registered

**Problem**: Custom tool not appearing in tool list

**Checklist**:
- [ ] Configuration file exists and is valid
- [ ] Tool ID is unique (no conflicts)
- [ ] All required fields are present
- [ ] Configuration hot-reload completed

**Debug**:
```bash
# Validate configuration
ricecoder config validate

# List tools
ricecoder tools list

# Check configuration
cat .ricecoder/custom-tools.json
```

### Invalid Configuration

**Error**: `Invalid configuration: missing required field 'handler'`

**Solutions**:
1. Check all required fields are present
2. Verify JSON syntax: `jq . .ricecoder/custom-tools.json`
3. Check Markdown format if using Markdown
4. Review examples above

### Handler Not Found

**Error**: `Handler 'math::sum' not found`

**Solutions**:
1. Verify handler name is correct
2. Check handler is implemented
3. Verify handler is in correct module
4. Check handler is exported

## See Also

- [MCP Integration](./MCP-Integration.md)
- [MCP Server Configuration](./MCP-Server-Configuration.md)
- [Permission Configuration](./MCP-Permissions.md)
- [Configuration Guide](./Configuration.md)

---

*Last updated: December 6, 2025*
