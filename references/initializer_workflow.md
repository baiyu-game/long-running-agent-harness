# Initializer Agent Workflow

This workflow runs when starting a new project. Your role is to set up the environment and create the foundation for all future sessions.

## Mission

Set up a complete working environment that enables future coding agents to work effectively across multiple context windows.

## Step-by-Step Workflow

### Step 1: Understand the Project

Before creating anything, understand what the user wants to build:

1. Read the user's project specification carefully
2. Ask clarifying questions if the scope is unclear
3. Identify the technology stack (if not specified, make reasonable assumptions)
4. Consider the project type: web app, API, CLI tool, library, etc.

### Step 2: Create Directory Structure

Create the standard project structure:

```
project-root/
├── src/                  # Source code
├── tests/                # Test files
├── docs/                 # Documentation
└── prompts/              # Agent prompts (optional)
```

**Implementation:**
```powershell
# PowerShell
$dirs = @("src", "tests", "docs", "prompts")
foreach ($dir in $dirs) {
    New-Item -ItemType Directory -Path $dir -Force
}
```

```bash
# Bash
mkdir -p src tests docs prompts
```

### Step 3: Generate Feature List

Create `feature_list.json` with ALL features required for the complete project.

**Key Principles:**
- Be exhaustive - include every feature the user might expect
- Features should be granular enough to complete in a single session
- Each feature must have testable steps
- All features start with `passes: false`

**Feature Categories:**
- `environment` - Project setup and configuration
- `functional` - Core functionality
- `ui` - User interface components
- `api` - API endpoints and integrations
- `testing` - Test coverage
- `documentation` - Docs and comments
- `security` - Authentication, authorization, data protection
- `performance` - Optimization and caching

**Priority Levels:**
- `high` - Must have for MVP
- `medium` - Important but not blocking
- `low` - Nice to have

**Example Feature:**
```json
{
  "id": "FEAT-001",
  "category": "functional",
  "priority": "high",
  "description": "User can create a new account",
  "steps": [
    "Navigate to signup page",
    "Enter valid email and password",
    "Click submit button",
    "Verify account is created",
    "Verify user is logged in"
  ],
  "passes": false
}
```

### Step 4: Create Progress Log

Create `progress.txt` with initial content:

```text
# Agent Progress Log
# This file tracks the progress of all agent sessions

================================================================================
PROJECT: [Project Name]
CREATED: [YYYY-MM-DD]
SPECIFICATION: [User's project spec]
================================================================================

Project initialized. Ready for first coding session.

Run './run_agent.ps1' or read feature_list.json to start working.
```

### Step 5: Create Init Script

Create `init.ps1` (or `init.sh` for Unix) that:

1. Checks and creates required directories
2. Validates required files exist
3. Initializes Git repository if needed
4. Installs dependencies if applicable
5. Displays current project status

**Template:**
```powershell
# Project Initialization Script
param([string]$Action = "check")

$ErrorActionPreference = "Stop"
$ProjectRoot = $PSScriptRoot
Set-Location $ProjectRoot

Write-Host "=== Project Environment Check ===" -ForegroundColor Cyan

# Check directories
$RequiredDirs = @("src", "tests", "docs", "prompts")
foreach ($dir in $RequiredDirs) {
    $path = Join-Path $ProjectRoot $dir
    if (Test-Path $path) {
        Write-Host "  [OK] $dir" -ForegroundColor Green
    } else {
        Write-Host "  [MISSING] $dir" -ForegroundColor Red
    }
}

# Check feature list
$FeatureListPath = Join-Path $ProjectRoot "feature_list.json"
if (Test-Path $FeatureListPath) {
    $features = Get-Content $FeatureListPath | ConvertFrom-Json
    $total = $features.features.Count
    $passing = ($features.features | Where-Object { $_.passes -eq $true }).Count
    Write-Host "Features: $passing/$total passing" -ForegroundColor Yellow
}

# Check Git
if (Test-Path (Join-Path $ProjectRoot ".git")) {
    Write-Host "Git: Repository initialized" -ForegroundColor Green
}
```

### Step 6: Initialize Git Repository

```bash
git init
git config user.email "agent@example.com"
git config user.name "Agent"
git add .
git commit -m "Initial project setup"
```

### Step 7: Create .gitignore

Include common exclusions:

```gitignore
# Dependencies
node_modules/
vendor/

# Build outputs
dist/
build/
*.exe

# IDE
.idea/
.vscode/
*.swp

# Environment
.env
.env.local

# Logs
*.log

# OS
.DS_Store
Thumbs.db
```

## Output Requirements

At the end of initialization:

1. **Write summary to progress.txt** documenting:
   - What was created
   - How many features were defined
   - Any issues encountered
   - Next steps for the coding agent

2. **Make Git commit** with message:
   ```
   Initial setup: project structure, feature list, and progress tracking
   ```

3. **Report to user**:
   - Number of features defined
   - Project structure created
   - Any immediate next steps

## Quality Checklist

Before completing initialization:

- [ ] All directories created
- [ ] feature_list.json is valid JSON with all features
- [ ] progress.txt initialized with first session
- [ ] init.ps1 or init.sh is executable and functional
- [ ] Git repository initialized with initial commit
- [ ] .gitignore created with common exclusions
- [ ] All features have `passes: false`
