---
title: "How to score the KPI action \"Meeting not held\""
description: "How to factor canceled, deleted and empty video meetings on a deal into KPI: the four reasons, who the action is credited to and how to choose reasons."
keywords: "101, construction ERP, renovation business software, Sales and CRM, KPI actions, Meeting not held"
section: "Sales and CRM / KPI actions"
source: https://101-app.com/help/app/sales/settings/kpi/actions/01a23958-eb2c-7172-94de-572e054f5268
updated: 2026-12-03
lang: en
---

# How to score the KPI action "Meeting not held"

[Contents](../../../../README.md) › [Sales and CRM](../../../README.md) › KPI actions

> How to factor canceled, deleted and empty video meetings on a deal into KPI: the four reasons, who the action is credited to and how to choose reasons.

The **Meeting not held** (Встреча не состоялась) action counts when a 101 video meeting linked to a deal did not take place. The caption under the action in the list reads: "Canceled, deleted, nobody showed up, or there was no call". The action has its own setting, the **Reason** (Причина) field: you can count all meetings that did not take place or only selected reasons.

## Who gets the points and for what

A meeting in the calculation is a 101 video meeting, that is, a task with a call linked to a deal. This is stated directly under the **Action** (Действие) field: "Meetings outside 101 are not included in the calculation". For each record 101 specifies one of four reasons:

- **The meeting was canceled** (Встречу отменили): for example, the meeting task was manually set to the **Canceled** (Отменено) status, or the video meeting was turned off for the task.
- **Nobody showed up** (Никто не пришёл): there was a call, but no one other than the organizer was on it and recording was off. 101 cancels such a meeting itself.
- **The meeting task was deleted** (Задачу встречи удалили): the task of a meeting that had not yet been completed or canceled was deleted.
- **There was no call** (Звонка не было): an hour has passed since the scheduled end of the meeting and the call never started. The task status does not change.

- The points go to the meeting organizer, that is, the assignee of the meeting task shown in the **Organizer** (Организатор) field, not to whoever pressed the buttons. If a meeting has no organizer, the action is not counted for anyone. If another person canceled or deleted the meeting, the action is still credited to the organizer.
- If one meeting is linked to two deals, two actions are counted, one for each deal.
- If the meeting did take place after a **There was no call** record, the **There was no call** reason is not counted: the outcome is **Meeting held** (Встреча состоялась).
- The action falls into the settlement period in which the meeting was canceled or deleted, or the empty call was ended. **There was no call** belongs to the period that contains the scheduled end of the meeting.

## What you need beforehand

- The **Pipeline: edit structure** (Воронка: редактировать структуру) permission, or the role of company owner or manager. To find the pipeline settings, see [How to open pipeline settings](../../pipeline-settings.md).
- A rule version that has not yet taken effect: the metrics of the current version cannot be changed, so for changes you create a new version with the **Create version** (Создать версию) button.
- Meetings are held in 101 and linked to a deal. To learn how video meetings work, see the [Video meetings](../../../../11-communication/README.md) section.

How versions, the settlement period and metrics work is described in [How performance (KPI) calculation works](../how-kpi-works.md), how to filter actions with conditions is described in [KPI metric conditions](../kpi-metric-conditions.md), and how the **Per action** (За действие), **Tiers** (Ступени) and **% of amount** (% от суммы) scales are calculated is described in [KPI point scales](../kpi-score-scales.md).

## How to add a metric

### On a computer

1. Open CRM and the pipeline you need, click the gear icon **Edit pipeline** (Редактировать воронку) and select **Performance (KPI)** (Эффективность (KPI)) in the menu on the left.
2. In the version headed **Effective from …** (Действует с …), click **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** list and, in the **Meetings** (Встречи) group, select **Meeting not held**.
4. Open the **Reason** field and check the reasons you need. If you check nothing, the field stays at **Any reason** (Любая причина) and every meeting that did not take place is counted.

![The Reason list for the Meeting not held action: Nobody showed up and There was no call are checked](https://articles-api.101-app.com/api/media/files/7428cc56-b1a8-4ee6-aaef-5d598f5395c3/original)

5. If necessary, in the **Only if** (При условии) block click **Add condition** (Добавить условие) and select a deal condition.
6. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** (Не больше одного раза на сделку) if necessary, choose a scale, for example **Per action**, select **Reward** (Поощрение) or **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points.
7. Click **Save** (Сохранить).

### On a phone

1. Open CRM and the pipeline you need, tap **Pipeline actions** (Действия воронки) → **Settings** (Настройки) and select **Performance (KPI)** (Эффективность (KPI)) in the list of sections.
2. In the version headed **Effective from …** (Действует с …), tap **Add metric** (Добавить показатель). The **New metric** (Новый показатель) window opens.
3. Open the **Action** list and, in the **Meetings** (Встречи) group, select **Meeting not held**.
4. Tap the **Reason** field to open the **Reason** window. Check the reasons you need and close the window. If you check nothing, the field stays at **Any reason** (Любая причина).

![The Reason list for the Meeting not held action: Nobody showed up and There was no call are checked](https://articles-api.101-app.com/api/media/files/7428cc56-b1a8-4ee6-aaef-5d598f5395c3/original)

5. If necessary, in the **Only if** (При условии) block tap **Add condition** (Добавить условие) and select a deal condition.
6. In the **KPI points** (Баллы KPI) block, turn on **No more than once per deal** (Не больше одного раза на сделку) if necessary, choose a scale, for example **Per action**, select **Reward** (Поощрение) or **Penalty** (Штраф) in the **Type** (Тип) field, and enter the points.
7. Tap **Save** (Сохранить).

To award different points for different reasons, create several **Meeting not held** metrics with different reasons: for example, a penalty of 10 points for **Nobody showed up** and **There was no call**, and a penalty of 3 points for **The meeting was canceled**.

## Calculation example

The **Meeting not held** metric, **Reason**: **Nobody showed up** and **There was no call**; scale **Per action**, **Penalty**, 10 KPI points per action; settlement period — a week.

- One of Anna's meetings was canceled manually: the **The meeting was canceled** reason is not selected in the metric, so it does not count.
- Nobody showed up to two meetings: 2 actions.
- For one meeting the call did not start on time, but Anna held it later: the **There was no call** record is not counted.

Total: 2 × (−10) = **−20 KPI points**.

## When the action is not counted

- **The reason is not selected in the metric.** Check the **Reason** field.
- **The meeting is already completed or canceled.** Deleting it does not create a second record.
- **There was no call has not been recorded yet.** The record appears no earlier than an hour after the scheduled end of the meeting.
- **The meeting is not linked to a deal.** The **Schedule meeting** (Назначить встречу) button in the deal card creates a video meeting with no link to the deal, and such a meeting does not count toward KPI. For a meeting to count, create it from the deal with the **Create task** (Создать задачу) button and switch the task to **Video meeting** (Видеовстреча). For details, see [KPI action "Meeting scheduled"](meeting-scheduled.md).
- **The meeting took place outside 101**, in another video service or in person. Such meetings are not included in the calculation.
- **The meeting has no organizer.** There is no one to credit the action to.

In the deal history, such a meeting is recorded as **Meeting not held** with a **Reason** line.

The point total is visible on employee cards in the **Members** (Участники) section. The company owner and manager and employees with the **Pipeline: edit structure** permission see the points of all members there; a user who has only the **Members and access: manage** (Участники и доступ: управлять) permission can open **Members** but sees only their own points. The interface does not provide a breakdown by metric; the meeting actions themselves are visible in the deal history.

## Related guides

- Previous: [Meeting held](meeting-held.md)
- Next: [Task created](task-created.md)
- Chapter: [3. Sales and CRM](../../../README.md)
- [All workflows, from lead to profit](../../../../workflows/README.md) · [Interface index: buttons and sections](../../../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/kpi/actions/01a23958-eb2c-7172-94de-572e054f5268). Updated 2026-12-03. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../../GET-101.md)
