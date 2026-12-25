---
title: "KPI action \"Deal fields changed\""
description: "How to award KPI points for editing deal fields: any field or one field, how text edits are merged, repeats per deal and a calculation example."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Deal fields changed"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23bad-2b32-7435-8b0d-6994558a4439
updated: 2026-12-03
lang: en
---

# KPI action "Deal fields changed"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to award KPI points for editing deal fields: any field or one field, how text edits are merged, repeats per deal and a calculation example.

The **Deal fields changed** (Изменены поля сделки) action is counted when an employee changes deal fields: the title, contact, unregistered contact or the pipeline's own custom fields. With it you can train managers to keep deals up to date in the CRM, for example to fill in the contract amount on time. The action has one setting of its own — **Deal field** (Поле сделки).

## Who gets it and for what

- The points go to the employee who changed the field: in the browser, in the app, through [101 AI](../../../../13-ai/assistant.md) or an [MCP connection](../../../../14-integrations/mcp.md).
- An edit is a change to **Deal name** (Название сделки), **Contact** (Контакт), **Unregistered contact** (Контакт без регистрации) or the deal's custom fields, including clearing a value.
- One save of a deal is one action, even if several fields were changed in it.
- Changing the stage and changing the deal owner are separate actions: **Deal moved to stage** (Сделка переведена на этап) and **Deal assigned to manager** (Сделка назначена менеджеру).
- Values filled in when the deal was created are not counted as edits.
- If a field changed without an employee, for example a source webhook added data, the action is not credited to anyone.

## How edits are merged

Text is saved as you type, so consecutive edits to the same text fields by one employee through the same channel — only in the browser, only in the iOS app, only in the Android app or only through MCP — are merged into one action as long as no more than 5 minutes pass between edits and there were no other entries in the deal between them. If the text is eventually returned to the original, the action disappears.

Edits to the content of a **Page** (Страница) type field by one employee are also counted as one action per 5 minutes.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or head. Where pipeline settings are located is described in "[How to open pipeline settings](../../pipeline-settings.md)".
- A rule version that has not taken effect yet: the metrics of the current version cannot be changed; to make changes, create a new version with the **Create version** (Создать версию) button.
- To count edits to your own field, the field must exist in the pipeline and be enabled — see "[How to add a text field in deal settings](../../deal-fields.md)".

How versions, the settlement period and metrics work is described in "[How performance (KPI) calculation works](../how-kpi-works.md)", how to filter actions with conditions in "[KPI metric conditions](../kpi-metric-conditions.md)", and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales calculate in "[KPI point scales](../kpi-score-scales.md)".

## How to add the metric

### On a computer

1. Open the CRM and the pipeline you need, click the **Edit pipeline** (Редактировать воронку) gear and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Deal** (Сделка) group, select **Deal fields changed**. The **Deal field** field with the value **Any field** (Любое поле) appears below it.
4. To count any edit, leave **Any field**. To count edits to one field, click **Deal field** — a list opens below the field — and select **Deal name**, **Contact**, **Unregistered contact** or your own pipeline field, for example **Contract amount** (Сумма договора).

![Open Deal field list: Any field, Deal title, Contact, Unregistered contact, Contract amount](https://articles-api.101-app.com/api/media/files/f422b39f-8575-4261-9620-1577520dbeb8/original)

5. If not all such actions should count, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Only actions that match all conditions at once are counted.
6. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** (Не больше одного раза на сделку) if you need to count the deal rather than every edit. Choose a scale, for example **Per action**, in the **Type** (Тип) field choose **Reward** (Поощрение) and enter the points.
7. Click **Save** (Сохранить). A metric with a selected field is named **Field "…" changed** (Изменено поле «…») in the list.

![New metric window: Deal fields changed, Contract amount field, no more than once per deal, 1 KPI point](https://articles-api.101-app.com/api/media/files/72fcab66-ff4a-4c51-9b8d-8204c2bb2218/original)

### On a phone

1. Open the CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the section list.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** (Действие) list and, in the **Deal** (Сделка) group, select **Deal fields changed**. The **Deal field** field with the value **Any field** (Любое поле) appears below it.
4. To count any edit, leave **Any field**. To count edits to one field, tap **Deal field** — the list opens as a separate sheet — and select **Deal name**, **Contact**, **Unregistered contact** or your own pipeline field, for example **Contract amount** (Сумма договора).

![Open Deal field list: Any field, Deal title, Contact, Unregistered contact, Contract amount](https://articles-api.101-app.com/api/media/files/f422b39f-8575-4261-9620-1577520dbeb8/original)

5. If not all such actions should count, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and choose what to check, for example **Stage** (Этап) or **Deal owner** (Ответственный). Only actions that match all conditions at once are counted.
6. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** (Не больше одного раза на сделку) if you need to count the deal rather than every edit. Choose a scale, for example **Per action**, in the **Type** (Тип) field choose **Reward** (Поощрение) and enter the points.
7. Tap **Save** (Сохранить). A metric with a selected field is named **Field "…" changed** (Изменено поле «…») in the list.

![New metric window: Deal fields changed, Contract amount field, no more than once per deal, 1 KPI point](https://articles-api.101-app.com/api/media/files/72fcab66-ff4a-4c51-9b8d-8204c2bb2218/original)

## How field selection works

If one field is selected in **Deal field**, the action is counted when that field changed in a save, even together with other fields. One field is selected per metric; for several fields, add several metrics.

Conditions are checked against the deal immediately after the edit. If the deal is changed later, points already awarded are not recalculated.

## Calculation example

A training example; names and numbers are fictional. The **Field "Contract amount" changed** metric: **No more than once per deal** on, **Per action** scale, **Reward**, 1 KPI point, settlement period of one month.

- Over a month, Goodman Alex changed **Contract amount** 9 times in 4 deals and edited the titles of other deals another 15 times.
- This metric does not count title edits. Because of the toggle, each of the 4 deals is counted once: 4 × 1 = **4 KPI points**. Without the toggle — 9 × 1 = **9 KPI points**.

## Common mistakes

- **Points for every small edit.** Text edits by one employee are merged, but edits with a break of more than 5 minutes are separate actions. Turn on **No more than once per deal** if the number of deals is what matters.
- **The field was filled in when the deal was created.** That is not an edit — no action occurs.
- **A webhook added the data.** Without an employee, the action is not credited to anyone.
- **The field you need is not in the list.** **Deal field** shows the standard fields and the enabled custom fields of this pipeline.

## Related guides

- Previous: [Deal assigned to a manager](deal-assigned-to-manager.md)
- Next: [Deal deleted](deal-deleted.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23bad-2b32-7435-8b0d-6994558a4439). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
