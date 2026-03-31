---
description: Run a full Compound Engineering sprint cycle (Brainstorm → Plan → Work → Review → Compound)
---

# Compound Engineering Sprint

This workflow runs the full CE sprint: ideate, brainstorm, plan, work, review, and compound knowledge.

## Steps

### 1. (Optional) Ideate — surface improvement ideas
Run `/ce:ideate` if you need AI-generated ideas before brainstorming.
Use when asking "what should we improve?" or "give me ideas".

### 2. Brainstorm — refine the requirements
Run `/ce:brainstorm` to collaboratively refine the feature idea into a requirements document.
This is the main entry point. It runs interactive Q&A and short-circuits when ceremony isn't needed.

### 3. Plan — create the technical plan
// turbo
Run `/ce:plan` to convert the requirements document into a detailed technical plan that agents can execute.

### 4. Work — implement the plan
Run `/ce:work` to execute the implementation plan efficiently.

### 5. Review — catch issues and capture learnings
// turbo
Run `/ce:review` to perform a structured code review using tiered personas.

### 6. Compound — document the learnings
// turbo
Run `/ce:compound` to capture the key patterns and solutions discovered during this cycle.

Each cycle compounds: brainstorms sharpen plans, plans inform future plans, reviews catch more issues, patterns get documented so future cycles are faster.
