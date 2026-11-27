# Claude Certified Exams: Prep Roadmap (all 5, easiest → hardest)

Goal: pass all five **Claude Certified** exams, one at a time, in order of difficulty.
Each exam has its own guide with domain weights, what to study, hands-on practice,
practice questions with answers, and a readiness checklist.

> Exam details are from third-party prep sites and blogs that cite Anthropic's exam guides
> (checked 2026-11-27). **Download the official exam guide PDF for each exam from the
> Anthropic Partner Academy / Pearson VUE page before you book**, and use it as the final word.

**Start here → [0-introduction.md](0-introduction.md)**: what Claude is, the models, the
products, a glossary, the full list of certificates, and **which ones individuals can take
vs which need a Claude Partner Network company**.

| Credential | Individual | Partner-company employee |
|---|---|---|
| Free Claude Academy course badges | ✅ | ✅ |
| All 5 Claude Certified exams | ⚠️ No official route; unofficial paid route via a partner firm's individual programme ([§7.1](0-introduction.md#71-routes-for-individuals-whose-employer-is-not-a-partner)) | ✅ |
| Frontier Academy | ❌ | Nomination only |

Each exam guide contains: what the certificate is for · exam format · domain-weight pie chart ·
every domain explained with tables, examples and **flow diagrams** · hands-on practice ·
week-by-week plan · practice questions **with explanations** · cheat sheet · readiness checklist.
Diagrams are Mermaid (render on GitHub, VS Code with a Mermaid preview extension, Obsidian).

---

## 1. The order

| # | Exam | Code | Price | Difficulty | Prep time* | Guide |
|---|---|---|---|---|---|---|
| 1 | Claude Certified **Associate**, Foundations | CCAO-F | $99 | ★☆☆☆☆ No coding | 2–3 weeks | [1-associate-foundations-CCAO-F.md](1-associate-foundations-CCAO-F.md) |
| 2 | Claude Certified **Developer**, Foundations | CCDV-F | $125 | ★★☆☆☆ API + Node.js | 4–5 weeks | [2-developer-foundations-CCDV-F.md](2-developer-foundations-CCDV-F.md) |
| 3 | Claude Certified **Architect**, Foundations | CCAR-F | $125 | ★★★☆☆ Agent design + Claude Code | 4–5 weeks | [3-architect-foundations-CCAR-F.md](3-architect-foundations-CCAR-F.md) |
| 4 | Claude Certified **Developer**, Professional | CCDV-P | $175 | ★★★★☆ Production agents | 5–6 weeks | [4-developer-professional-CCDV-P.md](4-developer-professional-CCDV-P.md) |
| 5 | Claude Certified **Architect**, Professional | CCAR-P | $175 | ★★★★★ End-to-end solution ownership | 6 weeks | [5-architect-professional-CCAR-P.md](5-architect-professional-CCAR-P.md) |

\* At ~1.5–2 h/day. **Total: about 5–6 months** for all five. Total cost at full price: **$699**
(partner companies at Select tier or above get 50% off, retakes included).

**Why this order:** each exam builds on the one before. Associate = using Claude well →
Developer-F = calling the API → Architect-F = designing agent systems → Developer-P =
running them in production → Architect-P = owning the whole solution, including business,
risk and stakeholders.

---

## 2. Rules that apply to all 5 exams (reported)

| Item | Detail |
|---|---|
| Who can take them | Employees of companies in the **Claude Partner Network**. Register in the Anthropic Partner Academy with a **company email** (personal emails rejected). Age 18+. Joining the network is free for companies. |
| Prerequisites | None. You can take them in any order. |
| Delivery | Pearson VUE: online (OnVUE, webcam proctoring) or test centre. English or Japanese. |
| Length | 120 minutes. Plan ~135 min seat time. |
| Questions | 60–70 multiple-choice and multiple-response, mostly **scenario-based**. ~10 unscored. |
| Book | Closed book. Online candidates get a digital whiteboard. |
| Pass mark | Scaled **720 / 1000**. |
| Validity | 12 months. On-time renewal is a free, unproctored assessment; if it lapses you pay and retake. |
| Retakes | Max 4 attempts in 12 months. Waits: 14 days, then 30, then 90. |
| **Dec 7, 2026 update** | New guides for **CCAO-F, CCDV-F, CCAR-P**. Check which version applies to your booking date. |

> ⚠️ If your company is not a Claude Partner Network member, ask your manager about joining
> (free) before you start studying. Without that you can't book.

---

## 3. How to prepare for each exam (same loop every time)

1. **Get the official exam guide PDF.** Compare its domains with the table in my guide and update.
2. **Diagnostic (Day 1):** answer the practice questions in the guide cold. Note weak domains.
3. **Study by weight:** spend time in proportion to the domain %. Big domains first.
4. **Hands-on every day:** these exams are scenario-based, and you only answer scenarios
   well if you've built the thing.
5. **Write your own questions:** for each domain, write 5 "what should you do if…" questions.
6. **Final week:** timed mock (60 questions / 120 min), review every wrong answer, re-read weak domains.
7. **Book when you score 80%+** on mocks twice in a row (gives margin over the 720 pass mark).

### Exam-day tips for scenario questions
- Read the **last line first** (what is being asked), then the scenario.
- Look for the constraint words: *cheapest, lowest latency, most secure, least effort, production*.
- Anthropic's preferred answer is usually the **simplest thing that works**: single call before
  workflow, workflow before agent, prompt fix before fine-grained engineering, measure (evals) before changing.
- Eliminate answers that remove human oversight, hard-code secrets, or skip evaluation.
- Multiple-response: the question tells you how many to pick. Each option is true/false on its own.

---

## 4. Progress tracker

| Exam | Guide read | Diagnostic score | Hands-on done | Mock 1 | Mock 2 | Booked | Passed | Expires |
|---|---|---|---|---|---|---|---|---|
| CCAO-F | ☐ | | ☐ | | | ☐ | ☐ | |
| CCDV-F | ☐ | | ☐ | | | ☐ | ☐ | |
| CCAR-F | ☐ | | ☐ | | | ☐ | ☐ | |
| CCDV-P | ☐ | | ☐ | | | ☐ | ☐ | |
| CCAR-P | ☐ | | ☐ | | | ☐ | ☐ | |

---

## 5. Free study material

The free Claude Academy courses (academy.claude.com) cover most exam topics.
Also read the official docs at **docs.claude.com / platform.claude.com/docs** and
**code.claude.com/docs** (Claude Code), and **modelcontextprotocol.io** (MCP).
