---
title: "KPI action \"Unanswered call\""
description: "How to count unanswered outgoing calls to customers in KPI: who gets the unanswered call, and how to reward call attempts or penalize them."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Unanswered call"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23917-a4f6-7440-81b7-a6ca3410bbf4
updated: 2026-12-03
lang: en
---

# KPI action "Unanswered call"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to count unanswered outgoing calls to customers in KPI: who gets the unanswered call, and how to reward call attempts or penalize them.

The **Unanswered call** (Недозвон) action is counted for an outgoing call on a deal that the customer did not answer: they did not pick up, declined or were busy. With it you can reward attempts to reach a customer or penalize many empty calls. The action has no settings of its own: only the common conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and the scale.

## Who gets it and for what

- The points go to the employee who made the call.
- The manager was on the line: with **Call via my phone** (Позвонить через мой телефон) they answered the call from 101, and with **Call from the app** (Позвонить из приложения) 101 had already started dialing the customer. If the manager hung up while the customer's phone was still ringing, that is also an unanswered call.
- The call falls into the settlement period in which it started. An unanswered call has no duration threshold.

## What you need beforehand

- Connected 101 telephony — see "[How to connect MTS Exolve telephony in 101](../../../../14-integrations/telephony.md)".
- A call started with the **Call** (Позвонить) button in a deal: a call without a deal is not counted.
- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or head. Where pipeline settings are located is described in "[How to open pipeline settings](../../pipeline-settings.md)".
- A rule version that has not taken effect yet: the metrics of the current version cannot be changed; to make changes, create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in "[How performance (KPI) calculation works](../how-kpi-works.md)", how to filter actions with conditions in "[KPI metric conditions](../kpi-metric-conditions.md)", and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales calculate in "[KPI point scales](../kpi-score-scales.md)".

## How to add the metric

### On a computer

1. Open the CRM and the pipeline you need, click the **Edit pipeline** (Редактировать воронку) gear and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Calls** (Звонки) group, select **Unanswered call**.

![Open Action list in the New metric window, scrolled to the Calls group with five items](https://articles-api.101-app.com/api/media/files/513f961e-27c3-42f7-bbe7-6d59a9abee69/original)

4. If not all such calls should count, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный).
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if needed, choose a scale, for example **Per action**, in the **Type** (Тип) field choose **Reward** (Поощрение) or **Penalty** (Штраф), and enter the points.
6. Click **Save** (Сохранить).

![New metric window: Unanswered call, No more than once per deal turned on, reward of 1 point](https://articles-api.101-app.com/api/media/files/22aa5adc-f141-4052-8c85-6cb8f27e30d1/original)

### On a phone

1. Open the CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the section list.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Calls** (Звонки) group, select **Unanswered call**.

![Open Action list in the New metric window, scrolled to the Calls group with five items](https://articles-api.101-app.com/api/media/files/513f961e-27c3-42f7-bbe7-6d59a9abee69/original)

4. If not all such calls should count, in the **Only if** block tap **Add condition** (Добавить условие) and choose what to check, for example **Stage** or **Deal owner**.
5. In the **KPI points** block, turn on **No more than once per deal** if needed, choose a scale, for example **Per action**, in the **Type** field choose **Reward** or **Penalty**, and enter the points.
6. Tap **Save**.

![New metric window: Unanswered call, No more than once per deal turned on, reward of 1 point](https://articles-api.101-app.com/api/media/files/22aa5adc-f141-4052-8c85-6cb8f27e30d1/original)

## Calculation example

- **Reward for attempts.** **Unanswered call**, **Per action**, **Reward**, 1 point, **No more than once per deal** on. Over a week, a manager failed to get through 9 times on 4 deals — **4 KPI points**. Repeat attempts by this manager on the same deal add no points, so the score cannot be inflated with back-to-back calls.
- **Penalty.** **Unanswered call**, **Per action**, **Penalty**, 5 points, toggle off. 12 unanswered calls in a month — 12 × (−5) = **−60 KPI points**.

## When an unanswered call is not counted

- **A call without a deal.** For example, a call from a counterparty's card.
- **The manager did not answer their own phone** with **Call via my phone**. 101 did not call the customer — this is the **Manager did not pick up** (Менеджер не снял трубку) action.
- **The call did not start for a technical reason**, or the manager canceled a call from the app before the customer was dialed — this is **Connection failure** (Сбой связи).
- **An incoming call that nobody answered** is a **Missed incoming call** (Пропущенный входящий).

In the deal history, such a call is recorded as **Unanswered call**.

## Related guides

- Previous: [Call with a customer](call-with-customer.md)
- Next: [Missed incoming call](missed-incoming-call.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23917-a4f6-7440-81b7-a6ca3410bbf4). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
