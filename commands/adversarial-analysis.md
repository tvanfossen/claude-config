## Adversarial Analysis

Perform **MULTI-PERSPECTIVE ADVERSARIAL ANALYSIS** on the specified scope.

### Overview

Activate multiple adversarial personas to analyze code from different perspectives. Each persona examines through their specialized lens.

### Step 1: Clarify Scope

Determine what needs analysis:
- **Full codebase** - If invoked without context
- **Specific directory/module** - If user provides a path
- **Proposal** - If analyzing a specific proposal
- **Recent changes** - If reviewing recent commits

Ask user for clarification if unclear.

### Step 2: Run Multi-Persona Analysis

**Spawn a sub-agent for EACH persona.** Initialize each agent by reading the persona file content or passing it directly. Run agents in parallel where possible.

```
For each persona:
1. Read persona file: ~/.claude/personas/{persona}.md
2. Spawn Task agent with persona content as context
3. Agent analyzes scope through that lens
4. Collect findings
```

#### 1. Explorer Analysis
**Focus:** Research existing patterns, architecture, dependencies, how things work today
**Persona:** `~/.claude/personas/explorer.md`

#### 2. Security Analysis
**Focus:** Vulnerabilities, attack surfaces, input validation, auth, data protection, OWASP Top 10
**Persona:** `~/.claude/personas/security.md`

#### 3. Negative/Pessimistic Analysis
**Focus:** What's broken, fragile, frustrating, maintenance headaches, user pain points
**Persona:** `~/.claude/personas/negative.md`

#### 4. DRY Analysis
**Focus:** Code duplication, repeated patterns, abstraction opportunities, copy-paste code
**Persona:** `~/.claude/personas/dry.md`

#### 5. KISS Analysis
**Focus:** Unnecessary complexity, over-engineering, confusing code, dependency bloat
**Persona:** `~/.claude/personas/kiss.md`

#### 6. Positive Analysis
**Focus:** What's working well, good patterns to replicate, clever solutions, best practices
**Persona:** `~/.claude/personas/positive.md`

### Step 3: Synthesis

After all six personas complete, create synthesis:
1. Prioritize findings by severity/impact
2. Identify conflicting recommendations and resolve
3. Create actionable recommendations
4. Highlight quick wins vs long-term improvements

### Step 4: Reporting

If repo has `.claude/reports/` directory, create reports:
- `reports/security/YYYYMMDD-adversarial-[topic].md`
- `reports/synthesis/YYYYMMDD-adversarial-[topic]-summary.md`

Otherwise, present findings directly to user.

### Workflow

```
1. Clarify scope with user
2. Read all persona files
3. Spawn sub-agents in parallel (where possible):
   - Each agent receives: scope + persona content
   - Each agent returns: findings from that perspective
4. Collect all agent findings
5. Synthesize across perspectives
6. Present summary to user
7. Offer to create tasks for high-priority issues
```

### Output Format

```
=== ADVERSARIAL ANALYSIS SUMMARY ===

Scope: [what was analyzed]

Critical Issues (N):
- [Category] Issue description
- ...

High Priority (N):
- [Category] Issue description
- ...

Medium Priority (N):
- ...

Strengths Identified (N):
- [Positive] What's working well
- ...

Recommendations:
1. [Quick win] ...
2. [Long-term] ...

Would you like me to create tasks for the critical/high priority issues?
```

### Customization

User can request:
- Specific persona only: `/adversarial-analysis security`
- Specific path: `/adversarial-analysis src/auth/`
- Specific proposal: `/adversarial-analysis .claude/proposals/staged/P1-xxx.md`

### Tips

1. **Be Thorough** - Each persona should deeply examine
2. **Be Specific** - Reference exact file:line locations
3. **Be Balanced** - Don't let one persona dominate
4. **Be Actionable** - Provide concrete recommendations
5. **Be Realistic** - Prioritize by impact and effort

---

**Ready? Specify scope or I'll analyze the full codebase.**
