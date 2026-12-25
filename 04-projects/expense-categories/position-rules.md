---
title: "How to choose the allowed item sources"
description: "How to choose item sources in an expense category and link price-list-only mode with permission for manual items and rate changes."
keywords: "101, construction ERP, renovation business software, Projects and cost structure, Expense categories, How to choose the allowed item sources"
section: "Projects and cost structure / Expense categories"
source: https://101-app.com/help/app/projects/expense-categories/position-rules
updated: 2026-10-27
lang: en
---

# How to choose the allowed item sources

[Contents](../../README.md) › [Projects and cost structure](../README.md) › Expense categories

> How to choose item sources in an expense category and link price-list-only mode with permission for manual items and rate changes.

In an expense category, you can define where items for a report or estimate may be taken from. This helps agree on how the team works before events are created.

## Set up sources in the web version

1. Open the project → **Expense categories** (Статьи расходов).
2. On the category card, open the three-dot menu → **Edit** (Редактировать).
3. In the **Allowed item types for reports/estimates in the expense category** (Разрешенные типы позиций для отчета/сметы по статье расхода) block, check the four toggles: from the price list, from an estimate, actual, and from a QR receipt.
4. Leave the methods you need turned on and save the changes.

On a computer, the project sections are in the left column. In a phone browser, first open the project through **Projects and funds** (Проекты и фонды), then select **Expense categories** under its summary.

## What the sources mean

- **From price list** — items from a prepared price list.
- **From estimate** — items from an existing estimate.
- **Actual** — items added while the event is being filled in.
- **From QR receipt** — items obtained from a receipt.

## How to allow or forbid changing price list items

The sources also define how rates are handled. The **"price list items only"** mode is intended for working at approved price list rates without changing items. If the team needs to add manual items and change item data, including items taken from the price list, allow **Actual items** (Позиции по факту).

For "price list only" mode, leave **Items from price list** (Позиции из прайса) on and turn off **Items from estimate** (Позиции из сметы), **Actual items** and **Items from QR receipt** (Позиции из чека по QR). For a mode that allows editing price list items, turn on **Actual items** together with **Items from price list**.

### On a computer

1. Open the project → **Expense categories**, then the three-dot menu of the category → **Edit**.
2. For price list rates only, leave **Items from price list** on and turn the other three sources off.

![Expense category settings: price list on, estimate, actual items and QR off](https://articles-api.101-app.com/api/media/files/57071625-eb2c-4c17-80c6-29d75dec9a5f/original)

3. If you need to allow manual items and changes to price list items, turn on **Actual items** together with **Items from price list**. Choose the other sources according to your team's needs.

![Items from price list and Actual items turned on in the expense category settings](https://articles-api.101-app.com/api/media/files/756fffa6-8594-4b04-bc85-4ba616ee2eda/original)

4. Click **Save** (Сохранить). To verify, open the category for editing again and check the toggles.

### On a phone

Open the project → **Expense categories** to check an existing category. The screenshots below show the same parameters in the form for creating a new category inside a report; the new category in these frames has not been saved yet.

1. To open this form from a new report, select the project → **Events** (События) → "+" → **Report** (Отчёт) → **Expense category** (Статья расходов). Enter a new name in the search field and tap **Add category** (Добавить статью).
2. For price-list-only mode, leave **Items from price list** on, and turn off estimate, actual items and QR.

![New expense category: price list on; estimate, actual items and QR off.](https://articles-api.101-app.com/api/media/files/688adb91-36d4-42cc-8ac1-7f2ef2684b6e/original)

3. For a mode with manual items and changes to price list items, turn on **Actual items** together with the price list.

![New expense category: items from price list and actual items turned on.](https://articles-api.101-app.com/api/media/files/93e2d10a-1d64-4c18-b6c0-935c241b3b87/original)

Check the selected mode before creating. The button in this form is labeled **Create category** (Создать статью); editing an existing category uses **Save**. If you were only checking the parameters and do not want to create a category, close the new form with the cross.

This setting does not give a member access to amounts hidden by their role. For example, a contractor may work with the cost price available to them, while the customer price may remain unavailable. The owner's and partner's permissions are checked separately: what they see on their screen does not prove what an employee can do.

Changing an item price in a specific report and editing the shared price list are different actions. Permissions for the price list itself are described in the [guide to price list access](../../05-pricing-and-estimates/price-lists/permissions.md). How changed prices produce a discount and a markup is explained in the [guide with two report examples](../../09-finance/profit/profit-markup.md).

## Related guides

- Previous: [How to create and set up an expense category](expense-categories.md)
- Chapter: [4. Projects and cost structure](../README.md)
- Workflow: [Open a project in 101: customer, team, expense categories and price list](../../workflows/03-open-a-project.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/projects/expense-categories/position-rules). Updated 2026-10-27. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
