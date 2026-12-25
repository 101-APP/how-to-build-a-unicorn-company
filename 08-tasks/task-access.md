---
title: "Who can see a task, its description and linked events"
description: "Permissions of the creator, assignee, reviewer and watchers, and why task access does not automatically open the event, chat or Company Fund."
keywords: "101, construction ERP, renovation business software, Tasks and execution, Who can see a task, its description and linked events"
section: "Tasks and execution"
source: https://101-app.com/help/app/tasks/task-access
updated: 2026-09-22
lang: en
---

# Who can see a task, its description and linked events

[Contents](../README.md) › [Tasks and execution](README.md)

> Permissions of the creator, assignee, reviewer and watchers, and why task access does not automatically open the event, chat or Company Fund.

When assigning a task, check access to the task itself and to its source separately. An assignee may see the assignment but not have the right to open the linked estimate, report or Company Fund.

## Who takes part in a task

- **Creator**: the person who created the task. Changing the assignee or reviewer does not change the creator.
- **Assignee**: responsible for the result. They can be chosen among registered users; the assignment itself does not make the person a company member and does not grant access to all of its data.
- **Reviewer**: accepts the result if review is enabled. On the card, they are selected in a separate field.
- **Watchers**: follow the task and the discussion.

## How to assign participants

1. Open the task card.
2. In the assignee field, select the person who will do the work.
3. If acceptance is needed, add the **Reviewer** (Проверяющий) field and select who will check the result.
4. Add the watchers who need to follow the work.
5. Wait for it to save and check the selected names. If a field is unavailable, you may not have the right to change the corresponding participants.

## Task permissions

| Participant | View | Edit and status | Assigning the assignee and deletion |
| --- | --- | --- | --- |
| Creator and current task creator / reviewer | Yes | Yes | Yes |
| Assignee | Yes | Yes | No, unless they have another managing role |
| Watcher | Yes, including the discussion | No, unless they have another role | No, unless they have another role |
| Company owner and managing member | Yes | Yes | Yes |
| Manager of the project linked to the task | Yes | Yes | Yes |

One person can combine roles. If a watcher is also the manager of the linked project, their managing permissions are retained. Ordinary membership in a company or project does not by itself mean access to all tasks.

There is a separate rule for a task with review: only the current reviewer can set the final **Completed** (Выполнена) status. Another participant with the right to change status sends it for review. Changing the reviewer passes the acceptance right to the new person.

## Who can see comments and the description

The discussion opens to participants who have access to the task. A watcher can read and add comments even if they cannot change the task settings. Do not use a comment as a private note to a single recipient.

The description opens inside the card and is stored as a linked Knowledge base document. On the card, editing the description depends on the right to edit the task. Access to the document is also governed by Knowledge base rules; the list of task participants cannot by itself be treated as a guarantee that the description is hidden from all other employees. For confidential materials, check access to the page itself.

Creating a description does not enable public publication. Learn more about writing requirements in the instructions on the task description.

## Who can open a linked event

A task can refer to an estimate, report, income, transfer or a particular item of an event. Opening the event is checked separately: company access, the user's role and the restrictions of the event itself are taken into account.

For a contractor, access is limited to events where they are the creator, recipient or sender. Company Fund events are additionally subject to fund permissions. Do not promise an assignee access to the whole estimate just because you assigned them a task from one line.

If the source is visible but opening it is forbidden or an insufficient permissions message appears, the link is not necessarily lost. Check the permissions for the original event. Assigning someone as a task watcher does not replace this check.

## A task in a chat and access to the conversation

A task card can be displayed next to a message. The presence of the card or its short preview does not guarantee the right to open the whole task. The reverse is also true: access to a task does not make a person a member of the original chat and does not open the whole message history to them.

## Example: buyer and customer

A manager assigns a buyer to order tiles and adds the foreman as a watcher. The buyer works on the task, the foreman follows the result, and the manager accepts it. If the customer needs to see this particular assignment, check their role in the task. The customer's access to the project, access to the task and access to the original estimate are checked separately.

## If a participant cannot see what they need

1. Check whether the person signed in to the right account.
2. Make sure they are assigned in the task and are opening the right company.
3. For an event, check the role, participation in the operation and Company Fund permissions if the event is related to it.
4. For a message, check chat membership; for a description, check access to the document.
5. After changing access, refresh the data and try opening it again. Do not send restricted information to a general chat as a way around the restriction.

## Related guides

- Previous: [How to open the task list and a task card](task-views.md)
- Next: [Working week and exceptions](working-hours.md)
- Chapter: [8. Tasks and execution](README.md)
- Workflow: [Plan the work: Gantt chart from estimates, tasks and procurement](../workflows/05-plan-and-assign.md)
- [All workflows, from lead to profit](../workflows/README.md) · [Interface index: buttons and sections](../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/tasks/task-access). Updated 2026-09-22. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
