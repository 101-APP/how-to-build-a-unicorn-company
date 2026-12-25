---
title: "How to score the KPI action \"Task overdue\""
description: "How to factor overdue deal tasks into KPI: when a task counts as overdue, who the action is credited to and which period it falls into."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Task overdue"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23980-7c8f-71fb-8bba-b2352323b51d
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Task overdue"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to factor overdue deal tasks into KPI: when a task counts as overdue, who the action is credited to and which period it falls into.

The **Task overdue** (Задача просрочена) action counts when the deadline of a task linked to a deal (the date in the **Date** (Дата) field of the task card) has passed and the task is not yet **Completed** (Выполнена) or **Canceled** (Отменена). The system sets the mark itself: the check runs every five minutes. The action has no settings of its own: only the general conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and a scale.

## Who gets the points and for what

- The points go to **the task assignee at the time it became overdue**. If there is no assignee, the action is not counted for anyone.
- A deadline with a time is overdue immediately after that time. A deadline without a time is overdue from the start of the next day: a task "for today" is overdue from tomorrow.
- The action is recorded once per task and deadline. If the deadline was moved and the task again was not done on time, there will be a new action.
- Completing or canceling the task after it became overdue does not cancel the action.
- The action falls into the settlement period in which the task became overdue.
- Not included are, for example, tasks without a deadline and video meetings: for meetings there is **Meeting not held** (Встреча не состоялась).

## What you need beforehand

- Deal tasks have a **Date** (deadline) and an **Assignee** (Исполнитель) specified.
- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task overdue**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points, for example 5.
6. Click **Save** (Сохранить).

![The New metric window: Task overdue, Penalty, 5 KPI points per action](https://articles-api.101-app.com/api/media/files/2cde3df8-4476-4511-a2df-d8c47f7aa581/original)

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task overdue**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points, for example 5.
6. Tap **Save** (Сохранить).

![The New metric window: Task overdue, Penalty, 5 KPI points per action](https://articles-api.101-app.com/api/media/files/2cde3df8-4476-4511-a2df-d8c47f7aa581/original)

## Calculation example

**Task overdue**, **Per action**, **Penalty**, 5 points, settlement period — a month.

During the month, Alex Goodman had 3 overdue tasks on deals. He moved one of them to a new deadline and missed it again: that is one more action. Total: 4 × (−5) = **−20 KPI points**.

A task with a deadline of March 14 without a time counts as overdue from the start of March 15.

## When an overdue task is not counted

- **The task was completed or canceled before the deadline**: it is not overdue.
- **The deadline was moved in advance**: it is not overdue, but the move is counted as a separate **Task deadline moved** (Срок задачи перенесён) action if it is among the metrics.
- **The task has no assignee or deadline**.
- **The deadline passed long ago.** The system checks only tasks with a deadline no more than 7 days old and not earlier than the day deal history appeared in 101. If a task with an older deadline was linked to a deal later, the overdue mark is not recorded.

Overdue deal tasks are visible in the deal history as a **Task overdue** record.

## Related guides

- Previous: [Task deadline moved](task-deadline-moved.md)
- Next: [Task deleted](task-deleted.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../../../workflows/02-lead-to-deal.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23980-7c8f-71fb-8bba-b2352323b51d). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
