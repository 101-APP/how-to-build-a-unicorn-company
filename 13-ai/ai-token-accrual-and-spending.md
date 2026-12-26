---
title: "How AI Tokens Are Credited and Charged"
description: "Learn what AI token package is credited each month, when it expires, and how purchased tokens are spent."
keywords: "101, construction ERP, renovation business software, AI assistant, AI token credits and charges"
section: "AI assistant"
source: https://101-app.com/help/app/integrations/ai-token-accrual-and-spending
updated: 2026-12-25
lang: en
---

# How AI Tokens Are Credited and Charged

[Contents](../README.md) › [AI assistant](README.md)

> Learn what AI token package is credited each month, when it expires, and how purchased tokens are spent.

## What tokens are

**A token is a small piece of text that AI works with.** It can be a whole word, part of a word, or a punctuation mark. For example, in the request "Calculate the estimate" the model may split the word "calculate" into several tokens. The model receives a request as tokens and builds its answer from them as well.

**In 101, AI tokens measure the cost of AI working with your data:** in the built-in AI assistant and when you work through external AI services, that is, the 101 plugin for ChatGPT or an MCP connection. Two messages can cost different amounts. You can check your balance and usage history in the [**AI tokens** (AI-токены)](https://101-app.com/my-profile/info?tab=ai-tokens) section of your profile.

Each month a user receives an AI token package according to the plan. The limit applies within a single monthly window.

## Are AI tokens charged when you work through ChatGPT and other AI services

**Yes, they are.** When ChatGPT, Claude, or another AI service works with 101 through the [101 plugin for ChatGPT](../14-integrations/chatgpt-plugin.md) or an [MCP connection](../14-integrations/mcp.md), the conversation itself takes place in that service, while every request for your data is executed by 101 servers. They find projects, calculate totals, build tables, and create and change records. This server work is paid for with 101 AI tokens, just like the work of the built-in assistant.

Such work involves two independent meters:

- **101 AI tokens** are charged for every successfully completed call from the AI service to 101, both for reading and for changing data. The cost consists of a fixed part for the call itself, the request processing time, and the volume of data in the response. For one question of yours, the AI service may make several calls in a row, and each is counted separately.
- **Limits of ChatGPT or another AI service** are that service's own restrictions on the conversation: number of messages, choice of model, plan terms. 101 does not check, see, or use up these limits.

One meter does not replace the other. A paid ChatGPT subscription does not add 101 AI tokens, and a supply of 101 AI tokens does not raise ChatGPT limits.

If your available 101 AI tokens run out, the AI service receives an **Insufficient AI tokens** (Недостаточно AI-токенов) refusal from 101, including for a request that only reads data. Calls will work again once tokens become available: after [buying an AI token pack](../appendix/billing/ai-packs.md) or when the monthly package is credited. If a debt has built up, the monthly credit pays it off first. Charges for calls from external AI services appear in the same AI token charge history in your profile.

## Monthly package

- **Free**: 100,000 AI tokens per month.
- **Pro**: 500,000 AI tokens per month.
- **Pro+**: 1,000,000 AI tokens per month.

## When the package renews

On the free plan, the monthly window starts on the registration date. With an active subscription, it starts on the subscription renewal date. The unused remainder of the monthly package expires at the end of the current window and does not carry over. Missed months do not accumulate.

## Welcome bonus

Users who registered on or after October 22, 2026 (Moscow time) receive 500,000 AI tokens once, on their first balance request or first operation that spends tokens. The unused bonus carries over to the following months.

## Purchased tokens

Purchased AI tokens are stored separately from the monthly package, do not expire, and stay on the balance until they are spent.

## Charges and debt

The monthly package is spent first, then the welcome bonus, if there is one, and then purchased tokens. If the available tokens are not enough for an operation that has already started, the uncovered part of the cost becomes a debt. The next monthly credit pays off the debt first, so the remainder of the new package may be lower than the plan limit. Purchased tokens are added to the balance in full and are available for subsequent operations.

## Related guides

- Previous: [How to talk to the assistant and check results](voice-assistant.md)
- Chapter: [13. AI assistant](README.md)
- Workflow: [Automate with AI and integrations: assistant, MCP, ChatGPT, API, CRM and 1C](../workflows/09-ai-and-integrations.md)
- Workflow: [An AI agent for every department: how to make AI know your company from the inside](../workflows/10-ai-agent-across-departments.md)
- [All workflows, from lead to profit](../workflows/README.md) · [Interface index: buttons and sections](../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/integrations/ai-token-accrual-and-spending). Updated 2026-12-25. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
