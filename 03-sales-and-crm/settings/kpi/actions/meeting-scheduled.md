---
title: "How to score the KPI action \"Meeting scheduled\""
description: "How to award KPI points when a 101 video meeting is linked to a deal: what counts as scheduling, who gets the points and why a meeting may not count."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Meeting scheduled"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23947-cae3-7559-b194-21a10e88b972
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Meeting scheduled"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to award KPI points when a 101 video meeting is linked to a deal: what counts as scheduling, who gets the points and why a meeting may not count.

The **Meeting scheduled** (Встреча назначена) action counts when a 101 video meeting is linked to a deal. The caption under the action in the list reads: "A task with a 101 video meeting was linked to the deal". The action has no settings of its own: only the general conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and a scale.

## Who gets the points and for what

- A meeting in the calculation is a 101 video meeting, that is, a task with a call linked to a deal. This is stated directly under the **Action** (Действие) field: "Meetings outside 101 are not included in the calculation".
- The action is recorded, for example, when a video meeting task is created from a deal, when a video meeting is turned on for a task already linked to a deal, or when a visitor books a video meeting through the pipeline's request form, in which case 101 creates the meeting itself and links it to the deal.
- The points go to the meeting organizer, that is, the assignee of the meeting task shown in the **Organizer** (Организатор) field, not to whoever pressed the buttons. If a meeting has no organizer, the action is not counted for anyone.
- If one meeting is linked to two deals, two actions are counted, one for each deal.
- The action falls into the settlement period in which the meeting was scheduled, not the period of the meeting itself.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.
- Meetings are held in 101 and created from a deal. To learn how video meetings work, see [How to start or schedule a video meeting](../../../../11-communication/meetings/meetings.md).

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** list and, in the **Meetings** (Встречи) group, select **Meeting scheduled**. A note appears under the field explaining which meetings are included in the calculation.
4. If not all such meetings should be counted, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный).
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action**, select **Reward** (Поощрение) or **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points in the **KPI points per action** (Баллов KPI за действие) field.
6. Click **Save** (Сохранить). The metric appears in the **Metrics** (Показатели) list.

![The New metric window: the Meeting scheduled action, Per action, Reward, 10 KPI points](https://articles-api.101-app.com/api/media/files/3e74ffe3-fc5e-4b72-b41a-a07a754aa5dc/original)

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** list and, in the **Meetings** (Встречи) group, select **Meeting scheduled**. A note appears under the field explaining which meetings are included in the calculation.
4. If not all such meetings should be counted, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный).
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action**, select **Reward** (Поощрение) or **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points in the **KPI points per action** (Баллов KPI за действие) field.
6. Tap **Save** (Сохранить). The metric appears in the **Metrics** (Показатели) list.

![The New metric window: the Meeting scheduled action, Per action, Reward, 10 KPI points](https://articles-api.101-app.com/api/media/files/3e74ffe3-fc5e-4b72-b41a-a07a754aa5dc/original)

## How to schedule a meeting so that it counts

### On a computer

1. Open a deal and click **Create task** (Создать задачу).
2. In the header of the new task, switch **Task** (Задача) to **Video meeting** (Видеовстреча).
3. Enter the meeting title and the start and end date and time. In the **Organizer** field, select the employee who should be credited with the meeting actions; by default it is the deal owner.
4. Add colleagues to **Members** (Участники) and save the task.

### On a phone

1. Open a deal and tap **Create task** (Создать задачу).
2. In the header of the new task, switch **Task** (Задача) to **Video meeting** (Видеовстреча).
3. Enter the meeting title and the start and end date and time. In the **Organizer** field, select the employee who should be credited with the meeting actions; by default it is the deal owner.
4. Add colleagues to **Members** (Участники) and save the task.

A video meeting is available only for tasks with the **Not started** (Не начата) status that have no recurrence, reviewer or dependencies; otherwise 101 shows a warning. After you save, a **Meeting scheduled** record with the meeting title and time appears in the deal history.

## Calculation example

The **Meeting scheduled** metric: scale **Per action**, **Reward**, 10 KPI points per action, **No more than once per deal** turned on, settlement period — a week.

- During the week, Anna scheduled 6 meetings on 4 deals: two meetings on each of two deals. 4 actions are counted: 4 × 10 = **40 KPI points**.
- With the toggle off, all 6 meetings would be counted: 6 × 10 = **60 KPI points**. **No more than once per deal** counts, for one employee, only the first such action on each deal in the settlement period.
- A meeting for next Monday scheduled on Friday counts in the current week.

## When a meeting is not counted

- **The meeting is not linked to a deal.** The **Schedule meeting** (Назначить встречу) button in the deal card creates a video meeting with no link to the deal, and such a meeting does not count toward KPI. For a meeting to count, create it from the deal with the **Create task** button and switch the task to **Video meeting**.
- **The meeting took place outside 101**, in another video service or in person. Such meetings are not included in the calculation.
- **The meeting has no organizer.** There is no one to credit the action to.
- **Another employee got the points.** The action is credited to the meeting organizer, even if a manager created the task. Check the **Organizer** field.
- **A condition is not met.** Deal fields and **Deal owner** are checked at the time of scheduling; later edits to the deal do not change the score.

The point total is visible on employee cards in the **Members** section. The interface does not provide a breakdown by metric; the meeting actions themselves are visible in the deal history.

## Related guides

- Previous: [Manager did not pick up](manager-did-not-pick-up.md)
- Next: [Meeting rescheduled](meeting-rescheduled.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23947-cae3-7559-b194-21a10e88b972). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
