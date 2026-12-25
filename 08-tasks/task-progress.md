---
title: "How to change a task status and accept the result"
description: "Task statuses, pausing, sending for review and accepting the result. Why a dependent task cannot be completed until all blocking tasks are done."
keywords: "101, construction ERP, renovation business software, Tasks and execution, How to change a task status and accept the result"
section: "Tasks and execution"
source: https://101-app.com/help/app/tasks/task-progress
updated: 2026-10-16
lang: en
---

# How to change a task status and accept the result

[Contents](../README.md) › [Tasks and execution](README.md)

> Task statuses, pausing, sending for review and accepting the result. Why a dependent task cannot be completed until all blocking tasks are done.

A status shows the state of an assignment and controls time tracking. Open the status menu in the task card and choose the state that matches the real work. After a change, close the card with the **Done** (Готово) check mark button and check that the status was saved.

## What the statuses mean

| Status | When to use it |
| --- | --- |
| Not started | The assignment is planned, the assignee has not started yet. |
| In progress | The assignee is currently working on the task. Time accumulates. |
| Paused | Work is interrupted or waiting for data, approval or delivery. Time does not accumulate. |
| In review | The result is ready and waiting for acceptance. This is not yet confirmed completion. |
| Completed | The result has been obtained and, if a reviewer is assigned, accepted by them. |
| Canceled | The assignment is no longer needed. It is useful to record the reason in a comment. |

## A task without review

1. Open the task and read the description.
2. Before starting, choose **In progress** (В работе).
3. During a break, choose **Paused** (На паузе), then return to **In progress**.
4. Add the result in a comment and choose **Completed** (Выполнена).
5. Check the saved status and the accumulated time.

## A task with a reviewer

1. Make sure a reviewer is assigned in the card.
2. Do the work and attach the result: an explanation, confirmation, photo or file.
3. Send the task to **In review** (На проверке). For the assignee, the action may be called **Send for review** (Отправить на проверку).
4. The reviewer opens the task, checks the result against the description and sets **Completed** if the work is accepted.
5. If rework is needed, the reviewer writes down specific remarks and returns the task to work. After fixing it, the assignee sends the result for review again.

The current reviewer can give final acceptance to a task under review. Another participant, including one with managing permissions, sends such a task for review when trying to complete it. Changing the reviewer passes the acceptance right to the new person.

## If the task has blocking tasks

Before completing, check the **Depends on** (Зависит от) field on the card. If at least one of the listed tasks is not yet done, the current task cannot be completed: the system will show a warning. Open the blocking task and check its state. Wait for it to be completed, or complete it if you have the right to do so, then return to the dependent task.

![Warning that blocking tasks are not yet completed in the status menu of the materials purchase](https://articles-api.101-app.com/media/site-101/content-media/public/92ab9c2e32f271b4275dcc0fc446d82cda489512b7db9ffbd440995e6aed5047/help-body-responsive-original-1920.png)

The status menu shows the warning "Blocking tasks are not yet completed". The **Done** (Выполнено) button in this warning does not lift the restriction: when you confirm the card with the check mark button (**Done**), the server rejects the save. The message **Changes not saved** (Изменения не сохранены) and the **Not synced** (Не синхронизировано) mark in this situation mean that the task cannot be considered completed. Wait for the blocking tasks to be completed, then save the status you need again and check the result.

![Changes not saved message and Not synced mark after the refusal to complete a dependent task](https://articles-api.101-app.com/media/site-101/content-media/public/6b22cb0b27db7118a39b24d0ebe123ace145036e465e9c5fc0fed9d9a7047ba2/help-body-responsive-original-1920.png)

All blocking tasks must be completed. Canceling one of them does not remove the dependency and does not count as completion. If the work is no longer needed and the dependency has lost its meaning, delete the link following the instructions [on blocking tasks](task-links.md).

A dependency does not prevent moving the task to **In progress**, **Paused** or **In review**. It is checked on completion. Completing blocking tasks does not complete the dependent one automatically and does not change its deadlines. The requirement of acceptance by the reviewer, if one is assigned, also remains.

After the estimate approval is completed, a green check mark appears in the **Depends on** field, but the materials purchase stays in its previous status.

![Dependent task in Not started and a green check mark on the completed blocking task](https://articles-api.101-app.com/media/site-101/content-media/public/e3b66dcb45ef099d77d5c3fe03a09d7557c3dd609c1735a51707c6762555d599/help-body-responsive-original-1920.png)

Open the status menu of the materials purchase, choose **Completed** and close the card with the **Done** check mark button. Reopen it and check the saved status: both tasks are completed, and the link between them remains.

![Completed materials purchase with the completed estimate approval in the Depends on field](https://articles-api.101-app.com/media/site-101/content-media/public/263ac4d48b74d2890279040bb506a69af139be645e77abcbe8be98a67e90ba89/help-body-responsive-original-1920.png)

## Example: order confirmation

The procurement specialist placed an order and added the supplier's confirmation. This is grounds to send the task for review. The manager checks the model, quantity and delivery date, then accepts the result. Acceptance of the goods on site may remain a separate unfinished task.

## What to check if something goes wrong

**You cannot change the status:** check your role. A watcher without additional authority has no right to edit.

**Review appeared instead of completion:** the task requires acceptance; the reviewer must complete it.

**A completed task disappeared from the list:** check the status filter and include completed tasks.

**Time keeps growing:** make sure the change was saved and the task left **In progress**. Closing the browser does not replace a pause.

## Related guides

- Previous: [How to find tasks using filters](task-filters.md)
- Next: [How to open the task list and a task card](task-views.md)
- Chapter: [8. Tasks and execution](README.md)
- Workflow: [Plan the work: Gantt chart from estimates, tasks and procurement](../workflows/05-plan-and-assign.md)
- [All workflows, from lead to profit](../workflows/README.md) · [Interface index: buttons and sections](../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/tasks/task-progress). Updated 2026-10-16. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
