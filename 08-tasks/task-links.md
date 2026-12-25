---
title: "How to set up blocking tasks and dependencies"
description: "Link one-off tasks through the Blocks and Depends on fields: setup, completion checks, removing a link and limitations."
keywords: "101, construction ERP, renovation business software, Tasks and execution, How to set up blocking tasks and dependencies"
section: "Tasks and execution"
source: https://101-app.com/help/app/tasks/task-links
updated: 2026-10-16
lang: en
---

# How to set up blocking tasks and dependencies

[Contents](../README.md) › [Tasks and execution](README.md)

> Link one-off tasks through the Blocks and Depends on fields: setup, completion checks, removing a link and limitations.

Dependencies help you link tasks where the result of one is needed to complete another. The **Blocks** (Блокирует) field shows which tasks cannot be completed until the current one is done; the **Depends on** (Зависит от) field shows which tasks must be done before the current one.

## Before setting up

Create and save both tasks. One-off tasks of the same company that are available to you can be linked; they may belong to different projects. Open the card of a task you can edit.

Below we use the demo tasks "Demo for the article: Approve the estimate" and "Demo for the article: Purchase materials". In the example, the estimate has to be approved first, and then the materials purchase can be completed.

> **Recurring tasks cannot be blocked.** They cannot take part in dependencies either in the **Blocks** field or in the **Depends on** field. For a sequence of work, create one-off tasks.

## Set up the "Blocks" field

In the saved card of a one-off task, the empty fields are shown as the **Depends on** and **Blocks** buttons.

![Card of a demo task with the Depends on and Blocks buttons](https://articles-api.101-app.com/media/site-101/content-media/public/bf615ebb1aa20fb301157f30041f03decc40470c5815334971328b92f84b0ff4/help-body-responsive-original-1920.png)

1. Open the saved card of the task "Demo for the article: Approve the estimate".
2. Find the **Blocks** field and open the task selector.
3. Type "Purchase materials" in the search and select the demo task from the results.

![Searching for the demo task Purchase materials to add a dependency](https://articles-api.101-app.com/media/site-101/content-media/public/1ea9bf2d41b3e9d5b6af0c11b18a927b2c53ae86bb6422953d4dbd761024cc2e/help-body-responsive-original-1920.png)

## Check the reverse "Depends on" link

The selection is saved immediately, without a separate save button. The materials purchase appears in the **Blocks** field of the first task. Open the selected task: the estimate approval automatically appears in its **Depends on** field. You do not need to create the second link manually.

You can also start from the dependent task: open "Demo for the article: Purchase materials" and select the task "Demo for the article: Approve the estimate" in the **Depends on** field. The result is the same: the estimate approval blocks completion of the purchase.

![Filled Blocks field with the task Demo for the article: Purchase materials](https://articles-api.101-app.com/media/site-101/content-media/public/68f6e50dffa9c528a482e3cf14c2571aba1eced29fbf25fbb9b24d3407821c93/help-body-responsive-original-1920.png)

![Depends on field in the materials purchase with the linked estimate approval task](https://articles-api.101-app.com/media/site-101/content-media/public/addc822195c0b59526e2a9568ab302acd622837b7e644bd60b5d6a315fc27376/help-body-responsive-original-1920.png)

## Complete the dependent task

If you try to complete the materials purchase while the estimate approval is not done, the system will not let you complete the dependent task and will show a warning. Wait for the blocking task to be completed, or complete it if you have the right to do so. Then return to the dependent task and complete it.

![Warning that blocking tasks are not yet completed in the status menu of the materials purchase](https://articles-api.101-app.com/media/site-101/content-media/public/92ab9c2e32f271b4275dcc0fc446d82cda489512b7db9ffbd440995e6aed5047/help-body-responsive-original-1920.png)

The status menu shows the warning "Blocking tasks are not yet completed". The **Done** (Выполнено) button in this warning does not lift the restriction: when you confirm the card with the check mark button (**Done** (Готово)), the server rejects the save. The message **Changes not saved** (Изменения не сохранены) and the **Not synced** (Не синхронизировано) mark in this situation mean that the task cannot be considered completed. Wait for the blocking tasks to be completed, then save the status you need again and check the result.

![Changes not saved message and Not synced mark after the refusal to complete a dependent task](https://articles-api.101-app.com/media/site-101/content-media/public/6b22cb0b27db7118a39b24d0ebe123ace145036e465e9c5fc0fed9d9a7047ba2/help-body-responsive-original-1920.png)

If there are several blocking tasks, each of them must be completed. Canceling a blocking task does not count as completion and does not remove the dependency. If the canceled work is no longer needed, review the link and delete it only when the dependency has really lost its meaning.

The link restricts completion: the dependent task can be started, paused or sent for review. Completing a blocking task does not complete the dependent one automatically and does not move its dates. Check deadlines and the state of work separately.

After the estimate approval is completed, a green check mark appears in the **Depends on** field, but the materials purchase stays in its previous status.

![Dependent task in Not started and a green check mark on the completed blocking task](https://articles-api.101-app.com/media/site-101/content-media/public/e3b66dcb45ef099d77d5c3fe03a09d7557c3dd609c1735a51707c6762555d599/help-body-responsive-original-1920.png)

Open the status menu of the materials purchase, choose **Completed** (Выполнена) and close the card with the **Done** check mark button. Reopen it and check the saved status: both tasks are completed, and the link between them remains.

![Completed materials purchase with the completed estimate approval in the Depends on field](https://articles-api.101-app.com/media/site-101/content-media/public/263ac4d48b74d2890279040bb506a69af139be645e77abcbe8be98a67e90ba89/help-body-responsive-original-1920.png)

## Delete a link

Open the card and click the cross next to the task you need in the **Blocks** or **Depends on** field. Only the link is deleted; the tasks themselves remain. The link is removed from both sides. If another card still shows the old link, refresh the page and check it again.

![Demo materials purchase with no filled dependencies after the link was removed](https://articles-api.101-app.com/media/site-101/content-media/public/209f87166e96b05399b90d7f853ad5b24fcf14a5a113b585ca13176f5e2760a4/help-body-responsive-original-1920.png)

## Limitations and common mistakes

- **The task cannot be found:** check the selected company, access to the task and its name. Tasks from different projects can be linked if they belong to one company and are available to you.
- **The link is not added:** you cannot link a task to itself, add the same link again or create a cycle. For example, if the estimate approval blocks the purchase, the purchase cannot at the same time block the estimate approval.
- **The task belongs to a recurring series:** dependencies are unavailable for such tasks. For a sequence of work, use separate one-off tasks.
- **Recurrence cannot be enabled:** first delete all links from the **Blocks** and **Depends on** fields. While at least one link remains, recurrence cannot be enabled.

![Notification that recurrence is unavailable for a task with a filled Depends on field](https://articles-api.101-app.com/media/site-101/content-media/public/78b58fc49e86a172e3b1ce7be7c3dde65b9b2e253ba6b4c7f3cd919e627f64e6/help-body-responsive-original-1920.png)

## Useful instructions

[Create a task and assign an assignee](create-task.md), [add a description and result](task-page.md), [understand the card fields](task-details.md), [change the status and accept the result](task-progress.md), [set up a recurring task](recurrence.md).

## Related guides

- Previous: [How to organize fit-out and procurement with tasks from an estimate](procurement.md)
- Next: [How to link a task to a chat, project, fund, event or item](task-sources.md)
- Chapter: [8. Tasks and execution](README.md)
- Workflow: [Plan the work: Gantt chart from estimates, tasks and procurement](../workflows/05-plan-and-assign.md)
- [All workflows, from lead to profit](../workflows/README.md) · [Interface index: buttons and sections](../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/tasks/task-links). Updated 2026-10-16. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
