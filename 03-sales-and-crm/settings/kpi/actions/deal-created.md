---
title: "KPI action \"Deal created\""
description: "How to award KPI points for new deals: who gets Deal created, including deals from forms and the API, with a setup and calculation example."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Deal created"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a2398d-2116-73c2-81bb-b97040a94d79
updated: 2026-12-03
lang: en
---

# KPI action "Deal created"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to award KPI points for new deals: who gets Deal created, including deals from forms and the API, with a setup and calculation example.

The **Deal created** (Сделка создана) action awards KPI points for every new deal in a pipeline. With it you can reward managers who enter deals themselves, or set a target for the number of new deals per settlement period. The action has no settings of its own: only the common conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and the scale.

## Who gets it and for what

- If an employee created the deal in the browser or in the app, they get the points.
- If the deal was created through an [MCP connection](../../../../14-integrations/mcp.md) or [101 AI](../../../../13-ai/assistant.md), the employee on whose behalf the assistant acted gets the points.
- If the deal arrived without an employee's involvement, for example by API key, from a website form, through registration or through a source webhook, the points go to the deal owner the deal received at creation: the default one or the one chosen by a distribution rule.
- The action falls into the settlement period in which the deal was created.
- A deal is created only once, so **No more than once per deal** does not affect this metric.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or head. Where pipeline settings are located is described in "[How to open pipeline settings](../../pipeline-settings.md)".
- A rule version that has not taken effect yet: the metrics of the current version cannot be changed; to make changes, create a new version with the **Create version** (Создать версию) button.
- For deals from forms and sources to be credited to the right managers, configure who becomes the deal owner — see "[How to set up deal distribution in a 101 pipeline](../../distribution.md)".

How versions, the settlement period and metrics work is described in "[How performance (KPI) calculation works](../how-kpi-works.md)", how to filter actions with conditions in "[KPI metric conditions](../kpi-metric-conditions.md)", and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales calculate in "[KPI point scales](../kpi-score-scales.md)".

## How to add the metric

### On a computer

1. Open the CRM and the pipeline you need, click the **Edit pipeline** (Редактировать воронку) gear and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Deal** (Сделка) group, select **Deal created**. This action has no settings of its own.
4. If not all such actions should count, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Only actions that match all conditions at once are counted.
5. In the **KPI points** (Баллы KPI) block, choose a scale, for example **Per action**, in the **Type** (Тип) field choose **Reward** (Поощрение) and enter a number in the **KPI points per action** (Баллов KPI за действие) field.
6. Click **Save** (Сохранить).

![New metric window: Deal created action, Per action, Reward, 2 KPI points per action](https://articles-api.101-app.com/api/media/files/a9c2deee-ffea-470c-bc52-b6f817cc7660/original)

### On a phone

1. Open the CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the section list.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Deal** (Сделка) group, select **Deal created**. This action has no settings of its own.
4. If not all such actions should count, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Only actions that match all conditions at once are counted.
5. In the **KPI points** (Баллы KPI) block, choose a scale, for example **Per action**, in the **Type** (Тип) field choose **Reward** (Поощрение) and enter a number in the **KPI points per action** (Баллов KPI за действие) field.
6. Tap **Save** (Сохранить).

![New metric window: Deal created action, Per action, Reward, 2 KPI points per action](https://articles-api.101-app.com/api/media/files/a9c2deee-ffea-470c-bc52-b6f817cc7660/original)

## How conditions are checked

Conditions are checked against the deal at the moment of creation: what its stage, source, deal owner and fields were. If the deal is changed later, points already awarded are not recalculated. A field value filled in after creation does not affect this action.

The **Deal owner** condition only filters deals and does not decide who gets the points. If Goodman Alex created a deal and immediately made Anna the deal owner, with the condition "Deal owner: Anna" the points go to Goodman Alex — he created the deal.

## Calculation example

A training example; names and numbers are fictional. The **Deal created** metric without conditions: **Per action** scale, **Reward**, 2 KPI points per action, settlement period of one month.

- Over a month, Goodman Alex created 14 deals himself. Another 6 deals came from a website form, and a distribution rule made him their deal owner.
- Goodman Alex is credited with 20 actions: (14 + 6) × 2 = **40 KPI points**.

## Common mistakes

- **The points for a form deal went to someone other than the person who handled it.** Creation is credited to the deal owner at the moment of creation. If the deal was later passed to another manager, the points for creation stay with the first one.
- **The deal was created before the version started.** Only deals created in the periods of this version are counted.
- **The deal was deleted.** Deletion does not cancel an already credited creation.
- **The No more than once per deal toggle changes nothing.** Creation never repeats.

How to add a source that deals come from is described in "[How to add a lead source record](../../sources.md)".

## Related guides

- Previous: [Task deleted](task-deleted.md)
- Next: [Deal moved to a stage](deal-moved-to-stage.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../../../workflows/02-lead-to-deal.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a2398d-2116-73c2-81bb-b97040a94d79). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
