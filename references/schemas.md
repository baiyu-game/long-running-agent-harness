# JSON Schemas

This document defines the JSON structures used by the Long-Running Agent Harness.

## Feature List Schema

### Complete Structure

```json
{
  "project_name": "string",
  "project_description": "string",
  "created_at": "YYYY-MM-DD",
  "last_updated": "YYYY-MM-DD",
  "features": ["Feature"]
}
```

### Field Definitions

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `project_name` | string | Yes | Human-readable project name |
| `project_description` | string | Yes | Brief description of the project |
| `created_at` | string | Yes | ISO date when project was created |
| `last_updated` | string | Yes | ISO date of last update |
| `features` | array | Yes | Array of Feature objects |

## Feature Object Schema

### Complete Structure

```json
{
  "id": "FEAT-XXX",
  "category": "string",
  "priority": "high|medium|low",
  "description": "string",
  "steps": ["string"],
  "passes": false
}
```

### Field Definitions

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique identifier (e.g., "FEAT-001") |
| `category` | string | Yes | Feature category |
| `priority` | string | Yes | Priority level: "high", "medium", or "low" |
| `description` | string | Yes | Clear description of what the feature does |
| `steps` | array | Yes | Array of testable steps to verify the feature |
| `passes` | boolean | Yes | Whether the feature is complete and tested |

### Category Values

| Category | Description |
|----------|-------------|
| `environment` | Project setup, configuration, tooling |
| `functional` | Core business functionality |
| `ui` | User interface components and layouts |
| `api` | API endpoints and integrations |
| `testing` | Test coverage and testing infrastructure |
| `documentation` | Documentation and comments |
| `security` | Authentication, authorization, data protection |
| `performance` | Optimization, caching, scalability |
| `deployment` | CI/CD, hosting, infrastructure |
| `accessibility` | A11y compliance and assistive technology support |

### Priority Values

| Priority | Description |
|----------|-------------|
| `high` | Must have for MVP, blocking other work |
| `medium` | Important but not blocking |
| `low` | Nice to have, can be deferred |

## Example Feature List

```json
{
  "project_name": "Todo Application",
  "project_description": "A simple todo application with user authentication",
  "created_at": "2024-01-15",
  "last_updated": "2024-01-20",
  "features": [
    {
      "id": "FEAT-001",
      "category": "environment",
      "priority": "high",
      "description": "Initialize project structure with required directories",
      "steps": [
        "Create src directory for source code",
        "Create tests directory for test files",
        "Create docs directory for documentation",
        "Verify all directories exist"
      ],
      "passes": true
    },
    {
      "id": "FEAT-002",
      "category": "functional",
      "priority": "high",
      "description": "User can create a new account",
      "steps": [
        "Navigate to signup page",
        "Enter valid email and password",
        "Click submit button",
        "Verify account is created in database",
        "Verify user is redirected to dashboard"
      ],
      "passes": false
    },
    {
      "id": "FEAT-003",
      "category": "functional",
      "priority": "high",
      "description": "User can log in to their account",
      "steps": [
        "Navigate to login page",
        "Enter valid credentials",
        "Click login button",
        "Verify user is authenticated",
        "Verify user is redirected to dashboard"
      ],
      "passes": false
    },
    {
      "id": "FEAT-004",
      "category": "functional",
      "priority": "medium",
      "description": "User can create a new todo item",
      "steps": [
        "Click 'Add Todo' button",
        "Enter todo title",
        "Click save button",
        "Verify todo appears in list",
        "Verify todo is saved to database"
      ],
      "passes": false
    },
    {
      "id": "FEAT-005",
      "category": "ui",
      "priority": "low",
      "description": "Application has responsive design for mobile",
      "steps": [
        "Open application on mobile viewport",
        "Verify layout adapts to screen size",
        "Verify all controls are accessible",
        "Verify text is readable"
      ],
      "passes": false
    }
  ]
}
```

## Progress Log Schema

The progress log is a plain text file with a specific format.

### Session Entry Format

```text
--------------------------------------------------------------------------------
Session: [NUMBER]
Date: [YYYY-MM-DD]
Agent Type: [Initializer|Coding]
--------------------------------------------------------------------------------

ACTIONS TAKEN:
1. [Action description]
2. [Action description]
...

FEATURE WORKED ON:
- [Feature ID]: [Description] - [PASSING|PENDING|FAILED]

CHANGES MADE:
- [File path]: [Change description]
- [File path]: [Change description]
...

TEST RESULTS:
- [Test name]: PASS|FAIL
- [Test name]: PASS|FAIL
...

ISSUES ENCOUNTERED:
- [Issue description or "None"]

NEXT STEPS:
1. [Next recommended action]
2. [Next recommended action]
...

--------------------------------------------------------------------------------
END OF SESSION [NUMBER]
--------------------------------------------------------------------------------
```

## Validation Rules

### Feature ID Format
- Must match pattern: `FEAT-\d{3}`
- Example: `FEAT-001`, `FEAT-002`, `FEAT-010`

### Date Format
- Must be ISO 8601 date: `YYYY-MM-DD`
- Example: `2024-01-15`

### Boolean Fields
- Must be literal `true` or `false` (not strings)
- Example: `"passes": true`

### Array Fields
- Must be valid JSON arrays
- Can be empty but must not be omitted
- Example: `"steps": []`

## Migration Guide

When updating the schema:

1. Add new fields with default values
2. Keep backward compatibility
3. Update all existing feature_list.json files
4. Document changes in this file
