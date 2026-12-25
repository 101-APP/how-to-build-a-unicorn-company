---
title: "KPI point scales"
description: "How 101 CRM calculates KPI points on the Per action, Tiers and % of amount scales, and how For the whole tier differs from For each in tier, with an example."
keywords: "101, construction ERP, renovation business software, Sales and CRM, Performance (KPI), Point scales"
section: "Sales and CRM / Performance (KPI)"
source: https://101-app.com/help/app/sales/settings/kpi/01a238d3-f6fb-765a-b6c4-a03afb854a5e
updated: 2026-12-03
lang: en
---

# KPI point scales

[Contents](../../../README.md) › [Sales and CRM](../../README.md) › Performance (KPI)

> How 101 CRM calculates KPI points on the Per action, Tiers and % of amount scales, and how For the whole tier differs from For each in tier, with an example.

The scale in the **KPI points** (Баллы KPI) block of the metric window decides how many points an employee gets for the actions credited to them during the settlement period. There are three scales: **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы). **Tiers** has two scoring methods — **For the whole tier** (За всю ступень) and **For each in tier** (За каждое в ступени). Below you will find how to set up each scale, how it calculates, and how the tier methods differ on the same numbers.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or head.
- A rule version that has not yet taken effect: the metrics of the active version cannot be changed, so you create a new version for changes.
- For **% of amount** — a deal field of the "Number" type in this pipeline, for example "Contract amount".

How versions, the settlement period and metrics work is described in "[How KPI performance calculation works](how-kpi-works.md)". Which actions fall into a metric is set by conditions — see "[KPI metric conditions](kpi-metric-conditions.md)".

## How to choose and fill in a scale

## On a computer

### 1. Open the metric

1. Open CRM and the pipeline you need, click the **Edit pipeline** (Редактировать воронку) gear icon and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель) or **Edit** (Изменить) on an existing metric.
3. Select the **Action** (Действие) and, if needed, add conditions.

The scale is set in the **KPI points** block of the metric window. In every scale the **Type** (Тип) field decides the sign: **Reward** (Поощрение) awards points, **Penalty** (Штраф) deducts them. The number is entered without a minus sign. You cannot enter zero: a field with zero is treated as empty.

In **Tiers**, a chart is shown above the rows. A tier with no points or with zero is labeled on it as "? KPI points" in **For the whole tier** and "? KPI points each" in **For each in tier**. A metric with such a tier will not save. The exception is the first row: in both methods it can be left empty. An empty first row in **For the whole tier** gives 0 points up to the first threshold and is labeled "0 KPI points" on the chart. An empty first row in **For each in tier** means that actions before the first threshold are worth 0 points each; on the chart it is labeled "? KPI points each", but the metric saves.

### 2. Per action

1. Select **Per action**.
2. In the **Type** field, select **Reward** or **Penalty**.
3. Enter a number in the **KPI points per action** (Баллов KPI за действие) field and click **Save** (Сохранить).

![Metric window for Call with a customer with the Per action scale: Reward, 2 points](https://articles-api.101-app.com/api/media/files/46b208f2-678d-42bd-8d5d-26546eb3287a/original)

### 3. Tiers → For the whole tier

1. Select **Tiers**, then **For the whole tier** below.
2. In the first row, the **Actions** (Действий) field shows the value "up to …". It is not editable: it adjusts to the threshold of the next row, so with a threshold of 40 it reads "up to 39". If you need a penalty for falling short, select **Penalty** in this row and enter the points. An empty first row gives 0 points up to the first threshold.
3. In the next row, enter the threshold in the **Actions from** (Действий от) field.
4. In each row, select **Reward** or **Penalty** and enter the points. If the rows already contain values, replace them with your own.
5. Click **Add tier** (Добавить ступень) for each further tier. The trash icon in a row removes an extra tier.
6. Click **Save**.

![The Tiers — For the whole tier scale: up to 39 actions a penalty of 20, from 40 — 30, from 60 — 50 KPI points](https://articles-api.101-app.com/api/media/files/ca062165-569a-4fae-bcda-88582f79d810/original)

### 4. Tiers → For each in tier

1. Select **Tiers**, then **For each in tier** below.
2. In the first row, the **Actions** field shows the value "up to …" — it is not editable. In the **Per action** field of this row, enter the value of one action before the first threshold. If you leave it empty, actions before the first threshold are worth 0 points each.
3. In the following rows, enter the threshold in the **Actions from** field and the value of one action starting from that threshold. **Add tier** adds new rows.
4. In each row, select **Reward** or **Penalty**. If the rows already contain values, replace them with your own.
5. Click **Save**.

![The Tiers — For each in tier scale: up to 9 actions 1 point each, from the 10th 2, from the 20th 3](https://articles-api.101-app.com/api/media/files/76b10944-7355-4bbf-81d5-74c360e8d4af/original)

The hint above the chart is a fixed example: it is not recalculated for your tiers, and the numbers in it may differ between versions of 101. Calculate the points for your tiers using the rule described below: with the tiers from the screenshot, 25 meetings give 47 KPI points.

### 5. % of amount

1. Select **% of amount**.
2. In the **Numeric field** (Числовое поле) field, select a deal field of the "Number" type. If there are no such fields, the message **No numeric fields** (Нет числовых полей) and the **Deal field settings** (Настройки полей сделки) button appear — add a field first.

![The % of amount scale without numeric fields: No numeric fields and the Deal field settings button](https://articles-api.101-app.com/api/media/files/086d74a0-deb1-4ac7-955b-0dcdf734a9a9/original)

3. In the **Type** field, select **Reward** or **Penalty**.
4. In the **Percent** (Процент) field, enter the percentage, for example 2.5.
5. Click **Save**.

The **No more than once per deal** (Не больше одного раза на сделку) toggle is always on for this scale and cannot be turned off.

![The % of amount scale: 2.5% of the Contract amount field for moving a deal to the Won stage](https://articles-api.101-app.com/api/media/files/2faa1d86-9154-4858-889c-2af3472ba543/original)

## On a phone

### 1. Open the metric

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** in the list of sections.
2. In the version headed **Effective from …**, tap **Add metric** or **Edit** on an existing metric.
3. Select the **Action** and, if needed, add conditions.

The scale is set in the **KPI points** block of the metric window. In every scale the **Type** field decides the sign: **Reward** awards points, **Penalty** deducts them. The number is entered without a minus sign. You cannot enter zero: a field with zero is treated as empty.

In **Tiers**, a chart is shown above the rows. A tier with no points or with zero is labeled on it as "? KPI points" in **For the whole tier** and "? KPI points each" in **For each in tier**. A metric with such a tier will not save. The exception is the first row: in both methods it can be left empty. An empty first row in **For the whole tier** gives 0 points up to the first threshold and is labeled "0 KPI points" on the chart. An empty first row in **For each in tier** means that actions before the first threshold are worth 0 points each; on the chart it is labeled "? KPI points each", but the metric saves.

### 2. Per action

1. Select **Per action**.
2. In the **Type** field, select **Reward** or **Penalty**.
3. Enter a number in the **KPI points per action** field and tap **Save**.

![Metric window for Call with a customer with the Per action scale: Reward, 2 points](https://articles-api.101-app.com/api/media/files/46b208f2-678d-42bd-8d5d-26546eb3287a/original)

### 3. Tiers → For the whole tier

1. Select **Tiers**, then **For the whole tier** below.
2. In the first row, the **Actions** field shows the value "up to …". It is not editable: it adjusts to the threshold of the next row, so with a threshold of 40 it reads "up to 39". If you need a penalty for falling short, select **Penalty** in this row and enter the points. An empty first row gives 0 points up to the first threshold.
3. In the next row, enter the threshold in the **Actions from** field.
4. In each row, select **Reward** or **Penalty** and enter the points. If the rows already contain values, replace them with your own.
5. Tap **Add tier** for each further tier. The trash icon in a row removes an extra tier.
6. Tap **Save**.

![The Tiers — For the whole tier scale: up to 39 actions a penalty of 20, from 40 — 30, from 60 — 50 KPI points](https://articles-api.101-app.com/api/media/files/ca062165-569a-4fae-bcda-88582f79d810/original)

### 4. Tiers → For each in tier

1. Select **Tiers**, then **For each in tier** below.
2. In the first row, the **Actions** field shows the value "up to …" — it is not editable. In the **Per action** field of this row, enter the value of one action before the first threshold. If you leave it empty, actions before the first threshold are worth 0 points each.
3. In the following rows, enter the threshold in the **Actions from** field and the value of one action starting from that threshold. **Add tier** adds new rows.
4. In each row, select **Reward** or **Penalty**. If the rows already contain values, replace them with your own.
5. Tap **Save**.

![The Tiers — For each in tier scale: up to 9 actions 1 point each, from the 10th 2, from the 20th 3](https://articles-api.101-app.com/api/media/files/76b10944-7355-4bbf-81d5-74c360e8d4af/original)

The hint above the chart is a fixed example: it is not recalculated for your tiers, and the numbers in it may differ between versions of 101. Calculate the points for your tiers using the rule described below: with the tiers from the screenshot, 25 meetings give 47 KPI points.

### 5. % of amount

1. Select **% of amount**.
2. In the **Numeric field** field, select a deal field of the "Number" type. If there are no such fields, the message **No numeric fields** and the **Deal field settings** button appear — add a field first.

![The % of amount scale without numeric fields: No numeric fields and the Deal field settings button](https://articles-api.101-app.com/api/media/files/086d74a0-deb1-4ac7-955b-0dcdf734a9a9/original)

3. In the **Type** field, select **Reward** or **Penalty**.
4. In the **Percent** field, enter the percentage, for example 2.5.
5. Tap **Save**.

The **No more than once per deal** toggle is always on for this scale and cannot be turned off.

![The % of amount scale: 2.5% of the Contract amount field for moving a deal to the Won stage](https://articles-api.101-app.com/api/media/files/2faa1d86-9154-4858-889c-2af3472ba543/original)

## How "Per action" calculates

Every counted action brings the same number of points: **points = number of actions × points per action**.

Example: **Call with a customer** (Разговор с клиентом) — 2 points. 25 conversations in a period give 25 × 2 = **50 KPI points**. A penalty of 5 points for an **Unanswered call** (Недозвон): 12 unanswered calls give 12 × (−5) = **−60**.

This scale fits when every action is equally valuable and there is no plan.

## How "For the whole tier" calculates

This is a plan scale. A tier sets how many points an employee gets **for the whole period** if they performed at least the specified number of actions. Only one tier applies — the one with the highest threshold the employee has reached. Tier points are not added together and are not multiplied by the number of actions.

- The first row applies even at zero actions, so this is where you set a penalty for falling short.
- If the first row is empty and the employee has not reached the first threshold, they get 0.

Example: the plan is 40 new deals per month. Tiers: up to 39 — **Penalty** 20, from 40 — 30 points, from 60 — 50 points.

| Deals created in the month | Tier that applies | Points |
| --- | --- | --- |
| 0 | up to 39 | −20 |
| 39 | up to 39 | −20 |
| 40 | from 40 | 30 |
| 59 | from 40 | 30 |
| 75 | from 60 | 50 |

Both 40 and 59 deals give the same 30 points: the scale rewards meeting the plan, not each individual action.

## How "For each in tier" calculates

This is a progressive scale. Points are awarded **for each action**, and the value of an action rises when the employee moves up to the next tier.

1. The employee's counted actions for the period are numbered in time order: 1st, 2nd, 3rd and so on.
2. Action number N is worth as much as set in the tier with the highest threshold that does not exceed N. The threshold belongs to the new tier: with a threshold of 10, the tenth action is already worth the new value.
3. The metric's points are the sum of the values of all actions.

Earlier actions are not recalculated at the new value: a threshold changes the value of subsequent actions only, so points grow smoothly, without jumps. If the first row is empty, actions before the first threshold give 0. If there are no actions, the points are also 0 — even when the first tier is a penalty: here the penalty applies to each action performed, not to falling short.

Example: **Meeting held** (Встреча состоялась), tiers up to 9 — 1 point each, from 10 — 2 each, from 20 — 3 each. For 12 meetings: 9 × 1 + 3 × 2 = **15 KPI points**. For 25 meetings: 9 × 1 + 10 × 2 + 6 × 3 = **47 KPI points**.

## The difference between tier methods on one example

Take the same tiers: up to 9 — 2 points, from 10 — 4, from 20 — 6, all **Reward**. For comparison, add **Per action** with 2 points.

| Actions in the period | Per action, 2 points | For the whole tier | For each in tier |
| --- | --- | --- | --- |
| 0 | 0 | 2 | 0 |
| 5 | 10 | 2 | 5 × 2 = 10 |
| 9 | 18 | 2 | 9 × 2 = 18 |
| 10 | 20 | 4 | 9 × 2 + 1 × 4 = 22 |
| 12 | 24 | 4 | 9 × 2 + 3 × 4 = 30 |
| 20 | 40 | 6 | 9 × 2 + 10 × 4 + 1 × 6 = 64 |
| 25 | 50 | 6 | 9 × 2 + 10 × 4 + 6 × 6 = 94 |

- **For the whole tier** pays once per period — the points of the tier reached. A filled first row with **Reward** pays even for zero actions.
- **For each in tier** pays for each action, and the further the employee has progressed, the more each next action is worth.
- The same numbers mean different things: in **For the whole tier** they are points for the whole period, in **For each in tier** — for a single action. If you switch the method, review the points.

## How "% of amount" calculates

The points are a percentage of a numeric deal field. This scale is suited to rewarding won deals in proportion to the amount, or penalizing lost ones.

- Points are calculated for each counted deal: **field value × percentage / 100**.
- The field value is taken at the moment of the action. If the deal amount is changed later, the counted points are not recalculated.
- The points for each deal are rounded to a whole number right away, with a half rounded away from zero: 30.5 → 31, −250.5 → −251.
- An empty field gives 0 points, a negative value gives points with the opposite sign.
- Each deal is counted once per period: if it is moved back and forth between stages, a repeated move is not counted.
- The percentage is from 0.01 to 1000, with no more than two decimal places.

Example: 2.5% of the "Contract amount" field for moving to the "Won" stage. A manager moved to this stage deals of 100,000 and 250,000 and a deal with an empty amount; the first one was later moved back to the previous stage and then moved again. Points: 2,500 + 6,250 + 0 = **8,750 KPI points**, the repeated move is not counted.

Rounding example: three deals of 1,230 each at 2.5%. Each gives 30.75 → 31 points, **93** in total, not 92 as calculated from the combined amount.

## Scale comparison

|  | Per action | For the whole tier | For each in tier | % of amount |
| --- | --- | --- | --- | --- |
| What you set | Points per action | Points for the whole period for each tier | Value of one action for each tier | Field and percentage |
| How points grow | Evenly with each action | In a jump when a threshold is reached | With each action, faster after a threshold | With the amount of each deal |
| Zero actions | 0 | Points of the first row, if it is filled | 0 | 0 |
| When it fits | Every action is equally valuable | A plan with a bonus for meeting it and a penalty for falling short | Rewarding overachievement without zeroing out small results | A bonus or penalty based on the deal amount |
| Repeats on one deal | Depends on the toggle | Depends on the toggle | Depends on the toggle | Always once per period |

## Limits

- Points are a whole number, not zero, up to 1,000,000. Zero in a points field is treated as an empty field.
- Up to 20 tiers including a filled first row; the **Actions from** thresholds must not repeat.
- Percentage from 0.01 to 1000, up to two decimal places.
- Up to 50 metrics per version.

An employee's total is the sum of the points of all metrics in the version; it can be negative.

## Common mistakes

- **You expected the tiers to add up.** In **For the whole tier**, only the highest tier reached applies: with tiers of 30 and 50 points, 75 deals give 50, not 80.
- **Points were awarded for doing nothing.** In **For the whole tier**, a first row with **Reward** awards points even to those with no actions. For a penalty for falling short, select **Penalty** in it.
- **You wanted to penalize falling short but chose For each in tier.** The progressive scale gives 0 at zero actions. A penalty for falling short is set in **For the whole tier**.
- **You expected past actions to be recalculated at the new value.** In **For each in tier**, only the actions after a threshold are worth more.
- **"The number of actions in tiers must not repeat".** Two thresholds are the same — change one.
- **The metric does not save and the chart shows "? KPI points" or "? KPI points each".** One of the tiers after the first has no points or has zero entered. Enter a number greater than zero and select **Reward** or **Penalty**. Only the first row can stay empty, in both methods.
- **There are no fields in % of amount.** You need a deal field of the "Number" type in this pipeline — see "[Deal fields](../deal-fields.md)".
- **You changed the deal amount but the points did not change.** The percentage is calculated from the value at the moment of the action.
- **A metric does not save.** Check the limits above: points up to 1,000,000, up to 20 tiers including a filled first row, up to 50 metrics.

Other articles of this section are in the "[Performance (KPI)](../../README.md)" category: "[How KPI performance calculation works](how-kpi-works.md)", "[KPI metric conditions](kpi-metric-conditions.md)".

## Related guides

- Previous: [How KPI works](how-kpi-works.md)
- Next: [Metric conditions](kpi-metric-conditions.md)
- Chapter: [3. Sales and CRM](../../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../../workflows/02-lead-to-deal.md)
- [All workflows, from lead to profit](../../../workflows/README.md) · [Interface index: buttons and sections](../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/01a238d3-f6fb-765a-b6c4-a03afb854a5e). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../GET-101.md)
