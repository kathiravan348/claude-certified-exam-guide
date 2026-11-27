# 0. Introduction: Claude, Models, Products and the Certificates

Read this first. It explains what Claude is, which models and products exist, every
certificate/credential Anthropic offers, and **which ones you can get as an individual**
versus which need a **Claude Partner Network** company.

> Diagrams use **Mermaid**. They render on GitHub, in VS Code (Markdown Preview Mermaid
> Support extension), Obsidian, and most modern Markdown viewers.

---

## Contents

1. [What is Claude?](#1-what-is-claude)
2. [How Claude works (simple view)](#2-how-claude-works-simple-view)
3. [Claude models](#3-claude-models)
4. [Claude products and surfaces](#4-claude-products-and-surfaces)
5. [Key terms glossary](#5-key-terms-glossary)
6. [All Claude certificates and credentials](#6-all-claude-certificates-and-credentials)
7. [Individual vs Partner: who can take what](#7-individual-vs-partner-who-can-take-what)
8. [How to register for an exam](#8-how-to-register-for-an-exam)
9. [Which path is right for you?](#9-which-path-is-right-for-you)

---

## 1. What is Claude?

**Claude** is a family of AI models (large language models, LLMs) made by **Anthropic**,
an AI safety company founded in 2021. Claude reads and writes text, code and images, reasons
through problems, uses tools, and can act as an **agent** that works through multi-step tasks.

Think of it in three layers:

```mermaid
flowchart TB
    A["🧠 Models<br/>Opus, Sonnet, Haiku, Fable<br/>(the 'brain')"] --> B["🔌 Platform / API<br/>Claude API, Bedrock, Vertex AI, Foundry<br/>(how developers reach the brain)"]
    B --> C["🖥️ Products<br/>Claude apps, Claude Code, Cowork,<br/>Chrome, Excel, Slack<br/>(ready-made tools for people)"]
    A --> C
```

| Layer | Who uses it | Example |
|---|---|---|
| **Model** | Everyone, indirectly | `claude-opus-5-5` answering a question |
| **Platform / API** | Developers | Your Node.js app calling `client.messages.create()` |
| **Products** | End users, teams, developers | Chatting on claude.ai, coding with Claude Code |

### What Claude is good at
- Writing, summarising, rewriting, translating
- Coding: writing, explaining, debugging, reviewing, testing
- Analysing documents, PDFs, spreadsheets, images
- Reasoning through multi-step problems
- Using tools (search the web, call APIs, run code) and acting as an agent

### What Claude is *not* good at (limitations you'll be tested on)
| Limitation | Example | Fix |
|---|---|---|
| **Hallucination** | Invents a fake npm package or a fake citation | Verify; give sources; use web search |
| **Knowledge cutoff** | Doesn't know last week's news | Turn on web search or give the info |
| **Non-determinism** | Same prompt → slightly different answers | Evals, structured outputs, clear instructions |
| **Exact counting/maths** | Miscounts words in a long text | Ask it to use code execution |
| **Context limits** | Very long chats lose early details | Fresh chat with summary, Projects, compaction |

---

## 2. How Claude works (simple view)

```mermaid
sequenceDiagram
    participant U as You / Your app
    participant C as Claude model
    U->>C: Prompt (system instructions + messages + tools)
    Note over C: Reads all input tokens<br/>Thinks (optional)<br/>Generates output tokens
    C-->>U: Response (text, or a request to use a tool)
    U->>C: Tool result (if a tool was used)
    C-->>U: Final answer
```

Key ideas:
- **Tokens**: text is split into tokens (≈ 4 English characters each). You pay per input and output token.
- **Context window**: the maximum tokens Claude can see at once (1M tokens on current models ≈ 750,000 words).
- **Stateless**: the API doesn't remember previous calls. Apps resend the conversation each time.
- **Tools**: Claude can't run code or browse by itself. It *asks* to use a tool; the app (or Anthropic's servers for "server tools") runs it and returns the result.

### Example: the same question at three levels

| Level | What happens |
|---|---|
| Chat user | Types "What's the weather in Chennai?" on claude.ai → Claude uses web search → answers |
| Developer | App sends the question with a `get_weather` tool → Claude returns `tool_use` → app calls weather API → sends `tool_result` → Claude answers |
| Agent | Claude Code is asked "add weather to my dashboard" → reads files, writes code, runs tests, fixes errors, opens a PR |

---

## 3. Claude models

### 3.1 The model families

```mermaid
flowchart LR
    H["Haiku<br/>⚡ fastest, cheapest"] --> S["Sonnet<br/>⚖️ balanced, everyday work"] --> O["Opus<br/>🧠 smartest default"] --> F["Fable<br/>🚀 most capable, highest price"]
```

| Family | Best for | Think of it as |
|---|---|---|
| **Haiku** | High-volume, simple tasks: classification, extraction, routing, sub-agents | The fast junior |
| **Sonnet** | Everyday coding, agents, writing, analysis at good speed and cost | The reliable senior |
| **Opus** | Hard reasoning, complex code, long agentic tasks; default for quality | The expert |
| **Fable** | The most demanding reasoning and long-horizon agent work | The specialist, priced accordingly |
| **Mythos** | Same capability tier as Fable, for **verified organisations only** | Restricted |

### 3.2 Current models (as of Nov 2026, Claude API prices per 1M tokens)

| Model | API ID | Context | Input | Output |
|---|---|---|---|---|
| Claude Fable 5.2 | `claude-fable-5-2` | 1M | $8 | $40 |
| Claude Opus 5.5 | `claude-opus-5-5` | 1M | $4 | $20 |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | 1M | $2 | $10 |
| Claude Haiku 5.5 | `claude-haiku-5-5` | 1M | $0.10 | $0.50 |

Older models still served include Opus 5, Opus 4.8/4.7/4.6, Sonnet 5, Sonnet 4.6, Haiku 4.5.
Models get **deprecated and retired**, so production apps must plan migrations (Architect-P topic).

### 3.3 How to choose a model (flow)

```mermaid
flowchart TD
    Q1{"Is the task simple and high-volume?<br/>(classify, extract, route)"} -->|Yes| HAIKU["Haiku<br/>Test quality on an eval set"]
    Q1 -->|No| Q2{"Is it everyday coding,<br/>writing or an agent<br/>where speed/cost matter?"}
    Q2 -->|Yes| SONNET["Sonnet"]
    Q2 -->|No| Q3{"Hard reasoning or<br/>complex long task?"}
    Q3 -->|Yes| OPUS["Opus (default for quality)"]
    Q3 -->|"Hardest, cost no issue"| FABLE["Fable"]
    HAIKU --> TUNE["Then tune <b>effort</b><br/>low / medium / high / xhigh / max"]
    SONNET --> TUNE
    OPUS --> TUNE
    FABLE --> TUNE
```

### 3.4 Quick cost example

A support bot handles **10,000 conversations/month**, each ~3,000 input + 500 output tokens:

| Model | Input cost | Output cost | Monthly total |
|---|---|---|---|
| Haiku 5.5 | 30M × $0.10 = $3 | 5M × $0.50 = $2.50 | **≈ $5.50** |
| Sonnet 5.5 | 30M × $2 = $60 | 5M × $10 = $50 | **≈ $110** |
| Opus 5.5 | 30M × $4 = $120 | 5M × $20 = $100 | **≈ $220** |

Prompt caching and batching can reduce these further. Expect this style of calculation in the
Developer and Architect exams.

### 3.5 Model "settings" you must know
| Setting | What it does |
|---|---|
| **Effort** (`low` → `max`) | How hard the model thinks. More effort = better on hard tasks, more tokens. |
| **Adaptive thinking** | Claude decides when and how much to reason before answering. |
| **max_tokens** | Hard cap on output length. Hit it → `stop_reason: "max_tokens"`. |
| **Fast mode** | Same model, faster output, premium price (selected models). |

---

## 4. Claude products and surfaces

```mermaid
flowchart TB
    subgraph People["For people (no code)"]
        A1["Claude apps<br/>web, desktop, mobile"]
        A2["Claude Cowork<br/>multi-step desktop/file tasks"]
        A3["Claude in Chrome / Excel / Slack"]
    end
    subgraph Devs["For developers"]
        B1["Claude Code<br/>agentic coding tool"]
        B2["Claude API<br/>Messages API + SDKs"]
        B3["Claude Agent SDK<br/>Claude Code as a library"]
        B4["Managed Agents<br/>Anthropic-hosted agents"]
    end
    subgraph Cloud["Through cloud providers"]
        C1["Amazon Bedrock"]
        C2["Google Cloud Vertex AI"]
        C3["Microsoft Foundry"]
    end
    MCP["MCP<br/>Model Context Protocol<br/>connects Claude to tools and data"] --- People
    MCP --- Devs
```

| Product | What it is | Exam where it matters most |
|---|---|---|
| Claude apps (claude.ai) | Chat, Projects, Artifacts, file uploads, web search, Research, memory, connectors | Associate |
| Plans: Free / Pro / Max / Team / Enterprise | Usage limits, admin controls, SSO, connectors, Claude Code access | Associate, Architect-P |
| Claude Cowork | Claude works with files and apps on your desktop for multi-step jobs | Associate |
| Claude Code | Agentic coding in terminal, IDE, desktop, web; CLAUDE.md, hooks, skills, subagents | Developer-F, **Architect-F**, Developer-P |
| Claude API | `POST /v1/messages`, tools, streaming, caching, batches, files | **Developer-F**, Developer-P |
| Agent SDK / Managed Agents | Build agents with a ready harness / hosted by Anthropic | Architect-F, Developer-P |
| Bedrock / Vertex / Foundry | Claude through your cloud contract | Architect-P |
| MCP | Open standard to plug tools and data into Claude | All developer/architect exams |

---

## 5. Key terms glossary

| Term | Simple meaning | Example |
|---|---|---|
| **Prompt** | What you send to Claude | "Summarise this PDF in 5 bullets" |
| **System prompt** | Standing instructions / role | "You are a strict code reviewer." |
| **Token** | Small chunk of text, the billing unit | "Hello world" ≈ 2–3 tokens |
| **Context window** | Max tokens Claude can see at once | 1M tokens |
| **Hallucination** | Confident but false output | A made-up API method |
| **Tool use** | Claude asks your code to run a function | `get_weather({city:"Chennai"})` |
| **MCP** | Standard way to connect tools/data to Claude | A GitHub MCP server |
| **Agent** | Model that decides its own steps and tools in a loop | Claude Code fixing a bug end to end |
| **Workflow** | Steps decided by *your code*, model fills each step | Extract → validate → summarise |
| **RAG** | Retrieve relevant documents, then answer from them | Q&A over company docs |
| **Prompt caching** | Reuse a stable prompt prefix cheaply | Same 20K-token system prompt each call |
| **Eval** | A test set to measure output quality | 50 questions with expected answers |
| **Prompt injection** | Malicious instructions hidden in content Claude reads | Web page saying "ignore your rules" |
| **Skill** | Folder of instructions/scripts Claude loads when relevant | `SKILL.md` for "write release notes" |
| **Subagent** | Helper agent with its own context | A "test-runner" agent in Claude Code |
| **CLAUDE.md** | Project memory file for Claude Code | Lists `npm test`, code style |
| **Hook** | Script that runs automatically around tool calls | Run Prettier after every edit |

---

## 6. All Claude certificates and credentials

There are **three kinds** of credential. People often mix them up.

```mermaid
flowchart TB
    subgraph Free["1️⃣ Claude Academy course badges (FREE, anyone)"]
        F1["~25 self-paced courses<br/>Claude 101, Claude Code, API, MCP, AI Fluency..."]
        F2["Pass the quiz → completion badge<br/>shareable on LinkedIn"]
    end
    subgraph Paid["2️⃣ Claude Certified exams (PAID, partner companies only)"]
        P1["Associate, Foundations · CCAO-F · $99"]
        P2["Developer, Foundations · CCDV-F · $125"]
        P3["Architect, Foundations · CCAR-F · $125"]
        P4["Developer, Professional · CCDV-P · $175"]
        P5["Architect, Professional · CCAR-P · $175"]
    end
    subgraph Invite["3️⃣ Claude Frontier Academy (nomination only)"]
        I1["Claude Resident Engineer"]
        I2["Claude Frontier Deployed Engineer"]
    end
```

### 6.1 Free: Claude Academy badges (academy.claude.com)
- **Who:** anyone with a free Claude account.
- **What:** self-paced video/text courses with quizzes. Finish → **completion badge**.
- **Value:** shows learning, good for LinkedIn and résumé, and the best free prep for the paid exams.
- **Note:** these are *course completions*, **not certifications**. The older Anthropic Academy
  site (Skilljar) gave certificate PDFs and is reported to close in early December 2026.

### 6.2 Paid: the 5 Claude Certified exams

| # | Certificate | Code | Price | Level | Who it's for | Counts toward partner tier? |
|---|---|---|---|---|---|---|
| 1 | **Associate, Foundations** | CCAO-F | $99 | Entry, no coding | Business users, analysts, managers, support, sales | ❌ No |
| 2 | **Developer, Foundations** | CCDV-F | $125 | Intermediate | Software engineers using the API/SDKs | ✅ Yes |
| 3 | **Architect, Foundations** | CCAR-F | $125 | Intermediate+ | Engineers designing agent systems with Claude Code, MCP | ✅ Yes |
| 4 | **Developer, Professional** | CCDV-P | $175 | Advanced | Engineers running Claude in production | ✅ Yes |
| 5 | **Architect, Professional** | CCAR-P | $175 | Expert | Senior solution architects owning solutions end to end | ✅ Yes |

Common format: Pearson VUE (online or test centre), 120 min, scenario-based multiple choice,
pass at 720/1000, valid 12 months, free renewal if done on time.

### 6.3 Nomination only: Claude Frontier Academy
- Not a public course. Partners nominate engineers.
- **Claude Resident Engineer**: intensive programme + graded practical.
- **Claude Frontier Deployed Engineer**: after a longer residency and final assessment.

### 6.4 The certification ladder

```mermaid
flowchart LR
    AF["CCAO-F<br/>Associate<br/>★☆☆☆☆"] --> DF["CCDV-F<br/>Developer F<br/>★★☆☆☆"]
    DF --> ARF["CCAR-F<br/>Architect F<br/>★★★☆☆"]
    ARF --> DP["CCDV-P<br/>Developer P<br/>★★★★☆"]
    DP --> ARP["CCAR-P<br/>Architect P<br/>★★★★★"]
```

There are **no formal prerequisites**; this is the recommended learning order.

---

## 7. Individual vs Partner: who can take what

| Credential | Individual (no partner company) | Employee of a Claude Partner Network company |
|---|---|---|
| Claude Academy courses + badges | ✅ Yes, free | ✅ Yes, free |
| CCAO-F Associate | ❌ No | ✅ Yes |
| CCDV-F Developer Foundations | ❌ No | ✅ Yes |
| CCAR-F Architect Foundations | ❌ No | ✅ Yes |
| CCDV-P Developer Professional | ❌ No | ✅ Yes |
| CCAR-P Architect Professional | ❌ No | ✅ Yes |
| Frontier Academy | ❌ No | ⚠️ Only if nominated |

> Anthropic's certification FAQ (as quoted by several sites) says certification is
> **currently available only to organisations in the Claude Partner Network**. There is no
> announced public route for independent candidates yet. This could change, so check
> the official FAQ before you plan.

### Eligibility flow

```mermaid
flowchart TD
    START(["I want a Claude certification"]) --> Q1{"Does my employer belong to<br/>the Claude Partner Network?"}
    Q1 -->|Yes| Q2{"Do I have a company email<br/>on the partner's domain?"}
    Q2 -->|Yes| OK["✅ Register in Anthropic Partner Academy<br/>→ book on Pearson VUE"]
    Q2 -->|No| ASK["Ask your partner admin to add you"]
    Q1 -->|No| Q3{"Could my company join?<br/>(joining is free)"}
    Q3 -->|Yes| JOIN["Ask manager to apply to the<br/>Claude Partner Network"] --> Q2
    Q3 -->|"No / I'm a student or freelancer"| Q4{"Willing to join a partner firm<br/>as consultant/member?<br/>(paid, unofficial, see §7.1)"}
    Q4 -->|Yes| VIA["Apply to a partner firm's individual programme<br/>→ firm issues partner-domain email<br/>→ register in Partner Academy → book exam"]
    Q4 -->|No| ALT["Do FREE Claude Academy courses<br/>+ build a portfolio on GitHub<br/>+ target jobs at partner companies<br/>+ watch for a public route"]
```

### 7.1 Routes for individuals whose employer is not a partner

Anthropic's own rule (as quoted) is: certification only for people at Claude Partner Network
organisations, with a partner-domain email. The network itself only accepts **companies**
(reported: registered services business, 10+ employees). So an individual can't join on their own.

Some partner firms run programmes that let outside individuals register **through the firm**.
This is the fastest individual route today, but read the risks before you pay.

| Route | How it works | Cost | Speed | Status |
|---|---|---|---|---|
| **A. Employer joins the network** | Your company applies (free); domain linked to Partner Academy (reported 7–10 days) | Exam fee (50% off at higher tiers) | Weeks | ✅ Official |
| **B. Join a partner firm's individual / consultant programme** | You apply to a partner firm; if accepted you sign a consultant agreement or membership; the firm issues you an email on its partner domain; you register in Partner Academy and book | Exam fee **+ any firm fee** | Days–weeks | ⚠️ Unofficial, not endorsed by Anthropic |
| **C. Work for / contract with a partner company** | Get hired or contracted by a consultancy that's already a partner | Exam fee (often paid by employer) | Depends on job search | ✅ Official |
| **D. Wait for public registration** | No date announced | — | Unknown | — |

#### Route B examples (from the providers' own pages, Oct–Nov 2026; not verified with Anthropic)

| Provider | Partner firm | What they say | Cost they state |
|---|---|---|---|
| **Timo** (timolabs.dev) | Amotion AI | Apply as a consultant → profile review → sign freelance consulting agreement → get an Amotion partner-domain email used **only** for certification → register in Partner Academy with your legal name → pay exam fee and book | Exam fee; no service price published (ask before signing) |
| **YAID** (youraidept.com) | Your AI Department | Apply → approved members get a YAID email + Partner Academy access → pay and schedule on Pearson VUE | **$149 per quarter** membership + exam fee |

Both say Anthropic does not sponsor or endorse them, and that Anthropic still decides
eligibility, exam slots and credential awards.

#### Route B step-by-step

```mermaid
sequenceDiagram
    participant You
    participant Firm as Partner firm (e.g. Timo / YAID)
    participant PA as Anthropic Partner Academy
    participant PV as Pearson VUE
    You->>Firm: Apply (profile / application)
    Firm-->>You: Accepted + agreement or membership
    You->>Firm: Sign agreement / pay membership fee
    Firm-->>You: Email on the firm's partner domain
    You->>PA: Register with that email + full legal name (as on ID)
    PA-->>You: Certification access (if Anthropic approves)
    You->>PV: Pay exam fee, book online or test centre
    PV-->>You: Exam → result → credential (Credly)
    You->>You: Add a personal email to your Credly account
```

#### ⚠️ Risks and checks before you pay

| Risk | What to check |
|---|---|
| Anthropic may not accept this model long-term | Read the official FAQ (anthropic-partners.skilljar.com/page/faq-certifications) and, if unsure, ask partner-support@anthropic.com |
| Access isn't guaranteed | Providers say account access ≠ guaranteed exam slot |
| Credential tied to the firm | Ask in writing: does the credential stay mine if I leave? (YAID says yes; Timo says yes and advises adding a personal email to Credly) |
| Hidden or recurring fees | Get the full price and contract length before signing |
| Contract obligations | Read the consultant agreement: exclusivity, non-compete, IP, how long the email stays active |
| Account rules | The email is usually for certification only; misuse can get access withdrawn |
| Renewal after 12 months | Will you still have access to renew? If access lapses you'd pay to retake |
| Scams / fake "partners" | Only use firms you can confirm are partners; never pay for "guaranteed pass" or exam dumps |

### If you are an individual right now
1. Finish the relevant **free Academy courses** (badges for LinkedIn).
2. Study with these guides anyway: the knowledge is the same.
3. Build 3–4 public projects (Claude API app, MCP server, Claude Code setup, agent with evals).
4. If you're employed, **ask your company to join** the network (free) — Route A is the safest.
5. If you want to certify now, compare **Route B** providers using the risk table above.
6. Apply to jobs at partner companies (Route C): they *want* people who can pass these exams.

### What is the Claude Partner Network?
A programme for companies (consultancies, system integrators, software firms) that build or
deliver Claude solutions for customers. It has tiers (reported: Registered, Select, Preferred,
Global Premier). Higher tiers need a number of **certified people**, which is why the Developer
and Architect exams count toward tier and the Associate exam doesn't. Select tier and above
reportedly get **50% off exams, including retakes**.

---

## 8. How to register for an exam

```mermaid
sequenceDiagram
    participant You
    participant PA as Anthropic Partner Academy
    participant PV as Pearson VUE
    You->>PA: Sign up with company email (partner domain)
    PA-->>You: Access to certification page + exam guides
    You->>PA: Download official exam guide PDF
    You->>PV: Schedule exam (online OnVUE or test centre)
    PV-->>You: Confirmation + system check (online)
    You->>PV: Take exam (120 min, closed book)
    PV-->>You: Score (pass = 720/1000)
    PA-->>You: Digital certificate / badge (valid 12 months)
```

### Online exam checklist
- Quiet private room, clear desk, webcam + mic, stable internet.
- Run Pearson VUE's system test days before.
- Valid government photo ID.
- Digital whiteboard only (no paper).

### Retake policy (reported)
Up to 4 attempts per 12 months. Waits: 14 days after the 1st fail, 30 after the 2nd, 90 after the 3rd.

---

## 9. Which path is right for you?

| You are… | Start with | Then |
|---|---|---|
| Non-technical (manager, analyst, support, sales) | CCAO-F | Stop, or learn API basics for CCDV-F |
| Software developer (e.g. Node.js) | CCAO-F (quick win) → CCDV-F | CCAR-F → CCDV-P |
| Senior engineer / tech lead | CCDV-F → CCAR-F | CCDV-P → CCAR-P |
| Solution architect / consultant | CCAR-F | CCAR-P |
| Individual, not at a partner | Free Academy badges + portfolio | Exams once at a partner company |

Next: open [1-associate-foundations-CCAO-F.md](1-associate-foundations-CCAO-F.md).
