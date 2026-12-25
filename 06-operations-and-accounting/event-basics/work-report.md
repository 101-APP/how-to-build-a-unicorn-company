---
title: "How to report completed work"
description: "A report records completed work, a transfer records payment. If an advance was already recorded by a separate transfer, do not add the same payment again."
keywords: "101, construction ERP, renovation business software, Recording work, materials and money, Basics, Report completed work"
section: "Recording work, materials and money / Basics"
source: https://101-app.com/help/app/accounting/event-basics/work-report
updated: 2026-12-25
lang: en
---

# How to report completed work

[Contents](../../README.md) › [Recording work, materials and money](../README.md) › Basics

> A report records completed work, a transfer records payment. If an advance was already recorded by a separate transfer, do not add the same payment again.

A report records completed work, a transfer records payment. If an advance was already recorded by a separate transfer, do not add the same payment again.

The report itself does not mean the person who did the work has been paid: how much you owe them is shown by the difference between their reports and the transfers to them. The video works through this with one example, with debt, an advance and an overpayment.

[Video for this guide](https://articles-api.101-app.com/api/media/files/4dbefb3f-2269-4ff2-9a07-b0b1de82ed24/original)

*Video: how a report differs from a transfer and how debt and overpayment arise from them. 2 minutes 22 seconds, with sound.*

## Why the report has one field instead of two (cost / price)

"No cost", "no price" and "one field instead of two" can mean the same thing: the report does not have separate entry of two amounts. First check where you are creating the report and whether accounting for the difference between cost and price is turned on in the expense category. If it is off, only one cost field remains; this also suits a tradesperson who works alone without a separate difference. In the Company Fund only the cost is ever recorded: a company does not earn from itself. If the report is in a project, difference accounting is turned on and there is no second field, check the member's access. More: [when cost and price are shown and where to check the setting](../../04-projects/expense-categories/expense-categories.md).

If you are creating the report in a browser, check **View mode** (Режим просмотра) in the user menu. In the **For customer** (Для заказчика) option, the cost is hidden on your screen, and in the **For contractor** (Для подрядчика) option, the customer price is hidden. Choose **Normal mode** (Обычный режим) and open the report again. If the field does not appear, check the expense category setting and your permissions as described above.

## In the phone app

1. Tap **+** → **Report** (Отчёт), choose **To project** (В проект), the customer and the project.
2. Choose an expense category for the completed work.
3. In the **Items** (Позиции) field, tap **Select** (Выбрать), open **Price list** (Прайс-лист), tick the completed work and enter the quantities. Tap **Done** (Готово).
4. Set the person who actually did the work as the recipient, including yourself if you did the work.
5. Check the amounts available to you: the customer price is shown if difference accounting is turned on in the expense category and the member's permissions allow it. Write a description and attach photos of the result.
6. If the money has already been handed to the person who did the work, tap **Add payment to recipient** (Добавить оплату получателю) and check the transfer. If there was no payment, save the report without a transfer.
7. Save the event and check its confirmation.

## In a browser on a computer

1. Open the project → **Events** (События) → **+ Event** (+ Событие) → **Report**. The project is filled into the form.
2. Choose an **Expense category** (Статью расходов) for the completed work.
3. Click **Add item** (Добавить позицию). In the bottom panel **Project price list** (Прайс-лист проекта), choose **From price list** (Из прайс-листа), a category and the item you need. In the upper table, double-click the quantity, enter the completed volume and finish with the Enter key. Click **Save** (Сохранить) to return to the report form.
4. Choose the **Recipient** (Получателя), check the quantities and the cost and price fields available to you. Fill in **Description** (Описание), check the date and time.
5. If you only need a record of completed work, click **Save** in the main report form. Add a linked payment only if money is actually handed over; do not record an already entered payment again.
6. Open the saved report. Check the amounts, items and status available to you. If confirmation is available to you and the data is correct, click **Confirm** (Подтвердить).

The available item sources depend on the expense category settings. For attachments, the form has **Add files to event** (Добавить файлы к событию).

## In a phone browser

Open the project → **Events**, tap the add button and choose **Report**. On a narrow screen, the project, expense category, description, date, recipient and amounts are available. If the source list is not visible in the item picker window, continue picking items on a computer.

## How the order of report items is determined

It is more convenient to set planned work dates in advance in the estimate on the [Gantt chart](../../07-planning/gantt/gantt.md). For report items, use the actual start dates. Within a report, items on the chart go from earliest to latest. If an item has no date of its own, the report start date is used. When the start day is the same, the saved row order is taken into account.

In the report card and when exporting a single report to PDF or Excel, the saved row order is used. In the web version you can set it manually while editing items. Start dates do not change this order.

## How to add a discount and understand the percentage next to the amount

If the cost of the report items differs from the saved original price list prices, a struck-through amount and a percentage of change may appear next to the total. A discount is shown with a minus sign, an increase with a plus sign. Different fields are compared for the amount to the recipient and the amount to the customer.

Open the [guide to discounts and markup in a report](../../09-finance/profit/profit-markup.md): it has both examples, an explanation of the original amount and [how to check the percentage of change](../../09-finance/profit/profit-markup.md).

## Related guides

- Previous: [Issue accountable funds](transfer.md)
- Next: [Record income and advances](income.md)
- Chapter: [6. Recording work, materials and money](../README.md)
- Workflow: [Record work, materials and money: reports, transfers, income and approval](../../workflows/06-record-work-and-money.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/accounting/event-basics/work-report). Updated 2026-12-25. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
