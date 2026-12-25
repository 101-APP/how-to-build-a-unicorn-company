---
title: "How to score the KPI action \"Task unlinked from a deal\""
description: "How to factor the unlinking of a task from a deal into KPI: when the action is recorded, who it is credited to and how it differs from task deletion."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Task unlinked from a deal"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23967-7f7c-719b-9396-e87d9bfe43ad
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Task unlinked from a deal"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to factor the unlinking of a task from a deal into KPI: when the action is recorded, who it is credited to and how it differs from task deletion.

The **Task unlinked from a deal** (Задача отвязана от сделки) action counts when a task's link to a deal is removed. The task itself remains but no longer belongs to the deal. The action has no settings of its own: only the general conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and a scale.

## Who gets the points and for what

- The points go to **the person who unlinked the task**. If 101 AI or a connected AI assistant did this at your request, the action is credited to you.
- The action is also recorded for video meetings: unlinking a task with a call also counts as **Task unlinked from a deal**.
- Deleting a task does not remove its link to the deal: that is a separate action, **Task deleted** (Задача удалена).

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task unlinked from a deal**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points, for example 3.
6. Click **Save** (Сохранить).

![The New metric window: Task unlinked from a deal, Penalty, 3 KPI points per action](https://articles-api.101-app.com/api/media/files/fb89163d-67fe-4373-ae44-364f1970901c/original)

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task unlinked from a deal**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points, for example 3.
6. Tap **Save** (Сохранить).

![The New metric window: Task unlinked from a deal, Penalty, 3 KPI points per action](https://articles-api.101-app.com/api/media/files/fb89163d-67fe-4373-ae44-364f1970901c/original)

## How a task is unlinked

The task window in the 101 web version has no button for unlinking a task from a deal. Unlinking is done through an AI assistant, either 101 AI or a connected neural network (see [How to use the AI assistant in 101 chat](../../../../13-ai/assistant.md) and [Claude (Anthropic), Grok (xAI) and other neural networks](../../../../14-integrations/mcp.md)), and also through the task API. After unlinking, a **Task unlinked** (Задача отвязана) record appears in the deal history.

## Calculation example

**Task unlinked from a deal**, **Per action**, **Penalty**, 3 points, settlement period — a month.

During the month, Alex Goodman unlinked 2 tasks from deals: 2 × (−3) = **−6 KPI points**.

If the same version has **Task linked to a deal** (Задача привязана к сделке) with a reward of 1 point, linking one task and unlinking it right away gives 1 − 3 = −2 KPI points.

## When the action is not counted

- **The task was deleted.** This is **Task deleted**; the link to the deal is not removed on deletion.
- **The deal was deleted.** The tasks' links to it are not removed.
- **The action has no author, either an employee or an AI assistant**: it is not counted for anyone.
- **A condition is not met.** Deal fields and **Deal owner** are checked at the time of unlinking.

## Related guides

- Previous: [Task linked to a deal](task-linked-to-deal.md)
- Next: [Task status changed](task-status-changed.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23967-7f7c-719b-9396-e87d9bfe43ad). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
