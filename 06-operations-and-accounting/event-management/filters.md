---
title: "How to find events and get totals for selected conditions"
description: "For example, to find fastener expenses, choose reports and type \"fasteners\". Markup is shown separately; a filtered total need not equal the overall balance."
keywords: "101, construction ERP, renovation business software, Recording work, materials and money, Working with events, Find events and get totals"
section: "Recording work, materials and money / Working with events"
source: https://101-app.com/help/app/accounting/event-management/filters
updated: 2026-11-03
lang: en
---

# How to find events and get totals for selected conditions

[Contents](../../README.md) › [Recording work, materials and money](../README.md) › Working with events

> For example, to find fastener expenses, choose reports and type "fasteners". Markup is shown separately; a filtered total need not equal the overall balance.

For example, to find fastener expenses, choose reports and type "fasteners". Take the displayed markup into account separately; the total of a filtered selection does not necessarily equal the overall balance.

## In the phone app

1. Open **Event history** (Историю событий) or **Events** (События) of a project and tap the filter.
2. Choose the period, type, status, counterparty, project, Company Fund or tags you need. Combine several conditions if necessary.
3. Refine the result with the search bar, for example by the name of the work or material.
4. Check which conditions are applied before comparing the total with the balance of the whole project.

## In the web version

History filters help narrow the event list to the project, members, type or status you need.

1. Open the project → **Events** and click the filter button. For a different selection, you can open events from a counterparty card or the Company Fund.
2. Fill in the available fields: for example, project, member, tags, event type or status.
3. Apply the selected conditions and check the result. If the event you need is missing, broaden the search conditions.

The set of fields depends on which section the history was opened from. An already set project or member context may limit the choice.

## What "Do not affect balance" means

The **Do not affect balance** (Не влияют на баланс) filter shows events associated with the selected counterparty that do not change their own or accountable balance. In **My profile** (Моём профиле) these are your events; in another counterparty's card, theirs. Authoring an event does not by itself mean money is accrued to the author.

### Which events fall here

- **Reports created by the selected counterparty for another recipient,** if the author has no non-zero markup or profit share in that report.
- **Estimates created by the selected counterparty.** An estimate is a preliminary calculation; by itself it does not change the balance.
- **"Agency fee" events where the selected counterparty is listed as the payer** but has no non-zero share of that fee.

A zero share amount is not considered participation in the distribution. For a counterparty in the "Customer" category, this group of events is not populated.

### Example: you created a report for another person

You entered a report on a tradesperson's work. The tradesperson is listed as the recipient, and you do not take part in the distribution of markup or profit for this report. Such a report will appear for you under **Do not affect balance**: you created it, but it does not accrue money to you and does not change your accountable balance. At the same time, the report may affect the project balance and settlements with the tradesperson or other members.

### How it differs from unconfirmed and rejected events

**Do not affect balance** is a selection by a person's role in the event, while **Unconfirmed, rejected events** (Неподтверждённые, отклонённые события) is by review status. These are different conditions: the same report can match both. A zero total of the list does not by itself mean that its events are among **Do not affect balance**.

#### On a computer

In the web version, open **My profile** → **Events and balances** (События и балансы). On the **Events** tab, choose **Do not affect balance** in the filter row. For another person, open events from their card: the filter will apply to the selected counterparty.

![The Do not affect balance filter selected in the profile's event filter row on a computer](https://articles-api.101-app.com/api/media/files/4c9e7067-f91f-4920-804c-60d8a81c1595/original)

#### On a phone

In the phone browser, open **My profile** → **Events and balances**. On the **Events** tab, choose **Do not affect balance**. If the label is not visible, scroll the filter row horizontally. For another person, open events from their card: the filter will apply to the selected counterparty.

![The Do not affect balance filter selected in the profile's event filter row on a phone](https://articles-api.101-app.com/api/media/files/0759c90e-44ef-4fd8-b21e-1ece3fa0dbdd/original)

## Do you need to export events and consolidate them in Excel?

If you want to find entered transactions by project, member or material, start by filtering events in 101. A separate file is not required to view such a selection. The set of available conditions depends on the platform and the section the history was opened from.

### Example: monthly expenses in the phone app

Open the events of the project you need, select the month period and the event type matching your task, for example reports. If needed, narrow by counterparty or tags. Check the dates and applied conditions. A report on work or materials and a money transfer are different events; do not add them up as one and the same payment.

### Example: find fastener expenses

In the phone app, choose reports and narrow the search with the word "fasteners". Make sure the records found belong to the right project and period. Searching by name depends on how the material is specified in the events; the absence of a match does not prove there was no expense.

In the web version, use the fields available in the open filter. Do not carry over a set of conditions from the phone app automatically: the entry point may already limit the project or member.

## What the result means and when you need a file

You will get a list of events matching the applied conditions. If a total is shown next to it, check what it means and the markup displayed: the total of a selection is not necessarily equal to the overall balance. Arbitrary calculations in your own spreadsheet are a separate task.

If you need a document for a period, [choose the period, the data set and the document format](../../10-documents-and-files/documents/formats.md). To hand it to a customer, use the [project report instructions](../../10-documents-and-files/documents/project-report.md); compare its contents with the selection you need before sending.

## Related guides

- Previous: [Delete and restore events](deleted.md)
- Next: [How to use tags for rooms, expenses and payment methods](tags.md)
- Chapter: [6. Recording work, materials and money](../README.md)
- Workflow: [Record work, materials and money: reports, transfers, income and approval](../../workflows/06-record-work-and-money.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/accounting/event-management/filters). Updated 2026-11-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
