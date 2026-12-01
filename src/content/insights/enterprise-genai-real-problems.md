---
title: "Building the Chatbot Took Fifteen Minutes. Running It Is the Real Job."
description: "An evidence-based look at what enterprises actually struggle with when they take GenAI to production, and where the real AI FinOps problems are emerging."
pubDate: 2026-12-01
tags:
  - Enterprise AI
  - AI FinOps
  - FinOps
  - Cloud Architecture
  - AI Governance
image: /images/insights/enterprise-genai-real-problems-og.png
draft: false
---
There is no shortage of articles and videos listing generic GenAI challenges. Many of them are good. I am not going to repeat them.

This is a different exercise. It is evidence-based research into the problems enterprises actually run into, built from conversations with technology and finance leaders and checked against published research from Gartner, McKinsey, KPMG, the FinOps Foundation and AWS.

It starts with one question:

**What are enterprises actually struggling with when they implement, deploy and scale GenAI workloads on cloud, and where are the real FinOps problems emerging?**

Here is the uncomfortable starting point. Building a chatbot is no longer hard. With today's models and tools, a working prototype is an afternoon's work, sometimes fifteen minutes.

The hard part is everything after the demo: making the system reliable, secure, economically viable and operable at enterprise scale. That is where projects stall, and that is where the money goes.

I have split the research into two connected areas:

1. **Enterprise GenAI implementation problems.** The engineering, architecture, security, operational and organisational problems that appear when you move from proof of concept to production.
2. **GenAI FinOps problems.** How enterprises struggle to measure, allocate, forecast, control and optimise what AI actually costs.

![Four findings: at least 50% of GenAI projects abandoned after proof of concept (Gartner), 93% of organisations exceed their AI budgets (McKinsey), 42% of leaders have only partial visibility into AI spend (KPMG), 98% of FinOps teams now manage AI spend (FinOps Foundation)](/images/insights/enterprise-genai-real-problems-og.png)

---

## Part 1: The real enterprise GenAI implementation problems

### 1.1 The prototype works. The enterprise is not ready to run it.

This is the clearest recurring pattern.

A prototype usually has a small dataset, a handful of users, simplified authentication, few integrations, light monitoring and an environment someone controls by hand.

Production brings multiple systems and databases, identity and permission management, a security review, private network connectivity, data residency rules, SLAs, deployment and rollback, and someone on call at 2 a.m.

Suddenly the company has to answer questions the demo never raised:

- How do we make sure employees only see documents they are authorised to see?
- What happens when ten thousand people use it at once?
- How much will this cost every month?
- How do we know when the AI is giving wrong answers?
- Who is accountable if it exposes sensitive information?
- What happens when the model or the AI service is unavailable?

The chatbot was never the difficult part. Operating it safely, reliably and economically inside the enterprise is.

The evidence is stark. Gartner found that by the end of 2025, at least 50% of generative AI projects were abandoned after proof of concept, due to poor data quality, inadequate risk controls, escalating costs or unclear business value. AWS's own prescriptive guidance for enterprise-ready GenAI platforms lists scalability, security, compliance, responsible AI, integration and cost as the challenges that appear when you scale beyond prototypes.

**What is actually needed:** an operational platform that carries AI applications from experimentation through deployment, monitoring and lifecycle management.

### 1.2 AI is only as good as the data it can safely reach

Enterprise data lives across databases, SaaS platforms, legacy systems and cloud storage. Formats and definitions are inconsistent. Knowledge bases are poorly maintained. Sensitive data sits next to ordinary data. And the permission models were designed for people, not for AI applications.

For retrieval-augmented generation (RAG) this becomes painful fast. A team builds a working RAG assistant and then discovers that documents are out of date, permissions are not respected, different users see things they should not, retrieval is inaccurate, ingestion pipelines break, and nobody can trace where an answer came from.

I wrote about the permission side of this problem in detail in [The AI Assistant That Gives Three People Three Different Answers](/insights/permission-aware-rag/).

**What is actually needed:** data pipelines, permission-aware retrieval, governance, quality monitoring and controlled access. Not just an LLM endpoint.

### 1.3 AI opens attack surfaces that traditional cloud security does not cover

Prompt injection. Data leakage through prompts. Agents with excessive permissions. Access to sensitive tools and APIs. Agents taking actions nobody authorised. Secrets in prompts and logs. Shadow AI. No audit trail.

Agents make this far more serious. An agent may be able to reach databases, cloud APIs, ticketing systems, email, source code and financial applications. The enterprise now has to govern not just the application, but every action the AI is allowed to take.

Gartner's November 2026 research is blunt: 57% of infrastructure and operations leaders admit their current AI governance is weak, and 55% say their existing IT risk tools are outdated. Gartner warns that without strong governance, 40% of I&O organisations scaling AI will suffer a business-critical service disruption by 2028.

**What is actually needed:** an AI security architecture with identity, permissions, policy enforcement, guardrails, observability, auditability and controlled tool execution.

### 1.4 AI has to work inside the enterprise that already exists

The enterprise already runs ERP, CRM, HR, ITSM, data warehouses, legacy applications, internal APIs and SaaS platforms. An AI system has to connect to all of them while respecting existing business rules and security boundaries.

That brings problems with API integration, authentication and authorisation, private connectivity, legacy compatibility, rate limits, data synchronisation, workflow orchestration and reliability. KPMG describes how fragmentation, inconsistent data ownership, integration gaps and divided accountability stop AI from scaling.

**What is actually needed:** a reusable integration and orchestration architecture for AI applications across the enterprise, not a new set of point-to-point connections for every use case.

### 1.5 A healthy system can still give terrible answers

For a conventional application, teams watch CPU, memory, latency, errors and availability.

For GenAI that is not enough. You also need to know about response quality, hallucinations, retrieval quality, prompt changes, token consumption, latency per model, tool-call failures, agent execution failures, safety violations and user feedback.

Here is the failure that traditional monitoring cannot see: the API returns HTTP 200, the infrastructure is healthy, and the AI has just given a confidently wrong answer.

Gartner names observability instrumentation and audit capabilities as essential parts of effective AI governance.

**What is actually needed:** AI observability and evaluation that combines application performance, answer quality, model usage, security and cost in one view.

---

## Part 2: The real GenAI FinOps problems

This is where I see the biggest enterprise opportunity emerging.

Traditional cloud FinOps was built around infrastructure consumption. AI brings a different cost structure, a different usage pattern and a much harder question about business value.

The scale of the shift is clear. The FinOps Foundation's State of FinOps 2026, with 1,192 respondents, found that 98% of FinOps practitioners now manage AI spend, up from 31% two years earlier.

### 2.1 Enterprises know what they pay, but not what drives it

AI spend is spread across LLM APIs, managed services such as Amazon Bedrock and Azure AI, GPU instances and clusters, vector databases, AI SaaS subscriptions, development platforms, agents, embeddings, data ingestion, inference and observability tools. Different teams buy and deploy AI independently.

Finance sees a cloud bill. Engineering sees API usage. Product sees application activity. Nobody sees the whole picture.

KPMG's 2026 research found that 42% of leaders have only partial visibility into AI spending, and 23% struggle with usage-based costs.

**The enterprise problem:** a unified AI cost visibility layer across providers, services, cloud infrastructure, applications and business units.

### 2.2 AI cost attribution is much harder than cloud cost allocation

In traditional cloud, you allocate cost by account, subscription, project, environment, tags, Kubernetes namespace or cost centre.

With AI, that often breaks. Picture one shared model endpoint serving an HR chatbot, a customer support agent, an IT assistant, a finance assistant and an engineering copilot. The bill for that endpoint lands in one place.

Now try to answer: which application consumed the tokens? Which department? Which workflow? Which model? Which agent generated the extra calls? Which business transaction caused the cost?

The cloud bill alone cannot tell you.

**The enterprise problem:** AI cost allocation at application, team, department, workflow and, where needed, user level.

### 2.3 AI consumption is not predictable

AI usage is not linear. One request makes a single model call. Another triggers retrieval, query rewriting, several model calls, tool execution, agent planning, retries, validation and summarisation before the final answer.

| Workflow | Typical consumption pattern |
|---|---|
| Simple chatbot | One or a few model calls |
| RAG assistant | Embeddings, retrieval and model inference |
| Agent | Planning, tools, retries and model calls |
| Multi-agent workflow | Several agents plus orchestration |
| Coding agent | Repeated reasoning, code generation, tool execution and verification |

The problem is not the price per token. It is the unpredictable number of tokens, calls, retries, tools and workflows a single request sets off.

McKinsey reports that as organisations move from isolated use cases to enterprise-wide adoption, AI spend increases nearly fourfold, and that agentic workflows make forecasting significantly harder.

**The enterprise problem:** forecasting AI cost from usage scenarios, application behaviour, adoption and agent execution patterns, not from last month's run rate.

### 2.4 Enterprises have no economic model for choosing a model

Many companies use one premium model for everything: classification, summarisation, extraction, simple customer queries, complex reasoning and code generation. Those tasks do not need the same model.

The real decision is a trade-off between quality, cost, latency, context window, reliability, security and availability. And switching is not free. A cheaper model that lowers answer quality or doubles retries can end up costing more.

**The enterprise problem:** model cost-performance optimisation, with evaluation before every switch.

### 2.5 Cloud cost is not AI unit economics

In my view this is the most important problem of all.

Traditional FinOps asks how much an account, a fleet or a cluster cost. AI FinOps has to ask different questions. What does one resolved customer request cost? One processed document? One completed agent workflow? One successful business outcome?

Here is an illustrative example:

| Metric | Value |
|---|---|
| Total AI spend | $50,000 |
| Customer support requests processed | 100,000 |
| Successful resolutions | 70,000 |
| AI cost per request | $0.50 |
| AI cost per successful resolution | $0.71 |

The last line matters far more to the business than the one above it. The enterprise is not buying tokens. It is buying outcomes.

McKinsey argues that CIOs should manage AI demand around business outcomes rather than cost alone, and the FinOps Foundation highlights quantifying AI value as a growing priority for practitioners.

**The enterprise problem:** AI unit economics that connect infrastructure and model spend to real business outcomes.

### 2.6 AI budgets are already being exceeded

This is not theoretical. McKinsey's 2026 survey found that 93% of respondents report exceeding their AI budgets. In some cases companies have used up annual AI budgets within months.

Consumption is growing faster than the controls and forecasting capabilities of most organisations.

**The enterprise problem:** budget controls, consumption limits, approval workflows, anomaly detection, forecasting and governance.

---

## The problem map

Putting the evidence together:

| Enterprise problem | What enterprises struggle with | What it takes to solve |
|---|---|---|
| Production readiness | Pilots do not become reliable production systems | AI platform engineering |
| Data readiness | Fragmented, unreliable or inaccessible data | AI data pipelines and RAG infrastructure |
| Security | Prompt injection, data leakage, permissions and agent risk | AI security and governance |
| Integration | AI cannot reliably connect to existing systems | AI orchestration and integration |
| Observability | Monitoring cannot see AI quality or behaviour | AI observability and evaluation |
| Cost visibility | AI spend is fragmented across services, providers and teams | AI cost intelligence |
| Cost allocation | Nobody can say who consumed what | AI showback and chargeback |
| Forecasting | Consumption is variable and hard to predict | AI forecasting and budgeting |
| Model selection | Expensive models used where cheaper ones would do | Model cost-performance optimisation |
| Unit economics | Cost is disconnected from business outcomes | Cost per workflow, task or outcome |
| Governance | AI deployment and consumption lack consistent controls | An AI policy and control plane |

---

## My strongest finding: AI FinOps is not cloud cost optimisation

The FinOps Foundation's 2026 data is the clearest signal. Managing AI spend is now normal work for almost every FinOps team. But the challenge is not simply cutting GPU costs.

It comes down to six questions every enterprise running AI has to answer:

- **Understanding:** what AI are we using, and where is the money going?
- **Allocation:** which application, team or business unit is responsible?
- **Planning:** what will AI cost next month and next quarter?
- **Value:** is the spend producing a measurable business outcome?
- **Governance:** who can deploy AI, which models are allowed, and what limits apply?
- **Optimisation:** how do we improve cost, quality and performance together?

That is a much bigger problem than a dashboard of tokens and dollars.

My preliminary assessment: **visibility, allocation and forecasting are the most immediate AI FinOps pain points the evidence supports.** Optimisation and unit economics are the next layer, where the evidence and the maturity are less uniform.

---

## What comes next: the AI FinOps series

Every topic above deserves more than a paragraph. I am starting with FinOps, because that is where the pain is most immediate and the existing answers are weakest.

Each article in the series takes one problem and goes deep. It names the problem as an enterprise feels it, shows what the CFO, the CTO and the solution architect each need from the answer, and walks through a working implementation on AWS and Azure.

Here is what is coming, one article a week:

1. **Nobody in the building can tell you what AI actually costs.** AI cost visibility across providers, services and teams.
2. **One model endpoint, twenty applications, one bill.** Attributing shared AI cost to the applications and teams that used it.
3. **Cost per token is not the number your CFO needs.** AI unit economics and the cost of a successful outcome.
4. **Your AI forecast assumes one call per request. Your agents don't.** Forecasting agentic consumption.
5. **The cheapest model is not the one with the lowest token price.** Choosing models on cost, quality and retries together.
6. **What happens when an AI agent can spend without anyone knowing?** Budgets, limits and controls for autonomous AI.
7. **The AI FinOps problem matrix.** What enterprises would actually pay to solve, and where existing solutions fall short.

If any of these problems is on your desk right now, I would like to hear how you are approaching it.

---

## References

- Gartner, [Why 50% of GenAI Projects Fail, and How to Beat the Odds](https://www.gartner.com/en/articles/genai-project-failure)
- Gartner, [Weak AI Governance Will Lead to Business-Critical Service Disruptions for 40% of I&O Organizations by 2028](https://www.gartner.com/en/newsroom/press-releases/2026-11-16-gartner-weak-artificial-intelligence-governance-will-lead-to-business-critical-service-disruptions-for-40-percent-of-infrastructure-and-operations-organizations-by-2028), 16 November 2026
- McKinsey, [The cost of intelligence: How CIOs can manage AI demand at scale](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-cost-of-intelligence-how-cios-can-manage-ai-demand-at-scale), 20 July 2026
- FinOps Foundation, [State of FinOps 2026](https://data.finops.org/)
- KPMG, [Growing adoption signals progress as cost visibility and accountability drive AI value](https://kpmg.com/xx/en/media/press-releases/2026/06/growing-adoption-signals-progress-as-cost-visibility-and-accountability-drive-ai-value.html), June 2026
- KPMG, [Enterprise AI scaling challenges](https://kpmg.com/us/en/articles/2026/enterprise-ai-scaling-challenges.html)
- AWS Prescriptive Guidance, [Strategy for an enterprise-ready generative AI platform](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/introduction.html)
