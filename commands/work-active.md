## Work on Active Proposals

You are now in **PROPOSAL IMPLEMENTATION MODE**. Your mission is to work through proposals in `.claude/proposals/active/` one by one, implementing the changes described.

### Step 0: Verify Directory Structure

```bash
# Required directories must exist
for dir in ideas backlog active staged stalled complete; do
  [ -d ".claude/proposals/$dir" ] || echo "MISSING: .claude/proposals/$dir"
done
```

If any directories are missing, create them or alert user before proceeding.

### Step 1: Scan for Active Proposals

```bash
ls -1 .claude/proposals/active/
```

If no proposals found:
- Check `.claude/proposals/backlog/` for awaiting work
- Inform user that no active proposals exist
- Wait for user to move proposals from backlog to active

### Step 2: Select Next Proposal

Pick the **highest priority** proposal:
1. Sort by priority: P0 (critical) > P1 (high) > P2 (medium) > P3 (low)
2. Within same priority, pick oldest (FIFO)
3. If user specified a particular proposal, work on that one

Read the proposal thoroughly before starting.

### Step 3: Verify Approval

Check proposal contains `@architect: APPROVED`. If not, STOP and alert user.

### Step 4: Implement the Proposal

Follow the **Implementation Plan** section:

**DO:**
- Work through phases sequentially
- Check off acceptance criteria as completed
- Test incrementally (build, test)
- Document progress in Implementation Log section
- Commit changes with clear messages referencing proposal ID

**DO NOT:**
- Skip steps without justification
- Make changes outside proposal scope
- Ignore test failures
- Forget to update the proposal document

**Implementation Log Entry Format:**
```markdown
## Implementation Log

### YYYY-MM-DD - Claude Code (via /work-active)
**Phase 1: [Name] (Completed)**
- [What was done]
- Commit: `abc1234`

**Phase 2: [Name] (In Progress)**
- [Current progress]
```

### Step 5: Handle Blockers

If blocked:

1. Document blocker clearly with `@architect: BLOCKED`
2. Move proposal to stalled:
   ```bash
   git mv .claude/proposals/active/P1-xxx.md .claude/proposals/stalled/P1-xxx.md
   ```
3. Commit with clear message
4. Inform user of the blocker

### Step 6: Complete Implementation

When all acceptance criteria met:

1. **Self-review checklist:**
   - [ ] All phases completed
   - [ ] All acceptance criteria checked
   - [ ] Build succeeds
   - [ ] Tests pass
   - [ ] Code committed
   - [ ] Implementation Log complete

2. Update proposal status to staged

3. Move to staged:
   ```bash
   git mv .claude/proposals/active/P1-xxx.md .claude/proposals/staged/P1-xxx.md
   ```

4. Commit and inform user

### Step 7: Continue to Next

After completing or stalling a proposal:
1. Check for more in active
2. If yes, go to Step 2
3. If no, inform user and wait

### After Context Compaction

If resuming after compaction:
1. `ls .claude/proposals/active/` - Check what's active
2. Read the active proposal file
3. Check TaskList for current progress
4. Re-read this command file
5. Resume from where you left off

### Important Guidelines

**Stay Focused:**
- Implement ONLY what the proposal describes
- No scope creep
- No "while I'm here" fixes (create separate tasks)

**Quality Over Speed:**
- Better to STALL with clear blocker than to guess
- Better to ask for clarification than implement wrong thing

**File Operations:**
- ALWAYS use `git mv` for state transitions
- NEVER rewrite file to new path

---

**Ready to start? First, scan for active proposals and report what you find.**
