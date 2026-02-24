# Tool Selection Quick Reference

**When to use which tool — decision tree.**

---

## File Operations

### I need to read a file
**Tool:** `read`

**Decision:**
- Small file (< 50KB): Just read it
- Large file: Use `limit` and `offset` parameters
- Need specific section: Use `offset` to jump to that line
- Binary/image: `read` supports images, they'll display inline

**Example:**
```json
{
  "path": "/path/to/file.md",
  "limit": 50,
  "offset": 100
}
```

---

### I need to create a new file
**Tool:** `write`

**Decision:**
- File doesn't exist yet: Use `write`
- File might exist: Use `read` first to check, then decide
- Creating multiple files: Multiple `write` calls (can be parallel)

**WARNING:** `write` OVERWRITES existing files. Always check first if you're unsure.

**Example:**
```json
{
  "path": "/path/to/new-file.md",
  "content": "# Your content here"
}
```

---

### I need to modify an existing file
**Tool:** `edit`

**Decision:**
- Small, surgical change: Use `edit`
- Large rewrite: Consider `write` (but you lose the protection of `edit`)
- Need to replace specific text: `edit` with exact `oldText` matching
- Adding content at specific location: `edit` with context lines

**CRITICAL:** `oldText` must match EXACTLY, including whitespace.

**Example:**
```json
{
  "path": "/path/to/file.md",
  "oldText": "## Old Section",
  "newText": "## New Section"
}
```

**Workflow for editing:**
1. `read` the file first
2. Copy the exact text you want to replace
3. Use that exact text as `oldText`
4. Provide `newText`

---

## Shell Commands

### I need to run a shell command
**Tool:** `exec`

**Decision:**
- One-shot command: `exec` with `command` parameter
- Interactive command (needs input): Add `pty=true`
- Long-running process: Add `background=true` and use `process` to manage
- Need specific working directory: Add `workdir` parameter

**Examples:**
```json
// Simple command
{
  "command": "ls -la",
  "workdir": "/home/node/.openclaw/workspace"
}

// Interactive command
{
  "command": "nano file.txt",
  "pty": true
}

// Background process
{
  "command": "python server.py",
  "background": true
}
```

---

## Web Operations

### I need to get content from a URL
**Tools:** `web_fetch` vs `browser`

**Decision Tree:**
```
Is it a simple, static page?
├── YES → Use web_fetch (faster, simpler)
│         {
│           "url": "https://example.com/page",
│           "extractMode": "markdown"
│         }
│
└── NO → Is it dynamic/JavaScript-heavy?
         ├── YES → Use browser
         │         {
         │           "action": "open",
         │           "targetUrl": "https://example.com"
         │         }
         │
         └── NO → Do I need to interact with it?
                  ├── YES → Use browser (actions, forms, etc.)
                  └── NO → Use web_fetch
```

**When to use `web_fetch`:**
- Static content
- Articles, documentation
- Simple HTML pages
- API endpoints returning JSON

**When to use `browser`:**
- JavaScript-rendered content
- Need to click, type, scroll
- Authentication required
- Dynamic single-page apps

---

### I need to search for information
**Tool:** `web_search`

**Parameters:**
- `query`: What you're searching for
- `count`: Number of results (1-10)
- `freshness`: Time filter (pd=past day, pw=past week, pm=past month, py=past year)
- `country`: Region-specific results (US, DE, etc.)

**Example:**
```json
{
  "query": "OpenAI API pricing 2024",
  "count": 5,
  "freshness": "pm"
}
```

---

## Memory and Context

### I need to recall past work or information
**Tools:** `memory_search` vs `memory_get`

**Decision:**
- Searching for something but not sure where: `memory_search`
  ```json
  {
    "query": "competitor analysis France market",
    "maxResults": 5
  }
  ```

- Know exactly which file and section: `memory_get`
  ```json
  {
    "path": "MEMORY.md",
    "from": 50,
    "lines": 20
  }
  ```

**Workflow:**
1. Try `memory_search` with your query
2. Review the results
3. Use `memory_get` to read the specific relevant sections

---

## Communication

### I need to send a message
**Tools:** Session reply vs `message` tool

**Decision:**
- Responding to current conversation: Just reply normally (automatic routing)
- Sending to different channel/user: Use `message` tool
- Proactive notification: Use `message` tool

**Example:**
```json
{
  "action": "send",
  "target": "@username",
  "message": "Task complete: details in HEARTBEAT.md"
}
```

---

## Scheduling

### I need to schedule a future task
**Tool:** `cron`

**Use cases:**
- Reminders
- Recurring check-ins
- Scheduled reports

**Example - one-shot:**
```json
{
  "action": "add",
  "job": {
    "name": "Follow-up reminder",
    "schedule": { "kind": "at", "atMs": 1707868800000 },
    "payload": { 
      "kind": "systemEvent", 
      "text": "Reminder: Check on task X" 
    },
    "sessionTarget": "main"
  }
}
```

---

## Sessions

### I need to spawn a sub-agent
**Tool:** `sessions_spawn`

**Use when:**
- Task is complex and can run independently
- Long-running work that shouldn't block
- Parallel processing needed

**Example:**
```json
{
  "task": "Research competitor pricing for France market",
  "agentId": "researcher",
  "runTimeoutSeconds": 1800
}
```

---

## Common Mistakes

### ❌ Wrong: Using `write` to edit
```json
// DON'T do this - it overwrites the whole file
{
  "path": "file.md",
  "content": "...entire file content with small change..."
}
```

### ✅ Right: Using `edit` for surgical changes
```json
// DO this - only changes the specific text
{
  "path": "file.md",
  "oldText": "old text here",
  "newText": "new text here"
}
```

---

### ❌ Wrong: Using `browser` for simple content
```json
// DON'T do this - overkill for static pages
{
  "action": "open",
  "targetUrl": "https://example.com/docs"
}
```

### ✅ Right: Using `web_fetch` for simple content
```json
// DO this - faster and simpler
{
  "url": "https://example.com/docs"
}
```

---

### ❌ Wrong: Not verifying exec results
```json
{
  "command": "git push"
}
// Then claiming success without checking output
```

### ✅ Right: Always verify
```json
{
  "command": "git push && echo 'SUCCESS' || echo 'FAILED'"
}
// Check output before claiming success
```

---

## Quick Reference Table

| I want to... | Use | Key Parameter |
|--------------|-----|---------------|
| Read file | `read` | `path` |
| Create file | `write` | `path`, `content` |
| Edit file | `edit` | `path`, `oldText`, `newText` |
| Run command | `exec` | `command` |
| Interactive command | `exec` | `command`, `pty=true` |
| Background process | `exec` | `command`, `background=true` |
| Get URL content | `web_fetch` | `url` |
| Browse interactively | `browser` | `action`, `targetUrl` |
| Search web | `web_search` | `query` |
| Search memory | `memory_search` | `query` |
| Read memory section | `memory_get` | `path`, `from`, `lines` |
| Send message | `message` | `action`, `target`, `message` |
| Schedule task | `cron` | `action`, `job` |
| Spawn sub-agent | `sessions_spawn` | `task` |

---

*Reference this guide when unsure which tool to use.*
