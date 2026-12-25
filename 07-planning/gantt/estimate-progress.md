---
title: "How to add progress to estimate items on the Gantt chart"
description: "Create a report with items from an estimate, enter the completed quantity and check the completion percentage on the Gantt chart in the 101 web version."
keywords: "101, construction ERP, renovation business software, Schedule and plan versus fact, Gantt chart, Estimate item progress"
section: "Schedule and plan versus fact / Gantt chart"
source: https://101-app.com/help/app/planning/gantt/estimate-progress
updated: 2026-10-01
lang: en
---

# How to add progress to estimate items on the Gantt chart

[Contents](../../README.md) › [Schedule and plan versus fact](../README.md) › Gantt chart

> Create a report with items from an estimate, enter the completed quantity and check the completion percentage on the Gantt chart in the 101 web version.

The progress of an estimate item on the Gantt chart is updated from reports. Create a report, add items to it through **From estimate** (Из сметы) and enter the completed quantity. 101 links this quantity to the plan and shows the completion percentage on the estimate item.

## What you need

- An estimate in the right project with items and planned quantities. If you do not have one yet, [create an estimate on the Gantt chart](gantt-estimate.md).
- Permission to create reports in this project.
- The actual quantity to include in the new report.

The 101 web version is shown below in the company owner's account. The percentage reflects the quantity for an item: for example, square meters completed or the share of a stage.

## 1. Open a report in the project

Open the project, go to **Events** (События) and click **Add event** (Добавить событие) → **Report** (Отчёт).

![Add event menu with the Report item in a 101 project](https://storage.yandexcloud.net/site-101/content-media/public/440e92e0b8f0f1e9dd45a22314ded8dae0c81eb958ae3ea5331c3b2ff10f6565/blog-body-desktop-1520.webp)

*Creating a report starts in the project's events.*

## 2. Add items from the estimate

Check the project and select an expense category for the report. Click **Add items** (Добавить позиции), then **From estimate**. Find the estimate and its items in the list.

The lower table shows the remaining quantity, the unit of measure, the prices available to you and a current completion indicator. Click **+** next to the item you want to report on: it appears in the upper table.

![Selecting items of the Comprehensive renovation and fit-out estimate: remaining quantity and completion indicators](https://storage.yandexcloud.net/site-101/content-media/public/d3470cf68d2ae1e62ac7ca6bceeef83783e069585f0f52e156c97037ffa55fe8/blog-body-desktop-1520.webp)

*The From estimate source shows the remaining quantity and the current progress.*

Be sure to select the item through **From estimate**. An item entered manually or added directly from a price list is not linked to the estimate item, even if the names match.

## 3. Enter the completed quantity

In the upper table, change **Qty** (Кол-во) to the quantity actually completed for this report. Check the unit of measure, prices and totals, then click **Done** (Готово).

When you add an item, 101 fills in the remaining quantity. If only part of the remainder has been completed, reduce it. In each new report, enter only the additional quantity: previously saved reports are already counted in the progress.

![An estimate item in a report: quantity 0.3 of a stage, totals and the Done button](https://storage.yandexcloud.net/site-101/content-media/public/9aaf44b5727fc3bf41a54f67969c91bff7333049793d96e72849d093dc746de8/blog-body-desktop-1520.webp)

*The upper table shows the completed quantity for the new report: 0.30 of a stage.*

## 4. Save the report

Select the report recipient, check the date and add a clear description of the completed work. Click **Save** (Сохранить) and make sure the report appears in the project events.

![Report form in 101: description, date, recipient field and Save button](https://storage.yandexcloud.net/site-101/content-media/public/40b0ef8baaffd25fb4a3d4c1ef1bbb0dde5008ae2a186b580a08bd0493e26a63/blog-body-desktop-1520.webp)

*Check the recipient, description and date before saving the report.*

No separate transfer is needed to update progress. The report records the completed quantity; record payment when it is actually made. Learn more about report fields in [How to report completed work](../../06-operations-and-accounting/event-basics/work-report.md).

## 5. Check progress on the Gantt chart

In the same project, open **Gantt chart** (График Ганта). Find the estimate and click the arrow to the left of its row to show the items. The items now show completion percentages and bars filled according to the completed quantity.

![Estimate items on the Gantt chart with filled bars and completion percentages](https://storage.yandexcloud.net/site-101/content-media/public/113f9c49dfa08d460f0bf204e2eebcb7f405c680de74877ce7d3d3f92088879f/blog-body-desktop-1520.webp)

*The expanded estimate shows completion bars and percentages for each item.*

## How the percentage is calculated

**Progress = sum of quantities from linked reports ÷ quantity in the estimate × 100%.**

Example: the estimate plans 100 m² and the first report states 30 m², so progress is 30%. If the next report adds another 20 m², the total becomes 50 m² and 50% completion. The second report must state exactly 20 m².

A saved linked report is also counted while it has the **Awaiting confirmation** (Ожидает подтверждения) status. Event confirmation and completion percentage are separate indicators.

The money plan and actual figures for cost and profit are described separately in [How to compare plan and actual for cost and profit](gantt-plan-fact.md).

## If the progress did not change

- **The item was added manually or from a price list.** A matching name does not create a link to the estimate. To count the quantity, select the **From estimate** source.
- **A different estimate or project was selected.** The quantity belongs to the estimate item you selected when creating the report. Check the source and the project.
- **The report has not been saved yet.** Filling in the table and clicking **Done** completes the item selection. The report itself is saved with the **Save** button.
- **The quantity includes previous reports again.** Check that the new report contains only the additional completed quantity.

For details on carrying over items and working with the remainder, see [How to report against an estimate without entering items again](../../05-pricing-and-estimates/estimates/estimate-to-report.md).

## Related guides

- Previous: [How to share the chart and turn off the public link](public-gantt.md)
- Chapter: [7. Schedule and plan versus fact](../README.md)
- Workflow: [Control money: balances, plan versus actual, profit and the Company Fund](../../workflows/07-control-money-and-profit.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/planning/gantt/estimate-progress). Updated 2026-10-01. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
