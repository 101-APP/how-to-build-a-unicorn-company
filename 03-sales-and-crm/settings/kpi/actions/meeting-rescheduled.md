---
title: "How to score the KPI action \"Meeting rescheduled\""
description: "How to award KPI points or a penalty when a video meeting on a deal is rescheduled: what counts as a reschedule, who is credited and how to skip repeats."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Meeting rescheduled"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a2394f-85db-7538-a422-8732684d5389
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Meeting rescheduled"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to award KPI points or a penalty when a video meeting on a deal is rescheduled: what counts as a reschedule, who is credited and how to skip repeats.

The **Meeting rescheduled** (Встреча перенесена) action counts when the time of a 101 video meeting linked to a deal is changed. The caption under the action in the list reads: "The time of a video meeting was changed". The action has no settings of its own: only the general conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and a scale.

## Who gets the points and for what

- A meeting in the calculation is a 101 video meeting, that is, a task with a call linked to a deal. This is stated directly under the **Action** (Действие) field: "Meetings outside 101 are not included in the calculation".
- A reschedule is a change to the start or end of an already set meeting interval: another day, another hour, or only a new end time. Each saved time change is a separate action.
- A reschedule counts only for a meeting that has not yet been completed or canceled.
- The points go to the meeting organizer, that is, the assignee of the meeting task shown in the **Organizer** (Организатор) field, not to whoever pressed the buttons. If a meeting has no organizer, the action is not counted for anyone. If a colleague or manager changed the time, the action is still credited to the organizer.
- If one meeting is linked to two deals, two actions are counted, one for each deal.
- The action falls into the settlement period in which the time was changed, not the period of the new meeting date.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.
- Meetings are held in 101 and linked to a deal. To learn how to reschedule a meeting, see [Video meeting history, ending and recording](../../../../11-communication/meetings/recordings.md).

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** list and, in the **Meetings** (Встречи) group, select **Meeting rescheduled**. A note appears under the field explaining which meetings are included in the calculation.
4. If not all such meetings should be counted, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный).
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action**, select **Reward** (Поощрение) or **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points in the **KPI points per action** (Баллов KPI за действие) field.
6. Click **Save** (Сохранить). The metric appears in the **Metrics** (Показатели) list.

![The New metric window: the Meeting rescheduled action, Per action, Penalty, 5 KPI points](https://articles-api.101-app.com/api/media/files/8493d30e-3d3f-4546-a6c0-e7f6e29f1c3e/original)

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** list and, in the **Meetings** (Встречи) group, select **Meeting rescheduled**. A note appears under the field explaining which meetings are included in the calculation.
4. If not all such meetings should be counted, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный).
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action**, select **Reward** (Поощрение) or **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points in the **KPI points per action** (Баллов KPI за действие) field.
6. Tap **Save** (Сохранить). The metric appears in the **Metrics** (Показатели) list.

![The New metric window: the Meeting rescheduled action, Per action, Penalty, 5 KPI points](https://articles-api.101-app.com/api/media/files/8493d30e-3d3f-4546-a6c0-e7f6e29f1c3e/original)

## Calculation example

The **Meeting rescheduled** metric: scale **Per action**, **Penalty**, 5 KPI points per action, settlement period — a week.

- During the week, Anna rescheduled three meetings on three deals, one of them twice. 4 actions are counted: 4 × (−5) = **−20 KPI points**.
- With **No more than once per deal** turned on, the same reschedules on 3 deals give 3 × (−5) = **−15 KPI points**. **No more than once per deal** counts, for one employee, only the first such action on each deal in the settlement period.
- If Anna's colleague moved her meeting by an hour, Anna gets the penalty as the organizer.

## When a reschedule is not counted

- **The meeting is already completed or canceled.** Changing its time does not count as a reschedule.
- **Something other than the time was changed.** The meeting's title, participants and description do not affect the action.
- **The meeting is not linked to a deal.** The **Schedule meeting** (Назначить встречу) button in the deal card creates a video meeting with no link to the deal, and such a meeting does not count toward KPI. For a meeting to count, create it from the deal with the **Create task** (Создать задачу) button and switch the task to **Video meeting** (Видеовстреча). For details, see [KPI action "Meeting scheduled"](meeting-scheduled.md).
- **The meeting took place outside 101**, in another video service or in person. Such meetings are not included in the calculation.
- **The meeting has no organizer.** There is no one to credit the action to.
- **A condition is not met.** Deal fields and **Deal owner** are checked at the time of the reschedule.

In the deal history, a reschedule is recorded as **Meeting rescheduled** with a **Time** (Время) line showing the previous and new intervals.

The point total is visible on employee cards in the **Members** (Участники) section. The company owner and manager and employees with the **Pipeline: edit structure** permission see the points of all members there; a user who has only the **Members and access: manage** (Участники и доступ: управлять) permission can open **Members** but sees only their own points. The interface does not provide a breakdown by metric; the meeting actions themselves are visible in the deal history.

## Related guides

- Previous: [Meeting scheduled](meeting-scheduled.md)
- Next: [Meeting held](meeting-held.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a2394f-85db-7538-a422-8732684d5389). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
