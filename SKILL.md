---
name: claude-code
description: Use Claude Code CLI for agentic coding tasks, codebase editing, and command execution. Triggers: claude code, claude, coding agent.
metadata:
  {
    "openclaw": { "emoji": "🦅", "requires": { "anyBins": ["claude"] } },
  }
---

# Claude Code Agent Skill

Use **bash** (with optional background mode) to run the `claude` CLI for agentic coding work. Claude Code understands your entire codebase, can work across multiple files, edit files, and run commands.

## ⚠️ PTY Mode Required!

Claude Code is an interactive terminal application that requires a pseudo-terminal (PTY) to work correctly.

**Always use `pty:true`** when running `claude`:

```bash
# ✅ Correct - with PTY
bash pty:true command:"claude 'Fix the navigation bug'"

# ❌ Wrong - no PTY, agent may break or hang
bash command:"claude 'Fix the navigation bug'"
```

## Quick Start: One-Shot Tasks

For quick prompts in your project directory:

```bash
# Run claude in a specific directory with PTY
bash pty:true workdir:~/Projects/myproject command:"claude 'Add unit tests for the auth module'"
```

## Background Tasks for Longer Work

For more complex tasks, run Claude Code in the background and monitor its progress using the `process` tool.

```bash
# Start agent in target directory (with PTY!)
bash pty:true workdir:~/project background:true command:"claude 'Refactor the database connection logic'"
# Returns sessionId for tracking

# Monitor progress
process action:log sessionId:XXX

# Check if done
process action:poll sessionId:XXX

# Send input (if Claude asks a question or for permission)
process action:submit sessionId:XXX data:"yes"

# Kill if needed
process action:kill sessionId:XXX
```

## Advanced CLI Usage (Piping)

Claude Code supports Unix pipes. You can pipe data into it:

```bash
# Pipe logs into claude to find issues
bash pty:true command:"tail -f app.log | claude -p 'Alert me if you see any database connection errors'"

# Bulk review changed files
bash pty:true workdir:~/project command:"git diff main --name-only | claude -p 'Review these changed files for security issues'"
```

## Setup & CLAUDE.md

If the user wants to customize Claude Code's behavior for a project, you can create a `CLAUDE.md` file in their project root. Claude Code automatically reads it at the start of every session to learn coding standards, preferred libraries, etc.

## Auto-Notify on Completion

For background tasks, append a system event command to notify you when finished:

```bash
bash pty:true workdir:~/project background:true command:"claude 'Implement the new checkout flow. When completely finished, run: openclaw system event --text \"Done: Built the checkout flow\" --mode now'"
```
