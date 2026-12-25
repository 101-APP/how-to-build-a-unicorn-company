---
title: "How to record an agency fee and how shares are calculated"
description: "How to create a project agency fee, specify the payer and check the event. How the profit shares of the selected expense category are applied."
keywords: "101, construction ERP, renovation business software, Recording work, materials and money, Basics, Agency fee and shares"
section: "Recording work, materials and money / Basics"
source: https://101-app.com/help/app/accounting/event-basics/agency
updated: 2026-10-30
lang: en
---

# How to record an agency fee and how shares are calculated

[Contents](../../README.md) › [Recording work, materials and money](../README.md) › Basics

> How to create a project agency fee, specify the payer and check the event. How the profit shares of the selected expense category are applied.

An agency fee records a fee, bonus or cashback actually received in connection with a project. The payer may differ from the project's customer. It is a separate kind of income: its amount is not added to regular income or to the project balance.

**Agency income is distributed according to the rules of the expense category you selected when saving it:** the recipients and percentages are taken from the profit shares configured there.

## What to prepare

- Select the company and the project the fee relates to.
- Decide which of the project's expense categories the agency fee should be distributed by. In the project card, open **Expense categories** (Статьи расходов), choose **Edit** (Редактировать) on the category you need and check its profit shares: the **Difference between cost and price** (Разница себестоимости и цены) block must list the recipients and their percentages. The shares must add up to 100%. If necessary, save the category setting before creating the income.
- Make sure the actual payer is among the company's counterparties. Specify exactly the party the money came from, even if the project's customer is someone else.
- Prepare the amount, date, payment basis and a supporting file, if you have one.

![Expense category editor of the demo project: Difference between cost and price is turned on, the recipient Stanislav Karlovich Odintsov has 100%, markup is off.](https://storage.yandexcloud.net/site-101/content-media/public/b6e572b9e55a4eae797aed5549cb105445fa5332c74eac38aa620a88c9c44442/blog-body-desktop-760.webp)

## How to record an agency fee in the web version

1. Open the project, click **Add event** (Добавить событие) and choose **Income** (Поступление).
2. Switch the income type to **Agency fee** (Агентское вознаграждение). For a new agency fee, an **Expense category** (Статья расходов) selector appears in the project block.

![New 101 agency income form: the Agency fee type is selected, the Expense category field is still empty.](https://storage.yandexcloud.net/site-101/content-media/public/b83c9e9a5b645edef0745750553b29eb084d9d8e2ed18458c9ab03e6575cc745/blog-body-desktop-760.webp)

3. Check the project and select in the **Expense category** field exactly the category where the required profit shares are configured. The distribution of the agency fee is taken from the selected category; check your choice before saving.
4. Check the money recipient shown in the **To** (Кому) field. In the **From** (От кого) field, select the actual payer and enter the amount received.
5. Enter the date and a description of the basis. If needed, add a tag and a payment document.

![Agency income form: the expense category "Demo: agency income" is selected, with the payer, recipient, an amount of 3,000 ₽ and a demo description.](https://storage.yandexcloud.net/site-101/content-media/public/fcda1a688ca292f92b04fd13862d51c4cea2f928601562abc84b7459243c6b9a/blog-body-desktop-760.webp)

6. Click **Save** (Сохранить). Find the created event in the feed and check the income type, members, amount and status. Open the event details and check the calculated shares, if they are available to your role. If the event is awaiting confirmation, what you can do next depends on the permissions available to you.

![Card of a saved agency income with the status Awaiting confirmation and a Share recipients block: Stanislav Karlovich Odintsov, 100%, 3,000 ₽.](https://storage.yandexcloud.net/site-101/content-media/public/ff15648efe92532d62c3fd51f4408640845f8e535c1f4a262eb48eed5faba2d7/blog-body-desktop-760.webp)

## How shares are calculated

The distribution of an agency fee is configured in the **selected expense category of the project**. When income is created under this category, its **profit shares** apply: recipients and percentages are taken from the category setting. The markup shares of the same category are not applied to the agency fee.

The recipients, percentages and calculated amounts are fixed in the event itself when it is saved; the selected expense category is not stored in the income. Changing the shares in the expense category later does not recalculate old income automatically. If no expense category is selected on creation, or it has no profit share recipients, no automatic shares are created for that event.

## How to check the result

The agency fee appears as a separate event type. Its amount does not increase the regular project balance. If shares were calculated when the event was created, members with the corresponding permissions will see them in the card after saving; accounting for a confirmed event depends on its status.

## Common mistakes

- **You specified the customer instead of the payer.** In the **From** field, select the counterparty that actually transferred the fee.
- **You expected profit shares but there are none.** Check whether a project expense category was selected and whether profit shares are configured in it. Configuring shares in a category alone does not add them to an event created without a category.
- **You chose a different expense category.** For a new agency fee, choose a category with the agreed profit share recipients and percentages; the distribution is taken from it, not from the general project setting.
- **You need to pay the fee to another member.** Record the actual handover of money with a separate transfer. An agency fee describes receiving money, not paying it out. If you agreed to pay a designer from the whole estimate, first accrue the obligation with a report: [agency fee to a designer from the estimate and installment payouts](agency-from-estimate.md).

More: [how to configure profit shares in an expense category](../../09-finance/profit/shares.md) and [how to record regular project income](income.md).

## Related guides

- Previous: [Request funds from a customer](request-funds.md)
- Next: [Agency fee from the contract amount](agency-from-estimate.md)
- Chapter: [6. Recording work, materials and money](../README.md)
- Workflow: [Record work, materials and money: reports, transfers, income and approval](../../workflows/06-record-work-and-money.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/accounting/event-basics/agency). Updated 2026-10-30. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
