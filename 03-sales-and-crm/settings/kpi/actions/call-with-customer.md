---
title: "KPI action \"Call with a customer\""
description: "How to award KPI points for a completed incoming or outgoing call on a deal, set a minimum call duration and not count repeats."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Call with a customer"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23903-9a88-7203-8f8a-bd15c20b0553
updated: 2026-12-03
lang: en
---

# KPI action "Call with a customer"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to award KPI points for a completed incoming or outgoing call on a deal, set a minimum call duration and not count repeats.

The **Call with a customer** (Разговор с клиентом) action awards KPI points for every completed call on a deal through 101 telephony — incoming or outgoing. A call is completed if a conversation started: the customer answered an outgoing call, or an employee took an incoming one. This is the only action in the **Calls** (Звонки) group for which you can set a minimum duration: for example, count only conversations of a minute or more.

## Who gets it and for what

- The points go to the employee who talked to the customer: on an outgoing call, the one who called; on an incoming call, the one who took it. The deal owner gets no points for someone else's conversation.
- The call falls into the settlement period in which it started.
- A call is counted once. If the telephony operator sends the result later, for example the duration, 101 updates the same record instead of adding a second one.
- Duration is the time of the conversation itself. 101 takes it from the telephony operator's result, and if there is no result, counts from the answer to the end of the call: on an outgoing call from the customer's answer, on an incoming call from the employee's answer. The duration stays zero only if the call has neither a result nor these timestamps.
- The **Deal owner** (Ответственный) condition does not decide who gets the points: it only filters calls by who was handling the deal at the time of the call. Ivan's call on Anna's deal with the condition "Deal owner: Anna" is credited to Ivan.

## What you need beforehand

- Connected 101 telephony — how to connect it is described in "[How to connect MTS Exolve telephony in 101](../../../../14-integrations/telephony.md)". Calls from a personal phone that bypass 101 are not included in the calculation.
- The call is linked to a deal. An outgoing one is linked if it was started with the **Call** (Позвонить) button in the deal. 101 links an incoming one itself: it finds the contact with the caller's number and takes that contact's most recently modified deal.
- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or head. Where pipeline settings are located is described in "[How to open pipeline settings](../../pipeline-settings.md)".
- A rule version that has not taken effect yet: the metrics of the current version cannot be changed; to make changes, create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in "[How performance (KPI) calculation works](../how-kpi-works.md)", how to filter actions with conditions in "[KPI metric conditions](../kpi-metric-conditions.md)", and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales calculate in "[KPI point scales](../kpi-score-scales.md)".

## How to add the metric

### On a computer

1. Open the CRM and the pipeline you need, click the **Edit pipeline** (Редактировать воронку) gear and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Calls** group, select **Call with a customer**.

![Open Action list in the New metric window, scrolled to the Calls group with five items](https://articles-api.101-app.com/api/media/files/513f961e-27c3-42f7-bbe7-6d59a9abee69/original)

4. To leave short conversations uncounted, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and, in the **Action** group, select **Duration in seconds** (Длительность в секундах).
5. In the window that opens, enter the minimum duration in the **Value** (Значение) field, for example 60. The hint in the window says "Shorter ones are not counted". You can enter from 1 to 86,400 seconds. The condition row will show "Duration in seconds from 60".

![New metric window: the Duration in seconds condition with the Value field open, set to 60](https://articles-api.101-app.com/api/media/files/0bba18f9-9241-4a95-a5de-6986e934c322/original)

6. Add other conditions if needed, for example **Deal owner** or a deal field. Only calls that match all conditions at once are counted.
7. In the **KPI points** (Баллы KPI) block, decide whether to turn on **No more than once per deal** (Не больше одного раза на сделку), choose a scale, for example **Per action**, in the **Type** (Тип) field choose **Reward** (Поощрение) and enter a number in the **KPI points per action** (Баллов KPI за действие) field.
8. Click **Save** (Сохранить). In the **Metrics** (Показатели) list, a metric with a threshold is called **Call from 60 s** (Разговор от 60 с), and without a threshold **Call with a customer**.

![New metric window: Call with a customer, duration from 60, Per action scale, reward of 2 points](https://articles-api.101-app.com/api/media/files/aa451dba-8ce0-4640-9d1e-30c149335e00/original)

### On a phone

1. Open the CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the section list.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Calls** group, select **Call with a customer**.

![Open Action list in the New metric window, scrolled to the Calls group with five items](https://articles-api.101-app.com/api/media/files/513f961e-27c3-42f7-bbe7-6d59a9abee69/original)

4. To leave short conversations uncounted, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and, in the **Action** group, select **Duration in seconds** (Длительность в секундах).
5. In the window that opens, enter the minimum duration in the **Value** (Значение) field, for example 60. The hint in the window says "Shorter ones are not counted". You can enter from 1 to 86,400 seconds. The condition appears as a **Duration in seconds** row; on a narrow screen the value in it may be truncated to "from…".

![New metric window: the Duration in seconds condition with the Value field open, set to 60](https://articles-api.101-app.com/api/media/files/0bba18f9-9241-4a95-a5de-6986e934c322/original)

6. Add other conditions if needed, for example **Deal owner** or a deal field. Only calls that match all conditions at once are counted.
7. In the **KPI points** (Баллы KPI) block, decide whether to turn on **No more than once per deal** (Не больше одного раза на сделку), choose a scale, for example **Per action**, in the **Type** (Тип) field choose **Reward** (Поощрение) and enter a number in the **KPI points per action** (Баллов KPI за действие) field.
8. Tap **Save** (Сохранить). In the **Metrics** (Показатели) list, a metric with a threshold is called **Call from 60 s** (Разговор от 60 с), and without a threshold **Call with a customer**.

![New metric window: Call with a customer, duration from 60, Per action scale, reward of 2 points](https://articles-api.101-app.com/api/media/files/aa451dba-8ce0-4640-9d1e-30c149335e00/original)

## Calculation example

The **Call from 60 s** metric: **Per action** scale, **Reward**, 2 KPI points per action, settlement period of one week.

- Over a week, a manager has 14 completed calls on deals, 3 of them shorter than a minute. 11 are counted: 11 × 2 = **22 KPI points**.
- With **No more than once per deal** turned on, the same 11 conversations on 6 deals give 6 × 2 = **12 KPI points**: for each deal, only the first matching conversation in the period is credited to one employee.

One action can be used in several metrics. For example, **Call from 60 s** at 1 point and **Call from 300 s** at 2 points: a five-minute conversation is counted in both and gives 3 KPI points.

## When a call is not counted

- **A call without a deal.** The call was not started from a deal, for example from a counterparty's card, or the caller's number is not among the contacts of any deal.
- **A conversation shorter than the threshold.** Only conversations whose saved duration is at least the threshold are counted. A call with zero duration does not pass the threshold.
- **An outgoing call the customer did not answer** is an **Unanswered call** (Недозвон).
- **An incoming call that no employee answered** is a **Missed incoming call** (Пропущенный входящий).
- **The manager did not answer their own phone** with **Call via my phone** (Позвонить через мой телефон) and the conversation did not start — this is **Manager did not pick up** (Менеджер не снял трубку).
- **The call did not start for a technical reason**, or the manager canceled it before the customer was dialed — this is **Connection failure** (Сбой связи).

You can check a call in the deal history: it is recorded there as **Call with a customer** with its duration.

## Related guides

- Next: [Unanswered call](call-not-answered.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../../../workflows/02-lead-to-deal.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23903-9a88-7203-8f8a-bd15c20b0553). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
