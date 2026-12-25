---
title: "How to score the KPI action \"Task deleted\""
description: "How to factor the deletion of deal tasks into KPI: who the action is credited to, how deletion differs from canceling and unlinking, and an example."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Task deleted"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23986-c2dd-76d8-a9ff-bec383e0a5bd
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Task deleted"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to factor the deletion of deal tasks into KPI: who the action is credited to, how deletion differs from canceling and unlinking, and an example.

The **Task deleted** (Задача удалена) action counts when a task linked to a deal is deleted. The action has no settings of its own: only the general conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and a scale.

## Who gets the points and for what

- The points go to **the person who deleted the task**.
- If the task was linked to several deals, one action is counted for each deal.
- Deletion of a video meeting is counted in the **Meetings** (Встречи) group: if the meeting is not yet closed, **Meeting not held** (Встреча не состоялась) is recorded with the reason **The meeting task was deleted** (Задачу встречи удалили).
- Deletion is not the same as canceling or unlinking. The **Canceled** (Отменена) status is the **Task status changed** (Сменился статус задачи) action, and removing the link is **Task unlinked from a deal** (Задача отвязана от сделки).

## What you need beforehand

- Who can delete tasks is described in [Who can see a task, its description and related events](../../../../08-tasks/task-access.md).
- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task deleted**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points, for example 5.
6. Click **Save** (Сохранить).

![The New metric window: Task deleted, Penalty, 5 KPI points per action](https://articles-api.101-app.com/api/media/files/956fd5ab-0aa6-4a79-a553-22d024244235/original)

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task deleted**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points, for example 5.
6. Tap **Save** (Сохранить).

![The New metric window: Task deleted, Penalty, 5 KPI points per action](https://articles-api.101-app.com/api/media/files/956fd5ab-0aa6-4a79-a553-22d024244235/original)

## How a deal task is deleted

1. Open the deal and, in the **Tasks** block, click the task name.
2. In the card header, click the trash can icon **Delete task** (Удалить задачу). The icon is visible only to those who have permission to delete the task.
3. In the question **Are you sure you want to delete the task?** (Вы точно хотите удалить задачу?), click **Delete task**. If the task is recurring, 101 asks **This is a recurring task. Do you want to delete the task and all repeats?** (Это задача с повтором. Хотите удалить задачу и все повторы?): confirm with the **Delete task and all repeats** (Удалить задачу и все повторы) button.

A **Task deleted** record appears in the deal history.

## Calculation example

**Task deleted**, **Per action**, **Penalty**, 5 points, settlement period — a month.

Alex Goodman deleted 2 tasks on deals and canceled 3. The action is counted only for deletion: 2 × (−5) = **−10 KPI points**. If one of the deleted tasks was linked to two deals, there are 3 actions: **−15 KPI points**.

## When a deletion is not counted

- **A video meeting was deleted**: if it is not yet closed, this is **Meeting not held** in the **Meetings** group; deletion of an already closed meeting is not factored into KPI.
- **The task was not linked to a deal**: it does not count in the pipeline's KPI.
- **The deal itself was deleted**: this is the **Deal deleted** (Сделка удалена) action, not task deletion.
- **The action has no author, either an employee or an AI assistant**: it is not counted for anyone.

## Related guides

- Previous: [Task overdue](task-overdue.md)
- Next: [Deal created](deal-created.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23986-c2dd-76d8-a9ff-bec383e0a5bd). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
