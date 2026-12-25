---
title: "Agency fee as a percentage of the contract amount"
description: "How to accrue an agency fee from the contract amount in 101: a 100,000 ₽ report, zero to the customer, three partners' shares, partial payouts and the balance owed."
keywords: "101, construction ERP, renovation business software, Recording work, materials and money, Basics, Agency fee from the contract amount"
section: "Recording work, materials and money / Basics"
source: https://101-app.com/help/app/accounting/event-basics/agency-from-estimate
updated: 2026-09-30
lang: en
---

# Agency fee as a percentage of the contract amount

[Contents](../../README.md) › [Recording work, materials and money](../README.md) › Basics

> How to accrue an agency fee from the contract amount in 101: a 100,000 ₽ report, zero to the customer, three partners' shares, partial payouts and the balance owed.

> **Just 10% of the estimate can be half of your profit.** Always work out the benefit: whether to take such a job and how much you will have left after the agency fee.

If you agreed to pay an agent a percentage of the contract amount, calculate the fee in rubles and accrue it with a separate report. In the example the contract amount equals the estimate price, **1,000,000 ₽**, the rate is **10%** and the agency fee is **100,000 ₽**. You can create the report at the start of the site, then pay in installments and track the remaining debt.

Below is a verified example in the 101 web version, in the account of the owner of Forge Construction. Names, members and amounts are for demonstration; the actions available depend on your role.

## How a profitable report covers the agency loss

The price of the work for the customer is 1,000,000 ₽. The cost without the agency fee is 800,000 ₽. The difference is 200,000 ₽. After a 100,000 ₽ fee to the agent, the three partners together are left with 100,000 ₽.

![Diagram styled as event cards: a 100,000 ₽ report to the agent with zero to the customer gives −100,000 ₽; work worth 1,000,000 ₽ at a cost of 800,000 ₽ gives +200,000 ₽. 100,000 ₽ of the profit covers the minus, 100,000 ₽ remains for the partners. The agent is accrued 100,000 ₽, each partner about 33,333 ₽.](https://storage.yandexcloud.net/site-101/content-media/public/4c133d9e8ea86211f4bbcee37d0cecd8ef48ce82bb34a10c6de9fb3fc82240bd/blog-body-desktop-760.webp)

These are **two separate reports**. The first accrues 100,000 ₽ to the agent and 0 ₽ to the customer, so the company's result is **−100,000 ₽**. The second accrues 1,000,000 ₽ to the customer for completed work at a cost of 800,000 ₽, so it gives **+200,000 ₽**. Of this 200,000 ₽, the first 100,000 ₽ covers the minus of the first report. The remaining 100,000 ₽ is distributed among the partners: 33,340 ₽, 33,330 ₽ and 33,330 ₽.

**The agent got half of the pre-agency profit, as much as the whole company of three.** Each partner earned about a third of what the agent who brought in the site did. This is accrued earnings, not money already received. The difference between price and cost cannot be called net profit if taxes and overheads have not yet been accounted for.

> **Do not give away your profit.** Promising a percentage of the estimate without calculating your margin is a costly mistake: here 10% of the estimate ate 50% of the profit, and you split the remaining half three ways. Improve your financial literacy: keep price, cost, shares and actual payments in 101. Consider a transparent agreement to pay the agent out of profit, agreeing on the calculation base in advance.

## What to prepare

Agree with the agent on the amount and payment dates, what the calculation base consists of and how the fee changes if the estimate changes. Calculate manually: **1,000,000 × 10 / 100 = 100,000 ₽**. This is a percentage of the estimate price, not of the profit; 101 does not derive this fixed amount from the estimate automatically.

The agent must be among the company's counterparties. In the example, a separate counterparty in the "Employee" category was created without an invitation. In the screenshots it is named "Demo Designer — agency from estimate"; in this guide it acts as the agent. For details on working with counterparties and their settlements, see the [help article on counterparty balances](../../09-finance/balances/contact-balances.md).

![Card of the demo designer before the agency fee is accrued.](https://storage.yandexcloud.net/site-101/content-media/public/60757ce1bc6ccf92a1275db93cc7b95d0f9a332cd4f1c83c5a6bcda4281b7e8e/blog-body-desktop-760.webp)

## 1. Configure who bears the agency expense

In the project, open **Expense categories** (Статьи расходов) and choose **Edit** (Редактировать) on the category you need. Turn on **Difference between cost and price** (Разница себестоимости и цены) and add the share recipients: the partners who bear the agency expense. In the example: 33.34%, 33.33% and 33.33%, 100% in total. Save the category and check the setting by reopening it.

Apply the same distribution scheme to the work reports. You can use one category, as in the example, or separate categories with agreed shares. The setting applies to the events of the corresponding category; it does not mean an automatic calculation from the whole profit of the site. For more, see [expense categories](../../04-projects/expense-categories/expense-categories.md).

![Expense category editor: the difference between cost and price is turned on and three share recipients are specified.](https://storage.yandexcloud.net/site-101/content-media/public/b013ec5061ed7e4197efa20782c6be07d7b133f530ee104a4029c10da5eaedec/blog-body-desktop-760.webp)

## 2. Create a report to the agent for the full amount

In the project, open **Events** (События) → **Add event** (Добавить событие) → **Report** (Отчёт). Choose the category with the configured shares and set the agent as the recipient. In the amount to the recipient enter **100,000 ₽**, in the amount to the customer enter **0 ₽**. Add a clear description of the accrual and click **Save** (Сохранить).

A customer amount of 0 ₽ means that this report does not charge the customer any additional payment. It is not a privacy setting. Do not choose **Agency fee** (Агентское вознаграждение) under income: [agency fee](agency.md) records money that you receive.

![Completed report form with the designer as recipient, an amount of 100,000 ₽ and a zero customer amount.](https://storage.yandexcloud.net/site-101/content-media/public/51da40e55f8dc902688120e903624fea09e0dd22c9fbb3910855f5e81dba593a/blog-body-desktop-760.webp)

## 3. Check the status and the negative distribution

Open the saved event. In the example it was first awaiting confirmation; the company owner clicked **Confirm** (Подтвердить), after which the status became **Confirmed by partner** (Подтверждено партнёром). Confirm only if you have the corresponding permission.

The report difference is **0 − 100,000 = −100,000 ₽**. In the **Profit** (Прибыль) block, the expense is distributed among the partners: −33,340 ₽, −33,330 ₽ and −33,330 ₽. The agent, as the report recipient, is accrued a fixed 100,000 ₽; there is no need to assign the agent 10% of a negative profit.

![Saved report to the designer with the status Confirmed by partner and negative shares of −33,340 ₽, −33,330 ₽, −33,330 ₽.](https://storage.yandexcloud.net/site-101/content-media/public/fd138912d9cd777239cedc7924504efd9cdf5ee1b67c46b577e0fc6a569dfc06/blog-body-desktop-760.webp)

## 4. Record the work and compare earnings

When the work is actually done, create a work report. In the demo report, 800,000 ₽ is accrued to the recipient and 1,000,000 ₽ to the customer. The same expense category and the same shares of the three partners are used.

![Completed work report form with a cost of 800,000 ₽ and a customer price of 1,000,000 ₽.](https://storage.yandexcloud.net/site-101/content-media/public/413e6f7025eedf7402292e6a7c1af0e28f8a7678453ac28e645e4984e1041f87/blog-body-desktop-760.webp)

After saving and confirmation, the work report gave **+200,000 ₽** of distributable difference. It covered the −100,000 ₽ agency fee, so the result of the two reports for the partners is **100,000 ₽**. At the start of the site, before profit is earned, the negative shares remain an expense; future profit is not guaranteed.

![Two confirmed reports: profit from work 200,000 ₽ and agency fee −100,000 ₽; three positive shares are shown on the right.](https://storage.yandexcloud.net/site-101/content-media/public/797bd0bd13ec48170b66ef87f5fd220160d9ba9ecb7018e279a0c465932b786e/blog-body-desktop-760.webp)

On the **Members** (Участники) tab you can check your own balances. In the demo, partners are accrued 33,340 ₽, 33,330 ₽ and 33,330 ₽. A negative own balance shows the amount still to be paid to the member; it does not mean the member has already received the money. Record payments and accountable funds separately.

![Members of the demo project: own balances of two partners −33,330 ₽ and of the designer −70,000 ₽.](https://storage.yandexcloud.net/site-101/content-media/public/466ec5a75584a0b65cf39744c500a6a51f384f2fffb17786319967eda1a8553d/blog-body-desktop-760.webp)

## 5. Pay in installments and track the agent's balance

**One report is the whole obligation; individual transfers are the actual payouts.** The 100,000 ₽ report can be created at the start of the site. Do not create a new agency report for each payout: otherwise you will accrue the debt again.

To record money actually handed over, create a **Transfer** (Перевод) in the same project. Check the sender, select the agent as the recipient, the type **Payment or advance for the project** (Оплата или аванс по проекту) and the payout amount, for example 30,000 ₽. Save the event and complete the confirmation available to you. Creating a record in 101 does not by itself send money to a bank.

![Form for a 30,000 ₽ transfer to the designer with the type Payment or advance for the project.](https://storage.yandexcloud.net/site-101/content-media/public/ad74e79d6011e53c1eef659d88f93180a562b4b7da3e7873bd9a18d4c673d0bb/blog-body-desktop-760.webp)

Open the agent counterparty → **Balances** (Балансы) and check the specific project. In the example, after the confirmed payout of 30,000 ₽ the own balance changed from −100,000 ₽ to **−70,000 ₽**, and **Profit not received** (Прибыли не получено) was **70,000 ₽**. This is the remainder to be paid.

![Designer balances: Profit not received 70,000 ₽ and own balance for the project −70,000 ₽.](https://storage.yandexcloud.net/site-101/content-media/public/f69f79aa7cbfe4c656f1d03564e37f48b8e829cfac6d3c7e8e2d9207ac6282d3/blog-body-desktop-760.webp)

Record the next actual payout with a transfer for this project again. For example, another 20,000 ₽ will reduce the calculated remainder from 70,000 ₽ to 50,000 ₽ if there are no other accruals or payouts. The overall company balance may include other projects, so do not use it instead of checking this site.

## Important limitation: zero does not guarantee that the event is hidden

In a check using the owner's View mode "For customer", the profit was hidden, but the agent report with a 0 ₽ customer amount **remained in the list**. This view mode is not signing in as a real customer and does not prove all the rules of their access. Do not count on an event being hidden automatically because of a zero amount.

The description may also remain visible: in the demo screenshot, the text of the work report contains the cost. Do not write internal financial information in a description meant for the customer. Check visibility taking into account the actual role and access settings.

![Feed in the View mode "For customer": the agency report with an amount of 0 ₽ is visible, the profit block is absent.](https://storage.yandexcloud.net/site-101/content-media/public/5334d954a085e9f6a0768c98bf231b22ddfab9ab88f22c24e9958fbec35a0ac0/blog-body-desktop-760.webp)

## Why it is worth agreeing on a percentage of profit

With the same pre-agency profit of 200,000 ₽, a rate of 10% of that base gives the agent **20,000 ₽** and leaves the partners together **180,000 ₽**, about 60,000 ₽ each. Compare that with 100,000 ₽ to the agent at a rate of 10% of a million-ruble estimate.

Agree in advance which expenses you deduct and what you consider profit. In this comparison the base is the profit before deducting the agency fee, to avoid a circular calculation. Work transparently with agents: record the base, share, dates and confirmed payouts. For further analysis, see [orders from an interior design agent and the agency scheme](https://101-app.com/blog/zakazy-ot-dizaynera-interyera-kak-podkatit).

## Common mistakes

- Confusing a percentage of the estimate with a percentage of the profit.
- Assigning the agent a share of negative profit instead of a fixed amount to the report recipient.
- Not configuring the shares of the partners who bear the agency expense.
- Leaving the event without the required confirmation and expecting the balance to change.
- Creating a new report for each partial payout and doubling the accrual.
- Treating accrued earnings as money already received.
- Expecting that a change to the estimate will automatically recalculate a manually accrued agency fee.
- Considering a zero customer amount a guarantee that the event is hidden.

## Related guides

- Previous: [Agency fee and shares](agency.md)
- Chapter: [6. Recording work, materials and money](../README.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/accounting/event-basics/agency-from-estimate). Updated 2026-09-30. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
