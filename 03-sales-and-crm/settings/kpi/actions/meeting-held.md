---
title: "How to score the KPI action \"Meeting held\""
description: "How to award KPI points for a completed video meeting on a deal, set a minimum duration in minutes, and understand when 101 counts a meeting as held."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Meeting held"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23954-56ae-72de-97b0-ba88c95302c6
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Meeting held"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to award KPI points for a completed video meeting on a deal, set a minimum duration in minutes, and understand when 101 counts a meeting as held.

The **Meeting held** (Встреча состоялась) action counts when the video call of a 101 meeting linked to a deal has ended and the call was not empty. The caption under the action in the list reads: "The video call took place, and someone other than the organizer was on it". This is the only action in the **Meetings** (Встречи) group for which you can set a minimum duration: for example, count only meetings of 15 minutes or longer.

## Who gets the points and for what

- A meeting in the calculation is a 101 video meeting, that is, a task with a call linked to a deal. This is stated directly under the **Action** (Действие) field: "Meetings outside 101 are not included in the calculation".
- 101 determines from the call itself whether the meeting was held: you cannot mark a meeting as completed manually. When the call ends, it is considered held if someone other than the organizer joined it (a colleague with an account, a guest via the link, or a participant by phone), or if recording was on during the call. The meeting task then moves to the **Done** (Выполнено) status on its own.
- The points go to the meeting organizer, that is, the assignee of the meeting task shown in the **Organizer** (Организатор) field, not to whoever pressed the buttons. If a meeting has no organizer, the action is not counted for anyone.
- If one meeting is linked to two deals, two actions are counted, one for each deal.
- Duration is the time of the whole call from start to end. A meeting falls into the settlement period in which its call started.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.
- Meetings are held in 101 and linked to a deal. To learn how to run and end a call, see [Video meeting history, ending and recording](../../../../11-communication/meetings/recordings.md); to invite a guest, see [How to invite a participant and join via a link](../../../../11-communication/meetings/meeting-invite.md).

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** list and, in the **Meetings** group, select **Meeting held**.
4. To avoid counting short calls, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and, in the **Action** group, select **Duration in minutes** (Длительность в минутах).

![The Add condition menu for the Meeting held action: the Action group with the Duration in minutes item](https://articles-api.101-app.com/api/media/files/22441cc1-f251-4d2a-b480-c35e81bb25e4/original)

5. In the window that opens, enter the minimum meeting duration in minutes in the **Value** (Значение) field, for example 15. The hint in the window reads: "Shorter ones are not counted". You can enter from 1 to 1,440 minutes.
6. If necessary, add other conditions, for example **Deal owner** (Ответственный) or a deal field. Only meetings that match all the conditions at once are counted.
7. In the **KPI points** (Баллы KPI) block, decide whether to turn on **No more than once per deal** (Не больше одного раза на сделку), and choose a scale. For example, for **Tiers** → **For the whole tier** (За всю ступень): in each row select **Reward** (Поощрение) or **Penalty** (Штраф) and enter the points, and in the following rows enter the threshold in the **Actions from** (Действий от) field; if the rows already contain values, replace them with your own. The first row with the **Actions** (Действий) field ("up to …") is optional.
8. Click **Save** (Сохранить).

![The New metric window: Meeting held, Tiers — For the whole tier, tiers up to 7, from 8 and from 15 actions](https://articles-api.101-app.com/api/media/files/d4c0da34-701c-4d79-ad4d-f001b3c5b75a/original)

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** list and, in the **Meetings** group, select **Meeting held**.
4. To avoid counting short calls, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and, in the **Action** group, select **Duration in minutes** (Длительность в минутах).

![The Add condition menu for the Meeting held action: the Action group with the Duration in minutes item](https://articles-api.101-app.com/api/media/files/22441cc1-f251-4d2a-b480-c35e81bb25e4/original)

5. In the window that opens, enter the minimum meeting duration in minutes in the **Value** (Значение) field, for example 15. The hint in the window reads: "Shorter ones are not counted". You can enter from 1 to 1,440 minutes.
6. If necessary, add other conditions, for example **Deal owner** (Ответственный) or a deal field. Only meetings that match all the conditions at once are counted.
7. In the **KPI points** (Баллы KPI) block, decide whether to turn on **No more than once per deal** (Не больше одного раза на сделку), and choose a scale. For example, for **Tiers** → **For the whole tier** (За всю ступень): in each row select **Reward** (Поощрение) or **Penalty** (Штраф) and enter the points, and in the following rows enter the threshold in the **Actions from** (Действий от) field; if the rows already contain values, replace them with your own. The first row with the **Actions** (Действий) field ("up to …") is optional.
8. Tap **Save** (Сохранить).

![The New metric window: Meeting held, Tiers — For the whole tier, tiers up to 7, from 8 and from 15 actions](https://articles-api.101-app.com/api/media/files/d4c0da34-701c-4d79-ad4d-f001b3c5b75a/original)

## Calculation example

The **Meeting held** metric with the condition **Duration in minutes** 15: scale **Tiers** → **For the whole tier**, tiers: up to 7 actions — a penalty of 20 KPI points, from 8 — 30 KPI points, from 15 — 60 KPI points; settlement period — a month.

- During the month, Anna held 10 video meetings on deals, 2 of them shorter than 15 minutes. 8 are counted, so the "from 8" tier applies: **30 KPI points**.
- If there had been 5 qualifying meetings, the first tier would have applied: **−20 KPI points**.
- The same metric with the **Per action** scale, **Reward**, 5 points: 8 × 5 = **40 KPI points**.

## When a meeting is not counted

- **Only the organizer was on the call and recording was off.** 101 cancels such a meeting itself; in the calculation this is the **Meeting not held** (Встреча не состоялась) action with the reason **Nobody showed up** (Никто не пришёл).
- **The call never started.** This is the **Meeting not held** action with the reason **There was no call** (Звонка не было).
- **The meeting is shorter than the threshold.** If the call duration is unknown, it is treated as zero and does not pass the threshold.
- **The meeting is not linked to a deal.** The **Schedule meeting** (Назначить встречу) button in the deal card creates a video meeting with no link to the deal, and such a meeting does not count toward KPI. For a meeting to count, create it from the deal with the **Create task** (Создать задачу) button and switch the task to **Video meeting** (Видеовстреча). For details, see [KPI action "Meeting scheduled"](meeting-scheduled.md).
- **The meeting took place outside 101**, in another video service or in person. Such meetings are not included in the calculation.
- **The meeting has no organizer.** There is no one to credit the action to.

In the deal history, a completed meeting is recorded as **Meeting held** with its duration.

The point total is visible on employee cards in the **Members** (Участники) section. The company owner and manager and employees with the **Pipeline: edit structure** permission see the points of all members there; a user who has only the **Members and access: manage** (Участники и доступ: управлять) permission can open **Members** but sees only their own points. The interface does not provide a breakdown by metric; the meeting actions themselves are visible in the deal history.

## Related guides

- Previous: [Meeting rescheduled](meeting-rescheduled.md)
- Next: [Meeting not held](meeting-not-held.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../../../workflows/02-lead-to-deal.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23954-56ae-72de-97b0-ba88c95302c6). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
