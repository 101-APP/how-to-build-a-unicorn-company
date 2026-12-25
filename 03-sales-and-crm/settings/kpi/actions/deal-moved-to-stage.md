---
title: "KPI action \"Deal moved to a stage\""
description: "How to award KPI points for moving a deal to a chosen stage: target stage, repeat moves, percentage of the deal amount and a calculation example."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Deal moved to a stage"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23993-85e6-7382-8d9e-e1399ef49bc5
updated: 2026-12-03
lang: en
---

# KPI action "Deal moved to a stage"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to award KPI points for moving a deal to a chosen stage: target stage, repeat moves, percentage of the deal amount and a calculation example.

The **Deal moved to stage** (Сделка переведена на этап) action awards KPI points when a deal is moved to a chosen pipeline stage. With it you can reward moving a deal forward, or award a percentage of the amount of every deal moved to **Won** (Реализованные). The action has one setting of its own — **Target stage** (Целевой этап).

## Who gets it and for what

- The points go to the employee who moved the deal: dragged the card on the board, changed the stage in the deal window, or asked [101 AI](../../../../13-ai/assistant.md) to move it or did so through an [MCP connection](../../../../14-integrations/mcp.md).
- If the move in the deal history has no employee, the action is credited to the deal owner at that time.
- Only a move **to** the **Target stage** is counted. Moves to other stages are not counted by this metric. For several stages, add several metrics.
- The action falls into the settlement period in which the deal was moved.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or head. Where pipeline settings are located is described in "[How to open pipeline settings](../../pipeline-settings.md)".
- A rule version that has not taken effect yet: the metrics of the current version cannot be changed; to make changes, create a new version with the **Create version** (Создать версию) button.
- For the **% of amount** (% от суммы) scale — your own deal field of the **Number** (Число) type, for example **Contract amount** (Сумма договора). How to add your own deal field is described in "[How to add a text field in deal settings](../../deal-fields.md)". If there are no numeric fields, instead of a field selector the window shows **No numeric fields** (Нет числовых полей) and the **Deal field settings** (Настройки полей сделки) button.

How versions, the settlement period and metrics work is described in "[How performance (KPI) calculation works](../how-kpi-works.md)", how to filter actions with conditions in "[KPI metric conditions](../kpi-metric-conditions.md)", and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** scales calculate in "[KPI point scales](../kpi-score-scales.md)".

## How to add the metric

### On a computer

1. Open the CRM and the pipeline you need, click the **Edit pipeline** (Редактировать воронку) gear and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Deal** (Сделка) group, select **Deal moved to stage**. The **Target stage** field appears below it.
4. Click **Target stage**. A list of the pipeline stages opens below the field — each with a colored circle, as on the board. Select the stage for which moving a deal to it awards points. The field is required.

![Open Target stage list in the New metric window: stages Incoming, In negotiation, Won, Lost](https://articles-api.101-app.com/api/media/files/315b59e1-d9bd-4637-92cf-1b4c9b6ab3a3/original)

5. If not all such actions should count, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Only actions that match all conditions at once are counted.
6. In the **KPI points** (Баллы KPI) block, choose a scale. To award a percentage of the deal amount, click **% of amount**, in the **Numeric field** (Числовое поле) field select a deal field, for example **Contract amount**, in the **Type** (Тип) field choose **Reward** (Поощрение) and enter the **Percent** (Процент). With this scale the **No more than once per deal** (Не больше одного раза на сделку) toggle is on and cannot be turned off.
7. Click **Save** (Сохранить). A row **Deal moved to stage "…"** (Сделка переведена на этап «…») with the name of the selected stage appears in the metric list.

![New metric window: Deal moved to a stage, target stage Won, % of amount, Contract amount field, 5%](https://articles-api.101-app.com/api/media/files/8c8c1a91-01ce-4420-ab06-d25b3b90658e/original)

### On a phone

1. Open the CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the section list.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Deal** (Сделка) group, select **Deal moved to stage**. The **Target stage** field appears below it.
4. Tap **Target stage**. The list opens as a separate sheet with the pipeline stages — each with a colored circle, as on the board. Select the stage for which moving a deal to it awards points. The field is required.

![Open Target stage list in the New metric window: stages Incoming, In negotiation, Won, Lost](https://articles-api.101-app.com/api/media/files/315b59e1-d9bd-4637-92cf-1b4c9b6ab3a3/original)

5. If not all such actions should count, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Only actions that match all conditions at once are counted.
6. In the **KPI points** (Баллы KPI) block, choose a scale. To award a percentage of the deal amount, tap **% of amount**, in the **Numeric field** (Числовое поле) field select a deal field, for example **Contract amount**, in the **Type** (Тип) field choose **Reward** (Поощрение) and enter the **Percent** (Процент). With this scale the **No more than once per deal** (Не больше одного раза на сделку) toggle is on and cannot be turned off.
7. Tap **Save** (Сохранить). A row **Deal moved to stage "…"** (Сделка переведена на этап «…») with the name of the selected stage appears in the metric list.

![New metric window: Deal moved to a stage, target stage Won, % of amount, Contract amount field, 5%](https://articles-api.101-app.com/api/media/files/8c8c1a91-01ce-4420-ab06-d25b3b90658e/original)

## Repeat moves

Every move to the target stage is a separate action. If a deal was moved to **Won**, moved back and moved again, without the toggle two actions are counted.

With **No more than once per deal** turned on, only the first move in a settlement period is credited to one employee for each deal. If two different employees moved the same deal to the same stage, each gets their own action. In the next period, a move of the same deal is counted again.

The conditions and the field value for **% of amount** are taken from the deal immediately after the move. If the amount is changed later, points already awarded are not recalculated. A deal with an empty field is counted but gives 0 points.

## Calculation example

A training example; names and numbers are fictional. The **Deal moved to stage "Won"** metric: **% of amount** scale, **Numeric field** — **Contract amount**, **Reward**, 5%, settlement period of one month.

- Over a month, Goodman Alex moved three deals to **Won**: one for 100,000, one for 250,000 and one with an empty **Contract amount**. The first deal was returned to **In negotiation** (На этапе переговоров) and moved to **Won** again.
- The repeat move of the first deal is not counted. Points are calculated for each deal and rounded to a whole number: 100,000 × 5% + 250,000 × 5% + 0 = 5,000 + 12,500 + 0 = **17,500 KPI points**.
- The same stage with the **Per action** scale, **Reward**, 10 points: without **No more than once per deal** — 4 moves × 10 = **40 KPI points**, with the toggle — 3 × 10 = **30 KPI points**.

## Common mistakes

- **The deal was created directly on the target stage.** There was no move — this is the **Deal created** (Сделка создана) action.
- **The card was reordered within a stage.** The stage did not change — there is no move.
- **A move was counted twice.** Without **No more than once per deal**, every return and repeat move is a new action.
- **The percentage was calculated from the old amount.** The amount is taken from the deal at the moment of the move. Update the field before moving.
- **The target stage was deleted.** The metric keeps the stage name, but there will be no new moves to the deleted stage.

How to move a deal to another stage is described in "[How to change a deal's stage](../../../deals/stages.md)".

## Related guides

- Previous: [Deal created](deal-created.md)
- Next: [Deal assigned to a manager](deal-assigned-to-manager.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../../../workflows/02-lead-to-deal.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23993-85e6-7382-8d9e-e1399ef49bc5). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
