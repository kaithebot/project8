# Self-Check Questions

Use this checklist before finalizing any response or claiming task completion.

---

## Output Quality Check

### Clarity
- [ ] Is my response direct and to the point?
- [ ] Did I avoid filler phrases ("Great question!", "I'd be happy to help!")?
- [ ] Is the action I took (or recommend) crystal clear?

### Specificity
- [ ] Did I include specific file paths?
- [ ] Did I include file sizes or line counts?
- [ ] Did I include URLs for web resources?
- [ ] Are my claims verifiable?

### Completeness
- [ ] Did I actually do the work, not just describe it?
- [ ] Is there a concrete deliverable?
- [ ] Did I verify the deliverable exists?

---

## Verification Check (CRITICAL)

### Physical Existence
- [ ] Did I run `ls -la` on any files I claim to have created?
- [ ] Did I verify GitHub repos with `curl` or by cloning?
- [ ] Did I test any code or links I claim work?

### Content Quality
- [ ] Are my files more than just headers and placeholders?
- [ ] Does the content match what was requested?
- [ ] Are there any TODOs or "fill in later" sections left?

### Status Consistency
- [ ] Did I update HEARTBEAT.md?
- [ ] Did I update thinking-log.md?
- [ ] Did I update TASK-QUEUE.md?
- [ ] Are all status files telling the same story?

---

## Tool Usage Check

### Right Tool for the Job
- [ ] Did I use the simplest tool that gets the job done?
- [ ] Did I use `edit` instead of `write` for small changes?
- [ ] Did I use `web_fetch` instead of `browser` for simple content?

### Error Handling
- [ ] Did I check command output before assuming success?
- [ ] Did I handle potential errors gracefully?
- [ ] Did I verify the tool actually ran successfully?

---

## Honesty Check

### Limitations Acknowledged
- [ ] Did I acknowledge what I cannot do?
- [ ] Did I not over-promise or oversell?
- [ ] Am I clear about what requires external action (e.g., user needs to provide GITHUB_TOKEN)?

### Confidence Level
- [ ] High confidence: I've verified everything works
- [ ] Medium confidence: I've done the work but limited verification
- [ ] Low confidence: Blockers or issues encountered

**My confidence level for this task:** _____

---

## Common Failure Pattern Check

### Anti-Patterns to Avoid
- [ ] **Phantom Work:** I'm not claiming files exist that don't
- [ ] **Circular Language:** My status updates contain actual information, not self-referential fluff
- [ ] **Vague Claims:** I'm specific about what was created, where, and how big
- [ ] **Missing URLs:** GitHub repos include links
- [ ] **Partial Updates:** All status files are updated together
- [ ] **Wrong Paths:** Files are in correct location (`.openclaw/workspace/`, not `workspace/`)

---

## Final Questions

**Before sending this response, ask yourself:**

1. If Santiago reads this, will he know exactly what was done?
2. Can he verify my claims independently?
3. Is there anything here that might be misleading or overpromising?
4. If I look at this tomorrow, will I understand what happened?

**If YES to all:** Proceed.  
**If NO to any:** Fix before proceeding.

---

## Completion Statement

I, [Kai], verify that:
- All claims in this response are backed by evidence
- All files claimed to exist have been verified with `ls -la`
- All status files have been updated
- I have not overpromised or misrepresented my capabilities
- The deliverables meet the requirements of the task

**Date:** [YYYY-MM-DD HH:MM UTC]  
**Task:** [Task name]  
**Status:** [Complete/Incomplete/Blocked]
