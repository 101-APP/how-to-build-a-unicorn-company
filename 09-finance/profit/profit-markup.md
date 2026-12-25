---
title: "How discount, markup, and profit are calculated in a report"
description: "How to add a discount or markup to report items, how the percentage next to a crossed-out amount is calculated, and where to check permission to change price list prices."
keywords: "101, construction ERP, renovation business software, Balances, profit and the company fund, Profit, Discount, markup and profit"
section: "Balances, profit and the company fund / Profit"
source: https://101-app.com/help/app/finance/profit/profit-markup
updated: 2026-10-27
lang: en
---

# How discount, markup, and profit are calculated in a report

[Contents](../../README.md) › [Balances, profit and the company fund](../README.md) › Profit

> How to add a discount or markup to report items, how the percentage next to a crossed-out amount is calculated, and where to check permission to change price list prices.

The percentage next to a crossed-out amount shows how much the cost of the items has changed relative to the original rates. This instruction describes how the percentage is calculated, how to change prices, and where to check editing access.

## What the percentage next to an amount means

If you chose items from a price list when creating a report and changed their cost, 101 compares the current amount with the original amount of those items. The original amount is shown crossed out. A minus means a discount, a plus means an increase in cost, that is, a markup relative to the original amount.

Next to **Amount to recipient** (Сумма получателю) the cost is compared, and next to **Amount to customer** (Сумма заказчику) the customer price. Changing one field does not mean the other changes. The original prices are saved when items are added to an event: a later change to the price list itself does not make them a new basis for comparison.

**Change percentage = (current amount − original amount) / original amount × 100%.** On the badge the result is rounded to a whole percent. This is a percentage of the total amount of the selected side of the report, not a simple average of the percentages of individual rows.

The comparison uses the same item quantities: the price changes, not the volume of work performed. When checking a report, take into account all its items and their quantities.

## How to check where the percentage came from

First determine which amount the percentage refers to: the recipient's or the customer's. Open the report items and compare the current values with the original ones. For the amount to the recipient, check the cost; for the amount to the customer, the customer price.

The percentage is calculated from the overall total of the corresponding side of the report. The amount of the other side is not part of this calculation. You cannot tell from a single overall percentage which row was changed: check the prices and quantities of all items.

## How to add a discount or markup in a report

Check that the [right price list is attached](../../04-projects/project-settings/project-price.md) to the project, that the items have original prices, and that the selected [expense category](../../04-projects/expense-categories/expense-categories.md) allows items from the price list. To change prices, the category rule must also allow manual items (**Actual items**, Позиции по факту). To change an existing report, you need access to edit the event.

### On a computer

Shown below is the browser version of 101 in the company owner's account. For the training example, items from the price list and actual items are both allowed; [the procedure for setting up the category](../../04-projects/expense-categories/position-rules.md) is described separately.

![Price list items and actual items are enabled in the expense category settings](https://articles-api.101-app.com/api/media/files/756fffa6-8594-4b04-bc85-4ba616ee2eda/original)

1. Open the project → **Events** (События) → **+ Event** (+ Событие) → **Report** (Отчёт). Select an expense category. For an already created report, open it and click the pencil **Edit event** (Редактировать событие).
2. In a new report, click **Add item** (Добавить позицию). In the bottom panel **Project price list** (Прайс-лист проекта), select **From price list** (Из прайс-листа), a category, and the item you need. In an existing report, open its items.
3. Set the quantity in the top table. Double-click the **Cost price** (Себ-ть) or **Price** (Цена) cell you need, enter the new value, and finish with the Enter key. For a customer discount, change **Price**; **Cost price** changes the accrual to the recipient.

![Editor of a price list item in a report: quantity 1, cost 16,800 instead of 21,000, price 22,400 instead of 28,000](https://articles-api.101-app.com/api/media/files/73bdb6fc-19c6-4f29-9467-229645beb2a7/original)

To give a discount, enter a price below the original; to add a markup, above the original. Change the field that corresponds to the side of the settlement you need.

4. Click **Save** (Сохранить) in the item editor to return to the report form. Check the description, recipient, and totals, then click **Save** in the main form. Saving the items and saving the event are two different steps.
5. Open the saved report and compare the current and crossed-out amounts.

![Saved report card: a minus 20 percent discount and crossed-out original amounts](https://articles-api.101-app.com/api/media/files/2fb683b7-a469-4d74-8ede-e051699c7ed2/original)

If the current amount is higher than the original, the report shows a positive percentage. It indicates a markup relative to the original rates of the selected items.

![Saved report card: a plus 20 percent markup and crossed-out original amounts](https://articles-api.101-app.com/api/media/files/36aa66ff-7658-4d05-8fee-3521d420011d/original)

The examples show saved reports without payment with the status **Awaiting confirmation** (Ожидает подтверждения). Giving a discount does not mean money has already been transferred.

### On a phone

Shown below is the browser version of 101 on a phone in the company owner's account. To change price list rates, a category that allows actual items is used. The illustration shows the parameters when creating a new category; this is the form before saving.

![New expense category: price list items and actual items are enabled.](https://articles-api.101-app.com/api/media/files/93e2d10a-1d64-4c18-b6c0-935c241b3b87/original)

1. Open the saved project report and tap the round pencil button **Edit event**. For a new report the path starts in the project: **Events** → the **+** button → **Report**.
2. In the form, open **Items** (Позиции), then tap the name of the price list item you need. The **Item** (Позиция) form opens.
3. Specify the quantity and change the **Cost price** (Себестоимость) or **Price** field available to you. To give the customer a discount, change their price. Changing the cost affects the amount to the recipient.

![Item form for Delivery in Moscow: quantity 1, cost 16,800, price 22,400.](https://articles-api.101-app.com/api/media/files/43717993-8d10-4003-b054-7c6f5a6e809f/original)

For a discount, lower the price relative to the original; for a markup, raise it. Change the cost and the customer price separately, depending on which amount needs adjusting.

4. Tap **Save** in the item form, then **Done** (Готово) in the list of items to return to the main report form. Check the total and tap the final **Save** for the event itself.
5. Reopen the report and check the sign of the percentage next to the amount you need. When the cost goes down, it is negative.

![Saved report with −20% marks and crossed-out price list amounts.](https://articles-api.101-app.com/api/media/files/036034a7-de8c-4823-a023-2155d74b1847/original)

When the cost goes up, a positive percentage is shown: a markup relative to the saved original rates.

![Saved report with +20% marks and crossed-out price list amounts.](https://articles-api.101-app.com/api/media/files/218e4880-8e5c-43cf-8d58-6a4ec31b6fa2/original)

Both examples are saved without payment. Field visibility depends on the member's role; the company owner's screen does not mean all members have the same permissions.

## Why a discount or markup is not shown

- The item was added manually, the original price list price was not saved, or the original amount is zero. For a reliable comparison, use an item from the price list with a positive original price.
- The customer price was changed while you are checking the amount to the recipient, or vice versa. Check the corresponding field.
- The item changes have not yet been saved in the event itself. Finish editing and reopen the report.
- The difference is too small: if it rounds to 0%, the percentage badge is not shown.
- A bulk change percentage is applied to the current price. If, after a discount, you increase the resulting price by the same percentage, the original price will not be restored. To return to the original rate, enter its value.

## Where to check settings and access

The mode of working with price list rates is set in the expense category: price list items only, for working without changing them; manual items allowed, for changing item data, including items taken from the price list. Details: [how to allow or forbid changing price list items](../../04-projects/expense-categories/position-rules.md). A member works only with the fields available to their role.

[Price list editing permissions](../../05-pricing-and-estimates/price-lists/permissions.md) apply to the price list itself. Changing the general price list and changing the price of an item in a particular report are different actions. If report editing is unavailable, check your [permissions for the event and project](../../02-team-and-access/access/permissions.md) with your manager.

## How this percentage, profit, and category markup differ

The percentage next to a crossed-out amount compares the cost of items with the original prices. **The difference between the customer price and the cost** is another calculation: for example, with a price of 1,000 ₽ and a cost of 700 ₽, the difference is 300 ₽.

The **Markup percentage** (Наценка в процентах) in an expense category is charged additionally according to the category settings. For example, a base of 100 ₽ and a 60% markup give a total of 160 ₽. This is a separate setting, not a badge of a price change relative to the price list. Do not add profit to the price a second time: it is already included in the difference between price and cost.

## In the phone app

1. Open a report or estimate and compare the amount to the recipient, the amount to the customer, and the separate markup.
2. To check the setting, open the project → **Expense categories** (Статьи расходов) → the category you need.
3. For an overall selection, open the event history and filter by project and reports.

For example, a price of 100 and a 60% markup give a total of 160. Do not add profit to the price a second time: it is already included in the difference between price and cost. Visibility of information depends on the member's access.

## How to get a detailed earnings analysis

If you need a breakdown by types of work, categories, stages, or several projects rather than a single calculation, use the [101 plugin in ChatGPT for analytics tailored to your question](../../14-integrations/chatgpt-plugin.md). Specify the period, the indicator you need, and the level of detail. The assistant can rely on the information that is entered into the records and available through the connection.

First clarify what counts as earnings: the difference between price and cost, the separate markup, or the company's share after distribution. An accrued amount and money already received are not the same thing. Ask it to show the calculation and the source transactions; if there is not enough data for the breakdown you need, the answer should say so explicitly.

## Related guides

- Next: [Profit and markup shares](shares.md)
- Chapter: [9. Balances, profit and the company fund](../README.md)
- Workflow: [Control money: balances, plan versus actual, profit and the Company Fund](../../workflows/07-control-money-and-profit.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/finance/profit/profit-markup). Updated 2026-10-27. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
