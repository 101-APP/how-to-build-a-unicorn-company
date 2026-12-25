---
title: "How to create and set up an expense category"
description: "Expense categories separate accounting within a project, such as labor, materials and transport. Choose item sources for estimates and reports and how profit accrues."
keywords: "101, construction ERP, renovation business software, Projects and cost structure, Expense categories, How to create and set up an expense category"
section: "Projects and cost structure / Expense categories"
source: https://101-app.com/help/app/projects/expense-categories/expense-categories
updated: 2026-11-08
lang: en
---

# How to create and set up an expense category

[Contents](../../README.md) › [Projects and cost structure](../README.md) › Expense categories

> Expense categories separate accounting within a project, such as labor, materials and transport. Choose item sources for estimates and reports and how profit accrues.

An expense category helps separate accounting within a project: for example, into labor, materials and transport. Its settings define which item sources are allowed for estimates and reports, and how profit is accrued.

## An expense category is a type of work or cost, not a stage

Expense categories classify accounting by type. For example: "Labor", "Materials", "Engineering works", "Painting works". The name can be general or specify the line of work — this does not turn the category into a construction stage.

In 101, one stage is set up as one separate estimate within a project. The expense category answers the question "what type of work or cost is this?", while the stage estimate holds its planned items, quantities and cost. Even identical names of a category and an estimate do not mean they are the same thing. Read more: [how projects, stages and estimates are related](../../05-pricing-and-estimates/estimates/create-estimate.md).

## Create a category in the web version

1. Open a project and select **Expense categories** (Статьи расходов). On a computer, the section is in the left column of the project card; in a phone browser, it is in the list under the project summary.
2. Click the add button at the top of the page, then **Add category** (Добавить статью).
3. Enter a name. You can click one of the examples: **Labor** (Работы), **Materials** (Материалы) or **Transport expenses** (Транспортные расходы).
4. Check the allowed item types: **Items from price list** (Позиции из прайса), **Items from estimate** (Позиции из сметы), **Actual items** (Позиции по факту), **Items from QR receipt** (Позиции из чека по QR).
5. To create a category without a markup, leave the toggles in the **Profit accrual and distribution methods** (Способы начисления и распределения прибыли) block off. The percentage markup fields are described below.
6. Click **Create category** (Создать статью) and check that the new card appears in the list.

![Creating the Labor expense category in the mobile web version](https://articles-api.101-app.com/api/media/files/29480177-408b-5a63-a281-eb0041bca8e4/variants/886e0c02-b562-5e78-ad06-504f1e20d85a)

*The name and allowed item types are set at creation.*

## Change settings

On the category card, open the three-dot actions menu and select **Edit** (Редактировать). Change the fields you need and click **Save** (Сохранить). To discard unsaved changes, close the form with the cross.

When you turn on **Markup percentage** (Наценка в процентах), fields for the markup rate and for adding a share recipient appear. Turning the toggle on does not complete the setup by itself: fill in the fields that appear.

## When a report has both a cost price and a customer price

- **The project tracks profit as the difference between cost price and price.** The report uses two fields: the cost price is the amount paid to the contractor or supplier, and the customer price is the amount billed to the customer. Field visibility also depends on the member's permissions.
- **Difference tracking is turned off.** The separate customer price field is hidden, and only the cost price remains. This suits a tradesperson who works alone and does not track a separate difference: the whole amount for their work is due to them as the contractor.
- **The report is created in the Company Fund.** For internal expenses, only the cost price is recorded. There is no separate customer price: a company does not earn money from itself.

To check the setting, open a project → **Expense categories** → the category → **Edit**. In the **Profit accrual and distribution methods** block, check **Difference between cost and price** (Разница себестоимости и цены). For separate tracking, turn it on, set up the share recipients and save the category. **Markup percentage** is a separate setting and does not replace difference tracking.

### Why does a report have one field instead of two (cost price / price)?

The phrases "there is no cost price field", "there is no price field" or "I only see one amount" may describe the same situation: you expect two fields, but the report has one. In this case, first check whether you are creating the report in a project or in the Company Fund, and then whether the expense category tracks the difference between cost price and price.

When difference tracking is off, only the cost price field remains. The Company Fund also uses only the cost price: a separate customer price is not needed. If the report is created in a project and difference tracking is on, but the second field is still missing, check the member's role and access with the project manager. The name of the "missing" field alone does not mean the cause is permissions.

### If the customer is virtual or not invited, is only the cost price counted?

No. A placeholder or virtual customer whom you have not yet invited to the app does not by itself switch a report to cost-price-only accounting. When you create a report in a project, the separate **Cost price** (Себестоимость) and **Customer price** (Цена заказчику) fields depend on the **Difference between cost and price** setting of the selected expense category. It makes no difference whether the customer has been invited.

For example, if you see one amount instead of two in a report on completed work, check this setting in the expense category. With the setting off, only the cost price remains; with it on, you can record the customer price separately, including with a virtual customer. You do not need to invite the customer to get the second field.

Next: [report on completed work](../../06-operations-and-accounting/event-basics/work-report.md), [materials purchase report](../../06-operations-and-accounting/event-basics/materials-report.md), [report from an estimate](../../05-pricing-and-estimates/estimates/estimate-to-report.md) or [internal expenses of the Company Fund](../../09-finance/company-fund/fund.md).

## How to check the result

The card shows the name, the allowed item types and markup information. For example, for a "Labor" category without a markup, check that only the item sources your team needs are allowed.

## Deletion in the web version

The category menu in the web version contains **Edit**. If there is no separate delete command, do not try to substitute it by changing financial data. Do not replace deletion with zeroing amounts or renaming: these are different actions. If you need to delete a category, ask support about the available way to do it.

## Related guides

- Previous: [How to copy expense categories from another project](copy-categories.md)
- Next: [How to choose the allowed item sources](position-rules.md)
- Chapter: [4. Projects and cost structure](../README.md)
- Workflow: [Open a project in 101: customer, team, expense categories and price list](../../workflows/03-open-a-project.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/projects/expense-categories/expense-categories). Updated 2026-11-08. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
