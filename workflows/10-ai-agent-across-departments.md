---
title: "An AI agent for every department: how to make AI know your company from the inside"
description: "How to run sales, estimating, projects, site work and finance with the 101 AI assistant: write your rules into the knowledge base, give tasks in plain language, check the result."
keywords: "101, construction ERP, AI agent for business, AI assistant for company, company knowledge base AI, AI operations, AI employee, business automation with AI"
lang: en
---

# An AI agent for every department: how to make AI know your company from the inside

[Contents](../README.md) › [Workflows](README.md)

> How to run sales, estimating, projects, site work and finance with the 101 AI assistant: write your rules into the knowledge base, give tasks in plain language, check the result.

## The idea

A general chatbot knows how companies work in general. The 101 assistant works inside one company: it reads the same projects, estimates, events, tasks, price lists and knowledge base that your team uses, within the permissions of the person who asks. So it answers with your numbers and your rules, and it creates real records, not advice.

That makes the knowledge base more than documentation. Every procedure you write down is something the assistant can find, explain and apply the next time anyone asks. The more of the company is written down, the more of it the assistant can run.

## The loop

1. **Write the rule down.** Open **Knowledge base**, click **New knowledge base**, name it and write the procedure: how a purchase is approved, how work is accepted, what a finished task looks like. Guides: [Create a knowledge base](../12-knowledge-base/wiki.md), [Write and format a page](../12-knowledge-base/pages.md), [Nested pages](../12-knowledge-base/page-tree.md).
2. **Decide who can read it.** The assistant sees a page only if the person asking can. [Access levels](../12-knowledge-base/permissions.md), [Public link](../12-knowledge-base/public-page.md).
3. **Ask in plain language.** On a computer click **Open chat**, open the **101 Assistant** conversation and describe the task: action, project, specific data, desired result. [AI assistant in the 101 chat](../13-ai/assistant.md). By voice: **Start voice conversation**, [Voice assistant](../13-ai/voice-assistant.md).
4. **Let it create the records.** Estimates, reports, incomes, transfers and tasks are created from the conversation, with your price list and your project structure.
5. **Check and approve yourself.** Open the record and verify it. Confirming, accepting, rejecting or deleting a financial event is done by a person in 101, never by the assistant: [Review, confirm or reject an event](../06-operations-and-accounting/event-basics/approve.md).
6. **Fix the rule, not the answer.** If the assistant answered from an outdated procedure, update the knowledge base page. Everyone's next answer improves.

## By department

Names, amounts and dates below are examples.

### Onboarding and standards

> Find in our company's knowledge base the procedure for approving material purchases. Explain it step by step and show the source.

A new employee gets the company's own answer with a link to the page, and can ask follow-up questions. Work standards are attached to price list items: [Work specifications](../05-pricing-and-estimates/templates/specifications.md).

### Sales

> Show my tasks for this week. Highlight overdue tasks separately.

Deals, owners and stages live in the CRM: [From lead to deal](02-lead-to-deal.md). What managers do is scored automatically: [How KPI works](../03-sales-and-crm/settings/kpi/how-kpi-works.md).

### Estimating

> In the project "Apartment on Lesnaya Street", create an estimate for plastering 80 m² of walls and priming 80 m². Take the items and prices from our price list "Finishing works". If you find several suitable items, show them to me first.

The assistant uses your price list, not market averages: [Price the work](04-price-and-estimate.md). From project drawings it can build a 3D model and take the quantities off it: [Estimate from a 3D model](11-estimate-from-3d-model.md).

### Project management

> In the project "Apartment on Lesnaya Street", create the task "Order tiles". Assignee: Alexey Petrov, deadline: September 18, 2026, 12:00. Add to the description: "Agree the article number with the customer and check the delivery time".

An agreement becomes a task with an assignee and a deadline in one message: [Plan and assign](05-plan-and-assign.md).

### Site and purchasing

> Record a purchase report in the project "Apartment on Lesnaya Street": 20 bags of plaster at 450 each. Expense category: "Rough materials". This is only a purchase report, do not create a separate payment event. If any data is missing, ask me.

The foreman reports from the site in a sentence or by voice: [Record work and money](06-record-work-and-money.md).

### Finance and the owner

> Show whom we owe money to across projects and help prepare a payment plan for the week.

> Show the company's income and expenses for last month. Include projects and the Company Fund. Compare them in a table and a chart.

Answers are calculated from confirmed records: [Control money and profit](07-control-money-and-profit.md).

## Use the assistant you already have

The same company data and actions are available from outside 101: [ChatGPT plugin](../14-integrations/chatgpt-plugin.md), [Claude, Grok and other assistants through MCP](../14-integrations/mcp.md), your own software through the [public API](../14-integrations/public-api.md). The assistant signs in through your 101 account and acts with your permissions.

## Limits worth knowing

- The assistant acts when someone asks. It does not approve money, delete events or change their status.
- It knows what is recorded. A rule that lives in someone's head, or a payment nobody entered, does not exist for it.
- A direct request to create a record may be carried out at once. To discuss first, add: "Don't change anything yet. First show me what you propose."
- Requests spend AI tokens: [Balance and history](../13-ai/ai-balance.md), [How tokens are accrued and spent](../13-ai/ai-token-accrual-and-spending.md).

## Check yourself

- Ask the assistant for a procedure you have written down. It should quote your page and show the source.
- Ask for a number you already know, such as a project balance. It should match the record.

## Back to the start

[All workflows](README.md)

---
Buttons are named as in the linked guides, where each label is also given in the original Russian. Full list: [Interface index](../appendix/interface/README.md).

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
