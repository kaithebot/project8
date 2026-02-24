# Work Session Template

**Use this template to structure your work sessions consistently.**

---

## Session Info

**Date**: YYYY-MM-DD  
**Time Started**: HH:MM UTC  
**Task**: [Brief description]  
**From**: TASK-QUEUE.md item #[X]

---

## Pre-Work Checklist

- [ ] Read AGENTS.md
- [ ] Read SOUL.md
- [ ] Read HEARTBEAT.md
- [ ] Verified workspace location: `/home/node/.openclaw/workspace/`
- [ ] Validated any dependencies exist
- [ ] Checked for relevant skills

---

## Work Log

### Step 1: [Action Description]
**What I did**: 
**Files touched**:
**Commands run**:
**Result**: ✅ Success / ❌ Failed / ⏳ In Progress

### Step 2: [Action Description]
**What I did**: 
**Files touched**:
**Commands run**:
**Result**: ✅ Success / ❌ Failed / ⏳ In Progress

[Continue for each step...]

---

## Verification

### Files Created/Modified
```
- path/to/file1.ext (size: X KB) - description
- path/to/file2.ext (size: X KB) - description
```

### Verification Commands Run
```bash
# File existence
ls -la ~/workspace/path/to/file

# Content verification
head -20 ~/workspace/path/to/file

# GitHub repo check (if applicable)
curl -s https://api.github.com/repos/kaithebot/REPO-NAME | grep "full_name"
```

### Screenshots/Evidence
[If applicable]

---

## Completion Assessment

- [ ] All files verified to exist
- [ ] All content verified to be correct
- [ ] No placeholder/stub content
- [ ] Specific details documented (not vague)
- [ ] All status files updated atomically

**Completion Status**: ✅ COMPLETE / ⏳ PARTIAL / ❌ BLOCKED

---

## Post-Work Actions

### Status Files Updated
- [ ] HEARTBEAT.md updated
- [ ] TASK-QUEUE.md marked complete
- [ ] _system/thinking-log.md entry added

### Summary for User

**What was completed**:
[Specific, concrete description]

**Files created**:
- File 1: path and description
- File 2: path and description

**URLs** (if applicable):
- https://...

**Next steps**:
[What should happen next]

---

## Notes/Issues

[Any problems encountered, lessons learned, or things to remember]

---

**Template Version**: 1.0  
**Purpose**: Consistent work session documentation
