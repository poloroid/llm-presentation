---
theme: default
title: Claude Code for Your Team
info: Practical demo-led introduction to Claude Code for engineering teams
class: text-left
highlighter: shiki
drawings:
  persist: false
transition: slide-left
mdc: true
---

# Claude Code for Your Team

Practical ways to use Claude in real engineering workflows

- Terminal-native coding agent, not just autocomplete
- Best results come from good project context and clear task framing
- Goal for today: understand the core building blocks and where they fit

---
layout: two-cols-header
---

# What is Claude Code?

::left::

### Core idea

It is not a code completion tool. It is an agent working in your terminal.

- Lives in the terminal and works against your actual repo
- Understands large parts of the codebase in one session
- Can plan, inspect files, run commands, edit code, and iterate

::right::

### Why it feels different

- Copilot/Cursor suggest tokens or small edits
- Claude Code reasons across multi-step tasks
- It behaves more like an operator than an inline assistant
- It can run on Claude Sonnet or Opus with a large context window

---
layout: two-cols
---

# `CLAUDE.md`: Project Memory

::left::

Claude always reads `CLAUDE.md` at the project root before it starts working.

Think of it as the team's standing brief:

- stack conventions
- architecture rules
- coding style expectations
- test and build commands
- safety rules such as "do not commit without approval"
- repo-specific guidance that should override generic habits

::right::

### Why it matters

- Eliminates repeated setup every session
- Makes outputs more consistent across the team
- Reduces prompt drift and forgotten constraints
- Turns tribal knowledge into reusable instructions
- Works alongside centralized user-level config in `~/.claude/`

```md
# CLAUDE.md
- Use pnpm
- Run `pnpm test` before proposing a fix
- Never push or commit without approval
- Prefer service-layer changes over controller logic
```

```text
~/.claude/        -> personal or team-wide defaults
./CLAUDE.md       -> project-specific instructions
```

---
layout: two-cols
---

# Context: What It Is

::left::

Context is the working set Claude currently has loaded while it helps you.

That usually includes:

- your conversation so far
- files it has read from the repo
- project instructions like `CLAUDE.md`
- task-specific constraints and goals

::right::

### Why engineers should care

- Better context leads to better plans and better edits
- Good context turns a generic answer into repo-aware action
- Missing context is one of the fastest ways to get weak output
- `/context` helps you inspect what Claude is currently using

---
layout: two-cols-header
---

# MCPs: Model Context Protocol

::left::

### Core message

MCP is the bridge between Claude and the rest of your tooling.

- Without MCP, Claude is smart but isolated
- With MCP, it can read and act inside real systems
- That means less copy-paste and fewer manual hops between tools

::right::

### Team examples

- Jira: read and update tickets
- GitHub: inspect PRs, diffs, and issues
- Playwright or Postgres: connect to tests and data
- MCP servers can be local via `npx` or remote via URL

Typical config surface:

```json
{
  "mcp": {
    "servers": {
      "playwright": {
        "command": "npx",
        "args": ["@playwright/mcp@latest"]
      },
      "jira": {
        "url": "https://mcp.example.com/jira"
      }
    }
  }
}
```

---
layout: two-cols
---

# Skills

::left::

Skills are reusable Markdown playbooks that teach Claude how your team wants tasks handled.

- Stored under `.claude/skills/...`
- Described with metadata and instructions
- Invoked through natural language when context matches

Example team skills:

- review a PR
- write tests for a service
- document a new endpoint

::right::

### Why teams should care

- Encodes repeatable workflows once
- Makes quality expectations explicit
- Gives Claude better defaults for common tasks
- Can include scripts, supporting files, and sub-agent guidance

```text
.claude/
  skills/
    review-pr/
      SKILL.md
```

---
layout: two-cols
---

# Key Slash Commands

::left::

- `/init` Draft a starter `CLAUDE.md`
- `/plan` Plan first, no file edits
- `/model` Switch between Sonnet and Opus
- `/compact` Summarize and preserve session context

::right::

- `/mcp` Inspect or manage MCP servers
- `/context` Show what Claude has loaded
- `/schedule` Run a prompt later or on a recurring schedule
- `/clear` Reset the session for a new task
- `/help` List built-in and custom commands

Practical note: `Shift` + `Tab` cycles interaction modes.

---
layout: two-cols-header
---

# Agents and Sub-agents

::left::

### Core message

Claude can spawn specialist agents to work in parallel.

- Good for exploration, planning, and implementation splits
- Useful when one thread should keep researching while you continue working
- Helps break larger tasks into bounded responsibilities

::right::

### Team guidance

- Use least privilege per agent
- Keep read-only research agents read-only
- Reserve file edits and shell access for agents that need them
- Custom agents can live in `.claude/agents/`

Examples:

- explorer agent for codebase research
- planning agent for architecture options
- implementation agent for a scoped change

---
layout: center
---

# Demo

Live walkthrough placeholder

Use this slide later to show a real session, for example:

- start in a repo with `CLAUDE.md`
- inspect available MCP servers
- ask Claude to plan a change
- let it implement a small feature or fix
- review the result and discuss what worked well

At the end, generate a PDF version of these slides:

<PdfExportLink />
