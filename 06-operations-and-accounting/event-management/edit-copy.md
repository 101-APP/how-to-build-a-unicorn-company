---
title: "How to edit or copy an event"
description: "How to fix or duplicate an event and create a similar report or estimate for another project, taking into account its price list and expense category rules."
keywords: "101, construction ERP, renovation business software, Recording work, materials and money, Working with events, Edit or copy an event"
section: "Recording work, materials and money / Working with events"
source: https://101-app.com/help/app/accounting/event-management/edit-copy
updated: 2026-11-16
lang: en
---

# How to edit or copy an event

[Contents](../../README.md) › [Recording work, materials and money](../README.md) › Working with events

> How to fix or duplicate an event and create a similar report or estimate for another project, taking into account its price list and expense category rules.

Editing corrects an existing record. The **Duplicate** (Дублировать) command immediately creates another event and opens its card, so keep this in mind to avoid recording one transaction twice.

## Why you can't simply change the project and category in a report or estimate

If you need a similar estimate or report for another project, create a separate event there. Changing the project and expense category in an existing record does not by itself recalculate the items against another price list or make them allowed for the selected category.

- **Projects may have different price lists.** In another project's price list, the same work may have a different price or cost. Some items may be missing. [Which price list is used in a project](../../04-projects/project-settings/project-price.md)
- **Expense categories have different rules.** For example, one category allows ad-hoc items, while another permits only items from the price list. Even categories with the same name may have different settings. [Which item sources are allowed](../../04-projects/expense-categories/position-rules.md)

### How to create a similar event with the AI assistant

[Open the 101 AI chat](https://101-app.com/my-profile?openAssistant=1)

State the source report or estimate, the target project name and the expense category if you know it. A sample request for an estimate:

> Take the items and quantities from the "Kitchen finishing" estimate of the "Forest" project. Create a separate estimate in the "Garden" project under the "Finishing works" category. Use the "Garden" project's price list. If an item is not in the price list or does not fit the category, ask me what to do.

For a report, ask to create a separate report with the same list of items and specify the actual quantities and amounts for the new project. Check the project, category, items and total before confirming. Creating a new event requires permissions in the target project.

## In the web version

### Edit an event

1. Open the event and click the pencil button **Edit event** (Редактировать событие), if it is available.

   ![Cards of the source estimate and its new copy with edit buttons in 101](https://articles-api.101-app.com/media/site-101/content-media/public/23cc46849d8f2e60e5aa09ba681f21f0533598a4074b86b59bacc03955e4a90d/blog-body-desktop-1520.webp)

2. Correct the permitted fields. Check the project, members, date, items and amounts.

3. Click **Save changes** (Сохранить изменения), then check the data and status in the card.

### Change prices in bulk in a report or estimate

You can change the price or cost of several items of the current event at once.

1. Open editing of the report or estimate with the pencil button, then click **Edit items** (Изменить позиции).

   ![Report edit form with the Edit items and Save changes buttons](https://articles-api.101-app.com/media/site-101/content-media/public/d1481112da447112c422fc2c9a3a8e0f6ce4ad1a17308a6fc9f5812dfd19f91f/blog-body-desktop-1520.webp)

2. **First tick the items you need with the checkboxes on the left of the table.** To select all rows, use the checkbox in the table header. After selection an action bar appears; click **Change prices** (Изменить цены) on it.

   ![Two estimate items selected with checkboxes; the Change prices button is visible at the bottom](https://articles-api.101-app.com/media/site-101/content-media/public/0f927c1ae94d712fc3d554fbaf69e0009ebb1958a028cadb239da8cb1a37a617/blog-body-desktop-1520.webp)

   ![Two report items selected with checkboxes; a bar with the Change prices button has appeared](https://articles-api.101-app.com/media/site-101/content-media/public/23695d7de6dc2035b092c8c783a94ba758a702b4dc6a4efb69707b83bd60b30a/blog-body-desktop-1520.webp)

3. Choose **Increase** (Увеличить) or **Decrease** (Уменьшить), then specify what to change: **Price** (Цена), **Cost** (Себ-ть) or **Price and Cost** (Цена и Себ-ть). Set the size of the change, choose percent **%** or **units** (ед.) and a rounding option. **The change applies to the selected rows of the current event.** For example, to increase only the price by 10%, choose **Increase**, **Price**, the value 10, **%** and **No rounding** (Без округления). Click **Apply** (Применить).

   ![Bulk price change form for two selected items: a 10% price increase and the Apply button](https://articles-api.101-app.com/media/site-101/content-media/public/5e8df442f9c1c2bd05e77228e4ff8d0b5f9372e5abdfffc2c97513cc508ac899/blog-body-desktop-1520.webp)

4. Check the new values in the table and click **Done** (Готово) to return to the event form.

   ![Changed estimate item prices 275 and 385, total 33,000 and an active Done button](https://articles-api.101-app.com/media/site-101/content-media/public/421fd6641f4824472e4b9eb90df20585e8fe1f4289a87dc793b4b7751af66e75/blog-body-desktop-1520.webp)

5. Click **Save changes**, then check the prices, amounts and status in the card. **Apply** or **Done** alone is not enough to save the event.

   ![Estimate editing with new prices and the Edit items and Save changes buttons](https://articles-api.101-app.com/media/site-101/content-media/public/e07fc3770e589af7e012735bb9bd89fb2c8575ae0d714466f298585ee6bed67c/blog-body-desktop-1520.webp)

In the training example, the prices of 250 and 350 were raised to 275 and 385. The costs of 180 and 240 and the quantity of 50 m² each did not change: the amount to the customer grew from 30,000 to 33,000, the amount to the recipient stayed at 21,000, and profit grew from 9,000 to 12,000. The saved result is shown below next to the source estimate.

### Create a copy

1. Open the **Event actions** (Действия с событием) menu and choose **Duplicate**.

   ![Estimate actions menu with the Duplicate item](https://articles-api.101-app.com/media/site-101/content-media/public/eb846cb3d54b5e3c047e02656eaa7575cdcdf50a26d06e2ddd36f6b2cbf8a730/blog-body-desktop-1520.webp)

2. Wait for the message **Event duplicated** (Событие продублировано) and for the new record's card to open.

3. Open editing of the copy, correct the data of the new transaction in this project and save the changes.

4. Check the status of the copy and the required confirmation. If the copy was created by mistake, delete it after checking that it really is the new record.

![The source estimate for 30,000 and a separate saved copy for 33,000 with prices of 275 and 385](https://articles-api.101-app.com/media/site-101/content-media/public/69aa211900402db0d22b3b656f57b9b5cd0774fe8457ed98aee09313871ef340/blog-body-desktop-1520.webp)

Whether editing and duplication are available depends on your permissions for the event.

Before saving, compare the amounts with the items, and afterwards with the event card. The total customer amount field in the form may differ from the calculation of the rows: do not confirm the event until you find out why they differ.

## Related guides

- Next: [Custom event fields](fields.md)
- Chapter: [6. Recording work, materials and money](../README.md)
- Workflow: [Record work, materials and money: reports, transfers, income and approval](../../workflows/06-record-work-and-money.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/accounting/event-management/edit-copy). Updated 2026-11-16. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
