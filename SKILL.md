---
name: long-running-agent-harness
description: |
  Manage AI agent workflows across multiple context windows for long-running projects. Supports project initialization, feature tracking, progress logging, and incremental development. Use PROACTIVELY when the user mentions "long-running project", "incremental development", "feature tracking", "multi-session development", "project progress", "create new project scaffold", or any complex task that needs to be completed in stages across multiple sessions.
---

# Long-Running Agent Harness

A workflow system for managing AI agents across multiple context windows. Enables consistent progress on large projects by maintaining state through structured tracking files.

## Why This Skill

Large projects cannot be completed in a single session. This skill provides:

- **Context Continuity**: Pick up where you left off across sessions
- **Progress Visibility**: Clear tracking of what's done and what's next
- **Incremental Delivery**: Complete one feature at a time with verification
- **Quality Assurance**: Test before marking features complete

## Core Workflows

### 1. Project Initialization (First Session)

Use when starting a new project. Read [initializer_workflow.md](references/initializer_workflow.md) for detailed instructions.

**Quick Start:**
1. Create directory structure: `src/`, `tests/`, `docs/`, `prompts/`
2. Generate `feature_list.json` with all planned features
3. Create `progress.txt` for session logging
4. Initialize Git repository

### 2. Incremental Development (Continuation Sessions)

Use when continuing work on an existing project. Read [coding_workflow.md](references/coding_workflow.md) for detailed instructions.

**Session Routine:**
1. Read `progress.txt` to understand recent work
2. Check `git log --oneline -20` for recent commits
3. Read `feature_list.json` to find next failing feature
4. Implement ONE feature completely
5. Test thoroughly before marking as passing
6. Update `progress.txt` with session summary
7. Commit changes with descriptive message

## Required Files

```
project-root/
├── feature_list.json     # Feature tracking (JSON)
├── progress.txt          # Progress log (text)
├── init.ps1              # Environment initialization
├── src/                  # Source code
├── tests/                # Test files
├── docs/                 # Documentation
└── prompts/              # Agent prompts (optional)
```

## Feature List Structure

See [schemas.md](references/schemas.md) for complete JSON schema.

```json
{
  "project_name": "My Project",
  "project_description": "Description",
  "created_at": "2024-01-01",
  "last_updated": "2024-01-15",
  "features": [
    {
      "id": "FEAT-001",
      "category": "functional",
      "priority": "high",
      "description": "Feature description",
      "steps": ["Step 1", "Step 2", "Step 3"],
      "passes": false
    }
  ]
}
```

## Feature Selection Rules

When choosing the next feature to work on:

1. **Priority Order**: high > medium > low
2. **Within Priority**: First failing feature in list order
3. **One at a Time**: Complete ONE feature per session
4. **Full Completion**: Test and verify before marking passing

## Progress Log Format

```text
--------------------------------------------------------------------------------
Session: [N]
Date: [YYYY-MM-DD]
Agent Type: Coding
--------------------------------------------------------------------------------

ACTIONS TAKEN:
1. [Action 1]
2. [Action 2]

FEATURE WORKED ON:
- [Feature ID]: [Description] - [STATUS]

CHANGES MADE:
- [File]: [Change description]

TEST RESULTS:
- [Test]: PASS/FAIL

NEXT STEPS:
1. [Next action]
--------------------------------------------------------------------------------
END OF SESSION [N]
--------------------------------------------------------------------------------
```

## Quality Rules

### MUST Do
- Test features thoroughly before marking `passes: true`
- Update `progress.txt` after each session
- Make Git commits with descriptive messages
- Leave codebase in working state

### MUST NOT Do
- Mark features passing without testing
- Modify feature descriptions or steps
- Remove features from the list
- Leave half-implemented features

## Session Checklist

Before ending each session:

- [ ] Feature selected from `feature_list.json`
- [ ] Code changes implemented
- [ ] Feature tested end-to-end
- [ ] Existing tests still pass
- [ ] `progress.txt` updated
- [ ] Git commit made
- [ ] App is in working state

## Common Scenarios

### Starting a New Project
```
User: "I want to build a todo app"
→ Use initializer workflow
→ Create comprehensive feature list
→ Set up project structure
```

### Continuing Development
```
User: "Continue working on my project"
→ Read progress.txt
→ Find next failing feature
→ Implement and test
→ Update tracking files
```

### Checking Status
```
User: "What's the project status?"
→ Read feature_list.json
→ Report: X/Y features passing (Z%)
→ Show next feature to work on
```

### Running Tests
```
User: "Run tests for feature FEAT-005"
→ Execute test steps
→ Update passes field based on results
→ Report results to user
```

## Reference Files

| File | Purpose |
|------|---------|
| [initializer_workflow.md](references/initializer_workflow.md) | Detailed initialization workflow |
| [coding_workflow.md](references/coding_workflow.md) | Detailed development workflow |
| [schemas.md](references/schemas.md) | JSON structure definitions |
