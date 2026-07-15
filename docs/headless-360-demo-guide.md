# Headless 360 POC — Demo & Implementation Guide

**Project:** Multi-Org Customer 360 via Agentforce Agent API  
**Document purpose:** Detailed walkthrough for demos, handoffs, and technical reviews  
**Last updated:** July 2026

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Phase 1 — Solution Architecture](#2-phase-1--solution-architecture)
3. [Phase 2 — Data Cloud & Unified Customer Profile](#3-phase-2--data-cloud--unified-customer-profile)
4. [Phase 3 — Org A: Data Layer (Apex + Flow)](#4-phase-3--org-a-data-layer-apex--flow)
5. [Phase 4 — Org A: Employee Agent](#5-phase-4--org-a-employee-agent)
6. [Phase 5 — Org A: Data Library & Knowledge Grounding](#6-phase-5--org-a-data-library--knowledge-grounding)
7. [Phase 6 — Org A: Agent Testing](#7-phase-6--org-a-agent-testing)
8. [Phase 7 — Org A: External Client App & Agent API](#8-phase-7--org-a-external-client-app--agent-api)
9. [Phase 8 — Org B: Headless Caller Package](#9-phase-8--org-b-headless-caller-package)
10. [Phase 9 — Org B: Quick Action (One-Shot 360)](#10-phase-9--org-b-quick-action-one-shot-360)
11. [Phase 10 — Org B: Agent Chat Box LWC (Interactive Chat)](#11-phase-10--org-b-agent-chat-box-lwc-interactive-chat)
12. [Phase 11 — Demo Script & Scenarios](#12-phase-11--demo-script--scenarios)
13. [Phase 12 — Troubleshooting & Lessons Learned](#13-phase-12--troubleshooting--lessons-learned)
14. [Appendix A — Key Metadata & File Paths](#appendix-a--key-metadata--file-paths)
15. [Appendix B — CLI Commands Reference](#appendix-b--cli-commands-reference)
16. [Appendix C — Screenshot Checklist](#appendix-c--screenshot-checklist)

---

## 1. Executive Summary

### Business problem

Sales users in a **Child CRM org (Org B)** need a unified view of a customer across:

- **Support activity** (cases, accounts, contacts) in the **Master org (Org A)**
- **Sales activity** (opportunities, tasks) in **Org B**
- **Policy and playbook guidance** from a curated knowledge base

Org B does **not** run Agentforce natively. Instead, it invokes the same intelligence layer in Org A **headlessly** via the **Agent API**.

### What we built

| Capability | Where | How the user accesses it |
|------------|-------|--------------------------|
| Native Agentforce chat | Org A (`myAIOrgg`) | Agentforce Builder / Employee Agent UI |
| One-shot 360 summary | Org B (`architectOrg`) | Account → **Get Customer 360 Insights** Quick Action |
| Interactive multi-turn chat | Org B (`architectOrg`) | **Agent Chat Box** LWC on App/Home/Record page |

### Org roles

| Org | CLI alias | Role |
|-----|-----------|------|
| **Org A (Master)** | `myAIOrgg` | Data Cloud, Agentforce, Employee Agent, ECA, data layer |
| **Org B (Child CRM)** | `architectOrg` | Sales CRM; headless caller via Agent API |

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: High-level architecture diagram (two orgs, Data Cloud, Agent API)*  
> *Suggested capture: Draw.io / Lucidchart export or whiteboard photo*

---

## 2. Phase 1 — Solution Architecture

### 2.1 Design principles

1. **Intelligence stays in Org A** — Agentforce, Data Cloud queries, and RAG live in the master org.
2. **Org B is a thin caller** — Apex HTTP client + UI; no agent logic duplicated in Org B.
3. **Same agent, multiple surfaces** — `Customer_360_Emp_Assistant` serves native chat, Quick Action, and LWC chat.
4. **Data Cloud is the source of truth** for structured CRM facts; the LLM never invents case numbers, amounts, or dates.

### 2.2 Architecture diagram

```mermaid
flowchart TB
    subgraph OrgB["Org B — architectOrg (Child CRM)"]
        QA[Quick Action: Get 360 Insights]
        LWC[Agent Chat Box LWC]
        Flow[Customer_360_Headless_Insights Flow]
        Invocable[Customer360InsightsInvocable]
        ChatCtrl[AgentChatController]
        Filter[AgentChatResponseFilter]
        Client[Customer360HeadlessClient]
        Config[Customer360HeadlessConfig__c]
    end

    subgraph OrgA["Org A — myAIOrgg (Master)"]
        ECA[External Client App]
        AgentAPI[Agent API]
        Agent[Customer 360 Emp Assistant]
        AgentFlow[Get_Customer_360_Context Flow]
        Apex[Customer360ContextService]
        DC[Data Cloud DMOs]
        Library[Customer360 Data Library]
    end

    QA --> Flow --> Invocable --> Client
    LWC --> ChatCtrl --> Filter --> Client
    Client --> Config
    Client -->|OAuth Client Credentials| ECA
    Client -->|Create Session / Send Message| AgentAPI
    AgentAPI --> Agent
    Agent --> AgentFlow --> Apex --> DC
    Agent --> Library
```

### 2.3 Request lifecycle (Quick Action)

| Step | Component | Action |
|------|-----------|--------|
| 1 | User | Opens Account in Org B, clicks **Get Customer 360 Insights** |
| 2 | Screen Flow | Loads `Account.Name`, `Account.AccountNumber` |
| 3 | Invocable Apex | Calls `Customer360HeadlessClient.getInsights()` |
| 4 | Headless Client | Mints OAuth token against Org A My Domain |
| 5 | Headless Client | Creates Agent API session |
| 6 | Headless Client | Sends sync message with account context |
| 7 | Org A Agent | Routes to Customer360Insights subagent |
| 8 | Agent action | Calls `Get_Customer_360_Context` Flow |
| 9 | Apex | Queries Data Cloud DMOs via `ConnectApi.CdpQuery` |
| 10 | Agent | Optionally calls Knowledge action for playbook guidance |
| 11 | Agent | Returns formatted markdown (5 sections) |
| 12 | Headless Client | Parses response, ends session |
| 13 | Screen Flow | Displays markdown on result screen |

### 2.4 Request lifecycle (Agent Chat Box — multi-turn)

| Step | Difference from Quick Action |
|------|---------------------------|
| Session | **Persisted** across messages (not deleted after each turn) |
| Message text | **Raw user input** (not templated "Summarize X.") |
| Sequence ID | Incremented each turn (`1`, `2`, `3`, …) |
| Section filtering | `AgentChatResponseFilter` strips unwanted sections on follow-ups |
| End session | User clicks **New chat** or closes component |

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: End-to-end sequence diagram (User → Org B → Agent API → Org A → Data Cloud)*

---

## 3. Phase 2 — Data Cloud & Unified Customer Profile

### 3.1 Purpose

Data Cloud ingests CRM data from **both orgs** and maps it to **Data Model Objects (DMOs)**. The agent does not query Org A or Org B CRM directly — it queries **unified DMOs** in Org A.

### 3.2 Key DMOs used

| DMO | Purpose | Example fields |
|-----|---------|----------------|
| `ssot__Account__dlm` | Account profile | `ssot__Name__c`, `ssot__Number__c`, `ssot__Description__c` |
| `ssot__Case__dlm` | Open support cases | `ssot__CaseNumber__c`, `ssot__Subject__c`, `ssot__CaseStatusId__c` |
| `ssot__Opportunity__dlm` | Pipeline opportunities | `ssot__Name__c`, `ssot__OpportunityStageId__c`, `ssot__CloseDate__c` |
| `ssot__Task__dlm` | Pending tasks | `ssot__SubjectText__c`, `ssot__RelatedToItemAccountId__c` |
| `ssot__ContactPointEmail__dlm` | Email → account resolution | `ssot__EmailAddress__c`, `ssot__PartyId__c` |

### 3.3 Unified profile concept (demo talking point)

The same customer may exist as **separate Account records** in Org A and Org B with **different Salesforce Ids** and sometimes **different Account Numbers**. Data Cloud **identity resolution** links them into one logical customer profile for 360 queries.

**Demo example:** Account **Denise Acc** exists in both `myAIOrgg` and `architectOrg`. Data Cloud returns opportunities from the child org stream while cases may live under the master account id.

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Data Cloud — Account DMO record for Denise Acc / Horizon Healthcare*  
> *Location: Org A → Data Cloud → Data Explorer*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Data Cloud — Identity resolution / unified profile (if configured in your org)*

### 3.4 Sample POC accounts

| Account name | Account number | Typical demo use |
|--------------|----------------|------------------|
| Acme Manufacturing | ACC-001 | Full 360 with cases, opps, tasks |
| Horizon Healthcare | ACC-002 | Partial name search ("Horizon") |
| Denise Acc | (varies by org) | Cross-org unified profile demo |

---

## 4. Phase 3 — Org A: Data Layer (Apex + Flow)

### 4.1 Components

| Component | Path | Type |
|-----------|------|------|
| `Customer360ContextService` | `force-app/main/default/classes/Customer360ContextService.cls` | Invocable Apex |
| `Get_Customer_360_Context` | `force-app/main/default/flows/Get_Customer_360_Context.flow-meta.xml` | Autolaunched Flow |
| GenAiFunction | `force-app/main/default/genAiFunctions/Get_Customer_360_Context/` | Agent action binding |

### 4.2 Inputs and outputs

**Inputs:**

| Parameter | Description |
|-----------|-------------|
| `accountName` | Fuzzy match via `LIKE '%name%'` |
| `accountNumber` | Exact match on `ssot__Number__c` (preferred when provided) |
| `contactEmail` | Resolve account via ContactPointEmail → AccountContact |
| `dataSections` | Optional filter: `overview`, `cases`, `opportunities`, `tasks`, or `all` |

**Outputs:**

| Parameter | Description |
|-----------|-------------|
| `customer360Payload` | Pre-formatted markdown sections with CRM facts |
| `accountFound` | Boolean |
| `recordCountSummary` | e.g. `accounts=1;cases=2;opportunities=1;activities=0;sections=overview,cases,...` |

### 4.3 Account lookup logic (low level)

```
1. If accountNumber provided → exact query on ssot__Number__c
   └─ If no match → fall back to contactEmail, then accountName

2. If contactEmail provided → email → party → account

3. If accountName provided →
   a. Normalize (trim, strip trailing punctuation like ".")
   b. Exact name match on ssot__Name__c
   c. Fuzzy LIKE '%name%' (LIMIT 1)
```

**Why normalization matters:** Headless prompts previously caused the agent to pass `"Denise Acc."` (with period), which failed fuzzy match against `"Denise Acc"` in Data Cloud.

### 4.4 Related record queries

| Object | Filter logic | Cross-org fallback |
|--------|--------------|-------------------|
| Cases | Open only (`IsClosed != true`), by account id | — |
| Opportunities | Exclude Closed Won/Lost; by `ssot__CustomerAccountId__c` | Child account id via opportunity name prefix |
| Tasks | By `ssot__RelatedToItemAccountId__c` | Same child account fallback |

### 4.5 Payload format (example)

```markdown
## Customer Overview
Account Name: Denise Acc
Account Number: N/A
Description: ...

## Open Support Cases
No open cases found in Data Cloud.

## Active Opportunities
- Denise Opp | Stage: Prospecting | Close Date: 2026-07-29

## Pending Tasks
No pending tasks found in Data Cloud.
```

### 4.6 Implementation steps (Phase 3)

| Step | Action | Verification |
|------|--------|--------------|
| 3.1 | Deploy `Customer360ContextService.cls` to Org A | Class visible in Setup → Apex Classes |
| 3.2 | Deploy `Get_Customer_360_Context` Flow | Flow active in Setup → Flows |
| 3.3 | Run regression script | `sf apex run -o myAIOrgg -f scripts/test-customer360-context-real.apex` |
| 3.4 | Confirm ACC-001 / ACC-002 return expected counts | Debug log shows `accounts=1;cases=...` |

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Flow Builder — Get_Customer_360_Context (Apex action call)*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Debug log / Apex test output showing recordCountSummary*

---

## 5. Phase 4 — Org A: Employee Agent

### 5.1 Agent identity

| Property | Value |
|----------|-------|
| API name | `Customer_360_Emp_Assistant` |
| Label | Customer 360 Emp Assistant |
| Type | `AgentforceEmployeeAgent` |
| BotDefinition Id | `0XxgK000001oLa9SAE` |
| Script bundle | `force-app/main/default/aiAuthoringBundles/Customer_360_Emp_Assistant/` |

### 5.2 Agent structure (Agent Script DSL)

```
start_agent agent_router
  └─ subagent customer360insights (Customer360Insights)
       ├─ action: get_customer_360_context → Flow Get_Customer_360_Context
       └─ action: answer_with_knowledge → Data Library RAG
```

### 5.3 Actions

| Action | Target | Purpose |
|--------|--------|---------|
| `get_customer_360_context` | `flow://Get_Customer_360_Context` | Structured CRM from Data Cloud |
| `answer_with_knowledge` | `standardInvocableAction://streamKnowledgeSearch` | Playbooks, escalation policies |

**Critical setting:** Flow outputs use `filter_from_agent: False` so the planner/LLM receives the **full** `customer360Payload`.

### 5.4 Response format rules

**Full 360 request** (e.g. "insights for Horizon"):

1. Customer Overview  
2. Open Support Cases  
3. Active Opportunities  
4. Pending Tasks  
5. Recommended Next Action  

**Partial request** (e.g. "only tasks", "show cases"):

- Return **only** the requested section(s)
- Pass `dataSections=tasks` (or `cases`, `opportunities`) to the Flow action

### 5.5 Implementation steps (Phase 4)

| Step | Action | Verification |
|------|--------|--------------|
| 4.1 | Author agent script in `Customer_360_Emp_Assistant.agent` | Validate bundle in Builder |
| 4.2 | Publish authoring bundle | `sf agent publish authoring-bundle --api-name Customer_360_Emp_Assistant -o myAIOrgg` |
| 4.3 | Activate agent version (v3) in Builder | No `404 No valid version available` on API |
| 4.4 | Test in native Agentforce UI | Partial name + follow-up section requests work |

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Agentforce Builder — Customer 360 Emp Assistant overview*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Agent script — Customer360Insights subagent with two actions*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Native agent chat — full 360 response for Horizon Healthcare*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Native agent chat — follow-up "only tasks" showing filtered response*

---

## 6. Phase 5 — Org A: Data Library & Knowledge Grounding

### 6.1 Purpose

The **Recommended Next Action** section combines:

- **CRM evidence** from `customer360Payload`
- **Playbook/policy guidance** from the Customer360 Data Library via RAG

### 6.2 Sample documents (repo)

| File | Content |
|------|---------|
| `sample-data/data-library/01-customer-360-escalation-policy.txt` | Escalation rules |
| `sample-data/data-library/02-manufacturing-cross-sell-playbook.txt` | Manufacturing upsell |
| `sample-data/data-library/03-healthcare-expansion-guidance.txt` | Healthcare expansion |
| `sample-data/data-library/04-financial-services-compliance-upsell.txt` | Financial compliance |
| `sample-data/data-library/05-headless-360-response-format.txt` | Required response structure |

### 6.3 RAG configuration

| Setting | Value |
|---------|-------|
| `rag_feature_config_id` | `ARFPC_1JDgK000007q8BFWAY` |
| Knowledge action source | `EmployeeCopilot__AnswerQuestionsWithKnowledge` |

### 6.4 Implementation steps (Phase 5)

| Step | Action | Verification |
|------|--------|--------------|
| 5.1 | Create/configure Data Library in Org A | Library visible in Agentforce setup |
| 5.2 | Upload sample playbook files | Documents indexed |
| 5.3 | Bind library to agent `answer_with_knowledge` action | Agent test includes playbook recommendation |
| 5.4 | Ask agent about escalation policy | Response cites library content |

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Data Library — Customer360 documents list*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Agent response showing Recommended Next Action with playbook guidance*

---

## 7. Phase 6 — Org A: Agent Testing

### 7.1 Test definition

| Item | Path |
|------|------|
| Test spec (YAML) | `specs/Customer_360_Emp_Assistant-testSpec.yaml` |
| Evaluation definition | `force-app/main/default/aiEvaluationDefinitions/Customer_360_Emp_Assistant_Test.aiEvaluationDefinition-meta.xml` |

### 7.2 Test cases (4)

| Case | Utterance theme | Validates |
|------|-----------------|-----------|
| 1 | Acme Manufacturing ACC-001 | Full 360 CRM sections |
| 2 | Escalation policy question | Data Library / knowledge |
| 3 | Horizon Healthcare ACC-002 | CRM summary |
| 4 | Manufacturing + CRM combined | Playbook + CRM recommendation |

### 7.3 Run tests

```powershell
sf agent test run --api-name Customer_360_Emp_Assistant_Test -o myAIOrgg --wait 15
```

Alternative: **Agentforce Builder → Testing tab → Customer_360_Emp_Assistant_Test**

### 7.4 Implementation steps (Phase 6)

| Step | Action | Verification |
|------|--------|--------------|
| 6.1 | Deploy test spec and evaluation definition | Test suite visible in Builder |
| 6.2 | Assign Agent User (if required) | See Phase 7 prerequisites |
| 6.3 | Run 4-case test suite | All cases pass |
| 6.4 | Run data-layer regression | ACC-001/ACC-002 counts correct |

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Agentforce Builder — Testing tab with 4 test cases and pass results*

---

## 8. Phase 7 — Org A: External Client App & Agent API

### 8.1 Why ECA is required

Org B cannot call the Agent API with a user's session cookie. It uses **OAuth 2.0 Client Credentials** against an **External Client App (ECA)** in Org A to obtain a bearer token.

### 8.2 ECA configuration checklist

Create in **Org A → Setup → External Client Apps → New External Client App**

**OAuth settings:**

| Setting | Value |
|---------|-------|
| Enable OAuth | Yes |
| Scopes | `api`, `refresh_token`, `chatbot_api`, `sfap_api` |
| Enable Client Credentials Flow | Yes |
| Issue JWT-based access tokens for named users | Yes |

**Policy tab:**

| Setting | Value |
|---------|-------|
| Enable Client Credentials Flow | Checked |
| Run As | API-only user with Agentforce + Data Cloud access |

Full checklist: [`scripts/create-eca-checklist.md`](../scripts/create-eca-checklist.md)

### 8.3 Agent API endpoints

| Step | Method | URL |
|------|--------|-----|
| 1. Token | POST | `{My Domain}/services/oauth2/token` |
| 2. Create session | POST | `https://api.salesforce.com/einstein/ai-agent/v1/agents/{AGENT_ID}/sessions` |
| 3. Send message (sync) | POST | `https://api.salesforce.com/einstein/ai-agent/v1/sessions/{sessionId}/messages` |
| 4. End session | DELETE | `https://api.salesforce.com/einstein/ai-agent/v1/sessions/{sessionId}` |

### 8.4 Session create body

```json
{
  "externalSessionKey": "<random-unique-string>",
  "instanceConfig": {
    "endpoint": "https://myagentenabledorg-dev-ed.develop.my.salesforce.com"
  },
  "streamingCapabilities": {
    "chunkTypes": ["Text"]
  },
  "bypassUser": false
}
```

### 8.5 `bypassUser` guidance

| Value | Runs as | When to use |
|-------|---------|-------------|
| `false` | ECA Run As user | POC default; Employee agent without Agent User UI |
| `true` | Agent User (BotUserId) | Production when Agent User is assigned in Builder |

### 8.6 Prerequisites

1. **Activate agent version v3** in Builder (inactive versions → `404 No valid version available`)
2. **Assign Agent User** (optional for `bypassUser: true`) — see [`scripts/setup-agent-user.md`](../scripts/setup-agent-user.md)

### 8.7 Manual API test (PowerShell)

```powershell
$env:SF_MY_DOMAIN = 'https://myagentenabledorg-dev-ed.develop.my.salesforce.com'
$env:SF_ECA_CONSUMER_KEY = '<consumer-key>'
$env:SF_ECA_CONSUMER_SECRET = '<consumer-secret>'
$env:SF_AGENT_ID = '0XxgK000001oLa9SAE'
.\scripts\headless-agent-api.example.ps1 -Prompt 'Summarize Horizon Healthcare'
```

### 8.8 Implementation steps (Phase 7)

| Step | Action | Verification |
|------|--------|--------------|
| 7.1 | Create ECA in Org A | Consumer Key/Secret generated |
| 7.2 | Configure Run As user with Data Cloud + Agentforce perms | Token mint succeeds |
| 7.3 | Test token endpoint | 200 + `access_token` |
| 7.4 | Test session + message via PowerShell script | 5-section markdown returned |
| 7.5 | Store credentials in Org B custom setting | Never commit secrets to git |

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: External Client App — OAuth settings*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: External Client App — Policies tab with Run As user*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Postman / PowerShell — successful token + session + message response*

---

## 9. Phase 8 — Org B: Headless Caller Package

### 9.1 Package location

```
org-b/force-app/main/default/
├── classes/
│   ├── Customer360HeadlessClient.cls      # Agent API HTTP client
│   ├── Customer360InsightsInvocable.cls   # Quick Action invocable
│   ├── AgentChatController.cls            # LWC @AuraEnabled controller
│   └── AgentChatResponseFilter.cls        # Section detection + response filter
├── flows/
│   └── Customer_360_Headless_Insights.flow-meta.xml
├── lwc/
│   └── agentChatBox/                      # Interactive chat UI
├── objects/
│   └── Customer360HeadlessConfig__c/      # Org-level credentials
└── remoteSiteSettings/
    ├── Agent_API.remoteSite-meta.xml
    └── OrgA_MyDomain.remoteSite-meta.xml
```

### 9.2 Customer360HeadlessClient — two modes

| Method | Use case | Session behavior |
|--------|----------|------------------|
| `getInsights(accountName, accountNumber)` | Quick Action / one-shot | Create session → 1 message → **delete session** |
| `sendChatMessage(userMessage, sessionId, sequenceId)` | Agent Chat Box | **Reuse session**, increment sequenceId |
| `endChatSession(sessionId)` | New chat / cleanup | DELETE session |

**Callout timeout:** 120 seconds (`CALLOUT_TIMEOUT_MS = 120000`) — agent runs often exceed default 10s.

### 9.3 Org B configuration

**Setup → Custom Settings → Customer 360 Headless Config → Manage → org-level default:**

| Field | Example |
|-------|---------|
| My Domain URL | `https://myagentenabledorg-dev-ed.develop.my.salesforce.com` |
| Agent Id | `0XxgK000001oLa9SAE` |
| Consumer Key | From Org A ECA |
| Consumer Secret | From Org A ECA |
| Bypass Agent User | Unchecked (`false`) for POC |

### 9.4 Deploy command

```powershell
sf project deploy start --source-dir org-b/force-app --target-org architectOrg `
  --test-level RunSpecifiedTests `
  --tests Customer360HeadlessClientTest,AgentChatControllerTest,AgentChatResponseFilterTest
```

### 9.5 Implementation steps (Phase 8)

| Step | Action | Verification |
|------|--------|--------------|
| 8.1 | Deploy org-b package | All tests pass, 75%+ coverage |
| 8.2 | Configure custom setting | All 5 fields populated |
| 8.3 | Verify Remote Site Settings | `api.salesforce.com` + Org A My Domain active |
| 8.4 | CLI smoke test | `sf apex run -o architectOrg -f org-b/scripts/test-headless-from-org-b.apex` |

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Org B — Customer 360 Headless Config custom setting (mask secret)*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Org B — Remote Site Settings list*

---

## 10. Phase 9 — Org B: Quick Action (One-Shot 360)

### 10.1 UI components

| Component | API name | Type |
|-----------|----------|------|
| Quick Action | `Get_Customer_360_Insights` | Screen Flow action on Account |
| Screen Flow | `Customer_360_Headless_Insights` | Loads Account → calls invocable → shows result |

### 10.2 Flow path

```
Start (recordId from Quick Action)
  → Get Account (Name, AccountNumber)
  → Get Customer 360 Insights (Apex invocable)
  → Check Error (decision)
      ├─ Success → Show Insights (markdown display)
      └─ Error   → Show Error
  Fault → Show Fault ($Flow.FaultMessage)
```

### 10.3 Prompt sent to agent (current)

For account **Denise Acc** with no Account Number:

```
Generate customer 360 insights. Pass accountName="Denise Acc" exactly to Get Customer 360 Context.
Do not add punctuation to the account name.
```

*(Previous bug: `"Summarize Denise Acc."` caused lookup failure due to trailing period.)*

### 10.4 Add Quick Action to page layout

1. **Setup → Object Manager → Account → Page Layouts**
2. Edit layout → **Mobile & Lightning Actions**
3. Drag **Get Customer 360 Insights** into actions section
4. Save

Or: **Lightning App Builder → Account Record Page → Dynamic Actions**

### 10.5 Implementation steps (Phase 9)

| Step | Action | Verification |
|------|--------|--------------|
| 9.1 | Confirm Quick Action deployed | Visible on Account record |
| 9.2 | Add to page layout | Button appears on Account |
| 9.3 | Click on Denise Acc / Horizon Healthcare | 5-section response within ~2 min |
| 9.4 | Compare with Org A native chat | Same CRM facts |

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Org B Account record — Get Customer 360 Insights button on highlights panel*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Screen Flow result — 5-section Customer 360 Insights for Denise Acc*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Side-by-side — Org A native chat vs Org B Quick Action (same account)*

---

## 11. Phase 10 — Org B: Agent Chat Box LWC (Interactive Chat)

### 11.1 Purpose

Provides **multi-turn conversational** access to the same Org A agent from Org B — closer to native Agentforce chat experience.

### 11.2 Components

| Component | Path | Role |
|-----------|------|------|
| `agentChatBox` LWC | `org-b/force-app/main/default/lwc/agentChatBox/` | Chat UI |
| `AgentChatController` | Apex | `@AuraEnabled` bridge to headless client |
| `AgentChatResponseFilter` | Apex | Section detection + response stripping |

### 11.3 Features

| Feature | Implementation |
|---------|----------------|
| Multi-turn session | `sessionId` + `sequenceId` stored in LWC state |
| Partial account names | User types "Horizon" → fuzzy match in Data Cloud |
| Section-only follow-ups | "only tasks" → filter returns Pending Tasks only |
| New chat | Ends Agent API session, resets state |
| Enter to send | Keyboard shortcut |

### 11.4 Why native chat ≠ headless chat (initial gap)

| Behavior | Native Org A chat | Original headless | After enhancement |
|----------|-------------------|-------------------|-----------------|
| Session | Multi-turn | One-shot, deleted | Multi-turn persisted |
| User text | Raw input | Templated prompt | Raw input |
| Partial names | LLM extracts term | Exact record fields | Fuzzy name lookup |
| "Only tasks" follow-up | Same session context | Full 360 again | Section filter applied |

### 11.5 Add LWC to a page

1. **Setup → Lightning App Builder**
2. Edit Home Page or App Page (or Account record page)
3. Drag **Agent Chat Box** component onto page
4. Save & Activate

### 11.6 Demo flows for chat

**Flow A — Partial name:**

```
User: Horizon
Agent: [Full 360 for Healthcare Horizon]
```

**Flow B — Section follow-up:**

```
User: Denise Acc
Agent: [Full 360]
User: only show opportunities
Agent: [Active Opportunities section only]
```

### 11.7 Implementation steps (Phase 10)

| Step | Action | Verification |
|------|--------|--------------|
| 10.1 | Deploy LWC + Apex to Org B | Component available in App Builder |
| 10.2 | Add to Home or Account page | Chat box renders |
| 10.3 | Test partial name | "Horizon" resolves account |
| 10.4 | Test follow-up | "only tasks" returns single section |
| 10.5 | Test New chat | Session resets, welcome message shown |

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Agent Chat Box LWC — welcome message and input area*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Chat — partial name "Horizon" with full 360 response*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Chat — follow-up "only tasks" with filtered section*

> **[SCREENSHOT PLACEHOLDER]**  
> *Title: Lightning App Builder — Agent Chat Box on page*

---

## 12. Phase 11 — Demo Script & Scenarios

### 12.1 Recommended demo order (30–45 minutes)

| # | Duration | Scene | Org | Talking points |
|---|----------|-------|-----|----------------|
| 1 | 5 min | Architecture overview | Slide / diagram | Two-org model, Data Cloud unification, headless Agent API |
| 2 | 5 min | Data Cloud unified profile | Org A | Same customer in two CRMs, one DMO view |
| 3 | 8 min | Native agent in Org A | Org A | Full 360, partial name, follow-up sections |
| 4 | 8 min | Quick Action in Org B | Org B | Sales user on Account, one-click 360, no Agentforce in Org B |
| 5 | 8 min | Agent Chat Box in Org B | Org B | Interactive chat, same intelligence |
| 6 | 5 min | Under the hood | Slide / Postman | ECA token → session → message → Data Cloud |
| 7 | 5 min | Q&A / troubleshooting | — | Security, scaling, production considerations |

### 12.2 Demo scenario A — Horizon Healthcare (full 360)

**Org A (native chat):**

1. Open Customer 360 Emp Assistant
2. Type: `Give me insights for Horizon`
3. Show 5 sections with cases, opportunities, tasks

**Org B (Quick Action):**

1. Open Horizon Healthcare Account
2. Click **Get Customer 360 Insights**
3. Show matching 5-section response

### 12.3 Demo scenario B — Denise Acc (cross-org unified profile)

**Talking point:** Same account exists in both orgs; Data Cloud unifies the view.

**Org A:** Native chat → `Denise Acc` → shows Denise Opp in Prospecting  
**Org B:** Quick Action on Denise Acc Account → same opportunity data

### 12.4 Demo scenario C — Interactive chat (Org B only)

1. Open page with Agent Chat Box
2. `Denise Acc` → full 360
3. `only opportunities` → filtered section
4. **New chat** → fresh session

### 12.5 Demo scenario D — Knowledge / playbook

**Org A native chat:**

- Ask: `What is the escalation policy for high-priority cases?`
- Show Recommended Next Action grounded in Data Library

---

## 13. Phase 12 — Troubleshooting & Lessons Learned

### 13.1 Common issues

| Symptom | Root cause | Fix |
|---------|------------|-----|
| `No matching account found for "Denise Acc."` | Trailing period in headless prompt | Fixed: quoted prompt + name normalization in Apex |
| `Message text is required` in chat LWC | Apex param mismatch (`message` vs `prompt`) | Fixed: accept both params; read live textarea value |
| Full 360 on every follow-up | One-shot session + agent instructions | Fixed: multi-turn session + `AgentChatResponseFilter` |
| Works in Org A, fails in Org B | Different lookup path (record fields vs free text) | Fixed: fallback lookup chain + fuzzy name |
| `Read timed out` | Default 10s HTTP timeout | Fixed: 120s in `Customer360HeadlessClient` |
| `404 No valid version available` | Agent version inactive | Activate v3 in Builder |
| `401` on Agent API | Bad token / ECA config | Verify scopes, Run As user, regenerate secret |
| Empty opps/tasks | DMO linkage / child account id | Apex fallback via opportunity name prefix |

### 13.2 Security summary

- ECA Consumer Secret stored in Org B **protected custom setting** (not in git)
- Org B users never see Org A credentials
- All calls over HTTPS; Remote Site Settings whitelist endpoints
- Agent runs as ECA Run As user when `bypassUser: false`

### 13.3 Production considerations (future)

| Enhancement | Benefit |
|-------------|---------|
| `bypassUser: true` + Agent User | Production headless identity |
| Named Credential instead of custom setting | Credential rotation |
| Async pattern (Queueable + polling) | Responses > 120 seconds |
| Error logging custom object in Org B | Operational visibility |
| Rich markdown LWC renderer | Better formatting in Flow screen |

---

## Appendix A — Key Metadata & File Paths

### Org A (`force-app/main/default/`)

| Artifact | Path |
|----------|------|
| Data layer Apex | `classes/Customer360ContextService.cls` |
| Context Flow | `flows/Get_Customer_360_Context.flow-meta.xml` |
| Employee Agent script | `aiAuthoringBundles/Customer_360_Emp_Assistant/Customer_360_Emp_Assistant.agent` |
| GenAiFunction | `genAiFunctions/Get_Customer_360_Context/` |
| Agent test spec | `specs/Customer_360_Emp_Assistant-testSpec.yaml` |
| Data library samples | `sample-data/data-library/*.txt` |

### Org B (`org-b/force-app/main/default/`)

| Artifact | Path |
|----------|------|
| Agent API client | `classes/Customer360HeadlessClient.cls` |
| Quick Action invocable | `classes/Customer360InsightsInvocable.cls` |
| Chat controller | `classes/AgentChatController.cls` |
| Response filter | `classes/AgentChatResponseFilter.cls` |
| Screen Flow | `flows/Customer_360_Headless_Insights.flow-meta.xml` |
| Chat LWC | `lwc/agentChatBox/` |
| Config custom setting | `objects/Customer360HeadlessConfig__c/` |
| Quick Action | `objects/Account/quickActions/Get_Customer_360_Insights.quickAction-meta.xml` |

### Documentation

| Doc | Path |
|-----|------|
| Technical overview | `docs/headless-360-overview.md` |
| Step 4 guide | `docs/step4-headless-api.md` |
| ECA checklist | `scripts/create-eca-checklist.md` |
| Agent user setup | `scripts/setup-agent-user.md` |
| Org B README | `org-b/README.md` |
| **This demo guide** | `docs/headless-360-demo-guide.md` |

---

## Appendix B — CLI Commands Reference

### Deploy Org A (data layer + agent)

```powershell
sf project deploy start --source-dir force-app/main/default/classes/Customer360ContextService.cls `
  --source-dir force-app/main/default/flows/Get_Customer_360_Context.flow-meta.xml `
  --source-dir force-app/main/default/genAiFunctions/Get_Customer_360_Context `
  --source-dir force-app/main/default/aiAuthoringBundles/Customer_360_Emp_Assistant `
  --target-org myAIOrgg

sf agent publish authoring-bundle --api-name Customer_360_Emp_Assistant --target-org myAIOrgg
```

### Deploy Org B (full package)

```powershell
sf project deploy start --source-dir org-b/force-app --target-org architectOrg `
  --test-level RunSpecifiedTests `
  --tests Customer360HeadlessClientTest,AgentChatControllerTest,AgentChatResponseFilterTest
```

### Test commands

```powershell
# Org A — agent tests
sf agent test run --api-name Customer_360_Emp_Assistant_Test -o myAIOrgg --wait 15

# Org A — data layer regression
sf apex run -o myAIOrgg -f scripts/test-customer360-context-real.apex

# Org B — headless smoke test
sf apex run -o architectOrg -f org-b/scripts/test-headless-from-org-b.apex

# Org B — query account for demo prep
sf data query -o architectOrg -q "SELECT Id, Name, AccountNumber FROM Account WHERE Name LIKE '%Denise%'"
```

### Headless API manual test

```powershell
$env:SF_MY_DOMAIN = 'https://myagentenabledorg-dev-ed.develop.my.salesforce.com'
$env:SF_ECA_CONSUMER_KEY = '<consumer-key>'
$env:SF_ECA_CONSUMER_SECRET = '<consumer-secret>'
$env:SF_AGENT_ID = '0XxgK000001oLa9SAE'
.\scripts\headless-agent-api.example.ps1 -Prompt 'Summarize Denise Acc'
```

---

## Appendix C — Screenshot Checklist

Use this checklist when capturing screenshots for your demo deck. Replace each placeholder in the document above.

| # | Screenshot title | Org | Status |
|---|------------------|-----|--------|
| 1 | High-level architecture diagram | Slide | ☐ |
| 2 | Data Cloud — Account DMO record | Org A | ☐ |
| 3 | Data Cloud — Unified profile / identity resolution | Org A | ☐ |
| 4 | Flow Builder — Get_Customer_360_Context | Org A | ☐ |
| 5 | Apex debug / test output (recordCountSummary) | Org A | ☐ |
| 6 | Agentforce Builder — agent overview | Org A | ☐ |
| 7 | Agent script — subagent + actions | Org A | ☐ |
| 8 | Native chat — full 360 (Horizon) | Org A | ☐ |
| 9 | Native chat — follow-up "only tasks" | Org A | ☐ |
| 10 | Data Library — document list | Org A | ☐ |
| 11 | Recommended Next Action with playbook | Org A | ☐ |
| 12 | Agent testing — 4 cases pass | Org A | ☐ |
| 13 | External Client App — OAuth settings | Org A | ☐ |
| 14 | External Client App — Run As policy | Org A | ☐ |
| 15 | Postman/PowerShell — API success | Org A | ☐ |
| 16 | Org B — Headless Config custom setting | Org B | ☐ |
| 17 | Org B — Remote Site Settings | Org B | ☐ |
| 18 | Account — Get 360 Insights button | Org B | ☐ |
| 19 | Quick Action — 5-section result | Org B | ☐ |
| 20 | Side-by-side Org A vs Org B response | Both | ☐ |
| 21 | Agent Chat Box — welcome + input | Org B | ☐ |
| 22 | Chat — partial name "Horizon" | Org B | ☐ |
| 23 | Chat — follow-up "only tasks" | Org B | ☐ |
| 24 | App Builder — chat component on page | Org B | ☐ |

---

*End of document*
