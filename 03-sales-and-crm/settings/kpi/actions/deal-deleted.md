---
title: "KPI action \"Deal deleted\""
description: "How to track deal deletion in manager KPI: who gets Deal deleted, how to set a penalty and what happens to points already awarded."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Deal deleted"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23bb6-e363-76c1-bf5a-802f631447aa
updated: 2026-12-03
lang: en
---

# KPI action "Deal deleted"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to track deal deletion in manager KPI: who gets Deal deleted, how to set a penalty and what happens to points already awarded.

The **Deal deleted** (Сделка удалена) action is counted for the employee who deleted a deal. With it you can penalize deal deletion, for example so that managers move unsuccessful deals to the stage for lost ones instead of deleting them. The action has no settings of its own: only the common conditions, the **No more than once per deal** (Не больше одного раза на сделку) toggle and the scale.

## Who gets it and for what

- The points go to the employee who deleted the deal: in the browser, in the app, through [101 AI](../../../../13-ai/assistant.md) or an [MCP connection](../../../../14-integrations/mcp.md).
- A deal can be deleted only by someone who has permission to delete deals in that pipeline.
- The action falls into the settlement period in which the deal was deleted.
- A deal is deleted only once, so **No more than once per deal** does not affect this metric.

## What happens to points already awarded

Deletion does not remove points already credited for this deal: for creating it, moving it to stages, editing fields and other actions. The penalty for deletion is added separately, only if this metric is set up.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or head. Where pipeline settings are located is described in "[How to open pipeline settings](../../pipeline-settings.md)".
- A rule version that has not taken effect yet: the metrics of the current version cannot be changed; to make changes, create a new version with the **Create version** (Создать версию) button.

How versions, the settlement period and metrics work is described in "[How performance (KPI) calculation works](../how-kpi-works.md)", how to filter actions with conditions in "[KPI metric conditions](../kpi-metric-conditions.md)", and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales calculate in "[KPI point scales](../kpi-score-scales.md)".

## How to add the metric

### On a computer

1. Open the CRM and the pipeline you need, click the **Edit pipeline** (Редактировать воронку) gear and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Deal** (Сделка) group, select **Deal deleted**. This action has no settings of its own.
4. If not all deletions should be penalized, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and choose what to check. For example, the condition **Deal has a contact** (У сделки есть контакт) with the value **yes** (да) leaves only deals with a customer contact in the calculation.
5. In the **KPI points** (Баллы KPI) block, choose a scale, for example **Per action**, in the **Type** (Тип) field choose **Penalty** (Штраф) and enter a number in the **KPI points per action** (Баллов KPI за действие) field without a minus sign: the sign is set by **Type**.
6. Click **Save** (Сохранить).

![New metric window: Deal deleted, condition Deal has a contact: yes, Penalty, 5 KPI points](https://articles-api.101-app.com/api/media/files/76ca1943-b6a1-48c6-b2ed-27c636fa2e2f/original)

### On a phone

1. Open the CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the section list.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Deal** (Сделка) group, select **Deal deleted**. This action has no settings of its own.
4. If not all deletions should be penalized, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and choose what to check. For example, the condition **Deal has a contact** (У сделки есть контакт) with the value **yes** (да) leaves only deals with a customer contact in the calculation.
5. In the **KPI points** (Баллы KPI) block, choose a scale, for example **Per action**, in the **Type** (Тип) field choose **Penalty** (Штраф) and enter a number in the **KPI points per action** (Баллов KPI за действие) field without a minus sign: the sign is set by **Type**.
6. Tap **Save** (Сохранить).

![New metric window: Deal deleted, condition Deal has a contact: yes, Penalty, 5 KPI points](https://articles-api.101-app.com/api/media/files/76ca1943-b6a1-48c6-b2ed-27c636fa2e2f/original)

## How conditions are checked

Conditions are checked against the deal as it was at deletion: the stage, fields, contact and deal owner before deletion. The **Deal owner** (Ответственный) condition filters deals by the deal owner before deletion, but the points still go to the person who deleted the deal.

## Calculation example

A training example; names and numbers are fictional. The **Deal deleted** metric with the condition "Deal has a contact: yes": **Per action** scale, **Penalty**, 5 KPI points, settlement period of one month.

- Over a month, Goodman Alex deleted 3 deals: two with a customer contact and one empty deal without a contact.
- 2 deletions are counted: 2 × (−5) = **−10 KPI points**.

## Common mistakes

- **Expecting deletion to write off the points for the deal.** Actions credited earlier for the deal remain.
- **The penalty was entered with a minus sign.** The number is entered as positive, and the penalty is set in the **Type** field.
- **The deal was deleted before the version started.** Only deletions in the periods of this version are counted.

## Related guides

- Previous: [Deal fields changed](deal-fields-changed.md)
- Next: [Deal opened for the first time](deal-opened-first-time.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23bb6-e363-76c1-bf5a-802f631447aa). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
