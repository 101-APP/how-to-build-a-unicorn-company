---
title: "KPI action \"Deal opened for the first time\""
description: "How the Deal opened for the first time KPI action works: who gets it, why each deal counts once per employee, and a calculation example."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Deal opened for the first time"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23bbc-8976-73bf-b4f5-dd4c127a9750
updated: 2026-12-03
lang: en
---

# KPI action "Deal opened for the first time"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How the Deal opened for the first time KPI action works: who gets it, why each deal counts once per employee, and a calculation example.

The **Deal opened for the first time** (Сделка открыта впервые) action is counted when an employee opens a deal window for the first time. With it you can check that managers open new deals rather than leaving them unattended. The action has no settings of its own: only the common conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and the scale.

## Who gets it and for what

- The points go to the employee who opened the deal window. Opening a deal through MCP or 101 AI does not count as the action. This can be not only the deal owner but any pipeline member who sees the deal.
- For each employee and each deal, the action is counted **once for all time** — on the very first opening. Repeat openings are not counted in this period or any later one.
- So **No more than once per deal** does not affect this metric.
- The action falls into the settlement period in which the deal was opened for the first time.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or head. Where pipeline settings are located is described in "[How to open pipeline settings](../../pipeline-settings.md)".
- A rule version that has not taken effect yet: the metrics of the current version cannot be changed; to make changes, create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in "[How performance (KPI) calculation works](../how-kpi-works.md)", how to filter actions with conditions in "[KPI metric conditions](../kpi-metric-conditions.md)", and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales calculate in "[KPI point scales](../kpi-score-scales.md)".

## How to add the metric

### On a computer

1. Open the CRM and the pipeline you need, click the **Edit pipeline** (Редактировать воронку) gear and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Deal** (Сделка) group, select **Deal opened for the first time**. This action has no settings of its own.
4. If not all such actions should count, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Only actions that match all conditions at once are counted.
5. In the **KPI points** (Баллы KPI) block, choose a scale. To set a target, click **Tiers** and **For the whole tier** (За всю ступень). If there is no second row, click **Add tier** (Добавить ступень) and enter a threshold in its **Actions from** (Действий от) field, for example 30. The **Actions** (Действий) field of the first row cannot be edited: before the threshold is entered it reads "up to the tier", after that "up to 29". In each row, choose **Reward** (Поощрение) or **Penalty** (Штраф) and enter the points; if the rows already contain values, replace them with your own. You do not have to enter points in the first row: an empty first row gives 0 points.
6. Click **Save** (Сохранить).

![New metric window: Deal opened for the first time, Tiers for the whole tier: up to 29 — penalty 10, from 30 — reward 20](https://articles-api.101-app.com/api/media/files/3e6840c0-575d-4818-b046-8feaeecb0e15/original)

### On a phone

1. Open the CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the section list.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Deal** (Сделка) group, select **Deal opened for the first time**. This action has no settings of its own.
4. If not all such actions should count, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Only actions that match all conditions at once are counted.
5. In the **KPI points** (Баллы KPI) block, choose a scale. To set a target, tap **Tiers** and **For the whole tier** (За всю ступень). If there is no second row, tap **Add tier** (Добавить ступень) and enter a threshold in its **Actions from** (Действий от) field, for example 30. The **Actions** (Действий) field of the first row cannot be edited: before the threshold is entered it reads "up to the tier", after that "up to 29". In each row, choose **Reward** (Поощрение) or **Penalty** (Штраф) and enter the points; if the rows already contain values, replace them with your own. You do not have to enter points in the first row: an empty first row gives 0 points.
6. Tap **Save** (Сохранить).

![New metric window: Deal opened for the first time, Tiers for the whole tier: up to 29 — penalty 10, from 30 — reward 20](https://articles-api.101-app.com/api/media/files/3e6840c0-575d-4818-b046-8feaeecb0e15/original)

## How conditions are checked

Conditions are checked against the deal at the moment of the first opening. The **Deal owner** condition filters deals by the deal owner at that moment, but the points go to whoever opened the deal: if you select Anna in the condition, first openings of deals whose deal owner is Anna are counted; everyone who opened one gets points — Anna herself and her colleagues.

## Calculation example

A training example; names and numbers are fictional. The **Deal opened for the first time** metric: **Tiers** scale, **For the whole tier**, up to 29 actions — **Penalty** 10 points, from 30 actions — **Reward** 20 points, settlement period of one month.

- Over a month, Anna opened 34 deals for the first time — this is the "from 30" tier: **20 KPI points**.
- Goodman Alex opened 12 deals for the first time — this is the first tier: **−10 KPI points**.

## Common mistakes

- **The employee had opened the deal before.** If they first opened it in one of the past settlement periods — including before the version started — the action has already occurred and will not occur again.
- **The deal was only seen on the board.** Opening the deal window is what counts, not the card on the board.
- **Expecting points for every opening.** Only each employee's first opening counts.
- **The points went to someone other than the deal owner.** The action is credited to anyone who opened the deal.

## Related guides

- Previous: [Deal deleted](deal-deleted.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23bbc-8976-73bf-b4f5-dd4c127a9750). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
