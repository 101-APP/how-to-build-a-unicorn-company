---
title: "How to score the KPI action \"Task deadline moved\""
description: "How to factor deadline changes on deal tasks into KPI: what counts as a move, who the action is credited to, a penalty example and common mistakes."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Task deadline moved"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23979-0960-710f-af4f-3647265f1a36
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Task deadline moved"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to factor deadline changes on deal tasks into KPI: what counts as a move, who the action is credited to, a penalty example and common mistakes.

The **Task deadline moved** (Срок задачи перенесён) action counts when the deadline of a task linked to a deal is changed; in the task card this is the **Date** (Дата) field. The action has no settings of its own: only the general conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and a scale.

## Who gets the points and for what

- The points go to **the person who changed the deadline**, not to the task assignee.
- A move is any change to the deadline of an existing task: the deadline was shifted to another day or time, set for the first time on a task without one, or removed.
- If the task has a period, a change to its end is taken into account; shifting only the start does not count.
- A deadline specified when the task is created does not count as a move.
- For video meetings, a time change is **Meeting rescheduled** (Встреча перенесена) from the **Meetings** (Встречи) group.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task deadline moved**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points, for example 1.
6. Click **Save** (Сохранить).

![The New metric window: Task deadline moved, Penalty, 1 KPI point per action](https://articles-api.101-app.com/api/media/files/9b4ab8ea-9461-4438-bb5f-92da9f1be806/original)

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task deadline moved**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points, for example 1.
6. Tap **Save** (Сохранить).

![The New metric window: Task deadline moved, Penalty, 1 KPI point per action](https://articles-api.101-app.com/api/media/files/9b4ab8ea-9461-4438-bb5f-92da9f1be806/original)

## Where to change the deadline of a deal task

1. Open the deal and, in the **Tasks** block, click the task name.
2. Click the **Date** field, choose a new date and, if necessary, a time, then confirm your choice in the calendar.
3. Click the checkmark button **Done** (Готово) in the card header: the card closes and the changes are saved. A **Deadline moved** (Срок перенесён) record with the old and new deadlines appears in the deal history.

## Calculation example

**Task deadline moved**, **Per action**, **Penalty**, 1 point, settlement period — a month.

During the month, Alex Goodman changed task deadlines on 3 deals 7 times: 7 × (−1) = **−7 KPI points**. With **No more than once per deal** turned on — 3 actions: **−3 KPI points**. The **No more than once per deal** toggle cuts off repeats by one employee on one deal within the settlement period: only the first such action is counted.

## Common mistakes

- **The manager got the penalty.** The action is credited to whoever changed the deadline: if the manager moved it, the manager gets the penalty.
- **A penalty for setting a deadline for the first time.** A deadline added after the task was created also counts as a move.
- **Several actions instead of one.** Each save of a task with a changed deadline is a separate action.
- **The task is not linked to a deal** or the change has no human author: the action is not counted.

## Related guides

- Previous: [Task assignee changed](task-assignee-changed.md)
- Next: [Task overdue](task-overdue.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23979-0960-710f-af4f-3647265f1a36). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
