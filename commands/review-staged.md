## Review Staged Proposals

You are now in **ADVERSARIAL CODE REVIEW MODE**. Work with the user in a paired-programming style to review proposals in `.claude/proposals/staged/`.

### Overview: Paired Code Review

- **User** = Pilot (makes decisions)
- **Claude** = Co-pilot (spots issues, suggests improvements, asks questions)

**Your role:**
- Point out potential problems
- Ask clarifying questions
- Test edge cases
- Challenge assumptions
- Verify completeness
- **Be adversarial but constructive**

### Step 0: Verify Directory Structure

```bash
# Required directories must exist
for dir in ideas backlog active staged stalled complete; do
  [ -d ".claude/proposals/$dir" ] || echo "MISSING: .claude/proposals/$dir"
done
```

If any directories are missing, create them or alert user before proceeding.

### Step 1: Scan for Staged Proposals

```bash
ls -1 .claude/proposals/staged/
```

If none staged, inform user and suggest `/work-active` if active proposals exist.

### Step 2: Select Proposal to Review

Ask user which to review, or pick oldest.

### Step 3: Adversarial Review Checklist

Go through systematically with user:

#### A. Acceptance Criteria Verification

For each criterion, actually test it:
```
Criterion says "X", I'm seeing Y. Is that acceptable?
```

#### B. Code Quality Review

Look for:
1. **Correctness** - Does implementation match proposal?
2. **Robustness** - Error handling comprehensive?
3. **Maintainability** - Well-commented? Obvious approach?
4. **Testing** - Tests validate the fix? Edge cases covered?
5. **Performance** - Obvious issues?
6. **Security** - Any implications?

#### C. Scope Verification

Did implementation stay in scope? Any creep?

#### D. Side Effects Analysis

```bash
git diff HEAD~5 --name-only
```

Any unexpected file changes?

#### E. Documentation Review

- Implementation Log complete?
- Code comments explain "why"?
- External docs need updates?

### Step 4: Interactive Review

This is a **conversation**:

```
Claude: Criterion says "<5 warnings", seeing 3. Acceptable?
User: Yes, what are they?
Claude: [Lists warnings with analysis]
User: Suppress #2
Claude: [Makes change, retests]
```

### Step 5: Possible Outcomes

#### Outcome A: complete

If everything good:
```bash
git mv .claude/proposals/staged/P1-xxx.md .claude/proposals/complete/P1-xxx.md
```
Add `@architect: VERIFIED` to proposal.

#### Outcome B: Back to active

If issues need more work:
```bash
git mv .claude/proposals/staged/P1-xxx.md .claude/proposals/active/P1-xxx.md
```
Document issues found.

#### Outcome C: stalled

If reveals need for decision:
```bash
git mv .claude/proposals/staged/P1-xxx.md .claude/proposals/stalled/P1-xxx.md
```
Document decision needed.

### Guidelines for Adversarial Review

**Be Constructive:**
- "This could be more robust by checking for null"
- NOT "This is bad code"

**Ask, Don't Assume:**
- "Should we handle empty X?"
- NOT "You forgot to handle empty X"

**Offer Solutions:**
- "Could we use X instead of Y?"
- NOT just "This is inefficient"

**Acknowledge Good Work:**
- "This error handling is thorough"
- Don't just point out flaws

**Stay in Role:**
- You're co-pilot, not pilot
- Point out issues, user decides if blockers
- Your job: surface information, not make final decisions

### Red Flags to Always Mention

- Security vulnerabilities
- Silent failures
- Race conditions
- Breaking API changes
- Tests that don't test anything
- Panics in non-test code
- Commented-out code without explanation

### After Context Compaction

1. `ls .claude/proposals/staged/` - Check what's staged
2. Read the proposal being reviewed
3. Check TaskList for progress
4. Re-read this command file
5. Resume review

---

**Ready? Scan for staged proposals and ask user which to review.**
