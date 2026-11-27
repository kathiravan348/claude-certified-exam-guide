# Exam 5: Claude Certified Architect, Professional (CCAR-P)

> Difficulty ★★★★★ · $175 · Solution ownership · Prep 6 weeks · Partner-company employees only
> Counts toward Claude Partner Network tiers ✅ · **New exam guide from Dec 7, 2026**

## Contents
1. [What is this certificate and what is it for?](#1-what-is-this-certificate-and-what-is-it-for)
2. [Exam at a glance](#2-exam-at-a-glance)
3. [The solution lifecycle](#3-the-solution-lifecycle)
4. [D1 Integration (19%)](#d1-integration-19)
5. [D2 Solution Design & Architecture (17%)](#d2-solution-design--architecture-17)
6. [D3 Evaluation, Testing & Optimization (16%)](#d3-evaluation-testing--optimization-16)
7. [D4 Governance, Safety & Risk Management (14%)](#d4-governance-safety--risk-management-14)
8. [D5 Stakeholder Communication & Lifecycle Management (14%)](#d5-stakeholder-communication--lifecycle-management-14)
9. [D6 Claude Models, Prompting & Context Engineering (13%)](#d6-claude-models-prompting--context-engineering-13)
10. [D7 Developer Productivity & Operational Enablement (7%)](#d7-developer-productivity--operational-enablement-7)
11. [Solution design template + worked example](#11-solution-design-template--worked-example)
12. [6-week study plan](#12-6-week-study-plan)
13. [Practice questions with explanations](#13-practice-questions-with-explanations)
14. [Cheat sheet](#14-cheat-sheet)
15. [Readiness checklist](#15-readiness-checklist)

---

## 1. What is this certificate and what is it for?

**CCAR-P proves you can own a Claude solution end to end**, from the business problem to a
running, governed system: choose platforms, design the architecture, define success and evals,
manage risk and compliance, communicate with executives, and run the solution through its
whole life (including model migrations).

| Architect-F asks | Architect-P asks |
|---|---|
| Single agent or multi-agent? | Should we build this at all? What's the ROI? |
| How do I configure Claude Code? | How do we roll Claude Code out to 2,000 engineers safely? |
| How do I design this tool? | Which platform meets our EU data-residency contract? |
| How do I make extraction reliable? | How do we prove to the regulator it's controlled? |

### Who it's for
Senior solution architects, principal engineers, AI practice leads, technical consultants at partner firms.

### What it's useful for
- ✅ Highest Claude credential; strongest signal for client-facing architect and consulting roles.
- ✅ Counts toward partner tiers.
- ✅ Mirrors real pre-sales/delivery work: business case, design doc, risk review, rollout.

---

## 2. Exam at a glance

| Item | Detail |
|---|---|
| Price | $175 |
| Time / questions | 120 min · ~70 · long business scenarios |
| Pass | 720 / 1000 |
| Update | New guide **from Dec 7, 2026**: D6 reported unchanged at 13%; other new weights not found publicly |

```mermaid
pie showData
    title CCAR-P domain weights (current guide, %)
    "D1 Integration" : 19
    "D2 Solution Design & Architecture" : 17
    "D3 Evaluation, Testing & Optimization" : 16
    "D4 Governance, Safety & Risk" : 14
    "D5 Stakeholder Comms & Lifecycle" : 14
    "D6 Models, Prompting & Context" : 13
    "D7 Dev Productivity & Enablement" : 7
```

---

## 3. The solution lifecycle

The whole exam follows this flow. Each domain is one or more stages.

```mermaid
flowchart LR
    A["1. Discover<br/>problem, users,<br/>success metrics"] --> B["2. Assess<br/>feasibility, risk,<br/>ROI"] --> C["3. Design<br/>architecture,<br/>platform, data"] --> D["4. Build & Evaluate<br/>prototype, evals"] --> E["5. Pilot<br/>limited users,<br/>measure"] --> F["6. Scale<br/>rollout, enablement,<br/>monitoring"] --> G["7. Operate & Evolve<br/>migrations, re-evals,<br/>decommission"]
    G -.-> A
```

| Stage | Main domains |
|---|---|
| Discover / Assess | D5, D4 |
| Design | D2, D1, D6 |
| Build & Evaluate | D3, D6 |
| Pilot / Scale | D5, D7 |
| Operate & Evolve | D3, D4, D5 |

---

## D1. Integration (19%)

### 1.1 Choosing the platform

```mermaid
flowchart TD
    Q1{"Existing cloud contract /<br/>procurement through a cloud?"} -->|AWS| BR["Amazon Bedrock"]
    Q1 -->|Google Cloud| VX["Vertex AI"]
    Q1 -->|Azure| FD["Microsoft Foundry"]
    Q1 -->|None / need newest features first| CA["Claude API"]
    BR & VX & FD & CA --> CHK["Check: feature availability,<br/>data residency/region, rate limits,<br/>pricing, compliance"]
```

| Factor | Claude API | Bedrock / Vertex / Foundry |
|---|---|---|
| New features | First, same-day | Often later; check availability |
| Billing | Anthropic | Existing cloud bill / commitments |
| Identity | API keys, workload identity | Cloud IAM |
| Data residency | Options like `inference_geo` | Cloud regions |
| Managed Agents | Yes | Varies by platform |

### 1.2 Enterprise integration patterns

```mermaid
flowchart LR
    subgraph Enterprise
        IDP["Identity (SSO)"]
        CRM["CRM"]
        DW[("Data warehouse")]
        DOCS["Docs / SharePoint / Drive"]
    end
    APP["Claude solution"] --> GW["API gateway"]
    GW --> CL["Claude"]
    APP --> MCP1["MCP server: CRM<br/>(OAuth, scoped)"] --> CRM
    APP --> MCP2["MCP server: warehouse<br/>(read-only)"] --> DW
    APP --> RAG["Retrieval index"] --> DOCS
    IDP --> APP
```

| Decision | Considerations |
|---|---|
| Build vs buy | Claude Enterprise + connectors may solve it with no custom code |
| MCP vs direct tools | MCP if reused across hosts/teams |
| Data flow | What data reaches the model, where it's logged, retention, ZDR eligibility |
| Identity | Act as the user (delegated) vs service account; least privilege |

---

## D2. Solution Design & Architecture (17%)

### 2.1 Build vs buy

| Need | Recommend |
|---|---|
| Knowledge workers chatting with company docs | Claude Team/Enterprise + Projects + connectors |
| Engineers coding faster | Claude Code (+ managed settings) |
| Customer-facing feature in your product | Custom app on the Claude API |
| Back-office bulk processing | API workflow + Batches |
| Long-running autonomous jobs | Managed Agents / Agent SDK |

### 2.2 Reference architectures

| Architecture | Shape |
|---|---|
| Knowledge assistant (RAG) | Ingest → chunk/embed → hybrid search → Claude with citations |
| Support agent | Agent + order/refund/KB tools + escalation + human approval |
| Document pipeline | Upload → extract (schema) → validate → review queue → system of record |
| Coding agents in SDLC | Claude Code in IDE + CI agents + review gates |
| Research agent | Lead + subagents + web/internal search + cited report |

### 2.3 Non-functional requirements (NFRs)

| NFR | Design levers |
|---|---|
| Latency | Streaming, smaller model, lower effort, caching |
| Throughput | Rate-limit tier, queueing, batches, multiple platforms |
| Availability | Retries, failover, graceful degradation |
| Cost | Caching, routing, batching, budgets |
| Security | Least privilege, sandboxing, approvals |
| Compliance | Region, retention, audit logs |

---

## D3. Evaluation, Testing & Optimization (16%)

### 3.1 From business metric to eval

```mermaid
flowchart LR
    BM["Business metric<br/>e.g. 'resolve 60% of tickets<br/>without human'"] --> PM["Product metric<br/>resolution rate, CSAT,<br/>wrong-answer rate"] --> EV["Eval<br/>500 historical tickets +<br/>rubric + expert labels"] --> GATE["Release gate<br/>≥ target & no safety regressions"]
```

### 3.2 Testing layers
| Layer | Example |
|---|---|
| Unit tests | Tool functions, validators |
| Offline evals | Quality on labelled dataset |
| Red-teaming | Injection, abuse, edge cases |
| Pilot | 50 real users, measured |
| A/B in production | New vs old prompt/model |
| Continuous monitoring | Drift, cost, refusals |

### 3.3 Optimization trade-off

```mermaid
quadrantChart
    title Model x effort options (illustrative)
    x-axis Low cost --> High cost
    y-axis Low quality --> High quality
    quadrant-1 Expensive & strong
    quadrant-2 Sweet spot
    quadrant-3 Cheap & weak
    quadrant-4 Avoid
    Haiku low: [0.1, 0.35]
    Haiku high: [0.2, 0.5]
    Sonnet medium: [0.4, 0.7]
    Opus medium: [0.6, 0.85]
    Fable high: [0.9, 0.92]
```

Pick the cheapest point that meets the quality bar **on your eval**, per route.

---

## D4. Governance, Safety & Risk Management (14%)

### 4.1 Risk assessment matrix

| | Low impact | High impact |
|---|---|---|
| **Reversible action** | Automate | Automate + monitoring + sampling review |
| **Irreversible action** | Automate with limits | **Human approval required** |

### 4.2 Controls by layer

```mermaid
flowchart TB
    P["Policy<br/>acceptable use, data classes, accountability"] --> T["Technical controls<br/>least privilege, approvals, sandboxes,<br/>guardrails, encryption"]
    T --> O["Operational controls<br/>monitoring, audit logs, incident response,<br/>periodic review"]
    O --> C["Compliance evidence<br/>documentation, eval results, logs for auditors"]
```

| Risk | Example control |
|---|---|
| Wrong advice to customers | Grounding in approved docs + citations + escalation |
| Data leakage | Data classification, redaction, retention settings, ZDR where eligible |
| Prompt injection via third-party content | Untrusted-content handling, no exfiltration paths, approvals |
| Untrusted MCP servers | Vetting, scoped credentials, allow-lists |
| Bias in decisions about people | Human decision-maker, fairness testing |
| Regulatory (health, finance, EU) | Region choice, documentation, human oversight, audit trail |
| Vendor/model change | Version pinning, migration process, evals |

---

## D5. Stakeholder Communication & Lifecycle Management (14%)

### 5.1 Talking to different stakeholders

| Stakeholder | Cares about | Bring |
|---|---|---|
| CEO / sponsor | ROI, risk, timeline | Business case, pilot plan |
| CFO | Cost, predictability | Cost model with ranges, budget controls |
| CISO / legal | Data, compliance, liability | Data-flow diagram, controls, vendor terms |
| Ops managers | Workload, process change | Workflow map, training plan |
| End users | Will it help / replace me? | Demos, training, feedback channel |
| Engineers | How to build/operate | Architecture, standards, platform |

### 5.2 Honest expectation setting
- AI is **probabilistic**: give measured error rates from evals, not promises.
- Show what stays with humans.
- Start with a **pilot** with clear success criteria and a go/no-go decision.

### 5.3 Business case example

| Item | Value |
|---|---|
| Tickets/month | 40,000 |
| Human cost per ticket | $4 |
| Target automated resolution | 50% |
| Claude cost per resolved ticket (est.) | $0.08 |
| Monthly saving | 20,000 × ($4 − $0.08) ≈ **$78,400** |
| Plus | Build, run, review costs; risk controls |

### 5.4 Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pilot
    Pilot --> Production: go decision
    Pilot --> Retired: no-go
    Production --> Migration: model deprecation / better model
    Migration --> Production: evals pass + canary OK
    Production --> Retired: replaced / no longer needed
    Retired --> [*]
```

Version everything: prompts, tools, models, eval sets. Re-run evals on every change.

---

## D6. Claude Models, Prompting & Context Engineering (13%)

| Topic | Architect-level point |
|---|---|
| Model portfolio | Different models per route (router + specialist) |
| Effort | Tune per route; default effort varies by model |
| Context | RAG vs long context (1M) vs memory vs subagents vs caching |
| Prompt management | Prompt library, versioning, review process, owners |
| Prompt portability | Re-tune prompts on model migration; newer models may need less prescriptive prompts |

```mermaid
flowchart TD
    K{"Knowledge size & change rate"} -->|"Small, stable"| SP["Put in cached system prompt"]
    K -->|"Large or changing often"| RAG["RAG with hybrid search"]
    K -->|"User-specific, across sessions"| MEM["Memory / user profile store"]
    K -->|"Huge exploration per task"| SUB["Subagents + just-in-time retrieval"]
```

---

## D7. Developer Productivity & Operational Enablement (7%)

### Rolling out Claude Code to a large engineering org

```mermaid
flowchart LR
    P1["Pilot team<br/>(2–3 squads)"] --> STD["Standards<br/>CLAUDE.md template,<br/>managed settings, plugins"] --> TR["Training<br/>Claude Code courses,<br/>champions"] --> SC["Scale to all teams"] --> ME["Measure<br/>cycle time, PR acceptance,<br/>revert rate, cost/engineer"]
```

| Enablement asset | Example |
|---|---|
| Platform team | Owns shared MCP servers, eval harness, observability standards |
| Templates | Starter repo with SDK setup, logging, evals |
| Policies | Managed settings: denied commands, allowed MCP servers |
| Community | Champions, internal skills marketplace |

---

## 11. Solution design template + worked example

### Template (use for every case study)
1. Problem & success metrics
2. Users & stakeholders
3. Architecture (diagram)
4. Models, prompts & context strategy
5. Integration & data flow (platform, identity, data residency)
6. Risks & controls
7. Evaluation plan & release gates
8. Rollout, enablement & lifecycle
9. Cost estimate

### Worked example: bank customer-service agent (short)

| Section | Content |
|---|---|
| Problem | 40k chats/month; goal: resolve 50% automatically, CSAT ≥ current |
| Users | Retail customers; support staff; compliance |
| Architecture | Chat UI → gateway → support agent (Sonnet, Haiku router) → tools: `get_balance` (read), `freeze_card` (needs re-auth), `create_ticket`; KB RAG with citations |
| Models | Haiku routes; Sonnet answers; Opus for complex disputes |
| Integration | Cloud the bank already uses; EU region; SSO for staff console; core banking via scoped MCP server |
| Risks & controls | No money movement tools; freeze needs customer re-auth; injection defences; full audit log; human escalation |
| Evals | 1,000 historical chats labelled by experts; red-team set; gate: accuracy ≥ 95% on policy questions |
| Rollout | Internal staff → 5% customers → 50% → 100%; training for support staff |
| Cost | Estimate per chat × volume; caching of KB/system prompt |

```mermaid
flowchart LR
    C["Customer"] --> UI["Chat UI"] --> GW["Gateway + auth"] --> R["Router (Haiku)"]
    R -->|simple| S["Support agent (Sonnet)"]
    R -->|complex| O["Dispute agent (Opus)"]
    S & O --> KB["KB RAG + citations"]
    S & O --> T1["get_balance (read)"]
    S & O --> T2["freeze_card (re-auth)"]
    S & O --> H["Escalate to human"]
    GW --> LOG["Audit log + monitoring"]
```

---

## 12. 6-week study plan

| Week | Design case (2–3 pages each, using template) | Focus |
|---|---|---|
| 1 | Bank support agent | D2, D4 |
| 2 | Hospital clinical-note summaries, EU residency | D1, D4 |
| 3 | Claude Code rollout for 2,000 engineers | D7, D5 |
| 4 | Insurance claims extraction, 1M docs/month, cost cap | D3, D6 |
| 5 | Executive pitch: business case + pilot plan for one case | D5 |
| 6 | Model migration plan for a live product; 2 timed mocks | D3, D5 |

---

## 13. Practice questions with explanations

**Q1.** EU hospital, must keep data in the EU, existing Google Cloud contract.
> **Evaluate Vertex AI in an EU region** (check feature availability) alongside Claude API data-residency options. Fits contract + residency.

**Q2.** Executives expect "100% accurate" contract review.
> **Explain measured error rates, propose human-in-the-loop, define metrics and a pilot.**

**Q3.** Support agent can issue refunds. Controls?
> **Limit enforced in code, approval above threshold, audit log, anomaly monitoring.**

**Q4.** Model retires in 6 months.
> **Inventory → migration notes → evals → fix prompts/params → canary → switch early.**

**Q5.** Internal Q&A over Drive and Slack: build or buy?
> **Start with Claude Enterprise + connectors/Projects; build only for gaps.**

**Q6. (Pick 2)** Metrics for a coding-agent rollout?
> **PR acceptance/revert rate; issue-to-merge cycle time.**

**Q7.** Third-party MCP server for CRM access.
> **Vet it; scoped credentials; restrict actions; log access.**

**Q8.** Cost forecast 3× over budget.
> **Caching + batching → trim context → lower effort → route easy docs to a cheaper model → re-evaluate.**

**Q9.** Pilot met accuracy targets but users don't adopt it.
> **Stakeholder/change-management problem**: training, workflow integration, champions, gather feedback; not a model problem.

**Q10.** Legal asks "how do we know it's still working well in 6 months?"
> **Continuous monitoring + scheduled re-evaluation + drift alerts + re-eval on every model/prompt change, with reports.**

**Q11.** HR wants AI to auto-reject job applicants.
> **High-impact decisions about people: AI may assist (summaries), humans decide; fairness testing; transparency; legal review.**

**Q12.** Two business units want different models and prompts for similar tasks.
> **Shared platform (gateway, eval harness, logging) with per-route configs, so standards stay consistent while routes differ.**

---

## 14. Cheat sheet

| Area | Remember |
|---|---|
| Lifecycle | Discover → Assess → Design → Build/Eval → Pilot → Scale → Operate |
| Platform | Contract + residency + features + identity |
| Build vs buy | Use Claude products first; custom where needed |
| Metrics | Business → product → eval → gate |
| Risk | Impact × reversibility → automation level |
| Controls | Policy · technical · operational · evidence |
| Stakeholders | Speak their language; honest error rates; pilot with go/no-go |
| Lifecycle mgmt | Version prompts/models/evals; plan migrations early |
| Context | Stable small → cached prompt; big/changing → RAG; user → memory; exploration → subagents |
| Enablement | Pilot → standards → training → scale → measure |

---

## 15. Readiness checklist
- [ ] Written 6 solution designs with the 9-part template.
- [ ] Can compare Claude API, Bedrock, Vertex AI and Foundry.
- [ ] Can run a risk assessment and choose controls.
- [ ] Can build a business case with cost estimate.
- [ ] Can plan a model migration and an org-wide Claude Code rollout.
- [ ] Have the Dec 7 guide (if booking after) and re-checked weights.
- [ ] 80%+ on two timed mocks.

🎉 Last exam. Back to [README.md](README.md).
