# AI operations for a real estate brokerage — a case study

How I turned the day-to-day operations of a small real estate brokerage into systems: leads, listings, documents
and requests. Written by **Muhammad Shahab Khan** · [LinkedIn](https://www.linkedin.com/in/shahabkhansk)

> The systems below run for a client, so there is no client data, no code and no screenshots here — only how they
> work and why they're built this way. I'm happy to walk through any of them on a call.

## 1 · The business

A real estate brokerage in Tulum, Mexico — sales, rentals and property management. I've run its operations
remotely from Pakistan for three years. It covers 12 business functions — listings, leads, contracts, property
management, marketing and more — with 50+ listings on a bilingual website, the MLS and social channels.

The goal was simple: **nothing gets lost, nothing is typed twice, and a person approves anything a client sees.**

## 2 · The lead pipeline

**The problem.** An audit found that inbound enquiries from the property portals had been going to an external inbox
for 13 months. Nobody was answering them.

**The build.** Every lead now comes in through a webhook, lands in one database and is followed up on a schedule.

```mermaid
flowchart LR
    A[Property portals] --> W[n8n webhook]
    B[Website form] --> W
    W --> S[(Supabase)]
    S --> H[HubSpot]
    H --> R{Route to the right agent}
    R --> F[Follow-ups: day 3 to day 30]
    W -. failed run .-> M[Retry + alert]
```

**What's monitored.** Every run is logged. A failed run retries, and if it still fails I get an alert — so a lead
can't silently disappear again.

## 3 · The AI operations layer

**The problem.** One broker, 12 business functions, and every request has to reach the right place.

**The build.** An orchestration agent on the Claude and OpenAI APIs reads each of the broker's requests, turns it
into a task and routes it to the workflow that owns it.

```mermaid
flowchart LR
    Q[The broker's request] --> O[Orchestration agent<br/>Claude / OpenAI APIs]
    O --> T[Task]
    T --> WF[The workflow that owns it<br/>one of 12 functions]
    WF --> C{Goes to a client?}
    C -- yes --> HA[Human approval] --> OUT[Sent]
    C -- no --> DONE[Done]
    WF --> L[(Audit log)]
```

**Why it's safe to trust.** The hard part wasn't the AI — it was making it safe: change control on every workflow,
an audit log of every run, and human approval on anything that goes to a client.

## 4 · The enquiry and qualification agent

**The problem.** Buyers and renters ask the same questions at any hour, and every lead needs qualifying before an
agent's time goes into it.

**The build.** A 24/7 assistant on the website and its enquiry form. It answers from the listing database and the
brokerage's policies (RAG), qualifies each lead on budget, dates and area, books viewings and hands the agent a
summary.

```mermaid
flowchart LR
    Q[Buyer or renter question] --> R[Retrieve from listings + policies]
    R --> A{Answer backed by a source?}
    A -- yes --> ANS[Answer + qualify:<br/>budget, dates, area]
    ANS --> V[Book a viewing]
    V --> S[Summary to the agent]
    A -- no --> E[Escalate to a person]
```

**How it was tested.** On real past enquiries before going live. If it can't back an answer with a source, it hands
the question to a person instead of guessing.

## 5 · Listings as one source of truth

**The problem.** The same listing lived in several places, and prices drifted apart between them.

**The build.** One record per listing drives everything. A new listing, a price change or a just-sold announcement is
entered once and published to a 230+ page bilingual Astro website, the MLS, Instagram, Facebook and WhatsApp Catalog.

```mermaid
flowchart LR
    L[(One record per listing)] --> WEB[Website<br/>230+ pages]
    L --> MLS[MLS]
    L --> IG[Instagram]
    L --> FB[Facebook]
    L --> WA[WhatsApp Catalog]
```

**The result.** No more pricing differences between channels.

## 6 · Running the rest of the operations

Client onboarding and document collection, property work orders with vendor alerts, owner statements, HOA notices,
and contracts and invoices across 10 templates — all automated in n8n and Make, with monitoring, retries and an
alert on any failed run. On top of it sits a control center built with Claude Code and MCP: a lead agent plans each
request and hands it to specialist agents connected to the CRM, Sheets and calendar, with an approvals queue, a live
view of every run, cost tracking and a weekly self-audit.

## 7 · How I keep it safe

- **Start with the people who do the work** — write down what actually happens, not what's supposed to happen.
- **Test on real past data first**, then with the team, before anything goes live.
- **Every workflow is monitored and logged**; failures retry and alert.
- **A person approves anything that reaches a client.**
- **Every change is recorded**, so it's always clear what changed and why.

---

**Tools:** Claude · OpenAI APIs · n8n · Make · Supabase · HubSpot · Astro · Claude Code · MCP · RAG · webhooks
