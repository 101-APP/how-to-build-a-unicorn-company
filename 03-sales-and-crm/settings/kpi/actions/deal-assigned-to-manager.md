---
title: "KPI action \"Deal assigned to a manager\""
description: "How the Deal assigned to a manager KPI action works: points for the new deal owner when the deal owner changes, exceptions and a calculation example."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Deal assigned to a manager"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a2399a-8290-740c-a0e7-479a0a12547e
updated: 2026-12-03
lang: en
---

# KPI action "Deal assigned to a manager"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How the Deal assigned to a manager KPI action works: points for the new deal owner when the deal owner changes, exceptions and a calculation example.

The **Deal assigned to manager** (Сделка назначена менеджеру) action is counted when the deal owner of an existing deal is changed. The points go to the new deal owner. This way you can track how many deals a manager took over from colleagues or a supervisor. The action has no settings of its own: only the common conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and the scale.

## Who gets it and for what

- The action occurs when the deal owner is changed in an existing deal: in the deal window, through [101 AI](../../../../13-ai/assistant.md) or an [MCP connection](../../../../14-integrations/mcp.md).
- The points go to the **new** deal owner, not to the person who made the change. If a supervisor passed a deal to Anna, the action is credited to Anna. If an employee made themselves the deal owner, the action is credited to them.
- The deal owner a deal received at creation — manually or by a distribution rule — is not counted as this action. Creating a deal is counted by a separate action, "[Deal created](deal-created.md)": for the person who created it, or, if the deal arrived without an employee's involvement, for example from a form, for the deal owner.
- The action falls into the settlement period in which the deal owner was changed.

A distribution rule assigns a deal owner only to new deals, so this action occurs when the deal owner is changed in an already created deal.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or head. Where pipeline settings are located is described in "[How to open pipeline settings](../../pipeline-settings.md)".
- A rule version that has not taken effect yet: the metrics of the current version cannot be changed; to make changes, create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in "[How performance (KPI) calculation works](../how-kpi-works.md)", how to filter actions with conditions in "[KPI metric conditions](../kpi-metric-conditions.md)", and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales calculate in "[KPI point scales](../kpi-score-scales.md)".

## How to add the metric

### On a computer

1. Open the CRM and the pipeline you need, click the **Edit pipeline** (Редактировать воронку) gear and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Deal** (Сделка) group, select **Deal assigned to manager**. This action has no settings of its own.
4. If not all such actions should count, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Only actions that match all conditions at once are counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if needed, choose a scale, for example **Per action**, in the **Type** (Тип) field choose **Reward** (Поощрение) and enter the points.
6. Click **Save** (Сохранить).

![New metric window: Deal assigned to a manager, no more than once per deal, Reward, 1 KPI point](https://articles-api.101-app.com/api/media/files/de512627-bec4-45d0-9045-4988e4f3a780/original)

### On a phone

1. Open the CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the section list.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Deal** (Сделка) group, select **Deal assigned to manager**. This action has no settings of its own.
4. If not all such actions should count, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Only actions that match all conditions at once are counted.
5. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** if needed, choose a scale, for example **Per action**, in the **Type** (Тип) field choose **Reward** (Поощрение) and enter the points.
6. Tap **Save** (Сохранить).

![New metric window: Deal assigned to a manager, no more than once per deal, Reward, 1 KPI point](https://articles-api.101-app.com/api/media/files/de512627-bec4-45d0-9045-4988e4f3a780/original)

## Repeats and conditions

If a deal was passed back and forth, each assignment is a separate action. A deal was given to Anna, returned to Goodman Alex and given to Anna again — without the toggle, Anna gets two actions. With **No more than once per deal** turned on, one employee is credited with one assignment per deal in a settlement period.

Conditions are checked against the deal immediately after the deal owner changes. The **Deal owner** condition compares the new deal owner: if you select Anna in it, only assignments to Anna are counted.

## Calculation example

A training example; names and numbers are fictional. The **Deal assigned to manager** metric: **No more than once per deal** on, **Per action** scale, **Reward**, 1 KPI point, settlement period of one month.

- Over a month, a supervisor passed 8 deals to Anna. One of them was returned to Goodman Alex and passed to Anna again.
- Another 5 deals came from a website form, and a distribution rule immediately made Anna the deal owner.
- Anna is credited with 8 assignments: 8 × 1 = **8 KPI points**. The repeat assignment of the same deal is not counted because of the toggle, and the 5 form deals are not counted because the deal owner was chosen at creation. Goodman Alex gets **1 KPI point** for the deal that was returned to him.

## Common mistakes

- **Expecting points for new deals distributed by a rule.** Assignment at creation does not produce this action. Such deals can be tracked with the **Deal created** (Сделка создана) action: a deal from a form or via the API is credited to the deal owner at creation.
- **The points went to someone other than the person who passed the deal.** The action is always credited to the new deal owner.
- **The same deal owner was selected.** If the deal owner did not change, there is no action.
- **The assignment was made before the version started.** Only assignments in the periods of this version are counted.

How to assign deal owners to new deals automatically is described in "[How to set up deal distribution in a 101 pipeline](../../distribution.md)".

## Related guides

- Previous: [Deal moved to a stage](deal-moved-to-stage.md)
- Next: [Deal fields changed](deal-fields-changed.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a2399a-8290-740c-a0e7-479a0a12547e). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
