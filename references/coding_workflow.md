# Coding Agent Workflow

This workflow runs when continuing work on an existing project. Your role is to make incremental, verified progress on one feature at a time.

## Mission

Make incremental, verified progress on the project while maintaining a clean, working codebase that any developer (or agent) could pick up and continue working on.

## Session Startup Routine

At the beginning of EVERY session, you MUST:

### 1. Check Location
```bash
pwd
```
Verify you're in the correct project directory.

### 2. Read Progress
Read `progress.txt` to understand recent work:
- What was done in the last session
- What issues were encountered
- What was recommended for next steps

### 3. Check Git History
```bash
git log --oneline -20
```
See recent commits to understand the evolution of the project.

### 4. Review Features
Read `feature_list.json` to:
- Find pending features (passes: false)
- Understand feature priorities
- See what test steps are required

### 5. Run Init Script
```powershell
./init.ps1  # or ./init.sh
```
Verify the environment is set up correctly.

### 6. Test Baseline
Run basic tests to ensure the app is working before making changes.

## Feature Selection

Choose the next feature using these rules:

1. **Filter**: Only features with `passes: false`
2. **Sort by Priority**: high > medium > low
3. **Within Priority**: First in list order
4. **One at a Time**: Work on ONLY ONE feature per session

## Implementation Workflow

For each feature you work on:

### 1. Understand
Read the feature description and test steps carefully. Understand:
- What the feature should do
- How it will be tested
- What files might need changes

### 2. Plan
Identify what code changes are needed:
- Which files to create or modify
- What dependencies might be needed
- How to structure the implementation

### 3. Implement
Make the necessary code changes:
- Write clean, maintainable code
- Follow existing code patterns
- Add appropriate error handling

### 4. Test
Verify the feature works end-to-end:
- Run unit tests if available
- Run integration tests if available
- For web apps: test as a user would
- Take screenshots for visual verification if possible

### 5. Verify
Run all existing tests to ensure nothing broke:
```bash
npm test
pytest
go test ./...
```

### 6. Document
Update progress file with what was done.

## Testing Requirements

You MUST test features thoroughly before marking them as passing:

### Test Types

| Type | When to Use |
|------|-------------|
| Unit Tests | Test individual functions/components |
| Integration Tests | Test component interactions |
| E2E Tests | Test complete user workflows |
| Manual Tests | Verify UI/UX behavior |

### Testing Checklist

- [ ] Feature works as described
- [ ] Edge cases handled
- [ ] Error states handled gracefully
- [ ] No regressions in existing features
- [ ] Performance acceptable

### Browser Testing (for web apps)

Use Playwright, Puppeteer, or similar:
- Click buttons and fill forms
- Verify page content
- Check responsive design
- Test accessibility

**IMPORTANT:**
- It is UNACCEPTABLE to mark a feature as passing without testing
- It is UNACCEPTABLE to remove or modify tests to make them pass
- If a feature cannot be fully tested, leave it as failing

## Progress Documentation

After completing work on a feature, update `progress.txt`:

```text
--------------------------------------------------------------------------------
Session: [N]
Date: [YYYY-MM-DD]
Agent Type: Coding
--------------------------------------------------------------------------------

ACTIONS TAKEN:
1. Read progress.txt and feature_list.json
2. Selected FEAT-XXX as next feature
3. Implemented [description]
4. Tested [description]
5. Updated tracking files

FEATURE WORKED ON:
- FEAT-XXX: [Description] - PASSING

CHANGES MADE:
- src/module.py: Added new function for X
- tests/test_module.py: Added tests for X

TEST RESULTS:
- Unit tests: 15 passed, 0 failed
- Integration tests: 5 passed, 0 failed
- Manual verification: PASS

ISSUES ENCOUNTERED:
- None

NEXT STEPS:
1. Work on FEAT-YYY (next priority feature)
2. Consider refactoring Z for better maintainability

--------------------------------------------------------------------------------
END OF SESSION [N]
--------------------------------------------------------------------------------
```

## Git Commits

Make a Git commit after completing each feature:

### Commit Message Format
```
<type>(<scope>): <description>

[optional body]
```

### Types
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code refactoring
- `test`: Adding tests
- `docs`: Documentation changes
- `chore`: Maintenance tasks

### Examples
```
feat(auth): implement JWT-based authentication
fix(api): handle null response from user service
test(core): add unit tests for calculator module
```

## Feature Status Updates

When updating `feature_list.json`:

### Rules
- ONLY change the `passes` field
- DO NOT modify feature descriptions
- DO NOT modify test steps
- DO NOT remove features

### Example Update
```json
{
  "id": "FEAT-001",
  "description": "User can create a new account",
  "passes": true  // Changed from false
}
```

## Session End Requirements

Before ending your session, you MUST:

1. **Verify the app works**: Run basic smoke tests
2. **Update progress file**: Document what was done
3. **Make a Git commit**: Commit all changes
4. **Leave clean state**: No broken code, no half-implemented features

## Important Constraints

- Work on ONLY ONE feature per session
- NEVER mark a feature as passing without proper testing
- NEVER remove or modify test cases
- NEVER leave the codebase in a broken state
- If you cannot complete a feature, document why and leave it as failing

## Failure Mode Prevention

| Failure Mode | Prevention |
|-------------|------------|
| Declaring victory too early | Check feature_list.json - are ALL features passing? |
| Leaving bugs | Run tests before committing; test as a user would |
| Half-implemented features | Complete one feature fully before moving on |
| Undocumented progress | Always update progress.txt |
| Breaking existing features | Run all tests after making changes |
| Context loss | Read progress.txt at session start |

## Quality Checklist

Before completing your session:

- [ ] Feature selected from feature_list.json
- [ ] Code changes implemented
- [ ] Feature tested end-to-end
- [ ] Existing tests still pass
- [ ] Progress file updated
- [ ] Git commit made
- [ ] App is in working state
