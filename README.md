# Agent-PM

An AI product manager agent powered by Claude. Describe what you want to build, and Agent-PM generates structured product artifacts.

## What it does

- **PRD generation** — Turn a one-line idea into a full product requirements document
- **Ticket writing** — Break PRDs into engineering tickets with acceptance criteria
- **Backlog prioritization** — Score and rank features using RICE, ICE, or custom frameworks
- **Sprint planning** — Suggest sprint compositions based on team velocity and dependencies

## Why this exists

Product managers spend 40% of their time on documentation that follows predictable patterns. Claude is excellent at structured generation with constraints — exactly what PRDs and tickets need.

Agent-PM doesn't replace PM thinking. It handles the formatting, structure, and boilerplate so PMs can focus on strategy and user understanding.

## Architecture

```
User input (natural language)
    |
    v
Claude (structured output with tool use)
    |
    v
Artifact templates (PRD, ticket, roadmap)
    |
    v
Output (Markdown, JSON, or Jira-compatible)
```

## Stack

| Component | Tech |
|-----------|------|
| LLM | Claude 3.5 Sonnet (via Anthropic API) |
| Framework | Python + FastAPI |
| Output | Markdown, JSON, Linear/Jira export |
| Frontend | CLI first, web UI planned |

## Status

**Early development.** Core PRD generation working. Ticket decomposition in progress.
