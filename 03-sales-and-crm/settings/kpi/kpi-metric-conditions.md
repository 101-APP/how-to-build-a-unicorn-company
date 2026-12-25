---
title: "KPI metric conditions"
description: "How to count only the right actions in KPI in 101 CRM: conditions on deal owner, fields and source, call and meeting duration. With examples."
keywords: "101, construction ERP, renovation business software, Sales and CRM, Performance (KPI), Metric conditions"
section: "Sales and CRM / Performance (KPI)"
source: https://101-app.com/help/app/sales/settings/kpi/01a238da-a86a-77fc-ade5-6585c60912b3
updated: 2026-12-03
lang: en
---

# KPI metric conditions

[Contents](../../../README.md) › [Sales and CRM](../../README.md) › Performance (KPI)

> How to count only the right actions in KPI in 101 CRM: conditions on deal owner, fields and source, call and meeting duration. With examples.

The conditions in the **Only if** (При условии) block of the metric window filter which actions count toward KPI. Without conditions every action of the selected type counts. With conditions, only those that match all of them at once count: for example, conversations with a customer lasting at least a minute, or new deals handled by a specific manager.

Conditions do not decide who gets the points: that is determined by the action itself. For example, a conversation is credited to the person who talked.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or head.
- A rule version that has not yet taken effect: the metrics of the active version cannot be changed, so you create a new version for changes.

How versions, the settlement period and metrics work is described in the "[Performance (KPI)](../../README.md)" section.

## How to add a condition

### On a computer

1. Open CRM and the pipeline you need, click the **Edit pipeline** (Редактировать воронку) gear icon and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель) or **Edit** (Изменить) on an existing metric.
3. Select the **Action** (Действие).
4. In the **Only if** block, click **Add condition** (Добавить условие) and choose in the menu what to check.

![The Add condition menu with the groups Action, Deal, Deal source and When the deal was created](https://articles-api.101-app.com/api/media/files/84ebb8df-b8cf-4f1e-8dd2-69e319272ef0/original)

5. In the list that opens, choose the comparison method, for example **Selected only** (Только выбранные) or **Except selected** (Кроме выбранных), and check the values. For numbers, enter a number instead.

![The Source type condition: Only selected or Except selected, with the options Instagram, Avito, Forms, Webhook, API](https://articles-api.101-app.com/api/media/files/5a2dcbf4-b392-4f3b-9c70-1c64f1403ef4/original)

6. To add another condition, click **Add condition** again. The trash icon in a condition's row removes it.
7. Click **Save** (Сохранить).

![The Conditions block with the condition Deal owner: Goodman Alex and the Add condition button](https://articles-api.101-app.com/api/media/files/9c248c30-47b2-485b-8238-ae8f8719c7cb/original)

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** in the list of sections.
2. In the version headed **Effective from …**, tap **Add metric** or **Edit** on an existing metric.
3. Select the **Action**.
4. In the **Only if** block, tap **Add condition** and choose in the menu what to check.

![The Add condition menu with the groups Action, Deal, Deal source and When the deal was created](https://articles-api.101-app.com/api/media/files/84ebb8df-b8cf-4f1e-8dd2-69e319272ef0/original)

5. In the list that opens, choose the comparison method, for example **Selected only** or **Except selected**, and check the values. For numbers, enter a number instead.

![The Source type condition: Only selected or Except selected, with the options Instagram, Avito, Forms, Webhook, API](https://articles-api.101-app.com/api/media/files/5a2dcbf4-b392-4f3b-9c70-1c64f1403ef4/original)

6. To add another condition, tap **Add condition** again. The trash icon in a condition's row removes it.
7. Tap **Save**.

![The Conditions block with the condition Deal owner: Goodman Alex and the Add condition button](https://articles-api.101-app.com/api/media/files/9c248c30-47b2-485b-8238-ae8f8719c7cb/original)

In the metric list, the conditions are shown under the action, after the words **Conditions:** (При условии:).

## How conditions combine

All conditions of a metric must be met at the same time. There is no "any of the conditions" option. One field can be added several times with different values or comparison methods, for example "Contract amount" **At least** (Не меньше) 100,000 and **At most** (Не больше) 500,000. The only thing not allowed is two completely identical conditions — the same field, the same comparison method and the same value: the window shows **Conditions must not repeat** (Условия не должны повторяться). **Deal owner** (Ответственный) and **Duration** (Длительность) can each be added only once: after the first time they disappear from the menu.

- **Several values of one field** are selected in a single condition: **Source type** (Тип источника) → **Selected only** → Forms and Webhook. A deal matches if it has any of the selected types.
- **An exclusion** is set with **Except selected**: **Source type** → **Except selected** → Avito.
- **Different fields joined by "or"** — make two metrics with the same action and different conditions. Make sure the conditions do not overlap: an action that matches both metrics is counted in both.

## Conditions are checked at the moment of the action

101 checks the deal as it was at the moment of the action. If the deal is changed later — its source, amount or deal owner — the points already counted do not change. The hint in deal conditions reminds you of this: **The deal the action was performed on is checked as it was at that moment. If the deal is changed later, the points do not change** (Проверяется сделка, по которой выполнено действие, — какой она была в этот момент. Если сделку изменят позже, баллы не изменятся).

Actions recorded before 101 started saving the state of the deal together with the action will not be counted in a metric with a condition on deal fields.

## Available conditions

The **Add condition** menu is divided into groups. The set depends on the action and the pipeline: the **Deal** (Сделка) group also contains the deal fields of this pipeline.

**Action** — only calls and meetings have this group:

- **Duration in seconds** (Длительность в секундах) — for **Call with a customer** (Разговор с клиентом): conversations no shorter than the specified value count, from 1 to 86,400 seconds;
- **Duration in minutes** (Длительность в минутах) — for **Meeting held** (Встреча состоялась): from 1 to 1,440 minutes.

The hint next to the field: **Shorter ones are not counted** (Более короткие не засчитываются).

**Deal**: **Deal owner**, **Stage** (Этап), **Deal name** (Название сделки), **Lead** (Лид), **Deal has a contact** (У сделки есть контакт), **Contact** (Контакт), **Deal creator** (Создатель сделки) and the pipeline's deal fields, for example "Contract amount".

The **Deal owner** condition checks who handled the deal at the moment of the action. You can select **All** (Все) — the deal had any owner — or specific people, up to 50. The list includes members who can create and edit the pipeline's deals, and the company owner. The hint: **Counted only if one of the selected people handled the deal at the moment of the action** (Засчитывается, только если в момент действия сделку вёл один из выбранных). An action on a deal without an owner does not match this condition.

![The Deal owner condition: Goodman Alex and Anna Orlova selected, the All option and the hint](https://articles-api.101-app.com/api/media/files/4115c3d0-522f-46eb-85af-ff8c78b94d27/original)

**Deal source** (Источник сделки): **Source** (Источник), **Source type**, **Source name** (Название источника), **Source is active** (Источник активен). **Source type** offers Instagram, Avito, Forms, Webhook and API.

**When the deal was created** (Когда создана сделка): **Deal creation hour** (Час создания сделки), **Deal creation day of week** (День недели создания сделки), **Deal created on a day off** (Сделка создана в выходной). The conditions in this group are not yet taken into account when calculating points, so do not add them to metrics.

**Comparison methods** depend on the field type:

- lists — source, stage, people, field options — **Selected only** or **Except selected**;
- numbers — **At least**, **At most** or **Exactly** (Ровно);
- text — **Contains** (Содержит) or **Matches** (Совпадает), case-insensitive;
- yes or no — **Yes** (Да) or **No** (Нет).

Refinements of the action itself, for example **Target stage** (Целевой этап) for **Deal moved to stage** (Сделка переведена на этап), are selected under the **Action** field, not in the **Only if** block.

## Examples

1. **Conversations of at least a minute.** Action **Call with a customer**, condition **Duration in seconds** — 60, scale **Per action** (За действие) — 1 point. Short connections are not counted.
2. **New deals from forms.** Action **Deal created** (Сделка создана), condition **Source type** → **Selected only** → Forms, **Per action** — 3 points.
3. **Missed calls on two managers' deals.** Action **Missed incoming call** (Пропущенный входящий), condition **Deal owner** → Goodman Alex and Anna Orlova, **Penalty** (Штраф) — 2 points. A missed call is credited to the deal owner, so the penalty goes to whichever of them handled the deal.
4. **Large deals separately.** Action **Deal moved to stage**, **Target stage** — "Won", condition "Contract amount" → **At least** → 500,000, scale **Per action** — 50 points. The amount is checked at the moment of the move.
5. **Deals within an amount range.** Action **Deal moved to stage**, **Target stage** — "Won", conditions "Contract amount" → **At least** → 100,000 and "Contract amount" → **At most** → 500,000, scale **Per action** — 20 points.
6. **Substantive meetings only.** Action **Meeting held**, condition **Duration in minutes** — 15.

## Common mistakes

- **The metric counts nothing.** Check whether the conditions contradict each other: all conditions must be met at the same time. If the metric has a condition from the **When the deal was created** group, remove it — such conditions are not yet taken into account.
- **Points went to someone other than the person specified in Deal owner.** The **Deal owner** condition only filters deals. Points go to whoever the action is credited to: with the condition "Goodman Alex", another manager's conversation on Goodman Alex's deal is credited to the person who talked.
- **You changed a deal's source or amount but the points were not recalculated.** Conditions are checked against the state of the deal at the moment of the action.
- **There is no Duration condition.** Only **Call with a customer** and **Meeting held** have it.
- **The person you need is not in Deal owner.** You can select only those who can create and edit the pipeline's deals. Check their access to the pipeline.
- **"Conditions must not repeat".** Two conditions are completely identical — delete the extra one or change the value.
- **An action was counted in two metrics.** The conditions of metrics with the same action overlap — separate them, for example **Selected only** in one and **Except selected** in the other.

## Further reading

- [Performance (KPI)](../../README.md) — all articles of the section.
- [Deal fields](../deal-fields.md) — how to add a field, for example "Contract amount".
- [Deal distribution](../distribution.md) — the same condition fields are used there to assign a deal owner.

## Related guides

- Previous: [Point scales](kpi-score-scales.md)
- Chapter: [3. Sales and CRM](../../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../../workflows/02-lead-to-deal.md)
- [All workflows, from lead to profit](../../../workflows/README.md) · [Interface index: buttons and sections](../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/01a238da-a86a-77fc-ade5-6585c60912b3). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../GET-101.md)
