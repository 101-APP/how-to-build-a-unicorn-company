---
title: "How to set up a recurring task"
description: "Set the date and repeat interval. Learn why recurrence is unavailable with dependencies and how to remove them from the Blocks and Depends on fields."
keywords: "101, construction ERP, renovation business software, Tasks and execution, How to set up a recurring task"
section: "Tasks and execution"
source: https://101-app.com/help/app/tasks/recurrence
updated: 2026-10-16
lang: en
---

# How to set up a recurring task

[Contents](../README.md) › [Tasks and execution](README.md)

> Set the date and repeat interval. Learn why recurrence is unavailable with dependencies and how to remove them from the Blocks and Depends on fields.

For regular work, set the task date and the repeat interval. The repeat setting is inside the date calendar.

## In the web version

1. Open the project → **Tasks** (Задачи) and the card of the task you need.
2. Click the task date. If there is no date yet, click **Add Date field** (Добавить поле Дата) and pick a day in the calendar.
3. At the bottom of the open calendar, find **Repeat** (Повтор) and choose **Every day** (Каждый день), **Every week** (Каждую неделю) or **Every month** (Каждый месяц).
4. Specify a positive interval. For example, to repeat every two weeks, choose weeks and an interval of 2. Check the schedule description and finish input by clicking outside the interval field.
5. Close the calendar and check the setting on the card. Then close the card with the **Done** (Готово) check mark button and check the saved schedule. For an already configured repeat, a separate schedule label appears next to the date: you can click it to make changes.

## Turn off recurrence

Deleting the task date removes its recurrence. Making changes requires permission to edit the task.

## How a series works

When recurrence is enabled, the system maintains a series and creates separate tasks according to the schedule. The next task is prepared in advance; completing one assignment does not replace future repeats.

For example, for a weekly order reconciliation, choose a weekly repeat with an interval of 1. For a reconciliation every two weeks, use an interval of 2. Individual tasks in the series have their own results and statuses.

Changing the repeat setting from an instance applies to the series. Turning off recurrence stops the further schedule; do not treat this as deleting already created assignments. After a change, check the ordinary task list and the date of the next job.

## Recurrence and blocking tasks

> **Recurring tasks cannot be blocked.** They cannot take part in dependencies either in the **Blocks** (Блокирует) field or in the **Depends on** (Зависит от) field. For a sequence of work, create one-off tasks.

If a one-off task has at least one link in the **Blocks** or **Depends on** field, recurrence cannot be enabled. When you try to enable it, an explanation appears: "Recurrence is unavailable while the task has dependencies".

![Open date calendar of a demo task with the Repeat setting](https://articles-api.101-app.com/media/site-101/content-media/public/ec26835ba45e55d148f57c6200f1cc2f381861759e07b749eed8905fd030c542/help-body-responsive-original-1920.png)

![Notification that recurrence is unavailable for a task with a filled Depends on field](https://articles-api.101-app.com/media/site-101/content-media/public/78b58fc49e86a172e3b1ce7be7c3dde65b9b2e253ba6b4c7f3cd919e627f64e6/help-body-responsive-original-1920.png)

To enable recurrence for such a task, first open its card and delete all links using the crosses next to the names in these two fields. This deletes only the links; the tasks themselves remain. Dependencies are removed from both sides. If another card still shows the old link, refresh the page and check it again. After that, return to the calendar and set up recurrence.

![Demo materials purchase with no filled dependencies after the link was removed](https://articles-api.101-app.com/media/site-101/content-media/public/209f87166e96b05399b90d7f853ad5b24fcf14a5a113b585ca13176f5e2760a4/help-body-responsive-original-1920.png)

Tasks belonging to a recurring series cannot be selected for a dependency. If you need to link sequential work, prepare separate one-off tasks. The setup procedure is in the instructions [on blocking tasks and dependencies](task-links.md).

## If recurrence was not set up

Check that the task has a date, the interval is positive and you have permission to edit the task. Do not create a second series until you have checked the result of the first setup.

## Related guides

- Previous: [How to track time spent on a task](time-tracking.md)
- Next: [How to organize fit-out and procurement with tasks from an estimate](procurement.md)
- Chapter: [8. Tasks and execution](README.md)
- Workflow: [Plan the work: Gantt chart from estimates, tasks and procurement](../workflows/05-plan-and-assign.md)
- [All workflows, from lead to profit](../workflows/README.md) · [Interface index: buttons and sections](../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/tasks/recurrence). Updated 2026-10-16. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
