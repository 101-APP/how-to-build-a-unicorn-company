---
title: "How to score the KPI action \"Task linked to a deal\""
description: "How to award KPI points when an existing task is linked to a deal: how this differs from setting a task, who gets the points and how to link a task."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Task linked to a deal"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23963-1d91-7753-9fb6-8b1942156a3b
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Task linked to a deal"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to award KPI points when an existing task is linked to a deal: how this differs from setting a task, who gets the points and how to link a task.

The **Task linked to a deal** (Задача привязана к сделке) action counts when an already existing task is linked to a deal. The action has no settings of its own: only the general conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and a scale.

## Who gets the points and for what

- The points go to **the person who linked the task**. If 101 AI or a connected AI assistant made the link at your request, the action is credited to you.
- 101 distinguishes linking from setting a task by time: if the link to the deal appeared within the first 10 seconds after the task was created, it is **Task created** (Задача поставлена); later, it is **Task linked to a deal**.
- Each new link is a new action: if a task was unlinked and linked again, one more linking is counted.
- A video meeting (a task with a call) linked to a deal counts as the [Meeting scheduled](meeting-scheduled.md) action in the **Meetings** (Встречи) group.

## What you need beforehand

- The person linking has access to the deal's pipeline: a task cannot be linked to a deal from a pipeline the employee cannot see.
- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task linked to a deal**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Reward** (Поощрение) in the **Type** (Тип) field, and enter the points, for example 1.
6. Click **Save** (Сохранить).

![The New metric window: Task linked to a deal, Reward, 1 KPI point per action](https://articles-api.101-app.com/api/media/files/3cb796f9-15a5-4913-8647-faba4168f9e7/original)

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Tasks** (Задачи) group, select **Task linked to a deal**.

![The open Action list in the New metric window, scrolled to the Tasks group with eight items](https://articles-api.101-app.com/api/media/files/a9e709c3-0dcf-4b8f-8fe4-a7ac4c7be364/original)

4. If not all such actions should be counted, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and select what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Without conditions, every action is counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if necessary, choose a scale, for example **Per action** (За действие), select **Reward** (Поощрение) in the **Type** (Тип) field, and enter the points, for example 1.
6. Tap **Save** (Сохранить).

![The New metric window: Task linked to a deal, Reward, 1 KPI point per action](https://articles-api.101-app.com/api/media/files/3cb796f9-15a5-4913-8647-faba4168f9e7/original)

## How to link a task to a deal

The task window in the 101 web version has no field for selecting a deal: an already created task is linked to a deal through an AI assistant, either 101 AI or a connected neural network (see [How to use the AI assistant in 101 chat](../../../../13-ai/assistant.md) and [Claude (Anthropic), Grok (xAI) and other neural networks](../../../../14-integrations/mcp.md)), and also through the task API.

1. Open the chat with 101 AI and write which task to link to which deal, for example: "Link the task \"Prepare the measurement\" to the deal \"Kitchen on Lesnaya Street\"".
2. Check the assistant's reply.
3. Open the deal: the task appears in the **Tasks** block, and a **Task linked** (Задача привязана) record appears in the deal history.

## Calculation example

**Task linked to a deal**, **Per action**, **Reward**, 1 point, settlement period — a month.

Alex Goodman linked 7 existing tasks: 4 to one deal and 3 to three others. Without the toggle, he is credited with 7 actions: **7 KPI points**. With **No more than once per deal** turned on — 4 actions, one per deal: **4 KPI points**.

## When the action is not counted

- **The task was created from a deal**: this is **Task created**.
- **A video meeting was linked**: this is **Meeting scheduled**.
- **The action has no author, either an employee or an AI assistant**: it is not counted for anyone.
- **A condition is not met.** Deal fields and **Deal owner** are checked at the time of linking.

## Related guides

- Previous: [Task created](task-created.md)
- Next: [Task unlinked from a deal](task-unlinked-from-deal.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23963-1d91-7753-9fb6-8b1942156a3b). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
