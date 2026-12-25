---
title: "How to score the KPI action \"Missed incoming call\""
description: "How to penalize missed customer calls in KPI: who a missed incoming call is credited to, which calls are included in the calculation and how to check."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Missed incoming call"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23932-b0c0-7326-9516-71013bd40fad
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Missed incoming call"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to penalize missed customer calls in KPI: who a missed incoming call is credited to, which calls are included in the calculation and how to check.

The **Missed incoming call** (Пропущенный входящий) action counts when a customer called a company number and no employee answered. It usually carries a penalty, so that the deal owner keeps an eye on incoming calls and calls back. The action has no settings of its own: only the general conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and a scale.

## Who gets the points and for what

- The points go to the **deal owner** at the moment the call ended, even if on-duty staff were the ones receiving the calls.
- An incoming call is considered missed if no one picked it up, if there was no one to route it to, or if the customer hung up before it was answered.
- A call falls into the settlement period in which it started. A missed call has no duration threshold.

## What you need beforehand

- 101 telephony connected and incoming calls turned on: see [How to connect MTS Exolve telephony to 101](../../../../14-integrations/telephony.md).
- The caller's number is specified for a contact of the deal. 101 finds the contact by the number and takes that contact's most recently modified deal: the call counts in that deal's pipeline.
- The deal has an owner. How to assign deal owners is described in [How to set up deal distribution in a 101 pipeline](../../distribution.md).
- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Calls** (Звонки) group, select **Missed incoming call**.

![The open Action list in the New metric window, scrolled to the Calls group with five items](https://articles-api.101-app.com/api/media/files/513f961e-27c3-42f7-bbe7-6d59a9abee69/original)

4. If not all such calls should be counted, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный).
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points.
6. Click **Save** (Сохранить).

![The New metric window: Missed incoming call, type Penalty, 10 KPI points per action](https://articles-api.101-app.com/api/media/files/25923820-042f-4e9b-981b-9b7cadd9049d/original)

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Calls** (Звонки) group, select **Missed incoming call**.

![The open Action list in the New metric window, scrolled to the Calls group with five items](https://articles-api.101-app.com/api/media/files/513f961e-27c3-42f7-bbe7-6d59a9abee69/original)

4. If not all such calls should be counted, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный).
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points.
6. Tap **Save** (Сохранить).

![The New metric window: Missed incoming call, type Penalty, 10 KPI points per action](https://articles-api.101-app.com/api/media/files/25923820-042f-4e9b-981b-9b7cadd9049d/original)

## Calculation example

**Missed incoming call**, **Per action**, **Penalty**, 10 points, **No more than once per deal** turned on, settlement period — a day.

During the day, the customer on Anna's deal called three times, and all three calls were missed; there was one more missed call on another of her deals. With the toggle on, two calls are counted for Anna, one for each of her deals: 2 × (−10) = **−20 KPI points**. Without the toggle — 4 × (−10) = **−40 KPI points**.

If on-duty staff missed the call but Ivan was handling the deal, Ivan gets the penalty.

## When a missed call is not counted

- **A call from an unknown number.** The number is not among the deal contacts, so the call has no deal.
- **The deal has no owner** at the moment the call ended: there is no one to credit.
- **The call was answered.** This is **Call with a customer** (Разговор с клиентом) for the person who answered.
- **An outgoing call the customer did not answer** is an **Unanswered call** (Недозвон).

In the deal history, such a call is recorded as **Missed incoming call**.

## Related guides

- Previous: [Unanswered call](call-not-answered.md)
- Next: [Connection failure](connection-failure.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23932-b0c0-7326-9516-71013bd40fad). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
