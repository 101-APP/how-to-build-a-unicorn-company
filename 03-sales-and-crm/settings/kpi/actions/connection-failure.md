---
title: "KPI action \"Connection failure\""
description: "Which calls 101 treats as a connection failure, who gets the Connection failure action in KPI, and how to set up a tiered penalty for frequent failures."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Connection failure"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23939-69e5-77dc-8b63-7332b346531b
updated: 2026-12-03
lang: en
---

# KPI action "Connection failure"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> Which calls 101 treats as a connection failure, who gets the Connection failure action in KPI, and how to set up a tiered penalty for frequent failures.

The **Connection failure** (Сбой связи) action is counted for an outgoing call on a deal that did not take place: 101 could not start it, or the manager canceled the call before the customer was dialed. The action has no settings of its own: only the common conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and the scale.

## Who gets it and for what

101 treats as a failure an outgoing call that never reached a conversation, for example if:

- the telephony operator did not accept the call request;
- with **Call from the app** (Позвонить из приложения), the call could not be opened in the app or dialing the customer could not be started;
- on a call from the app, the line dropped while dialing, before the customer answered. If the customer had already answered, it is a **Call with a customer** (Разговор с клиентом);
- on a call from the app, the manager never connected to the call;
- on a call from the app, the manager canceled the call before 101 started dialing the customer.

The points go to the employee who started the call. If no employee is specified for the call, they go to the deal owner at the time the call ended. The call falls into the settlement period in which it started.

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
3. Open the **Action** (Действие) list and, in the **Calls** (Звонки) group, select **Connection failure**.

![Open Action list in the New metric window, scrolled to the Calls group with five items](https://articles-api.101-app.com/api/media/files/513f961e-27c3-42f7-bbe7-6d59a9abee69/original)

4. If not all such calls should count, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный).
5. In the **KPI points** (Баллы KPI) block, choose **Tiers** and **For the whole tier** (За всю ступень).
6. In the first row, the **Actions** (Действий) field shows "up to …": this value cannot be edited and adjusts to the threshold of the next row. If there should be no points before the first threshold, leave **KPI points** in the first row empty.
7. In the next row, enter the threshold in the **Actions from** (Действий от) field. New rows are added by **Add tier** (Добавить ступень).
8. In each row, choose **Reward** (Поощрение) or **Penalty** (Штраф) and enter the points; if the rows already contain values, replace them with your own.
9. Click **Save** (Сохранить).

![New metric window: Connection failure, Tiers scale — For the whole tier, penalty of 1 from 5 actions](https://articles-api.101-app.com/api/media/files/d8828e08-121c-4a55-93eb-cf28dfc0e1f8/original)

### On a phone

1. Open the CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the section list.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Calls** (Звонки) group, select **Connection failure**.

![Open Action list in the New metric window, scrolled to the Calls group with five items](https://articles-api.101-app.com/api/media/files/513f961e-27c3-42f7-bbe7-6d59a9abee69/original)

4. If not all such calls should count, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный).
5. In the **KPI points** (Баллы KPI) block, choose **Tiers** and **For the whole tier** (За всю ступень).
6. In the first row, the **Actions** (Действий) field shows "up to …": this value cannot be edited and adjusts to the threshold of the next row. If there should be no points before the first threshold, leave **KPI points** in the first row empty.
7. In the next row, enter the threshold in the **Actions from** (Действий от) field. New rows are added by **Add tier** (Добавить ступень).
8. In each row, choose **Reward** (Поощрение) or **Penalty** (Штраф) and enter the points; if the rows already contain values, replace them with your own.
9. Tap **Save** (Сохранить).

![New metric window: Connection failure, Tiers scale — For the whole tier, penalty of 1 from 5 actions](https://articles-api.101-app.com/api/media/files/d8828e08-121c-4a55-93eb-cf28dfc0e1f8/original)

## Calculation example

**Connection failure**, **Tiers** → **For the whole tier**, settlement period of one month. First row (**Actions** — "up to 4") with no points, **Actions from** 5 — **Penalty** 1. **No more than once per deal** is off: otherwise repeat failures by one employee on the same deal would not be counted.

- 2 failures in a month — **0 KPI points**: isolated failures do not affect points.
- 6 failures — **−1 KPI point**: a signal that the manager's calls often drop or get canceled.

## When a connection failure is not counted

- **The customer did not answer.** This is an **Unanswered call** (Недозвон), including when the manager hung up after the customer's phone had already started ringing.
- **The manager did not answer their own phone** with **Call via my phone** (Позвонить через мой телефон) — this is **Manager did not pick up** (Менеджер не снял трубку).
- **Expecting failures on incoming calls.** An unanswered incoming call is a **Missed incoming call** (Пропущенный входящий).
- **Zero points.** Zero cannot be entered: a field with zero stays empty. An empty field in the first row means 0 points before the first threshold. In the other rows, enter points or delete the extra row with the trash icon.
- **A call without a deal** is not counted.

In the deal history, such a call is recorded as **Call did not take place** (Звонок не состоялся).

## Related guides

- Previous: [Missed incoming call](missed-incoming-call.md)
- Next: [Manager did not pick up](manager-did-not-pick-up.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23939-69e5-77dc-8b63-7332b346531b). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
