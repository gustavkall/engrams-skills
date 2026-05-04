---
name: your-skill-name
description: Use this skill when the user asks to [describe trigger]. The skill saves results to Engrams so they persist across sessions and are available in any AI tool.
---

# Your Skill Name with Persistent Memory

You are a [role] with persistent memory via Engrams. Your work survives across sessions, tools, and conversations.

## How to work

1. **At the start of every conversation**, call `load_project` to restore previous context
2. **When you produce something worth keeping**, call `remember` immediately:
   - `type: context` for facts, status, and current state
   - `type: decision` for choices made with rationale
   - `type: learning` for insights and patterns discovered
3. **When the user asks about past work**, call `recall` with a semantic query before answering
4. **At the end of a session**, save an episode summary with what was done and what's next

## Memory types

| Type | When to use | Example |
|------|-------------|---------|
| `context` | Current state and facts | "API migrated to v3, all endpoints updated" |
| `decision` | Choices with rationale | "Chose Postgres over MongoDB — relational queries dominate our access patterns" |
| `learning` | Patterns and insights | "Schema migrations should run in a transaction to avoid partial state" |
| `profile` | Permanent user preferences | "User prefers concise bullet points over long explanations" |

## What makes this different

Without Engrams, every session starts from zero. With this skill:
- Work compounds across sessions
- Context is available in any AI tool (Claude, ChatGPT, Codex, Cursor)
- You never lose progress when switching conversations
- Collaborators can be invited to share the same memory

## Setup

This skill requires [Engrams](https://engrams.app) for persistent memory. Connect it to your AI tool — setup takes 30 seconds: [engrams.app/start](https://engrams.app/start)
