---
title: "Nobody in the Building Can Tell You What AI Actually Costs"
description: "AI FinOps series, part 1. Every AI provider now reports cost and usage. So why do enterprises still struggle to explain where their AI money went? A look at the real visibility problem before anyone builds anything."
pubDate: 2026-12-02
tags:
  - AI FinOps
  - FinOps
  - Enterprise AI
  - Cloud Architecture
  - Cost Management
image: /images/insights/finops1-og.png
draft: false
---
Picture the monthly review in a large enterprise.

Finance runs an AI invoice bot. HR has an employee assistant. Support has an agent that answers refund questions. Engineering has a code assistant. Different teams, different models, different clouds.

The CFO asks one simple question:

**"We spent $250,000 on AI last month. Where exactly did that money go?"**

The room goes quiet. Somebody opens the AWS console. Somebody else opens Azure. There is a Google Cloud bill, an OpenAI invoice paid on a company card, and a vector database that sits under "infrastructure". Everyone can show a number. Nobody can answer the question.

*The $250,000 figure and the enterprise in this article are illustrative. They are not measured results from a real company.*

I have been in this room before. Around 2017, as an AWS Technical Account Manager, I sat in weekly calls with the finance team of a large Indian fintech. They had around seventy AWS accounts and no clear view of which team was spending what. Nobody had asked for a FinOps tool, because the word FinOps was not in common use yet. They just wanted to know where the money went. We built it with tagging, Athena, QuickSight and some Python, and it worked.

That was cloud. AI brings the same question back, and this time it is harder.

---

## How I am approaching this

I am not going to jump to an architecture. I have seen too many "solutions" that start with a gateway or a dashboard and only later ask what problem they solve.

So I am working through this in seven stages, and I am writing about each one as I go.

![The seven stages: problem, research, design, evaluate, document, build, publish. This article covers stages 1 and 2.](/images/insights/finops1-seven-stages.png)

This article covers the first two: **what exactly is the problem, and what already exists to solve it.** Design, evaluation, a reference build on AWS and the CFO, CTO and architect documentation come after that.

Three rules I am holding myself to:

1. **No unnecessary infrastructure.** If a cloud provider already gives you the answer, I will not tell you to build a gateway or run a cluster just to collect cost data.
2. **No toy architecture.** Every design decision has to survive security, scale, multi-tenancy, reliability, financial reconciliation and its own running cost.
3. **No invented claims.** Facts come with a source. Anything I build, I will show. Anything illustrative is labelled.

One more thing on scope. Companies pay for AI in two very different ways. Some AI comes inside software they buy, like Copilot licences, billed per user per month. That is licence management, and procurement already tracks it. This series is about the other kind: **AI the company builds with**, where applications call models on Bedrock, Azure OpenAI, Vertex AI or OpenAI directly, and the bill moves with every request.

---

## 1. Finance can see the bills. It cannot answer the questions.

Here is what the finance team actually has in front of it.

![What finance can see: five separate bills adding up to $250,000. What the CFO asks: which team, which application, which feature, what one invoice cost, and whether it matches the invoice.](/images/insights/finops1-bills-vs-questions.png)

Each provider gives a correct number. Add them up and you have a total. But the questions the business asks sound like this:

- How much did Finance spend? How much did HR spend?
- Which application consumed the most?
- Which feature inside that application is driving it?
- What does it cost us to process one invoice, or resolve one support ticket?
- Which agent is using far more than expected?
- How much is model inference, and how much is the infrastructure around it?
- Does our internal split actually add up to what we paid?

These are not billing questions. They are accountability questions.

Two recent surveys suggest many organisations cannot answer them yet. They asked different people, so I am keeping them separate:

- **KPMG** surveyed 2,145 C-suite and senior business leaders in 20 markets in April and May 2026. 42% said they have only partial visibility into AI spending, and 23% said they struggle with usage-based costs.
- **McKinsey** ran a smaller Enterprise AI FinOps survey in May 2026, with 120 enterprise participants and 75 qualified respondents across five industries. 93% of respondents reported exceeding their AI budgets, and McKinsey puts the share of companies with mature AI FinOps practices at only 20 to 25%.

Neither survey represents every enterprise. But both point the same way.

**Knowing what you paid is not the same as knowing what it paid for.**

---

## 2. Why AI cost is harder than cloud cost

It is easy to say "AI is expensive, so it is hard to track." That is a weak explanation. The real reasons are structural, and there are five of them.

### 2.1 The same request can cost very different amounts

With a traditional application on EC2, you know the instance type and how long it ran. The cost is easier to estimate, because the infrastructure configuration and running time are known.

AI does not work like that. Two users hit the same model endpoint:

- User A: *"Hi, what is the status of my order?"*
- User B: *"Analyse this 100-page financial report, compare it with last quarter and write me an executive summary."*

Same application. Same model. The second request can consume many times the tokens of the first.

So a report that says "100,000 requests last month" tells the CFO almost nothing. Were those cheap requests or expensive ones? Were they worth it? You only know if you can see the consumption behind each request.

### 2.2 One business transaction is not one model call

This is where agents change the picture.

![A customer asks a support agent "Where is my refund?". The agent makes three model calls, one knowledge base search and one order system call before answering.](/images/insights/finops1-one-question-many-calls.png)

The customer asked one question. Behind it, the agent understood the request, searched a knowledge base, checked the order system, validated the result and wrote the answer. That is three model calls for one customer interaction. The knowledge base search and the order lookup may add their own infrastructure or service costs on top, depending on how they are built.

So there are three different things to measure, and they are easy to confuse:

| What you measure | Example |
|---|---|
| Business transaction | One refund question answered |
| Model invocation | Each call the agent made to a model |
| Token consumption | What each of those calls used |

If you only count model calls, you still cannot say what one resolved refund question cost. And that is the number the business actually cares about.

### 2.3 Many applications share one model endpoint

Platform teams like shared endpoints. One deployment, one set of guardrails, easy to manage. Finance does not like them as much.

![Four applications (Finance, HR, Support, Engineering) all call one shared model endpoint, which produces one line on the bill. Who used what?](/images/insights/finops1-shared-endpoint.png)

The provider measures the consumption perfectly well. How it groups that on the bill depends on the provider and its billing dimensions: by model, by deployment, by usage type. In the simplest case it is one line, "Model X: $42,000". But the business wants a split like this:

| Application | Share of consumption |
|---|---|
| Finance invoice bot | 50% |
| HR employee assistant | 20% |
| Support refund agent | 25% |
| Engineering code assistant | 5% |
| **Total** | **100%** |

*Illustrative distribution, not measured results.*

If the provider only sees one shared boundary, such as one deployment, one API key or one IAM role, it cannot produce that table. The enterprise has to supply the extra usage information that tells the applications apart.

OpenAI's documentation is a good example of the distinction:

- OpenAI can report usage and spend by project, API key and other dimensions it records.
- It does not know your internal application structure.
- If several applications share the same project or key, the total for that boundary cannot tell you which application made a request.

The provider is not blind. It simply does not know your business structure unless you tell it.

### 2.4 The spend is spread across providers

Very few enterprises end up with one AI provider. It usually happens without anybody planning it:

- Azure OpenAI came in through the Microsoft enterprise agreement.
- Bedrock sits in the AWS landing zone.
- Vertex AI arrived with the data team's BigQuery work.
- A team bought OpenAI API access directly on a company card.

Each one has its own pricing, its own billing dimensions and its own export format. The CFO does not want four financial conversations. The CFO wants one.

The FinOps Foundation's guidance on direct model provider APIs rates that last channel, the one bought straight from the model provider, as the hardest to allocate. Developers buy it directly, the billing has little business context and the native allocation features are thin.

There is help on the data format side. The FinOps Open Cost and Usage Specification (FOCUS) gives providers a common schema for cost and usage data, and Google Cloud, for example, now offers a FOCUS billing export in preview. A common format makes the numbers easier to combine. It does not tell you which team or feature they belong to.

### 2.5 The model bill is only the visible part

This one is easy to miss, and it matters a lot.

![Model tokens are the visible part above the line. Below it: embeddings, vector database, orchestration and compute, storage, network and monitoring, and the people who build and run it.](/images/insights/finops1-model-cost-is-one-slice.png)

A production RAG application or agent does not run on tokens alone. It helps to think of AI cost in three categories:

| Cost category | Examples |
|---|---|
| Model consumption | Input and output tokens, embeddings, inference |
| Supporting infrastructure | Vector databases, compute, storage, networking, orchestration, monitoring |
| People and operations | Engineering, platform operations, evaluation, ongoing maintenance |

How big is the second category? The FinOps Foundation's paper on direct model provider APIs estimates that this surrounding infrastructure can be **40 to 60% of feature spend in production RAG and agentic systems**. That is a range for those architectures, not a rule for every AI application. Its newer Total Cost of AI work adds the third category and argues that cost has to be measured at the product level, including the delivery effort that most AI cost reports leave out.

If AI FinOps only tracks the first row, it is token accounting, not cost management.

So even a perfect model bill can understate what an AI capability really costs by a wide margin.

---

## 3. What the providers already give you

Before anyone proposes a new platform, it is only fair to look at what already exists. When I started this research, I expected gaps everywhere. What I found is that the providers have moved faster than most people realise.

### Amazon Bedrock

AWS now has several native ways to attribute Bedrock cost:

- **IAM principal attribution.** Bedrock records which IAM user or role made each call. That identity, and the tags on it, appear in the Cost and Usage Report (CUR 2.0) and in Cost Explorer once you enable it. Tag the role with team or cost centre, and the bill is split for you. Allow a day or two: activated tags take 24 to 48 hours to show up.
- **Application inference profiles.** You create a tagged profile per application and call it instead of the raw model. Costs then show up per application in Cost Explorer and CUR.
- **Projects**, which group cost by application for the newer Responses and Chat Completions APIs. A single project can span many models.
- **Per-request metadata tagging**, where each call carries tags such as team, feature or environment, recorded in the model invocation logs.

These are not interchangeable. They work with different APIs and give you different levels of detail:

| Mechanism | What it gives you | Finest detail | Watch out for |
|---|---|---|---|
| IAM principal attribution | Billed dollars per calling role or user | Per usage type, per hour or day | Behind a shared gateway, everything shows as the gateway's role |
| Application inference profiles | Billed dollars per tagged application | Per usage type, per day | InvokeModel and Converse only. Tags are not retroactive |
| Projects | Billed dollars per project | Aggregated, like the others | For Responses and Chat Completions APIs |
| Request metadata | Tokens per request, with your tags | Per request | In the invocation logs, not the bill. You calculate the cost yourself |

The last row deserves extra attention. AWS says clearly that CUR does not contain per-request line items, so per-prompt detail lives only in the invocation logs. And request metadata is opt-in. Bedrock does not reject a call that leaves the tags out. The call succeeds, the money is spent, and nobody knows who spent it. AWS's own best-practice guide warns that relying on every developer to set these tags consistently produces gaps that are hard to fix later.

That is not a tooling gap. It is a governance gap, and no dashboard fixes it.

AWS recommends combining the two: a native billing method for invoice-accurate dollars, plus request metadata for per-prompt detail.

**What this means:** on AWS alone, you do not need to build anything to know which team or application spent what. You need discipline in how roles, profiles and tags are set up.

### Microsoft Azure

Microsoft Foundry now shows costs across projects, individual agents and model deployments. Every Foundry project is automatically associated with a project tag on its usage, so FinOps teams can filter Azure Cost Analysis by project. For organisations using Azure API Management as an AI gateway, it can emit token metrics by API, product, user, subscription and backend.

But read the fine print, because these are not all the same kind of number:

- **Billed cost** comes from Azure Cost Management. Microsoft says Cost Management and the invoiced charges remain the system of record for financial reconciliation.
- **Agent-level cost** is an estimate, derived from model usage and pricing. Microsoft describes these figures as estimates for operating decisions. The agent estimates currently exclude prompt agents and agents built outside Foundry.
- **An agent's model cost is not the agent's full cost.** Microsoft's pricing page says tools and knowledge connections, such as Azure AI Search, are charged separately, and hosted agents are billed on the container compute they use.

One more detail: in Azure Cost Management, tags only apply to usage from the time the tag exists. They are not applied to history.

**What this means:** Azure gives you strong project, agent and model visibility. You still have to know which numbers are billed and which are estimated, what each one excludes, and reconcile the estimates to the invoice.

### Google Cloud

Google's approach is built around exporting Cloud Billing data to BigQuery: standard usage cost, detailed usage cost with resource-level information, pricing data, and a FOCUS export in preview. Billing data sits next to the rest of the enterprise data, ready to join.

Google has also gone further than most on per-request attribution. Vertex AI supports two kinds of labels on individual API calls, and they behave differently:

| | Request body labels | Header labels |
|---|---|---|
| Reaches Cloud Billing | Yes | No, never |
| Reaches request logs | Yes (partner models: billing only) | Yes |
| Pay-as-you-go traffic | Yes | Yes |
| Provisioned Throughput | Silently ignored | Yes |

So request body labels let you break down **billed** charges by team or feature, which is exactly what finance wants. But there are limits. They work only for specific models and API methods, sending them to an unsupported model returns an error, and traffic on Provisioned Throughput ignores them. Header labels work in more cases, but only reach the logs.

One more caution for anyone building financial reports on this: Google states that there are no delivery or latency guarantees for the billing export to BigQuery.

**What this means:** Google offers real per-request billing attribution where it is supported. Where it is not supported, you are back to logs, and the joining and timing rules are yours to design.

### OpenAI API

OpenAI lets an organisation split work into projects with their own API keys. The usage dashboard can be filtered by one project, several or all of them, and usage data can be exported.

One commercial detail is worth knowing. If you use Scale Tier, the bundle cost is attributed to the organisation, not to individual projects. Add up the project totals and you will not get the full picture.

**What this means:** projects give you clean application boundaries, as long as every application gets its own project and keys.

### Putting it side by side

| What you need | AWS Bedrock | Azure Foundry | Google Cloud | OpenAI API |
|---|---|---|---|---|
| Billed cost per service | Yes | Yes | Yes | Yes |
| Split by team or application | IAM roles, tagged profiles | Projects, tags | Projects, labels | Projects, keys |
| Per-request token detail | Invocation logs | Monitoring and gateway metrics | Request logs, and billing labels where supported | API responses and usage data |
| Invoice-level billing export | CUR 2.0 | Cost exports | BigQuery export | Usage export |
| One view across all four | No | No | No | No |

The last row is the point. Every provider is getting better at answering questions about itself. None of them answers questions about the others.

---

## 4. Two views of AI spend: operational consumption and financial cost

Here is the finding that changed how I think about this problem.

There is no shortage of data. The difficulty is that it comes as two different views, built for different jobs. Each provider implements them differently, but the pattern is the same.

![Operational consumption is per request, arrives quickly and carries an estimated cost. Financial cost is usually aggregated, arrives later and is the real money. Reconciling the two exposes the gap: retries, price changes and calls nobody tagged.](/images/insights/finops1-usage-vs-billed-cost.png)

**Operational consumption** is detailed. It tells you which caller, which model and how many tokens, request by request, usually quickly. But the cost on it is something you calculate, so it is an estimate.

**Financial cost** is the real money. But it is usually aggregated by usage type and time period, and it arrives later.

AWS is the clearest example: invocation logs on one side, an aggregated CUR with no per-request lines on the other. Azure separates billed cost in Cost Management from estimated agent costs in Foundry. Google narrows the gap, because request body labels can carry your tags into the bill itself, but only for supported models and traffic. OpenAI offers usage and spend views with different dimensions.

The details differ. The question does not: does the detailed view add up to the real bill?

Engineering trusts the first. Finance trusts the second. If the two numbers never meet, neither side trusts the other's report, and the CFO's question stays unanswered.

Connecting them is called reconciliation, and it is where most published solutions go quiet. The providers are honest about it. AWS describes joining invocation logs to CUR at the model and usage-type level for invoice-accurate totals. Microsoft says the invoice remains the system of record. In other words, the work of making the detailed view add up to the real bill is left to you.

---

## 5. Three people, three questions, one set of data

The same problem looks different depending on who is asking.

![The CFO, the CTO and the solution architect each ask a different question, but all three depend on the same foundation: usage, billed cost, ownership and business context.](/images/insights/finops1-three-stakeholders.png)

**The CFO** does not care about tokens. The CFO wants to know where the money is going, who owns each part of it, whether shared costs are split fairly, whether the internal numbers reconcile with the invoices, and whether the spend is producing value. For the CFO, this is about financial accountability.

**The CTO** wants governance without a new layer of complexity. Are teams using approved providers? Can a runaway agent be spotted early? Can we put controls in place without standing up infrastructure that costs more to run than it saves? For the CTO, this is about sustainable adoption.

**The solution architect** has to make it real. Where is usage generated? Which identifier links a request to an application and a team? Which billing dimensions does each provider offer? How do we connect one business transaction to all the calls underneath it? How do we include the surrounding infrastructure? And how do we prove our numbers match the bill? For the architect, this is a data and integration problem.

Three different conversations. But they all depend on the same foundation, and if that foundation is not designed properly, all three of them lose.

---

## 6. What I would do before building anything

When this problem shows up, the first instinct in most organisations is to buy a tool or build a gateway. That may well be the right answer eventually. It is the wrong place to start.

This is the order I would follow:

1. **Switch on what you already have.** IAM principal attribution and tagged profiles on AWS, projects and tags in Azure, labels and the BigQuery export in Google Cloud, projects and separate keys in OpenAI. Most of this costs nothing extra.
2. **Give every AI workload an owner.** Every production application should have a named owner, a business unit and a cost centre. No owner, no production access.
3. **Write down the questions you actually need answered.** Cost per provider, per application, per team, per agent, per customer interaction and per business outcome are different requirements. Each step down that list costs more to answer.
4. **Find where native features stop.** Usually it is across providers, inside a shared application, or at the level of a business transaction.
5. **Decide how you will reconcile.** Any internal allocation has to explain how its numbers relate to what was actually paid. Decide this before you build, not after the first audit question.

Only then decide whether you need more infrastructure. A central AI gateway is a good decision when you need its security, routing, budget enforcement or cross-provider view. It is a poor decision if its only job is to count tokens that your providers already count for you.

---

## 7. The real problem is financial explainability

Let me go back to the CFO's question: *"We spent $250,000 on AI last month. Where exactly did that money go?"*

By now it should be clear why this is hard. The enterprise usually has accurate invoices, usage records, application logs and billing exports. What it does not have is one connected picture that links:

- the money paid to each AI provider,
- the usage generated by each application and agent,
- the teams and people who own it,
- the infrastructure needed to deliver it,
- and the business outcomes it produced.

So here is the problem statement I will carry into the rest of this series:

> **Enterprises can see what they paid their AI providers. What they cannot do reliably is explain that spend in business terms: which team, application and transaction it belongs to, what it cost to deliver a capability end to end, and whether their internal numbers reconcile with the invoice. The data exists in pieces across providers. Nobody owns the job of connecting it.**

That is not a dashboard problem. It is a financial explainability problem.

---

## What comes next

The next article goes deeper into attribution: **one model endpoint, twenty applications, one bill.** How do you split shared AI cost fairly between the teams that used it, where do native provider features stop, and what has to be added to close the gap?

After that, I will move to stage three of the approach above: designing the solution on paper, comparing native cloud capabilities, a custom gateway and a central FinOps platform, including what each one costs to run. Only then will I build a reference implementation on AWS.

If you are a CFO, CTO or architect dealing with this right now, I would like to hear how your organisation answers that $250,000 question today.

---

## References

**Industry research**

- KPMG, [Growing adoption signals progress as cost visibility and accountability drive AI value](https://kpmg.com/xx/en/media/press-releases/2026/06/growing-adoption-signals-progress-as-cost-visibility-and-accountability-drive-ai-value.html), June 2026
- McKinsey, [The cost of intelligence: How CIOs can manage AI demand at scale](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-cost-of-intelligence-how-cios-can-manage-ai-demand-at-scale), July 2026 (Enterprise AI FinOps survey, May 2026)
- FinOps Foundation, [Managing AI Token Costs from Direct Model Provider APIs](https://www.finops.org/wg/token-economics-saas/)
- FinOps Foundation, [The Total Cost of AI (TCA) and per Product TCA](https://www.finops.org/?p=31510)
- FinOps Foundation, [How to Build a Generative AI Cost and Usage Tracker](https://www.finops.org/wg/how-to-build-a-generative-ai-cost-and-usage-tracker/)
- [FinOps Open Cost and Usage Specification (FOCUS)](https://focus.finops.org/)

**AWS**

- [Track usage and costs in Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-management.html)
- [Best practices for cost attribution](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-mgmt-best-practices.html)
- [Per-request metadata tagging](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-mgmt-request-metadata.html)
- [Understanding your Amazon Bedrock Cost and Usage Report data](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-mgmt-understanding-cur-data.html)
- [Application inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-mgmt-application-inference-profiles.html)
- [Introducing granular cost attribution for Amazon Bedrock](https://aws.amazon.com/blogs/machine-learning/introducing-granular-cost-attribution-for-amazon-bedrock/), April 2026

**Microsoft**

- [Manage costs in Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/manage-costs)
- [The economics of agent optimization: how AI agent governance controls cost and proves ROI](https://azure.microsoft.com/en-us/blog/the-economics-of-agent-optimization-how-ai-agent-governance-controls-cost-and-proves-roi/)
- [Understand Cost Management data](https://learn.microsoft.com/azure/cost-management-billing/costs/understand-cost-mgt-data)
- [Foundry Agent Service pricing](https://azure.microsoft.com/en-us/pricing/details/foundry-agent-service/)

**Google Cloud**

- [Export Cloud Billing data to BigQuery](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery)
- [Understand the Cloud Billing data tables in BigQuery](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables)
- [Custom metadata labels for Vertex AI API calls](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/multimodal/add-labels-to-api-calls)

**OpenAI**

- [Reviewing API usage and costs](https://help.openai.com/en/articles/10478918-reviewing-api-usage-and-costs)

*Diagrams are my own. Figures labelled illustrative are examples, not measured results.*
