---
title: "How to track time spent on a task"
description: "How to start and stop a task timer, exclude waiting and breaks, view the total and tell actual time apart from the schedule."
keywords: "101, construction ERP, renovation business software, Tasks and execution, How to track time spent on a task"
section: "Tasks and execution"
source: https://101-app.com/help/app/tasks/time-tracking
updated: 2026-09-22
lang: en
---

# How to track time spent on a task

[Contents](../README.md) › [Tasks and execution](README.md)

> How to start and stop a task timer, exclude waiting and breaks, view the total and tell actual time apart from the schedule.

Time tracking helps you understand how long a task was in progress. The counter is tied to the status: it starts when you choose **In progress** (В работе) and stops when you switch to any other status. Work intervals are added up.

## What you need before you start

Open an existing task and make sure you can change its status. A watcher without other authority does not have this right. Assign an assignee and agree on what action counts as the start and end of work.

## How to start, pause and finish tracking

1. Open **Tasks** (Задачи) in your profile or project and click the task name.
2. Right before working, click the current status and choose **In progress**. The card and the task row show the accumulated time.
3. Before lunch, switching to other work or waiting for a reply, choose **Paused** (На паузе). The time already accumulated is kept.
4. When you return to work, choose **In progress** again. The new interval is added to the previous ones.
5. After finishing, choose **Completed** (Выполнена). If a reviewer is assigned, send the result to **In review** (На проверке): only the reviewer can give such a task final acceptance.
6. Open the task again and check the total. Leaving **In progress** stops accumulation but does not reset the time.

## Which status counts time

| Status | What happens to time |
| --- | --- |
| Not started | Does not accumulate. |
| In progress | Accumulates continuously until the status is changed. |
| Paused | Accumulation is stopped; the previous total is kept. |
| In review | Time spent waiting for review is not added. |
| Completed or Canceled | Accumulation is stopped; the total stays in the task. |

## Example: purchasing lights

This is a training example. From 09:00 to 10:00 the procurement specialist compares offers: the task is **In progress**. At 10:00 they move it to **Paused** and wait for approval until 14:00. From 14:00 to 14:30 they place the order: **In progress** again. At 14:30 they send the result for review.

The counter shows 1 hour 30 minutes in total. The four hours of waiting are not included. If the task is returned for rework, the next **In progress** interval is added to this hour and a half.

## What happens when you close the browser

Closing a card, tab or app does not pause the task. Time is counted by the saved status. A task left **In progress** in the evening keeps accumulating time overnight. Before a break, change the status and wait for it to save.

## Task time, work schedule and deadline are different things

- **Working time** is the sum of intervals in the **In progress** status.
- **The task date and period** are when the work is planned to be done. The date arriving does not by itself start the counter.
- **Working hours** (Рабочее время) in the profile are days and intervals of availability. This schedule does not automatically subtract lunch, nights or weekends from the task counter.

The counter applies to the whole task. It is not a separate timesheet for each participant and not an automatic payroll calculation. If you need separate time figures for purchasing, delivery and acceptance, create separate tasks with their own assignees.

## Frequently asked questions

**Why is the time more than expected?** Check whether the task stayed **In progress** while waiting or after the end of the day. Simply closing a window does not stop the counter.

**Why is the counter not visible for a new task?** Before the first work interval, the accumulated time is zero; the figure may not be displayed yet.

**Can I correct the hours manually?** The card has no separate field for manually editing the accumulated time. Do not change the task deadline hoping to fix the counter. If you forgot to pause, record the correct time and the reason for the discrepancy in a comment for the participants.

**What if the figures differ between devices?** Wait for the status to save, refresh the data and open the same task in the same company. If the discrepancy persists, contact support.

## Related guides

- Previous: [Working week and exceptions](working-hours.md)
- Next: [How to set up a recurring task](recurrence.md)
- Chapter: [8. Tasks and execution](README.md)
- Workflow: [Plan the work: Gantt chart from estimates, tasks and procurement](../workflows/05-plan-and-assign.md)
- [All workflows, from lead to profit](../workflows/README.md) · [Interface index: buttons and sections](../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/tasks/time-tracking). Updated 2026-09-22. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
