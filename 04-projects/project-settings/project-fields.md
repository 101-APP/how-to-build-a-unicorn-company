---
title: "Additional project properties (custom fields)"
description: "Which additional property types projects have, how to create a field and fill in a value, who sees the data and how to use fields to link other systems."
keywords: "101, construction ERP, renovation business software, Projects and cost structure, Project, Additional project properties (custom fields)"
section: "Projects and cost structure / Project"
source: https://101-app.com/help/app/projects/project-settings/project-fields
updated: 2026-11-08
lang: en
---

# Additional project properties (custom fields)

[Contents](../../README.md) › [Projects and cost structure](../README.md) › Project

> Which additional property types projects have, how to create a field and fill in a value, who sees the data and how to use fields to link other systems.

Additional project properties (custom fields) let you keep in the project card information for which there is no standard field. The property name and type are created once for the whole company: the field appears in all its projects, and the value is filled in separately in each project.

**Who sees the data.** Additional fields and the values entered in them are visible to all project participants who have access to its card. Do not keep passwords, tokens or other secrets here if they must be hidden from even one participant. An additional field does not change access permissions to a project in 101.

## What field types there are

The type determines how the value is filled in within a project. Choose it when creating the field: the type cannot be changed after saving.

| Field type | What it stores and how it is filled in | Example |
| --- | --- | --- |
| Text | Any text, letters and digits, a link or an external identifier. The value is entered in a text line. | "Contract number" — "A-17"; "CRM ID" — "CRM-204". |
| Number | A numeric value, including fractions. Suits quantities that need to be recorded as a number, without units in the value itself. | "Area, m²" — 82.5. |
| Boolean (Yes/No) | One of two answers. In a project, you select "Yes" or "No". | "Acceptance certificate signed?" — "Yes". |
| Image | An image uploaded to the field of the relevant project. | "Room plan" — an image of the plan. |
| List | One option from predefined values. Options are added when the field is created, then the right one is selected in a project. | "Stage": "Planning", "In progress", "Completed". |

For a "List" field, add at least one option. Each project can have its own option selected from this list.

## How to add a field

The company owner or managing director can create an additional field. If a suitable field already exists, there is no need to create it again: go on to fill in the value in the relevant project.

1. On a computer, open **Projects** (Проекты), select a project and click **About the project** (О проекте). In a phone browser, open the project through **Projects and funds** (Проекты и фонды) and also tap **About the project**.
2. On the **Project information** (Информация о проекте) page, find the **Additional project properties** (Дополнительные свойства проекта) block and click **Add field** (Добавить поле). The **Add column** (Добавить столбец) form opens.
3. Enter a clear property name and choose one of the types from the table above. For a "List", add the answer options.
4. If the value must be required, turn on **Required property** (Обязательное свойство). Otherwise, leave the toggle off.
5. Click **Save** (Сохранить). The field appears in the additional properties and is available in all company projects.

![Form for creating an additional project property with a name, required flag and type selection](https://articles-api.101-app.com/api/media/files/1eceaf0d-0ac4-5eae-ad21-32b3bd4c40e9/variants/083eb810-7cdd-5457-acf0-2e89cb638b4a)

*Creating an additional property in the mobile web version.*

## How to fill in a value in a project

Open the project you need and find the field you created in the **Additional project properties** block. For the "Text" and "Number" types, enter a value and save it next to the field. For "Yes/No" and "List", select an answer; for "Image", upload a file. Open the project again and check the value. In another project, the same field has to be filled in separately.

The value of an ordinary field can be changed by the company owner or managing director, or by the project manager. Other participants can view it. A field managed by an integration may be available for viewing without the option to change it manually.

## What additional properties are good for

- For internal records — a site number, a contract or an area.
- For working notes — the project stage, whether an acceptance certificate is signed, or a room plan.
- For linking with another system — an external project ID, a link to the corresponding request or the status of data transfer.
- For a shared entry code to the site — only if it can be shown to all project participants.

Custom fields are convenient for integrations: an external ID or link lets you match a 101 project with a record in another system, and separate fields can hold the data that system needs. Creating a field does not by itself connect an integration or start a data exchange.

## Frequently asked questions

- **There is no Add field button.** Fields are created by the company owner or managing director. Ask them to add the property you need.
- **The field appeared in other projects.** This is expected: the property definition is shared across the company, but each project has its own value.
- **The field type needs to be changed.** The type cannot be changed after creation. Choose the right type before saving.
- **The value needs to be hidden from some participants.** An additional property is not suitable for this: its values are visible to all project participants with access to the card.
- **A person needs to be given access to the project.** A field value does not change permissions. See [how to set up a participant's access to a project](../../02-team-and-access/access/project-participants.md).

## Related guides

- Previous: [How to attach a price list to a project](project-price.md)
- Next: [How to close a project, archive it and restore it](archive.md)
- Chapter: [4. Projects and cost structure](../README.md)
- Workflow: [Open a project in 101: customer, team, expense categories and price list](../../workflows/03-open-a-project.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/projects/project-settings/project-fields). Updated 2026-11-08. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
