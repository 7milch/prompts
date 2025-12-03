# Claude Code Slash Command Rules

This document provides rules and guidelines for creating custom slash commands in Claude Code.
Based on the [official documentation](https://code.claude.com/docs/en/slash-commands#slash-commands).

## Table of Contents

- [Basic Concepts](#basic-concepts)
- [Command Types](#command-types)
- [File Structure](#file-structure)
- [Basic Syntax](#basic-syntax)
- [Frontmatter](#frontmatter)
- [Using Arguments](#using-arguments)
- [Advanced Features](#advanced-features)
- [Best Practices](#best-practices)
- [Examples](#examples)

## Basic Concepts

### What are Slash Commands?

Slash commands allow you to define frequently-used prompts as Markdown files that can be executed in the format `/command-name`.

### How to Execute

```bash
/<command-name> [arguments]
```

## Command Types

### 1. Project Commands

**Features:**
- Shared within the repository
- Available to the entire team
- Displayed with "(project)" in `/help`

**Location:**
```
.claude/commands/<command-name>.md
```

**Example:**
```bash
mkdir -p .claude/commands
echo "Optimize this code" > .claude/commands/optimize.md
```

### 2. Personal Commands

**Features:**
- Available across all projects
- Personal settings
- Displayed with "(user)" in `/help`

**Location:**
```
~/.claude/commands/<command-name>.md
```

**Example:**
```bash
mkdir -p ~/.claude/commands
echo "Perform a security review" > ~/.claude/commands/security-review.md
```

### 3. Namespaced Commands

**Features:**
- Can be organized in subdirectories
- Directory name appears in the description

**Location:**
```
.claude/commands/<category>/<command-name>.md
```

**Example:**
```
.claude/commands/frontend/component.md
# → Displays as /component (project:frontend)
```

## File Structure

### Basic Format

Slash commands are defined as Markdown files:

```markdown
# Command Description (optional)

Prompt describing what the command does.
Clearly describe what you want Claude to do.
```

### Frontmatter (YAML Format)

You can add frontmatter at the beginning of the file to set metadata:

```markdown
---
description: Brief description of the command
argument-hint: [arg1] [arg2]
allowed-tools: Bash(git add:*), Bash(git commit:*)
model: claude-3-5-haiku-20241022
disable-model-invocation: false
---

Command prompt content...
```

## Basic Syntax

### Simple Command

```markdown
# .claude/commands/review.md
Review this code and point out bugs and improvements.
```

**Usage:**
```bash
/review
```

### Command with Arguments

#### Get All Arguments: `$ARGUMENTS`

```markdown
# .claude/commands/fix-issue.md
Fix issue #$ARGUMENTS following our coding standards.
```

**Usage:**
```bash
/fix-issue 123 high-priority
# → Executed as "Fix issue #123 high-priority..."
```

#### Positional Arguments: `$1`, `$2`, `$3`...

```markdown
# .claude/commands/review-pr.md
---
argument-hint: [pr-number] [priority] [assignee]
description: Review pull request
---

Review PR #$1 with priority $2 and assign to $3.
Focus on security, performance, and code style.
```

**Usage:**
```bash
/review-pr 456 high alice
# → Review PR #456 with high priority and assign to alice
```

## Frontmatter

### Available Fields

| Field | Description | Default | Required |
|-------|-------------|---------|----------|
| `description` | Brief description of the command | First line of prompt | ❌ |
| `argument-hint` | Argument hint (shown during autocomplete) | None | ❌ |
| `allowed-tools` | Allowed tools (permission settings) | None | ❌ |
| `model` | Model to use | Conversation model | ❌ |
| `disable-model-invocation` | Disable invocation from SlashCommand tool | false | ❌ |

### Frontmatter Example

```markdown
---
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
argument-hint: [message]
description: Create a git commit
model: claude-3-5-haiku-20241022
---

Create a git commit with message "$ARGUMENTS".
```

### Configuring `allowed-tools`

The `allowed-tools` field specifies which tools the command can use. You can specify:

#### Bash Commands

Use the format `Bash(<command>:<pattern>)`:

```markdown
---
allowed-tools: Bash(git add:*), Bash(git commit:*), Bash(git status:*)
---

# Allows: git add, git commit, git status (any arguments)
```

#### MCP (Model Context Protocol) Tools

**Important:** Wildcards are **not supported** for MCP tools.

**Format:**
- `mcp__<server-name>` - Allows ALL tools from the specified MCP server
- `mcp__<server-name>__<tool-name>` - Allows a specific tool from the server

**Examples:**

```markdown
---
# Allow all tools from the github MCP server
allowed-tools: mcp__github

# Allow specific tools from multiple MCP servers
allowed-tools: mcp__github__get_issue, mcp__github__list_prs, mcp__jira__create_issue

# Combine Bash and MCP tools
allowed-tools: Bash(git status:*), mcp__github__get_issue, mcp__slack__send_message
---
```

**MCP Permission Rules:**

✅ **Correct:**
- `mcp__github` - Approves ALL tools from the github server
- `mcp__github__get_issue` - Approves only the specific `get_issue` tool
- `mcp__jira__create_issue` - Approves only the specific `create_issue` tool

❌ **Incorrect:**
- `mcp__github__*` - Wildcards are not supported
- `mcp__*` - Wildcards are not supported

**To check available MCP tools:**
```bash
/mcp
# View all configured MCP servers and their available tools
```

## Using Arguments

### `$ARGUMENTS` - All Arguments

Gets all arguments as a single string.

```markdown
# .claude/commands/greet.md
Hello, $ARGUMENTS!
```

```bash
/greet John
# → "Hello, John!"
```

### `$1`, `$2`, `$3` - Positional Arguments

Specify arguments by position.

```markdown
# .claude/commands/create-ticket.md
---
argument-hint: [title] [priority] [assignee]
---

Create a ticket with:
Title: $1
Priority: $2
Assignee: $3
```

```bash
/create-ticket "Bug fix" high alice
# → Title: Bug fix, Priority: high, Assignee: alice
```

## Advanced Features

### Bash Command Execution

You can execute Bash commands within a command:

```markdown
# .claude/commands/deploy.md
---
allowed-tools: Bash(deploy.sh:*)
---

Execute the deployment script:
```bash
./deploy.sh $ARGUMENTS
```
```

### File References

You can reference and edit files from commands:

```markdown
# .claude/commands/update-config.md
Update the config.json file:
- Update version to $1
- Set API endpoint to $2
```

### MCP Tool Integration

You can use MCP (Model Context Protocol) tools in your commands. First, ensure your MCP server is connected via `/mcp`, then specify the tools in `allowed-tools`:

```markdown
# .claude/commands/github-issue.md
---
allowed-tools: mcp__github__get_issue, mcp__github__create_issue
description: Create or view GitHub issues
argument-hint: [action] [issue-number-or-title]
---

$ARGUMENTS
```

**Example with multiple MCP tools:**

```markdown
# .claude/commands/sync-jira-github.md
---
allowed-tools: mcp__jira__get_issue, mcp__github__create_issue, mcp__github__list_prs
description: Sync Jira issue to GitHub
argument-hint: [jira-issue-key]
---

Get Jira issue $1 and create a corresponding GitHub issue with the same details.
```

### Thinking Mode

You can enable thinking mode:

```markdown
# .claude/commands/analyze.md
<think>
This command performs complex analysis.
First, read the code, then detect patterns, and finally generate a report.
</think>

Analyze the code and identify performance issues.
```

## Best Practices

### ✅ Recommendations

1. **Clear Description**: Clearly describe what the command does
2. **Appropriate Naming**: Command names should reflect their purpose (`/review`, `/optimize`, `/test`, etc.)
3. **Argument Hints**: Show argument format with `argument-hint`
4. **Permissions**: Only allow necessary tools (security)
5. **Documentation**: Explain command usage in comments

### ❌ Things to Avoid

1. **Overly Complex Commands**: Don't do multiple tasks in one command (use Agent Skills instead)
2. **Ambiguous Descriptions**: Avoid unclear prompts about what should be done
3. **Inappropriate Permissions**: Don't grant overly broad permissions

## Examples

### Example 1: Simple Review Command

```markdown
# .claude/commands/review.md
---
description: Perform code review
---

Review this code and check for:
- Bugs and potential issues
- Performance improvements
- Code style consistency
- Security concerns

Suggest specific improvements.
```

**Usage:**
```bash
/review
```

### Example 2: Optimization Command with Arguments

```markdown
# .claude/commands/optimize.md
---
description: Optimize code
argument-hint: [target-file]
---

Optimize the $ARGUMENTS file:
- Identify performance bottlenecks
- Remove unnecessary processing
- Suggest more efficient algorithms
- Explain the changes
```

**Usage:**
```bash
/optimize src/utils.ts
```

### Example 3: Git Commit Command (with Permissions)

```markdown
# .claude/commands/commit.md
---
description: Create git commit
argument-hint: [message]
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
---

Stage changes and commit with message "$ARGUMENTS".

Steps:
1. Check changes with git status
2. Stage with git add
3. Commit with git commit
```

**Usage:**
```bash
/commit "Feature: User authentication"
```

### Example 4: Namespaced Command

```markdown
# .claude/commands/frontend/component.md
---
description: Create React component
argument-hint: [component-name] [props...]
---

Create React component "$1".

- Use TypeScript
- Props: $ARGUMENTS
- Function component style
- Proper type definitions
- Add comments
```

**Usage:**
```bash
/component Button onClick label
```

### Example 5: MCP Tool Command (GitHub Integration)

```markdown
# .claude/commands/github-pr.md
---
description: Review GitHub pull request
argument-hint: [pr-number]
allowed-tools: mcp__github__get_pr, mcp__github__list_pr_comments, mcp__github__create_pr_comment
---

Review GitHub PR #$1:
1. Fetch PR details using the GitHub MCP tool
2. Analyze the changes
3. Check for bugs, security issues, and code quality
4. Post review comments with suggestions
```

**Usage:**
```bash
/github-pr 456
```

### Example 6: Combined Bash and MCP Tools

```markdown
# .claude/commands/deploy-with-notification.md
---
description: Deploy and notify team
argument-hint: [environment]
allowed-tools: Bash(deploy.sh:*), mcp__slack__send_message, mcp__github__create_issue
---

Deploy to $ARGUMENTS environment:
1. Run deployment script
2. If deployment succeeds, send Slack notification
3. If deployment fails, create a GitHub issue with error details
```

**Usage:**
```bash
/deploy-with-notification production
```

## Command Management

### Viewing Command List

```bash
/help
```

Project commands show "(project)" and personal commands show "(user)".

### Deleting Commands

Simply delete the file:

```bash
# Project command
rm .claude/commands/<command-name>.md

# Personal command
rm ~/.claude/commands/<command-name>.md
```

### Editing Commands

Edit the Markdown file directly. Changes are reflected immediately.

## Relationship with SlashCommand Tool

Claude has a `SlashCommand` tool that can automatically execute custom slash commands at appropriate times during a conversation.

### Commands Executable by SlashCommand Tool

- Only user-defined custom commands (built-in commands are excluded)
- Commands with `description` field set

### Disabling Specific Commands

To disable automatic execution of a command:

```markdown
---
disable-model-invocation: true
description: This command should only be executed manually
---

...
```

### Permission Settings

You can restrict the SlashCommand tool overall or specific commands using the `/permissions` command:

```bash
/permissions
# Add SlashCommand to deny → Disable automatic execution of all commands
# Allow SlashCommand:/commit → Only allow /commit
# Allow SlashCommand:/review-pr:* → Allow /review-pr with all arguments
```

**Note on MCP Tool Permissions:**

When configuring permissions for MCP tools in commands, you can also control them via `/permissions`:

```bash
/permissions
# Allow all tools from an MCP server
# Allow mcp__github → Approves ALL tools from the github server

# Allow specific MCP tools
# Allow mcp__github__get_issue → Approves only the get_issue tool

# ❌ Wildcards are NOT supported
# mcp__github__* → This will NOT work
```

To approve all tools from an MCP server, use just the server name: `mcp__servername`.
To approve specific tools only, list each tool individually.

## Slash Commands vs Agent Skills

| Use Case | Slash Commands | Agent Skills |
|----------|----------------|--------------|
| **Simple Prompts** | ✅ Appropriate | ❌ Overkill |
| **Complex Workflows** | ❌ Inappropriate | ✅ Appropriate |
| **Multiple Files** | ❌ Inappropriate | ✅ Appropriate |
| **Auto Discovery** | ❌ Manual execution only | ✅ Automatic from context |
| **Single File** | ✅ Possible | ❌ Multiple files |

**Examples:**
- Slash Command: `/review` (simple review)
- Agent Skills: Complex documentation generation workflow

## Reference Links

- [Official Documentation: Slash commands](https://code.claude.com/docs/en/slash-commands#slash-commands)
- [Official Documentation: Agent Skills](https://code.claude.com/docs/en/agent-skills)
- [Official Documentation: Permissions](https://code.claude.com/docs/en/iam#configuring-permissions)
