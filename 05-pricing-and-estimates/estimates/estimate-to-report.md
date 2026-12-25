---
title: "How to report against an estimate without re-entering items"
description: "Do not add a transfer just to close a report: it must reflect a payment that actually took place."
keywords: "101, construction ERP, renovation business software, Price lists, templates and estimates, Estimates, How to report against an estimate without re-entering items"
section: "Price lists, templates and estimates / Estimates"
source: https://101-app.com/help/app/prices/estimates/estimate-to-report
updated: 2026-11-15
lang: en
---

# How to report against an estimate without re-entering items

[Contents](../../README.md) › [Price lists, templates and estimates](../README.md) › Estimates

> Do not add a transfer just to close a report: it must reflect a payment that actually took place.

Do not add a transfer just to close a report: it must reflect a payment that actually took place.

## Why a report has one field instead of two (cost price / price)

"No cost price", "no price" and "one field instead of two" may mean the same thing: the report has no separate entry for the two amounts. First check where you are creating the report and whether the expense category tracks the difference between cost price and price. If it is off, only the cost price field remains; this also suits a tradesperson who works alone without a separate difference. The Company Fund always records only the cost price: a company does not earn money from itself. If the report is in a project, difference tracking is on, but the second field is missing, check the member's access. Read more: [when cost price and price are shown and where to check the setting](../../04-projects/expense-categories/expense-categories.md).

## The estimate is the stage plan, the reports are its execution

In 101, one stage is set up as one estimate. The estimate holds the planned items and quantities, and reports containing items from it reflect the work actually completed or materials actually purchased for that stage.

If a stage is done in parts, record in each report only the actual quantity of the corresponding part. Do not carry over the whole planned quantity again: check the remaining amount for the item. Creating an estimate by itself does not mean the stage is completed or paid.

To keep the link between plan and actual, select items from the estimate of the relevant stage. Read more: [how to organize project stages through estimates](create-estimate.md).

Set planned start dates for estimate items in advance. In a report, go by the actual work start dates. On the [Gantt chart](../../07-planning/gantt/gantt.md), items within a report go from earliest to latest; without a date of its own, the report's start date is used. The report card and the export of a single report use the saved row order. In the web version, you can change it manually when editing items.

## In the phone app

1. Open **Event history** (Историю событий) on the home screen or the **Events** (События) section in the project.
2. Find the estimate you need and tap **Add report** (Добавить отчёт).
3. Specify the recipient of the money — the contractor who did the work.
4. Check the carried-over items and quantities: the report should contain the completed work.
5. If the money has already been handed over, add the actual transfer and save the report with the transfer. If payment will come later, save the report without a transfer.

![Creating a report based on an estimate in the 101 app](https://101-app.com/img/help/posts/partner/faq/accounting/saving-advance-payment/1.png)

*Illustration from the mobile app guide.*

## On a computer in the web version

You can add items from an estimate of the selected project to a report. Enter the quantity actually completed before saving the event.

1. In the project, open **Events** → **Add event** (Добавить событие) → **Report** (Отчёт). Check the project and select an expense category.
2. Click **Add items** (Добавить позиции) and open **From estimate** (Из сметы). Open the estimate you need in the list. In the table, check the items, prices, remaining quantity and progress indicator.
3. Click the add button next to the item you need. Enter the quantity of work actually completed or materials purchased. Check the prices and the report total.
4. Add a description, date and any supporting files, then save the report.

If the **From estimate** source is unavailable, check the selected project and the category rules. The presence of an item in an estimate does not by itself confirm that it has been completed.

If the choice of item sources is not visible in a phone browser, select the items on a computer. Check the amounts in the saved report card.

## Related guides

- Previous: [How to speed up estimating a typical project](repeated-project.md)
- Next: [How to transfer items from a file or text and check the recognition](insert-file.md)
- Chapter: [5. Price lists, templates and estimates](../README.md)
- Workflow: [Record work, materials and money: reports, transfers, income and approval](../../workflows/06-record-work-and-money.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/prices/estimates/estimate-to-report). Updated 2026-11-15. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
