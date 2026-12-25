---
title: "Estimate vs report vs income vs transfer: what's the difference"
description: "How an estimate, report, income and transfer differ. How to keep records in any currency and convert amounts when settlements use several currencies."
keywords: "101, construction ERP, renovation business software, Recording work, materials and money, Basics, Estimate, report, income and transfer"
section: "Recording work, materials and money / Basics"
source: https://101-app.com/help/app/accounting/event-basics/event-types
updated: 2026-12-25
lang: en
---

# Estimate vs report vs income vs transfer: what's the difference

[Contents](../../README.md) › [Recording work, materials and money](../README.md) › Basics

> How an estimate, report, income and transfer differ. How to keep records in any currency and convert amounts when settlements use several currencies.

Choose the event type according to the fact you want to record: a calculation of future work, completed work or materials, receiving money or handing it over.

## In the web version

- **Estimate** (Смета) — a preliminary calculation.
- **Report** (Отчёт) — completed work or purchased materials.
- **Income** (Поступление) — receiving money.
- **Transfer** (Перевод) — handing money to a recipient.

1. Determine what actually happened.
2. Choose the corresponding type when creating the event.
3. Check the project or Company Fund, members, date and amounts.
4. After saving, check the status. Do not add a payment again if it has already been recorded by a separate transfer.

If the action is missing, check which company is selected and whether you have permissions for this data.

## How a report differs from a transfer

A report records that work was done or materials were bought and how much it cost. A transfer records that money was handed to a recipient. A created report does not mean you have settled with the tradesperson: how much you owe them is shown by the difference between their reports and transfers.

The video works through this with one example: work without payment, full settlement, an advance before work starts and the remaining debt after partial payment.

[Video for this guide](https://articles-api.101-app.com/api/media/files/4dbefb3f-2269-4ff2-9a07-b0b1de82ed24/original)

*Video: how a report differs from a transfer and how debt and overpayment arise from them. 2 minutes 22 seconds, with sound.*

## Which currency to use for records in 101

You can keep records in any currency in 101. Event amounts are entered as numbers without choosing a currency. If all settlements are in one currency, enter amounts as they are. For example, when keeping records in Uzbek sums (UZS), an income of 1,000,000 sums is entered as the number 1,000,000. The same rule applies to rubles (RUB), US dollars (USD), euros (EUR), tenge (KZT) and other currencies.

### How to account for settlements in several currencies

If you have transactions in different currencies, agree on one main accounting currency. In 101 event accounting, the main currency is not configured separately and is not chosen when recording an event: amounts are saved as numbers. Before recording an income, report or transfer, manually convert the amount into this main currency at the rate you apply to the transaction. The event amount is the result of the conversion. In the description of an income or report, and in the purpose of a transfer, state the actual amount and currency. If necessary, add the rate applied and its date so the calculation can be checked.

101 uses the numeric event amounts in calculations. There is no automatic conversion by exchange rate. If you record 100 dollars and 8,500 rubles as the numbers 100 and 8,500 in a single ruble ledger, the totals will add different currencies as identical units.

### Example: you received 100 dollars, records are kept in rubles

Suppose a rate of 85 rubles per 1 US dollar applies to the income. Then 100 USD × 85 = 8,500 rubles.

- **Income amount** — 8,500.
- **Income description** — "Received 100 US dollars (USD). Rate: 85 rubles per dollar".

The same rule applies to an expense report and a transfer. The numeric amount reflects the equivalent in the main accounting currency, and the text preserves the actual amount and currency of the transaction. If the report total is made up of items, the cost of each item must also be in the main accounting currency.

How to create each event is described in the help center: [receiving money](income.md), [purchase report](materials-report.md), [transfer of accountable funds](transfer.md).

## Related guides

- Previous: [Check, confirm or reject an event](approve.md)
- Next: [Report a materials purchase](materials-report.md)
- Chapter: [6. Recording work, materials and money](../README.md)
- Workflow: [Record work, materials and money: reports, transfers, income and approval](../../workflows/06-record-work-and-money.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/accounting/event-basics/event-types). Updated 2026-12-25. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
