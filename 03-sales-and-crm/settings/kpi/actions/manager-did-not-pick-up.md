---
title: "KPI action \"Manager did not pick up\""
description: "When Manager did not pick up is counted: a call via the manager's own phone did not start because they did not answer 101. Who gets it and how to score it."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Manager did not pick up"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23941-163d-73cc-a7e6-e6efefda6e86
updated: 2026-12-03
lang: en
---

# KPI action "Manager did not pick up"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> When Manager did not pick up is counted: a call via the manager's own phone did not start because they did not answer 101. Who gets it and how to score it.

With a **Call via my phone** (Позвонить через мой телефон) call, 101 first calls the manager on the number from their profile and dials the customer only after the manager answers. If the manager did not answer this call, the conversation does not start and 101 does not call the customer. The **Manager did not pick up** (Менеджер не снял трубку) action counts such calls — for example, when the manager clicked **Call** (Позвонить) and stepped away, or an old number is set in the profile. The action has no settings of its own: only the common conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and the scale.

## Who gets it and for what

- The points go to the employee who started the call.
- The action occurs only with a **Call via my phone** call. With **Call from the app** (Позвонить из приложения) there is no separate call to the manager.
- The call falls into the settlement period in which it started.

## What you need beforehand

- Connected 101 telephony and a phone number in the manager's profile — see "[How to connect MTS Exolve telephony in 101](../../../../14-integrations/telephony.md)".
- A call started with the **Call** button in a deal: a call without a deal is not counted.
- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or head. Where pipeline settings are located is described in "[How to open pipeline settings](../../pipeline-settings.md)".
- A rule version that has not taken effect yet: the metrics of the current version cannot be changed; to make changes, create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in "[How performance (KPI) calculation works](../how-kpi-works.md)", how to filter actions with conditions in "[KPI metric conditions](../kpi-metric-conditions.md)", and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales calculate in "[KPI point scales](../kpi-score-scales.md)".

## How to add the metric

### On a computer

1. Open the CRM and the pipeline you need, click the **Edit pipeline** (Редактировать воронку) gear and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Calls** (Звонки) group, select **Manager did not pick up**.

![Open Action list in the New metric window, scrolled to the Calls group with five items](https://articles-api.101-app.com/api/media/files/513f961e-27c3-42f7-bbe7-6d59a9abee69/original)

4. If not all such calls should count, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный).
5. In the **KPI points** (Баллы KPI) block, choose **Tiers** and **For the whole tier** (За всю ступень).
6. In the first row, the **Actions** (Действий) field shows "up to …": this value cannot be edited and adjusts to the threshold of the next row. If there should be no points before the first threshold, leave **KPI points** in the first row empty.
7. In the next row, enter the threshold in the **Actions from** (Действий от) field. New rows are added by **Add tier** (Добавить ступень).
8. In each row, choose **Reward** (Поощрение) or **Penalty** (Штраф) and enter the points; if the rows already contain values, replace them with your own.
9. Click **Save** (Сохранить).

![New metric window: Manager did not pick up, Tiers — For the whole tier, penalty of 10 from 5, penalty of 30 from 10](https://articles-api.101-app.com/api/media/files/b558769d-ade6-46c8-8367-bda233db440a/original)

### On a phone

1. Open the CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the section list.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Calls** (Звонки) group, select **Manager did not pick up**.

![Open Action list in the New metric window, scrolled to the Calls group with five items](https://articles-api.101-app.com/api/media/files/513f961e-27c3-42f7-bbe7-6d59a9abee69/original)

4. If not all such calls should count, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный).
5. In the **KPI points** (Баллы KPI) block, choose **Tiers** and **For the whole tier** (За всю ступень).
6. In the first row, the **Actions** (Действий) field shows "up to …": this value cannot be edited and adjusts to the threshold of the next row. If there should be no points before the first threshold, leave **KPI points** in the first row empty.
7. In the next row, enter the threshold in the **Actions from** (Действий от) field. New rows are added by **Add tier** (Добавить ступень).
8. In each row, choose **Reward** (Поощрение) or **Penalty** (Штраф) and enter the points; if the rows already contain values, replace them with your own.
9. Tap **Save** (Сохранить).

![New metric window: Manager did not pick up, Tiers — For the whole tier, penalty of 10 from 5, penalty of 30 from 10](https://articles-api.101-app.com/api/media/files/b558769d-ade6-46c8-8367-bda233db440a/original)

## Calculation example

**Manager did not pick up**, **Tiers** → **For the whole tier**, settlement period of one week. First row (**Actions** — "up to 4") with no points, **Actions from** 5 — **Penalty** 10, **Actions from** 10 — **Penalty** 30. **No more than once per deal** is off: otherwise repeats by one employee on the same deal would not be counted.

- 3 such calls in a week — no tier is reached, **0 KPI points**.
- 7 calls — **−10 KPI points**.
- 12 calls — **−30 KPI points**: the highest tier reached applies; tiers do not add up.

This way, occasional misses are not punished, but systematic ones are.

## Common mistakes

- **A call from the app.** If the manager canceled it before the customer was dialed, it is a "[Connection failure](connection-failure.md)", not this action.
- **The manager answered but the customer did not.** This is an "[Unanswered call](call-not-answered.md)".
- **An incoming call that nobody answered** is a "[Missed incoming call](missed-incoming-call.md)".
- **Zero points.** Zero cannot be entered: a field with zero stays empty. An empty field in the first row means 0 points before the first threshold. In the other rows, enter points or delete the extra row with the trash icon.

In the deal history, such a call is recorded as **Employee did not answer** (Сотрудник не ответил).

## Related guides

- Previous: [Connection failure](connection-failure.md)
- Next: [Meeting scheduled](meeting-scheduled.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23941-163d-73cc-a7e6-e6efefda6e86). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
