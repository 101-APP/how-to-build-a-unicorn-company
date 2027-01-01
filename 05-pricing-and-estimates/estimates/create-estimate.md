---
title: "How to create an estimate and what its total consists of"
description: "An estimate shows the preliminary cost of work and does not by itself change the project balance. Prepare quantities and a price list for the calculation."
keywords: "101, construction ERP, renovation business software, Price lists, templates and estimates, Estimates, How to create an estimate and what its total consists of"
section: "Price lists, templates and estimates / Estimates"
source: https://101-app.com/help/app/prices/estimates/create-estimate
updated: 2026-12-25
lang: en
---

# How to create an estimate and what its total consists of

[Contents](../../README.md) › [Price lists, templates and estimates](../README.md) › Estimates

> An estimate shows the preliminary cost of work and does not by itself change the project balance. Prepare quantities and a price list for the calculation.

An estimate shows the preliminary cost of work and does not by itself change the project balance. Prepare quantities and a price list for the calculation.

## How projects, stages and estimates are related

Choose the size of a stage to match the way you work: set up a large stage as an estimate with many items, and a small or short stage as an estimate with a few items. In the Gantt chart, create a separate estimate for each stage. The number of items varies, but the principle stays the same: one estimate is one stage. Expense categories denote types of work and cost and do not create stages.

## How the order of items is determined

When preparing an estimate, plan the work on the [Gantt chart](../../07-planning/gantt/gantt.md) right away and set a start date for each item. Within an estimate, items on the chart go from earliest to latest. If an item has no date of its own, the estimate's start date is used. When the start day is the same, the saved row order is taken into account.

The estimate card and the PDF or Excel export of a single estimate use the saved row order. In the web version, you can set it manually when editing items. Start dates do not change this order.

**An Estimate event is the calculation for a single stage or work section, not a ready estimate for the whole project.** A project brings the site together. If you are used to keeping one Excel file with all the work, imagine that in 101 each such part of the file becomes a separate **Estimate** (Смета) event, and the overall result is gathered into a combined estimate. Do not move all project items into one event.

The video shows the same principle with three estimates — "Demolition", "Electrical" and "Finishing": why a section in 101 is set up as a separate estimate and how the combined estimate gathers them into one file. The works and amounts in the video are illustrative.

[Video for this guide](https://articles-api.101-app.com/api/media/files/f3af14e7-c47c-4f61-89ce-94e2b5fa9c26/original)

*Video: why each section or stage in 101 is set up as a separate estimate and how to gather them into a combined estimate. 1 minute 21 seconds, with sound.*

Divide the work so that for each section it is clear what needs to be done and who is responsible for it: by stages, types of work, or the sections of different crews and contractors. For example, create separate **Estimate** events for plastering, building partitions and installation work. Choose the section size to suit your work: one event can have many items or just a few. If necessary, assign each section to a specialist and approve their calculation separately.

**The expense category is a different field.** It shows the type of work or cost inside an event, for example "Labor" or "Additional expenses", but does not create a stage by itself. Write the name of the specific stage in the description of the **Estimate** event.

![Example of how several Estimate events look in a combined estimate](https://articles-api.101-app.com/api/media/files/8f49adb0-3d1f-5044-a77b-5c68a31fa379/variants/3af93d36-3da1-597a-a82a-b112e10441ae)

*Example of how several separate estimates look in a project's combined calculation.*

An estimate contains the planned composition, quantities and cost of the work and materials of its stage. Give a clear stage name in the estimate description. As the work progresses, record actuals with [reports containing items from this estimate](estimate-to-report.md), not by re-entering the same items with no link to the plan.

For an overall calculation for the site, the separate stage estimates are gathered into a [combined estimate document](combined-estimate.md). The overall document merges the calculations but does not cancel stage-by-stage accounting against the original estimates.

An expense category is a type of work or cost, not a stage. For example: "Labor", "Materials", "Engineering works", "Painting works". It determines which type an accounting record belongs to and which rules apply to it. A stage is set up as a separate estimate, and a tag serves as an additional label for search. Even if the names of an expense category and an estimate match, they are different entities. The "one stage, one estimate" principle describes how work is organized in 101, not a universal definition of a construction stage.

## In the phone app

1. On the home screen, tap "+" and select **Estimate**.
2. Select the customer and the project you need. If a context choice is shown, use **In project** (В проекте).
3. Select a suitable expense category, for example "Labor".
4. In the **Items** (Позиции) field, tap **Select** (Выбрать), open **Price list** (Прайс-лист) and check the works.
5. Enter quantities and tap **Done** (Готово).
6. In the **Description** (Описание) field, write the stage name, for example "Plastering works".
7. Check the calculation and tap **Save** (Сохранить).

Further approval depends on your permissions: the estimate may be sent to the project manager for review. Do not treat saving as approval.

Create a separate estimate for each stage. Record completed work with reports containing items from the estimate of the corresponding stage. Stage estimates can be gathered into a combined document.

[Combined estimate](combined-estimate.md) · [Report from an estimate](estimate-to-report.md)

![Estimate in the 101 app](https://101-app.com/img/help/posts/partner/first-steps/creating-estimate/1.png)

*Illustration from the mobile app guide.*

## On a computer in the web version

Create an event of the **Estimate** type to assemble the planned list of work and materials and check the cost before the work starts.

1. Open **Events** (События) of the project you need, click **+ Event** (+ Событие) and select **Estimate**. Check the project and expense category, for example "Labor", and fill in the available participant fields.
2. Click **Add item** (Добавить позицию) to open the **Estimate items** (Позиции в смете) window. To enter items yourself, use **New item** (Новая позиция), if the action is available. The lower block shows the project's price list; in the training project shown, none is attached.
3. Check the name, quantity, unit of measurement, cost price and price of each item, then both totals — at cost price and at the customer price.
4. Click **Save** in the **Estimate items** window to return to the main form. Give the stage name in the description, check the date, project, expense category, recipient and both amounts. Click the separate **Save** button in the estimate form. Then open the saved card and verify the items, quantities, cost price, price and status. In the training example, the estimate has the status "Awaiting approval" (Ожидает подтверждения): saving does not mean approval.

![Estimate item with a quantity of 10 m², a cost price of 100 and a price of 150 rubles per unit](https://articles-api.101-app.com/media/site-101/content-media/public/e4d12271fe97afbc0b26395006060c27e2bf8b39234b041b53fa9c223c3e3a2c/help-body-responsive-original-1920.webp)

![Main form of the training estimate before saving, with both amounts and the selected recipient](https://articles-api.101-app.com/media/site-101/content-media/public/7dfd48d6745748664308a39e40f98f9e8525ee0a81e2aa0d63b5fe46c16e330d/help-body-responsive-original-1920.webp)

![Reopened training estimate with a 10 m² item and the Awaiting approval status](https://articles-api.101-app.com/media/site-101/content-media/public/f506e80bc9df973c7267824fce439dc891f2cdf7b0a61a081d0a38808c2f9361/help-body-responsive-original-1920.webp)

The available item sources depend on the category rules: the price list, estimates and manual items can be allowed separately.

If the sources are not visible in a phone browser when adding items, select the items on a computer. After saving, the estimate can be opened from a phone. Compare the amounts in the rows and in the saved card: the total field of the form may differ from the sum of the items.

## Related guides

- Previous: [How to build a combined estimate and download the document](combined-estimate.md)
- Next: [How to add items from a price list, template, another estimate or manually](estimate-items.md)
- Chapter: [5. Price lists, templates and estimates](../README.md)
- Workflow: [Price the work: price list, templates and stage estimates in 101](../../workflows/04-price-and-estimate.md)
- Workflow: [Construction estimate from a 3D model](../../workflows/11-estimate-from-3d-model.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/prices/estimates/create-estimate). Updated 2026-12-25. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
