---
title: "How to score the KPI action \"Task created\""
description: "How to award KPI points when a manager sets a task on a deal: which tasks count, who gets the points and why a task may not be counted."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Task created"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a2395d-c7c7-769f-8932-5ed68e15738e
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Task created"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to award KPI points when a manager sets a task on a deal: which tasks count, who gets the points and why a task may not be counted.

The **Task created** (Задача поставлена) action counts when a new task is created already linked to a deal, for example with the **Create task** (Создать задачу) button in the deal card. The action has no settings of its own: only the general conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and a scale.

## Who gets the points and for what

- The points go to **the person who set the task**, not to its assignee. If 101 AI or a connected AI assistant set the task at your request, the action is credited to you.
- A task counts as being set if its link to the deal appeared within the first 10 seconds after creation. If an existing task was linked to a deal later, that is the **Task linked to a deal** (Задача привязана к сделке) action.
- A task linked to two deals gives two actions, one for each deal.
- A video meeting (a task with a call) does not count as this action: it has its own [Meeting scheduled](meeting-scheduled.md) action in the **Meetings** (Встречи) group.

## What you need beforehand

- Tasks are set from the deal card. To learn how to fill in a task, see [How to create a task and assign an assignee](../../../../08-tasks/create-task.md).
- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task created**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal**, choose a scale, for example **Per action** (За действие), select **Reward** (Поощрение) in the **Type** (Тип) field, and enter the points, for example 2.
6. Click **Save** (Сохранить).

![The New metric window: Task created, Reward, 2 KPI points per action](https://articles-api.101-app.com/api/media/files/e2e8bc7b-d210-4dfe-8f92-04759aee395c/original)

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task created**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal**, choose a scale, for example **Per action** (За действие), select **Reward** (Поощрение) in the **Type** (Тип) field, and enter the points, for example 2.
6. Tap **Save** (Сохранить).

![The New metric window: Task created, Reward, 2 KPI points per action](https://articles-api.101-app.com/api/media/files/e2e8bc7b-d210-4dfe-8f92-04759aee395c/original)

## How to set a task on a deal

1. Open the deal and click **Create task** (Создать задачу). If the deal already has tasks, you can click **+ Task** (+ Задача) in the **Tasks** block.
2. Enter a title. The deal owner, if specified, is filled in as the assignee right away; select someone else if necessary.
3. If necessary, set a deadline in the **Date** (Дата) field and confirm your choice in the calendar. Click the checkmark button **Done** (Готово) in the card header: the card closes and the changes are saved.

The task appears in the deal's **Tasks** block, and a **Task created** (Задача создана) record appears in the deal history.

## Calculation example

**Task created**, **Per action**, **Reward**, 2 points, **No more than once per deal** turned on, settlement period — a month.

During the month, Anna Orlova set 9 tasks on 5 deals. The **No more than once per deal** toggle cuts off repeats by one employee on one deal within the settlement period: only the first such action is counted. She is credited with 5 actions: 5 × 2 = **10 KPI points**. Without the toggle — 9 × 2 = **18 KPI points**.

## When a task is not counted

- **The task was not created from a deal**, for example in the **Tasks** section or from a chat message: it has no link to a deal.
- **It is a video meeting**: it is counted in the **Meetings** group.
- **The action has no author, either an employee or an AI assistant**: for example, the task was created by a service process. Such an action is not counted for anyone.
- **A condition is not met.** Deal fields and **Deal owner** are checked at the time the task is set.

If the assignee should get points for the result, add a **Task status changed** (Сменился статус задачи) metric with the **Done** (Выполнено) status.

## Related guides

- Previous: [Meeting not held](meeting-not-held.md)
- Next: [Task linked to a deal](task-linked-to-deal.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a2395d-c7c7-769f-8932-5ed68e15738e). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
