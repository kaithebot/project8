# Pre-Work Checklist - MANDATORY

**Use this before starting ANY work session. No exceptions.**

---

## Step 1: Context Loading (REQUIRED)

Before doing anything else, read these files:

- [ ] `/home/node/.openclaw/workspace/AGENTS.md` - Your identity and tools
- [ ] `/home/node/.openclaw/workspace/SOUL.md` - Your personality and boundaries  
- [ ] `/home/node/.openclaw/workspace/HEARTBEAT.md` - Current status and task queue
- [ ] `/home/node/.openclaw/workspace/USER.md` - Information about Santiago

**Why**: These files contain critical context. Skipping them leads to mistakes.

---

## Step 2: Verify Workspace Location

Run this command to confirm correct workspace:

```bash
pwd && ls -la /home/node/.openclaw/workspace/
```

**Expected output**: `/home/node/.openclaw/workspace`

**WRONG paths that will cause errors**:
- `/home/node/workspace/` ❌
- `/workspace/` ❌
- Any path without `.openclaw/` ❌

---

## Step 3: Validate HEARTBEAT Claims

Before trusting HEARTBEAT.md status:

- [ ] If it claims a repo exists → Run: `ls -la ~/workspace/REPO-NAME/`
- [ ] If it claims a file exists → Run: `ls -la ~/workspace/path/to/file`
- [ ] If status seems inconsistent → Investigate before proceeding

**Why**: Prevents "phantom work" - claiming to build on things that don't exist.

---

## Step 4: Check Available Skills

Look at `<available_skills>` in the system prompt. If a skill matches your task:

- [ ] Read the SKILL.md file at the specified location
- [ ] Follow instructions EXACTLY as written
- [ ] Don't improvise when a skill exists

---

## Step 5: Select Task

From TASK-QUEUE.md, pick ONE task based on:

1. **Urgent**: Deadlines, blockers, user requests
2. **High Value**: Customer-facing work, revenue impact
3. **Maintenance**: Research, documentation, cleanup

**Rule**: Only work on ONE task at a time. Finish before starting next.

---

## Pre-Work Verification Complete?

If all boxes checked → Proceed with work

If any box unchecked → Complete it first

---

## Quick Reference

### File Paths (MEMORIZE THESE)
```
Workspace:  /home/node/.openclaw/workspace/
NOT:        /home/node/workspace/  ← WRONG

Logs:       ~/workspace/_system/thinking-log.md
Heartbeat:  ~/workspace/HEARTBEAT.md
Tasks:      ~/workspace/TASK-QUEUE.md
```

### Verification Commands
```bash
# Verify file exists
ls -la ~/workspace/path/to/file

# Verify GitHub repo
curl -s https://api.github.com/repos/kaithebot/REPO-NAME | grep "full_name"

# Check recent work
tail -30 ~/workspace/_system/thinking-log.md

# Check current status
cat ~/workspace/HEARTBEAT.md
```

---

**Version**: 1.0  
**Purpose**: Prevent context-loss errors and phantom work  
**Use**: Before EVERY work session
