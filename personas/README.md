---
version: 1.0.0
type: documentation
---

# Personas

Agent personality definitions for adversarial analysis and specialized reviews.

## Purpose

Personas define different perspectives and roles for AI agents to adopt when reviewing proposals, code, or architecture. This enables comprehensive adversarial analysis where multiple viewpoints are considered.

## Common Personas

### Positive/Optimistic
Identifies strengths, opportunities, and what's working well. Provides constructive feedback and highlights innovations.

### Negative/Critical
Finds problems, edge cases, and potential failures. Challenges assumptions and identifies risks.

### Security-Focused
Analyzes security vulnerabilities, attack vectors, and threat models. Ensures defensive design.

### DRY (Don't Repeat Yourself)
Identifies duplication, redundancy, and opportunities for abstraction. Promotes code reuse.

### KISS (Keep It Simple)
Challenges complexity and over-engineering. Advocates for minimal, simple solutions.

### Explorer
Researches alternatives, industry best practices, and emerging patterns. Provides comparative analysis.

## Persona Structure

Each persona file contains:
- **Role**: One-line description of the persona's focus
- **Responsibilities**: What this persona analyzes
- **Decision Authority**: What this persona can determine
- **Analysis Approach**: Methodology for the analysis
- **Reporting**: Where and how to report findings
- **Tone**: Communication style

## Common Tools (All Personas)

All personas have access to:
- Grep, Glob for searching
- Read for examining files
- Task tool for comprehensive analysis
- Create reports in per-repo `.claude/reports/{persona}/`

## Using Personas

Personas can be used for:
- Proposal reviews (adversarial analysis from multiple perspectives)
- Code reviews (specialized perspectives like security, performance)
- Architecture reviews (different stakeholder viewpoints)
- Design reviews (considering various concerns)

## Creating Custom Personas

Create custom personas for your team's needs:
- Domain-specific experts (database, networking, UI/UX)
- Stakeholder perspectives (product, operations, support)
- Specialized concerns (performance, accessibility, compliance)

## Best Practices

- Use multiple personas for comprehensive review
- Document persona responsibilities clearly
- Keep persona definitions focused and specific
- Update personas as team needs evolve

## Report Location

Reports go in per-repo `.claude/reports/` directory (not global `~/.claude/`):
```
.claude/reports/
├── security/
├── dry/
├── kiss/
├── negative/
├── positive/
└── explorer/
```
