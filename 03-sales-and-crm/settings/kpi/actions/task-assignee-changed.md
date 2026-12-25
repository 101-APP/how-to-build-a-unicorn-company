---
title: "How to score the KPI action \"Task assignee changed\""
description: "How to factor the handover of deal tasks to another assignee into KPI: who the action is credited to, how to set it up and when it is not counted."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Task assignee changed"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23972-6d3a-72fd-b6d4-371923663534
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Task assignee changed"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to factor the handover of deal tasks to another assignee into KPI: who the action is credited to, how to set it up and when it is not counted.

The **Task assignee changed** (Сменился исполнитель задачи) action counts when the assignee of a task linked to a deal is changed. The action has no settings of its own: only the general conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and a scale.

## Who gets the points and for what

- The points go to the **new assignee**, the person the task was handed to, not the person who handed it over. A penalty for this action also goes to the new assignee.
- If the assignee was removed and the task was left without one, the action is not counted for anyone.
- The assignee selected when the task is created does not count as a change.
- For video meetings, a change of organizer is not counted in KPI.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task assignee changed**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Reward** (Поощрение) in the **Type** (Тип) field, and enter the points, for example 2.
6. Click **Save** (Сохранить).

![The New metric window: Task assignee changed, Reward, 2 KPI points per action](https://articles-api.101-app.com/api/media/files/4532e5d9-a5c6-48cc-8f1a-c056b7c5f412/original)

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task assignee changed**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Reward** (Поощрение) in the **Type** (Тип) field, and enter the points, for example 2.
6. Tap **Save** (Сохранить).

![The New metric window: Task assignee changed, Reward, 2 KPI points per action](https://articles-api.101-app.com/api/media/files/4532e5d9-a5c6-48cc-8f1a-c056b7c5f412/original)

## How to change the assignee of a deal task

1. Open the deal and, in the **Tasks** block, click the task name.
2. In the **Assignee** (Исполнитель) field, select another employee.
3. Click **Done** (Готово): the card closes and the changes are saved. An **Assignee changed** (Исполнитель изменён) record appears in the deal history.

For the task fields, see [How to open a task card, add a date and check the project](../../../../08-tasks/task-details.md).

## Calculation example

**Task assignee changed**, **Per action**, **Reward**, 2 points, settlement period — a month.

While Alex Goodman was on vacation, 6 of his tasks on 4 deals were handed to Anna Orlova. She is credited with 6 actions: **12 KPI points**; with **No more than once per deal** — 4 actions: **8 KPI points**. Alex Goodman gets no points for the handover.

## When the action is not counted

- **The assignee was removed and no new one was appointed**: there is no one to credit.
- **The assignee was selected when the task was created**: this is not a change.
- **It is a video meeting**: a change of meeting organizer is not recorded.
- **The task is not linked to a deal**: it does not count in the pipeline's KPI.

## Related guides

- Previous: [Task status changed](task-status-changed.md)
- Next: [Task deadline moved](task-deadline-moved.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23972-6d3a-72fd-b6d4-371923663534). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
