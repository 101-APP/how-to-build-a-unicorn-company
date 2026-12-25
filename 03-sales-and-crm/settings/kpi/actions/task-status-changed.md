---
title: "How to score the KPI action \"Task status changed\""
description: "How to award KPI points for deal tasks that are completed, canceled or returned for rework: choosing a status, who gets the points and an example."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Task status changed"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a2396c-03b4-7550-8061-37bdb212bf11
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Task status changed"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to award KPI points for deal tasks that are completed, canceled or returned for rework: choosing a status, who gets the points and an example.

The **Task status changed** (Сменился статус задачи) action counts when a task linked to a deal receives the selected status. Unlike other task actions, it has its own required setting, the **New status** (Новый статус) field. In the list of metrics such a metric is called **Task: status "…"** (Задача: статус «…»), for example **Task: status "Done"** (Задача: статус «Выполнено»).

## Who gets the points and for what

- The points go to **the task assignee at the time of the status change**, not to whoever changed the status. For example, if a reviewer accepted the work and set **Completed** (Выполнено), the assignee gets the points.
- If the task has no assignee, the action is not counted for anyone.
- One metric takes one status into account. To track several statuses, add several metrics.
- Each entry into the status is a new action: a task that was returned to work and completed again is counted twice.
- The status a task was created with does not count, only a status change on an existing task.
- Video meeting statuses are counted in the **Meetings** (Встречи) group, not here.

The **New status** field has seven options: **Not started** (Не начато), **In progress** (В работе), **Paused** (На паузе), **In review** (На проверке), **Rework required** (Требуется доработка), **Completed**, **Canceled** (Отменено). The task card and the deal's **Tasks** (Задачи) block label the same statuses with the same names (in the Russian interface, in the feminine form): **Not started** (Не начата), **In progress**, **Paused**, **In review**, **Rework required**, **Completed** (Выполнена), **Canceled** (Отменена). What they mean is described in [How to change a task status and accept the result](../../../../08-tasks/task-progress.md).

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** group, select **Task status changed**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. In the **New status** field that appears, select a status, for example **Completed**. Without a status the metric cannot be saved.

![The New metric window: Task status changed, the New status list is open with seven statuses, Done is selected](https://articles-api.101-app.com/api/media/files/738ab108-64c9-45a7-9135-a2d260735bbf/original)

5. If not all such actions should be counted, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
6. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** (Не больше одного раза на сделку) if necessary, choose a scale, for example **Per action** (За действие), select **Reward** (Поощрение) in the **Type** (Тип) field, and enter the points, for example 3.
7. Click **Save** (Сохранить).

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** group, select **Task status changed**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. In the **New status** field that appears, select a status, for example **Completed**. Without a status the metric cannot be saved.

![The New metric window: Task status changed, the New status list is open with seven statuses, Done is selected](https://articles-api.101-app.com/api/media/files/738ab108-64c9-45a7-9135-a2d260735bbf/original)

5. If not all such actions should be counted, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
6. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** (Не больше одного раза на сделку) if necessary, choose a scale, for example **Per action** (За действие), select **Reward** (Поощрение) in the **Type** (Тип) field, and enter the points, for example 3.
7. Tap **Save** (Сохранить).

## Where to change the status of a deal task

1. Open the deal and find the **Tasks** block.
2. Click the status icon next to the task and select a new status: it is saved immediately. You can also change the status in the task card.

A **Task status changed** (Статус задачи изменён) record appears in the deal history.

## Calculation example

Two metrics, settlement period — a month:

- **Task: status "Done"**, **Per action**, **Reward**, 3 points;
- **Task: status "Rework required"** (Задача: статус «Требуется доработка»), **Per action**, **Penalty** (Штраф), 2 points.

During the month, 8 of Anna Orlova's deal tasks moved to **Completed**, and the reviewer returned 2 tasks for rework. Total: 8 × 3 + 2 × (−2) = 24 − 4 = **20 KPI points**.

If you turn on **No more than once per deal** for the **Completed** metric and the 8 tasks belong to 5 deals, she is credited with 5 completions: 15 − 4 = **11 KPI points**. The **No more than once per deal** toggle cuts off repeats by one employee on one deal within the settlement period: only the first such action is counted.

## Common mistakes

- **New status is not selected.** The field is required; without it the metric cannot be saved.
- **The points went to someone other than whoever clicked.** The action is credited to the assignee at the time of the status change.
- **The task has no assignee**: the action is not counted for anyone.
- **The task is not linked to a deal**: it does not count in the pipeline's KPI.
- **Expecting Done while the task is In review.** If a task has a reviewer, the assignee sends it for review, and the reviewer sets the **Completed** status after accepting it.

## Related guides

- Previous: [Task unlinked from a deal](task-unlinked-from-deal.md)
- Next: [Task assignee changed](task-assignee-changed.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a2396c-03b4-7550-8061-37bdb212bf11). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
