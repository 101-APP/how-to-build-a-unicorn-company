---
title: "How KPI performance calculation works"
description: "How to score managers' KPI points for deal actions in 101 CRM: rule versions, settlement period, metrics, who gets the points and initial setup."
keywords: "101, construction ERP, renovation business software, Sales and CRM, Performance (KPI), How KPI works"
section: "Sales and CRM / Performance (KPI)"
source: https://101-app.com/help/app/sales/settings/kpi/01a238ce-13e9-733f-add5-770d1a00bf5b
updated: 2026-12-03
lang: en
---

# How KPI performance calculation works

[Contents](../../../README.md) › [Sales and CRM](../../README.md) › Performance (KPI)

> How to score managers' KPI points for deal actions in 101 CRM: rule versions, settlement period, metrics, who gets the points and initial setup.

The **Performance (KPI)** (Эффективность (KPI)) section in the pipeline settings calculates managers' KPI points for actions on deals: calls, meetings, tasks, creating deals, moving a deal to a stage and others. You set the rules — how many points to award or deduct for which action — and 101 finds these actions in the deal history and adds up each employee's points per day, week or month.

The section calculates points only. Money, bonuses and compensation reports are not calculated in it. In the **Calculation procedure** (Порядок расчёта) block under the metric list, the item **At the end of the settlement period** (По окончании расчётного периода) mentions a report and a compensation calculation. That is what the interface says, but at present no report or compensation is calculated: the only result of a period is the total of KPI points.

## Who sets up the rules and who sees the points

- **Rules can be set up** by the company owner, the head of the company and pipeline members with the **Pipeline: edit structure** (Воронка: редактировать структуру) permission. Only they have the **Edit pipeline** (Редактировать воронку) gear icon that opens the settings.
- **Members' points** are shown in the pipeline's **Members** (Участники) section. It can be opened by those who have the **Members and access: manage** (Участники и доступ: управлять) permission.
- **All members' points** in this section are visible to the company owner, the head of the company and members with the **Pipeline: edit structure** permission, if they can open **Members**. An employee who has only the **Members and access: manage** permission can open **Members** but sees only their own points.
- Other pipeline members currently have no separate screen with KPI points.

## What the calculation consists of

### Rule versions

A pipeline's rules are stored as versions. Each version has its own start date, settlement period and list of metrics. The version heading shows its state:

- **Active now** (Действует сейчас) — the rules by which points are being calculated now;
- **Effective from …** (Действует с …) — the next version, which takes effect on the specified day. There can be only one next version: while it exists, the **Create version** (Создать версию) button is inactive;
- "start date — end date" — past versions.

Only the next version can be edited. The active and past versions cannot be changed: points are already calculated by them, and a retroactive edit would change the totals. You can delete the next version — together with its metrics — and a past one: a past version disappears from the list, but the KPI points for its periods are kept. The active version cannot be deleted. To change the calculation, create a new version — it replaces the active one from its start date. **A new version is created empty**: the metrics of the active version are not copied into it, so you need to add them again.

### Effective date

A version takes effect at 00:00 on the day specified in the **Effective date** (Начало действия) row. Right after creation it contains the start of the next settlement period of the active version: the 1st of next month, the nearest Monday or tomorrow. For the first version the period defaults to a month, so it starts on the 1st of next month; if you change its period before picking a date manually, the start date adjusts to the new period.

You pick a different date in the calendar: no earlier than tomorrow. If the new version starts within the current period of the active version, that period ends early — the calendar warns you about this.

### Settlement period

The settlement period is the span over which points accumulate: **Day** (День), **Week** (Неделя) or **Month** (Месяц). Periods follow the calendar: a day runs from 00:00 to 00:00, a week starts on Monday, a month on the 1st. The first period of a version can be partial: a monthly version started on the 10th first counts the days up to the end of the month.

Boundaries are calculated in the version's time zone. This is the time zone from the profile of the person who created the version, or, if the profile has none, the time zone of their device.

The total is saved permanently 2 hours after the period ends: this leaves time for call results and marks about meetings that did not take place to arrive. The next period starts from zero. A saved total no longer changes — neither deal edits nor new rule versions affect it.

### Metrics

A metric is a single scoring rule. In it you choose:

- **the action** — what counts: **Call with a customer** (Разговор с клиентом), **Deal created** (Сделка создана), **Meeting held** (Встреча состоялась), **Task overdue** (Задача просрочена) and others. Some actions have a refinement, for example **Target stage** (Целевой этап) for moving a deal to a stage. Each action is described in the "[Actions](../../README.md)" subcategory;
- **conditions** in the **Only if** (При условии) block — for example, only deals of a particular deal owner or only calls of 60 seconds or longer. Without conditions every action counts. See "[KPI metric conditions](kpi-metric-conditions.md)" for details;
- **the scale** in the **KPI points** (Баллы KPI) block — **Per action** (За действие), **Tiers** (Ступени) or **% of amount** (% от суммы). See "[KPI point scales](kpi-score-scales.md)" for details;
- the **No more than once per deal** (Не больше одного раза на сделку) toggle: repeats of the action on the same deal within the settlement period are not counted again for the same employee. For example, 3 calls by one manager on one deal count as 1 action; if two managers called, each of them gets one.

A metric has no separate name: in the list it is labeled with its action. One version can hold up to 50 metrics. The same action can be added to several metrics with different conditions. The points of all metrics are added together, and the total can be negative.

## Who gets the points

Points go to the person who performed the action, not necessarily to the deal owner:

- a conversation or unanswered call — to the employee who talked or called; a missed incoming call — to whoever owned the deal at that moment;
- a meeting — to the organizer, that is, the assignee of the task with a video meeting;
- **Deal assigned to manager** (Сделка назначена менеджеру) — to the new deal owner;
- task status change and overdue task — to the task assignee;
- creating and moving a deal — to whoever did it; if automation did it without a person, to the deal owner at that moment.

If an action has no employee it can be credited to, it is not credited to anyone.

The calculation includes all pipeline members who can work with deals, even without a single action, and everyone who was credited with at least one action during the period, including those who have left the pipeline.

## How to set up the calculation from scratch

Before you start, make sure you have the **Pipeline: edit structure** permission or that you are the owner or head of the company.

## On a computer

### 1. Open the section

1. Open CRM and the pipeline you need.
2. Click the **Edit pipeline** gear icon.
3. In the settings menu on the left, select **Performance (KPI)**.

![101 pipeline settings: the Performance (KPI) item and the "No calculation rules yet" empty state](https://articles-api.101-app.com/api/media/files/67fd9d86-7439-4ec7-b7e2-1c657e44e9c1/original)

If there are no rules yet, the section says **No calculation rules yet** (Правил расчёта пока нет).

### 2. Create a version

Click **Set up calculation** (Настроить расчёт) in the empty section or **Create version** at the top right. A version headed **Effective from …** appears right away: by default the period is a month and the start is the 1st of next month.

To choose a different date, click the date in the **Effective date** row and pick a day in the calendar.

![KPI rule version "Effective from January 1, 2027" with the Effective date calendar open](https://articles-api.101-app.com/api/media/files/e4733588-052c-4c8c-a9f6-e6a25e867846/original)

### 3. Choose the settlement period

Click the value in the **Settlement period** (Расчётный период) row and select **Day**, **Week** or **Month**. The "?" icon next to it explains what the period is. Changes are saved immediately.

![The Settlement period list with the options Day, Week, Month](https://articles-api.101-app.com/api/media/files/a0585366-db81-4066-8554-3e464d7a43ad/original)

### 4. Add a metric

1. Click **Add metric** (Добавить показатель).
2. In the **New metric** (Новый показатель) window, select the **Action** (Действие). Some actions show a refinement, for example **Target stage**.
3. If needed, click **Add condition** (Добавить условие) in the **Only if** block.
4. In the **KPI points** block, turn on **No more than once per deal** if needed and choose a scale.
5. In the **Type** (Тип) field, select **Reward** (Поощрение) — points are awarded — or **Penalty** (Штраф) — points are deducted. Enter the number of points.
6. Click **Save** (Сохранить).

![The New metric window with the Action, Conditions and KPI points fields](https://articles-api.101-app.com/api/media/files/e310584b-adc4-40a6-a4e3-425c96abfc35/original)

### 5. Check the metric list

The metric appears in the **Metrics** (Показатели) list. To change it, click **Edit** (Изменить); to delete it, click the trash icon. Add the other metrics the same way.

![Metric list of a KPI version: conversation with customer, deal creation, meeting and move to stage](https://articles-api.101-app.com/api/media/files/dd63f64d-3809-4d99-bef6-c26a1e283ca4/original)

Until a version takes effect, you can change it. If it has no metrics, the section warns you that no points will be calculated from the start date. You can delete the whole next version with the trash icon in its heading row.

## On a phone

### 1. Open the section

1. Open CRM and the pipeline you need.
2. In the pipeline list, on the card of the pipeline you need, tap **Pipeline actions** (Действия воронки) and select **Settings** (Настройки).
3. In the list of settings sections, tap **Performance (KPI)** — it is the last item. If another section opened right away, go back to the list.

![101 pipeline settings: the Performance (KPI) item and the "No calculation rules yet" empty state](https://articles-api.101-app.com/api/media/files/67fd9d86-7439-4ec7-b7e2-1c657e44e9c1/original)

If there are no rules yet, the section says **No calculation rules yet**.

### 2. Create a version

Tap **Set up calculation** in the empty section or the **Create version** button with the "+" icon. A version headed **Effective from …** appears right away: by default the period is a month and the start is the 1st of next month.

To choose a different date, tap the date in the **Effective date** row, pick a day and confirm with the checkmark.

![KPI rule version "Effective from January 1, 2027" with the Effective date calendar open](https://articles-api.101-app.com/api/media/files/e4733588-052c-4c8c-a9f6-e6a25e867846/original)

### 3. Choose the settlement period

Tap the value in the **Settlement period** row and select **Day**, **Week** or **Month**. The "?" icon next to it explains what the period is. Changes are saved immediately.

![The Settlement period list with the options Day, Week, Month](https://articles-api.101-app.com/api/media/files/a0585366-db81-4066-8554-3e464d7a43ad/original)

### 4. Add a metric

1. Tap **Add metric**.
2. In the **New metric** window, select the **Action**. Some actions show a refinement, for example **Target stage**.
3. If needed, tap **Add condition** in the **Only if** block.
4. In the **KPI points** block, turn on **No more than once per deal** if needed and choose a scale.
5. In the **Type** field, select **Reward** or **Penalty** and enter the number of points.
6. Tap **Save**.

![The New metric window with the Action, Conditions and KPI points fields](https://articles-api.101-app.com/api/media/files/e310584b-adc4-40a6-a4e3-425c96abfc35/original)

### 5. Check the metric list

The metric appears in the **Metrics** list. **Edit** opens it again, the trash icon deletes it. Add the other metrics the same way.

![Metric list of a KPI version: conversation with customer, deal creation, meeting and move to stage](https://articles-api.101-app.com/api/media/files/dd63f64d-3809-4d99-bef6-c26a1e283ca4/original)

Until a version takes effect, you can change it. If it has no metrics, the section warns you that no points will be calculated from the start date. You can delete the whole next version with the trash icon in its heading row.

## How to change the rules

1. Click **Create version**. The button is available only if there is no next version yet.
2. Add all the metrics you need to the new version — both the changed ones and those that stay the same.
3. Check the date in the **Effective date** row.

Until that date points are calculated by the active version, and from that date by the new one. If you change your mind, delete the next version with the trash icon: its metrics are deleted with it.

## Where the points are shown

Points for the current period are shown on employee cards in the pipeline's **Members** section, with the tooltip **KPI points for …** (Баллы KPI за …). A dash may appear instead of a number, with the reason in the tooltip:

- **Calculation starts …** (Расчёт начнётся …) — the first version has not taken effect yet;
- **Calculation rules are not set up** (Правила расчёта не настроены) — there are no versions;
- **Not included in the calculation** (Не участвует в расчёте) — the employee does not work with this pipeline's deals and nothing was credited to them during the period.

Clicking the points opens the **Calculation rules** (Правила расчёта) window with the active rules in read-only mode. If there are no rules yet and you can set them up, clicking takes you to the **Performance (KPI)** section.

## Calculation example

A training example with made-up numbers. The settlement period is a week. Metrics:

1. **Call with a customer** with the condition **Duration in seconds** (Длительность в секундах) from 60, **Per action** — 2 points.
2. **Unanswered call** (Недозвон), **Per action**, **Penalty** — 1 point.
3. **Deal moved to stage** (Сделка переведена на этап) with the target stage "Won", **% of amount** — 1% of the numeric field "Contract amount".

In a week a manager had 30 conversations longer than a minute, 8 unanswered calls and one deal of 150,000 moved to the "Won" stage. Result: 30 × 2 − 8 × 1 + 1,500 = **1,552 KPI points**.

For the third metric the **No more than once per deal** toggle is always on — the **% of amount** scale does not let you turn it off. So a deal that was moved back from the "Won" stage and then moved to it again will not be counted a second time in this period.

## Common mistakes

- **You cannot change the metrics.** Only a version that has not yet taken effect can be edited. For the active one, create a new version.
- **Points stopped being calculated after the version changed.** A new version is created empty. If you do not add metrics to it, no points are calculated from the start date.
- **You cannot delete a version.** The active version cannot be deleted — a new version replaces it from its own start date. The next and past versions are deleted with the trash icon in the heading row.
- **The Create version button is inactive.** A next version already exists. Edit it or delete it.
- **You cannot start the calculation today.** The earliest start date is tomorrow.
- **Points went to someone other than the deal owner.** Points go to the person who performed the action. The **Deal owner** (Ответственный) condition only filters deals and does not change who is credited with the action.
- **Repeated calls on one deal are counted several times.** Turn on **No more than once per deal**.
- **A metric does not save.** Check the limits: up to 50 metrics per version, up to 20 tiers, points up to 1,000,000.
- **A meeting was not counted.** Only video meetings in 101 count — tasks with a video call linked to a deal. Meetings outside 101 are not included in the calculation.
- **You changed a deal but the points were not recalculated.** Conditions are checked against the deal at the moment of the action, and actions already counted are not recalculated.

Other articles of this section are in the "[Performance (KPI)](../../README.md)" category, for example "[KPI metric conditions](kpi-metric-conditions.md)". Related settings: "[Pipeline settings](../pipeline-settings.md)", "[Deal distribution](../distribution.md)", "[Deal fields](../deal-fields.md)".

## Related guides

- Next: [Point scales](kpi-score-scales.md)
- Chapter: [3. Sales and CRM](../../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../../workflows/02-lead-to-deal.md)
- Workflow: [An AI agent for every department: how to make AI know your company from the inside](../../../workflows/10-ai-agent-across-departments.md)
- [All workflows, from lead to profit](../../../workflows/README.md) · [Interface index: buttons and sections](../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/01a238ce-13e9-733f-add5-770d1a00bf5b). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../GET-101.md)
