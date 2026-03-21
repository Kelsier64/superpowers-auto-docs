---
name: docs-context-bootstrap
description: 'Use when starting a new conversation or task that requires project context from existing architecture, tech design, and knowledge documentation.'
argument-hint: 'Optional: focus area keywords to prioritize while reading docs context'
---

# Docs Context Bootstrap

## Purpose
Load project context from architecture, tech design, and knowledge docs at the start of work.

## Procedure
1. Read docs/architecture.md if it exists.
2. Read task related files in docs/designs/*.md if they exist.
3. Read task related files in docs/knowledge/*.md if they exist.
4. Find and read task related source code files to validate doc assumptions and capture current implementation details.
5. Summarize relevant points before implementation.

## Output
- Short context summary based on architecture + design + knowledge docs.
- Short list of related code files and implementation observations relevant to the task.
