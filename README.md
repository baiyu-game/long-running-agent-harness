# Long-Running Agent Harness

[English](./README.md) | [中文](./README_CN.md)

A workflow system for managing AI agents across multiple context windows. Enables consistent progress on large projects by maintaining state through structured tracking files.

## Overview

This project implements the harness system described in Anthropic's engineering article [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents).

## The Problem

As AI agents become more capable, developers are increasingly asking them to take on complex tasks requiring work that spans hours, or even days. However, getting agents to make consistent progress across multiple context windows remains an open problem.

The core challenge: **each new session begins with no memory of what came before**.

## The Solution

We use a **two-part solution**:

### 1. Initializer Agent
The very first agent session uses a specialized prompt that asks the model to set up the initial environment:
- An `init.sh` / `init.ps1` script
- A `feature_list.json` file with comprehensive feature requirements
- A `progress.txt` file that keeps a log of what agents have done
- An initial git commit

### 2. Coding Agent
Every subsequent session asks the model to make incremental progress, then leave structured updates:
- Work on ONE feature at a time
- Test thoroughly before marking features complete
- Update progress files
- Make git commits with descriptive messages

## Key Components

### Feature List (feature_list.json)

A structured JSON file that tracks all features:

```json
{
  "project_name": "My Project",
  "features": [
    {
      "id": "FEAT-001",
      "category": "functional",
      "priority": "high",
      "description": "User can create a new account",
      "steps": [
        "Navigate to signup page",
        "Enter valid email and password",
        "Click submit button",
        "Verify account is created"
      ],
      "passes": false
    }
  ]
}
```

### Progress Log (progress.txt)

Tracks session-by-session progress:

```text
--------------------------------------------------------------------------------
Session: 1
Date: 2024-01-15
Agent Type: Coding
--------------------------------------------------------------------------------

ACTIONS TAKEN:
1. Implemented user registration
2. Added email validation
3. Created login form

FEATURE WORKED ON:
- FEAT-001: User can create a new account - PASSING
--------------------------------------------------------------------------------
```

## How It Works

### Session Startup

1. Run `pwd` to verify location
2. Read `progress.txt` to understand recent work
3. Check `git log --oneline -20` for history
4. Read `feature_list.json` to find next failing feature

### Feature Selection Rules

1. Filter: Only features with `passes: false`
2. Priority: high > medium > low
3. One at a time: Complete ONE feature per session

### Session End

1. Test feature thoroughly
2. Update `progress.txt`
3. Make git commit
4. Leave codebase in working state

## Common Failure Modes

| Problem | Solution |
|---------|----------|
| Agent tries to do too much at once | Work on ONE feature per session |
| Agent declares victory too early | Use feature list, test thoroughly |
| Agent leaves bugs | Always test before marking passing |
| Agent loses context | Read progress.txt and git history |

## File Structure

```
project-root/
├── feature_list.json     # Feature tracking (JSON)
├── progress.txt          # Progress log (text)
├── init.ps1              # Environment initialization
├── src/                  # Source code
├── tests/                # Test files
├── docs/                 # Documentation
└── prompts/              # Agent prompts
```

## Quick Start

1. **Initialize Project**: Run initializer agent to create feature list
2. **Work Incrementally**: Each coding session works on one feature
3. **Track Progress**: Update feature_list.json and progress.txt
4. **Verify**: Test features before marking as passing

## Resources

- [Original Article](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Claude Agent SDK](https://docs.anthropic.com/en/docs/claude-code/overview)

## License

MIT License - See [LICENSE](./LICENSE) for details.

## Acknowledgments

This implementation is based on the research and practices documented by Anthropic's engineering team.
