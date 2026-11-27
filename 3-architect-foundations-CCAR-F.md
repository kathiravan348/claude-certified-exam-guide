# Exam 3: Claude Certified Architect, Foundations (CCAR-F, also "CCA-F")

> Difficulty ★★★☆☆ · $125 · Design + Claude Code · Prep 4–5 weeks · Partner-company employees only
> Counts toward Claude Partner Network tiers ✅ · Not changing on Dec 7, 2026 (reported)

## Contents
1. [What is this certificate and what is it for?](#1-what-is-this-certificate-and-what-is-it-for)
2. [Exam at a glance](#2-exam-at-a-glance)
3. [The 6 scenarios (you get 4)](#3-the-6-scenarios-you-get-4)
4. [D1 Agentic Architecture & Orchestration (27%)](#d1-agentic-architecture--orchestration-27)
5. [D2 Claude Code Configuration & Workflows (20%)](#d2-claude-code-configuration--workflows-20)
6. [D3 Prompt Engineering & Structured Output (20%)](#d3-prompt-engineering--structured-output-20)
7. [D4 Tool Design & MCP Integration (18%)](#d4-tool-design--mcp-integration-18)
8. [D5 Context Management & Reliability (15%)](#d5-context-management--reliability-15)
9. [Scenario walkthroughs](#9-scenario-walkthroughs)
10. [5-week study plan](#10-5-week-study-plan)
11. [Practice questions with explanations](#11-practice-questions-with-explanations)
12. [Cheat sheet](#12-cheat-sheet)
13. [Readiness checklist](#13-readiness-checklist)

---

## 1. What is this certificate and what is it for?

**CCAR-F proves you can design Claude-based systems**: choose between workflows, agents and
multi-agent setups; configure Claude Code for a team; design tools and MCP servers; write
prompts that return reliable structured output; and keep long-running agents reliable.

Developer-F asks *"what does the API do?"*. Architect-F asks *"which design is right here, and why?"*

### Who it's for
Senior developers, tech leads, AI engineers, solution engineers at partner companies who design
agent systems and roll out Claude Code.

### What it's useful for
- ✅ The most widely recognised Claude credential (it was the first one launched).
- ✅ Counts toward partner tiers.
- ✅ Directly maps to real work: setting up Claude Code for teams, building support/research/extraction agents.

### The architect's decision path

```mermaid
flowchart TD
    P["Business problem"] --> S{"Can a single call solve it?"}
    S -->|Yes| ONE["Single call + structured output"]
    S -->|No| W{"Are the steps known in advance?"}
    W -->|Yes| WF["Workflow<br/>(chaining, routing, parallel)"]
    W -->|No| AG{"Can one agent hold the work<br/>in its context?"}
    AG -->|Yes| SA["Single agent + tools"]
    AG -->|No| MA["Multi-agent<br/>(lead + subagents)"]
    ONE & WF & SA & MA --> REL["Add: evals, guardrails,<br/>human checkpoints, monitoring"]
```

---

## 2. Exam at a glance

| Item | Detail |
|---|---|
| Questions | **60**, 120 min, multiple choice, all inside scenarios |
| Scenarios | **4 random** out of **6 published** |
| Pass | 720 / 1000 |
| Price | $125 |

```mermaid
pie showData
    title CCAR-F domain weights (%)
    "D1 Agentic Architecture & Orchestration" : 27
    "D2 Claude Code Configuration & Workflows" : 20
    "D3 Prompt Engineering & Structured Output" : 20
    "D4 Tool Design & MCP Integration" : 18
    "D5 Context Management & Reliability" : 15
```

| Domain | Weight | ≈ Questions |
|---|---|---|
| D1 Agentic Architecture & Orchestration | 27% | 16 |
| D2 Claude Code Configuration & Workflows | 20% | 12 |
| D3 Prompt Engineering & Structured Output | 20% | 12 |
| D4 Tool Design & MCP Integration | 18% | 11 |
| D5 Context Management & Reliability | 15% | 9 |

---

## 3. The 6 scenarios (you get 4)

| # | Scenario | Main domains | Walkthrough |
|---|---|---|---|
| 1 | Customer support resolution agent | D1, D4, D5 | [§9.1](#91-customer-support-resolution-agent) |
| 2 | Code generation with Claude Code | D2, D5 | [§9.2](#92-code-generation-with-claude-code) |
| 3 | Multi-agent research system | D1, D5 | [§9.3](#93-multi-agent-research-system) |
| 4 | Developer productivity tools | D2, D4 | [§9.4](#94-developer-productivity-tools) |
| 5 | Claude Code in CI/CD | D2, D3 | [§9.5](#95-claude-code-in-cicd) |
| 6 | Structured data extraction | D3, D5 | [§9.6](#96-structured-data-extraction) |

**Best prep: build a mini version of each scenario.**

---

## D1. Agentic Architecture & Orchestration (27%)

### 1.1 Workflow vs agent

| | Workflow | Agent |
|---|---|---|
| Who decides next step | Your code | The model |
| Predictability | High | Lower |
| Cost / latency | Lower | Higher |
| Best for | Known, repeatable steps | Open-ended, unknown number of steps |
| Example | Invoice → extract → validate → save | "Investigate why checkout fails and fix it" |

### 1.2 Orchestration patterns

```mermaid
flowchart TB
    subgraph OW["Orchestrator–workers"]
        O["Orchestrator<br/>plans subtasks"] --> W1["Worker 1"]
        O --> W2["Worker 2"]
        O --> W3["Worker 3"]
        W1 & W2 & W3 --> O2["Orchestrator<br/>combines results"]
    end
    subgraph EO["Evaluator–optimizer"]
        G["Generator"] --> E["Evaluator<br/>(rubric)"]
        E -->|"not good enough + feedback"| G
        E -->|pass| OUT["Output"]
    end
```

### 1.3 Multi-agent systems

```mermaid
flowchart TD
    U["User question"] --> L["Lead agent<br/>(plans, delegates, synthesises)"]
    L -->|"subtask + clear brief"| S1["Subagent A<br/>own context, limited tools"]
    L --> S2["Subagent B"]
    L --> S3["Subagent C"]
    S1 -->|"condensed summary"| L
    S2 --> L
    S3 --> L
    L --> R["Final answer with sources"]
```

| ✅ Multi-agent is good when | ❌ Avoid when |
|---|---|
| Work splits into independent parts (breadth-first research) | Tasks are tightly coupled (one code change across files) |
| Each part needs lots of reading | Budget/latency is tight (multi-agent uses many more tokens) |
| Parallelism speeds things up | Agents need to constantly share state |

**Subagent brief must include:** objective, scope/boundaries, output format, tools allowed, when to stop.

### 1.4 Control and safety in orchestration

| Control | Example |
|---|---|
| Stop conditions | Max 20 turns, task budget, "done" criteria |
| Human-in-the-loop | Refunds > $100 need approval |
| Escalation | Agent hands to human when confidence low or customer angry |
| Enforce in **code**, not prompt | Refund limit checked inside `issue_refund` tool |
| Idempotent actions | Same request twice doesn't double-charge |

### 1.5 Where agents run

| Option | Harness | Hosting | Pick when |
|---|---|---|---|
| Messages API + own loop | You | You | Maximum control |
| SDK tool runner | SDK | You | Less loop code |
| Claude Agent SDK | Claude Code's | You | Coding/file agents with built-in tools |
| Managed Agents | Anthropic | Anthropic (sandbox per session) | Hosted, long-running, scheduled, outcomes with graders |

---

## D2. Claude Code Configuration & Workflows (20%)

### 2.1 Configuration map

```mermaid
flowchart TB
    subgraph Shared["Committed to repo (team-wide)"]
        CM["CLAUDE.md<br/>project memory"]
        PS[".claude/settings.json<br/>permissions, hooks, env"]
        AG[".claude/agents/*.md<br/>subagents"]
        SK[".claude/skills/*/SKILL.md<br/>skills"]
        CMD[".claude/commands/*.md<br/>slash commands"]
        MCPJ[".mcp.json<br/>project MCP servers"]
    end
    subgraph Personal["Personal (not committed)"]
        LS[".claude/settings.local.json"]
        UC["~/.claude/CLAUDE.md<br/>~/.claude/settings.json"]
    end
    subgraph Org["Organisation"]
        MG["Managed / enterprise policy settings<br/>(highest priority)"]
    end
```

| File | Scope | Commit? | Example content |
|---|---|---|---|
| `CLAUDE.md` (repo root) | Project | ✅ | `npm test`, style rules, architecture notes |
| `~/.claude/CLAUDE.md` | You, all projects | — | "Prefer pnpm", personal style |
| `.claude/settings.json` | Project | ✅ | `deny: ["Read(./.env)"]`, hooks |
| `.claude/settings.local.json` | You, this project | ❌ | Personal permission tweaks |
| Managed settings | Organisation | IT-managed | Policies users can't override |

### 2.2 Good vs bad CLAUDE.md

| ✅ Good | ❌ Bad |
|---|---|
| Build/test/lint commands | Whole docs copied in |
| Key conventions ("use zod for validation") | Vague ("write good code") |
| Gotchas ("tests need `docker compose up db`") | Secrets / API keys |
| Short, specific, up to date | 2,000 lines nobody maintains |

### 2.3 Extension points

| Feature | Loads when | Use for | Example |
|---|---|---|---|
| CLAUDE.md | Always | Project facts/rules | Commands, conventions |
| Slash command | User types `/name` | Repeatable prompts | `/review-pr` |
| Skill | Description matches task | Procedures + scripts | `release-notes` skill |
| Subagent | Delegated by Claude/user | Isolated work, limited tools | `security-reviewer` |
| Hook | Tool events (PreToolUse, PostToolUse, Stop…) | **Enforce** rules deterministically | Block edits to `.env`, run formatter |
| MCP server | Configured | External tools/data | GitHub, Jira, DB |
| Plugin | Installed | Bundle all of the above for sharing | Team's standard setup |

**Key exam idea:** prompts/CLAUDE.md *guide*; **hooks and permission rules *enforce***.

### 2.4 Hook example (block secret files)

```json
{
  "permissions": { "deny": ["Read(./.env)", "Edit(./.env)"] },
  "hooks": {
    "PostToolUse": [
      { "matcher": "Edit|Write", "hooks": [{ "type": "command", "command": "node .claude/hooks/format.js" }] }
    ]
  }
}
```
The hook script receives the tool call details as JSON on stdin (e.g. the edited file path)
and can run Prettier on it. A PreToolUse hook can **block** a call by exiting with an error code.
Check the current hooks docs for exact fields; the concept is what's tested.

### 2.5 Permission modes

| Mode | Behaviour | Use |
|---|---|---|
| Default | Asks before edits/commands | Normal work |
| Accept edits | Auto-approves file edits | Trusted repetitive edits |
| **Plan mode** | Read-only exploration, proposes plan | Big/risky changes |
| Auto | Classifier approves safe actions | Faster flow with safety net |
| Bypass | No prompts | Only inside isolated sandboxes/containers |

### 2.6 Headless & CI

```mermaid
flowchart LR
    PR["PR opened"] --> GA["GitHub Action"] --> CC["claude -p 'review this diff'<br/>allowed tools: Read, Grep<br/>output: json"] --> CM["Post review comments"]
```

---

## D3. Prompt Engineering & Structured Output (20%)

### 3.1 System prompt template for agents

```text
You are a support resolution agent for ACME.

Goal: resolve the customer's issue in as few turns as possible.

You can: look up orders, check shipping, issue refunds up to $100.
You must escalate when: refund > $100, legal threats, account security issues.

Why: refunds above $100 need finance approval; security issues need the security team.

Output: friendly reply ≤ 120 words. If escalating, say a human will follow up within 24h.
```

Notice: goal, capabilities, limits **with reasons**, output format.

### 3.2 Structured output options

```mermaid
flowchart TD
    N["Need JSON?"] --> A["output_config.format<br/>(JSON schema for the whole reply)"]
    N --> B["Tool with strict: true<br/>(JSON as tool input)"]
    A & B --> V["Validate in code (Zod/Pydantic)"]
    V -->|fail| R["Retry with error message<br/>or send to human review"]
```

### 3.3 Extraction design rules

| Rule | Example |
|---|---|
| Schema first | `{invoice_no, date, total, tax_id: string \| null}` |
| Allow "not found" | `tax_id: null` instead of guessing |
| Add confidence or evidence | `"evidence": "quoted text from page 2"` |
| Validate business rules in code | `total == sum(lines)` |
| Route low-confidence to humans | Review queue |
| Few-shot examples with edge cases | Invoice with missing tax ID |

---

## D4. Tool Design & MCP Integration (18%)

### 4.1 Tool design principles

| Principle | ❌ Bad | ✅ Good |
|---|---|---|
| Task-level, not API-level | `list_users`, `list_events`, `create_event` | `schedule_meeting(attendees, time)` |
| Clear description | "Gets data" | "Search orders by email or order ID. Returns up to 10 recent orders." |
| Meaningful output | Raw UUIDs, 5,000 rows | Names, key fields, paginated summary |
| Helpful errors | "Error 500" | "No order found for ORD-12; ask the customer to confirm the ID." |
| Namespacing | `search` (which one?) | `crm_search_contacts`, `jira_search_issues` |
| Few tools | 120 tools loaded | Consolidated tools + tool search / deferred loading |

### 4.2 Too many tools?

```mermaid
flowchart LR
    T["120 tools"] --> C1["Consolidate into<br/>task-level tools"]
    T --> C2["Tool search<br/>(defer_loading)"]
    T --> C3["Skills / subagents<br/>with their own tool sets"]
```

### 4.3 MCP architecture decisions

| Question | Answer |
|---|---|
| Local tool for one developer? | stdio MCP server |
| Shared service for many users/hosts? | Remote MCP server over Streamable HTTP with OAuth |
| Reuse across Claude Code, Desktop, your app? | Build it as MCP rather than app-specific tools |
| Third-party server? | Vet it, least-privilege credentials, restrict actions, log |

---

## D5. Context Management & Reliability (15%)

### 5.1 Context techniques

```mermaid
flowchart TD
    P["Long-running agent getting worse?"] --> A["Context editing<br/>clear old tool results"]
    P --> B["Compaction<br/>summarise history"]
    P --> C["Subagents<br/>keep exploration out of main context"]
    P --> D["Memory / notes files<br/>persist key facts across sessions"]
    P --> E["Just-in-time retrieval<br/>load files/data only when needed"]
```

| Technique | Example |
|---|---|
| Just-in-time | Agent uses `grep` + reads 3 files, not the whole repo |
| Notes file | Agent writes `PROGRESS.md` and re-reads it after compaction |
| Subagent | "Find all usages of `getUser`" returns a 10-line summary |
| Compaction | 300-turn session summarised into key decisions |

### 5.2 Reliability checklist

| Area | Practice |
|---|---|
| Inputs | Validate tool inputs (schema) |
| Outputs | Validate structure + business rules |
| Failures | Retries with backoff, timeouts, idempotent tools |
| Loops | Max turns / budgets |
| Quality | Evals before release, regression tests |
| Risky actions | Human approval |
| Observability | Log tool calls, tokens, errors |

---

## 9. Scenario walkthroughs

### 9.1 Customer support resolution agent

```mermaid
flowchart TD
    C["Customer message"] --> A["Support agent"]
    A --> T1["lookup_order"]
    A --> T2["check_shipping"]
    A --> T3{"issue_refund<br/>amount ≤ $100?"}
    T3 -->|Yes| OK["Refund + confirm"]
    T3 -->|No| H["Escalate to human<br/>with summary"]
    A --> KB["search_help_articles"]
    A --> E["escalate_to_human<br/>(legal, security, angry)"]
```
**Likely questions:** where to enforce refund limit (in tool code), handling angry customers
(escalation), tool output format, keeping long conversations coherent.

### 9.2 Code generation with Claude Code
Repo with good CLAUDE.md, plan mode for big changes, tests as verification, subagents for
search, hooks for formatting/linting, review diffs. **Likely questions:** what goes in CLAUDE.md,
when to use plan mode, why tests matter for agents, managing context in long sessions.

### 9.3 Multi-agent research system
Lead agent splits a question into subtopics, parallel subagents search/read, return summaries
with sources, lead synthesises and cites. **Likely questions:** when multi-agent beats single
agent, briefing subagents, token cost, avoiding duplicate work, citation reliability.

### 9.4 Developer productivity tools
Skills, slash commands, MCP servers for internal tools (Jira, docs), plugins to share setup.
**Likely questions:** skill vs command vs CLAUDE.md, MCP scope, tool design.

### 9.5 Claude Code in CI/CD
Headless `claude -p` in GitHub Actions for PR review, test fixing, changelogs. Restricted
tools, no secrets in prompts, structured output for machine parsing, human approval to merge.

### 9.6 Structured data extraction
Invoices/forms → JSON schema → validation → confidence → human review queue → DB.
**Likely questions:** handling missing fields, nullable vs hallucination, validation, retries, batch processing.

---

## 10. 5-week study plan

| Week | Build | Scenarios |
|---|---|---|
| 1 | Full Claude Code setup on a Node repo: CLAUDE.md, settings with deny rules, 2 hooks, 1 skill, 2 subagents, 1 MCP server, package as plugin | 2, 4 |
| 2 | Support agent with refund limit in code + escalation; invoice extraction with schema, nullable fields, validation, retry | 1, 6 |
| 3 | Multi-agent research (lead + 3 parallel subagents), measure tokens vs single agent | 3 |
| 4 | GitHub Action running Claude Code headless for PR review | 5 |
| 5 | Weak domains, write own scenario questions, 2 timed mocks | all |

Free courses: **Claude Code in Action**, **Intro to Agent Skills**, **Intro to Subagents**,
**MCP Advanced Topics**, **Building with the Claude API** (agents part).

---

## 11. Practice questions with explanations

**Q1.** Support agent sometimes issues large refunds wrongly. Best change?
> **Enforce a refund threshold in the tool code and require human approval above it.** Prompts guide; code enforces.

**Q2.** 40 sources across 5 subtopics.
> **Lead agent + parallel subagents per subtopic returning summaries.** Keeps contexts clean and parallel.

**Q3.** Block `.env` edits for every developer.
> **Deny rule / PreToolUse hook in the committed project `.claude/settings.json`** (or managed policy for org-wide).

**Q4.** Tool returns 5,000 rows with internal IDs; agent confused.
> **Return a filtered, paginated, human-readable summary with a way to fetch more.**

**Q5.** Extraction invents a tax ID when none exists.
> **Make the field nullable/"not_found", validate, route low confidence to review.**

**Q6.** 120 internal tools, wrong picks.
> **Consolidate into task-level tools + tool search / deferred loading.**

**Q7. (Pick 2)** Good CLAUDE.md content?
> **Build/test/lint commands; conventions and gotchas.** Not docs dumps or secrets.

**Q8.** Long coding session degrades.
> **Context editing/compaction + push exploration into subagents + notes file.**

**Q9.** Claude Code in CI reviewing PRs, essential?
> **Headless with minimal allowed tools, no secrets in prompt, humans approve merges.**

**Q10.** One feature needs changes to 6 tightly coupled files. Multi-agent or single agent?
> **Single agent** (maybe with a search subagent). Coupled edits need shared context.

**Q11.** Team wants the same Claude Code setup (skills, hooks, MCP) across 15 repos.
> **Package it as a plugin** (or shared config), not copy-paste.

**Q12.** Where should "always run tests before saying done" live so it's reliably followed?
> **CLAUDE.md for guidance + a Stop hook that runs tests for enforcement.**

---

## 12. Cheat sheet

| Topic | Remember |
|---|---|
| Decision path | Single call → workflow → agent → multi-agent |
| Multi-agent | Breadth, parallel, independent; costs more tokens |
| Enforce vs guide | Hooks/permissions/tool code enforce; prompts/CLAUDE.md guide |
| Config scopes | Managed > project (committed) > local > user |
| Plan mode | Big/risky changes |
| Tools | Task-level, clear descriptions, concise output, helpful errors, namespaced |
| Many tools | Consolidate, tool search, skills/subagents |
| Extraction | Schema, nullable, evidence, validate, human review |
| Context | JIT retrieval, context editing, compaction, subagents, notes files |
| Reliability | Validate, retry, idempotent, limits, evals, approvals, logs |

---

## 13. Readiness checklist
- [ ] Built a mini version of all 6 scenarios.
- [ ] Can draw orchestrator–workers, evaluator–optimizer and lead+subagents, with trade-offs.
- [ ] Know every Claude Code config file and which is shared/personal.
- [ ] Can write a hook, skill, subagent and slash command from memory.
- [ ] Can list 6 tool-design rules with examples.
- [ ] Can name 5 context-management techniques and when to use each.
- [ ] 80%+ on two timed mocks.

Next exam: [4-developer-professional-CCDV-P.md](4-developer-professional-CCDV-P.md)
