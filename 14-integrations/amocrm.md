---
title: "How to Connect and Use amoCRM"
description: "How to link amoCRM with 101 projects and counterparties, work with documents, and create a project from a deal stage if you sell in amoCRM."
keywords: "101, construction ERP, renovation business software, Integrations and API, How to connect and use amoCRM"
section: "Integrations and API"
source: https://101-app.com/help/app/connections/amocrm
updated: 2026-12-15
lang: en
---

# How to Connect and Use amoCRM

[Contents](../README.md) › [Integrations and API](README.md)

> How to link amoCRM with 101 projects and counterparties, work with documents, and create a project from a deal stage if you sell in amoCRM.

The [101 ERP system](../01-foundation/first-steps/overview.md) has its own CRM (sales management system). If your managers already run deals in amoCRM, connect the integration so they can work with 101 data and documents in their familiar system. After connecting, you can link the CRM with 101 projects and counterparties, generate the provided documents, and trigger project creation from a digital pipeline stage.

## In the web version

Work under a 101 account with access to the company you need. The lists of counterparties and templates depend on that user's permissions.

## What the integration gives you

The integration is designed for the following tasks:

- linking a deal to a 101 counterparty and project;
- viewing available history, events, projects, and counterparties;
- generating documents from the deal card;
- creating a 101 project from a digital pipeline trigger;
- adding expense category templates to a new project;
- opening the details of an available 101 event from amoCRM;
- working with acceptance certificates, reports, and estimates in the context of a deal.

101 product materials also list the acceptance certificate, KS-2, balance details, expense statement, and combined estimate. A particular deal shows only the documents available to the current integration version and the selected context.

## What the integration does not promise

- Do not count on full two-way real-time synchronization of all fields: check which data the configured integration transfers.
- The integration does not flawlessly choose a counterparty when matches are ambiguous.
- Connecting does not replace setting up the digital pipeline and templates.
- Availability of all features on each plan must be checked before implementation.
- A document from the CRM does not exempt you from checking the source data in 101.

## What you will need

- an amoCRM account with permission to install and configure the integration;
- a 101 account with access to the company you need;
- an amoCRM deal on which you can safely test the connection;
- a configured digital pipeline, if projects are to be created automatically;
- prepared expense category templates, if new projects need them.

## How to connect 101 to amoCRM

1. In 101, open **Products and solutions** (Продукты и решения) and click **Connect** (Подключить) next to amoCRM. Complete the connection in the amoCRM window that opens. Then open the installed 101 widget in amoCRM. If the widget is already installed, start with it.
2. Open the integration and click **Sign in with 101** (Войти через 101).
3. On the 101 page, sign in with email or phone and password.
4. Confirm the connection in 101.
5. Return to amoCRM. The integration status should update automatically.
6. Check which 101 user is connected. If necessary, use user switching.
7. Open a test deal and make sure the 101 block is available in it.

The current step-by-step interface is shown in the [official guide to the 101 widget for amoCRM](https://sync.101-app.com/amo-widget/widget/guide).

## How to check the connection

- The integration status shows a successful connection.
- The name of the expected 101 user is visible.
- The 101 documents section opens in a test deal.
- The needed project is found unambiguously.
- A test PDF is generated for the selected project and period.
- A link or file is inserted into the deal chat only after checking.

If the user name, company, or project do not match your expectation, do not continue generating documents. First switch the user or fix the link.

## How to generate a document in a deal

1. Open the amoCRM deal you need.
2. Open the **101 App** (Приложение 101) tab, then **Documents** (Документы).
3. Select the document type from the available list.
4. Select a 101 project.
5. Specify the period or other parameters requested by the form.
6. Generate the PDF.
7. Open the file and check the parties, project, period, amounts, and scope of work.
8. After checking, use the resulting file in your work with the deal.

The PDF is generated from 101 data. If the document is wrong, do not correct it manually as a separate copy: first check the source data and the selected context, then generate it again.

## How to work with a counterparty and project

1. Open the deal and the 101 block.
2. Find the counterparty by several attributes, not only by name.
3. Verify the phone, email, and available company details.
4. On the **Counterparty** (Контрагент) tab, select the needed record from the name search. If there is no record, use **Add counterparty** (Добавить контрагента).
5. On the **Projects** (Проекты) tab, select a project: it shows projects where the linked counterparty is the customer.
6. Check that subsequent events and documents belong to the selected project.

## How to create a project from the digital pipeline

A project can be created by a digital pipeline trigger, for example after an approved deal stage. Before turning it on, check the setup:

1. Determine the single stage at which the project must be created.
2. Check the required deal data and the link to the counterparty.
3. Add the 101 integration action to the digital pipeline.
4. Select an expense category template, if required.
5. Think through a deal re-entering the stage so as not to create duplicates.
6. Save the setup.
7. Run one test deal and check the project created in 101.
8. Only after a successful check, enable the scenario for the working flow.

## Expense category templates

When working with templates, you can add and copy categories, use permitted sources, take markup and profit distribution settings into account, move categories between templates, and add them to a new project automatically.

Before applying a template:

- check which type of project it is intended for;
- remove extra categories and duplicates;
- verify sources, percentages, and responsible people;
- test the resulting project;
- do not treat a template change as an automatic change to old projects unless the interface explicitly says so.

## How to open 101 events

1. Open the linked deal.
2. On the **101 App** tab, open **Projects**, select a project and its event history.
3. Select an event of the needed project.
4. Open the details.
5. Verify the type: estimate, report, income, or transfer.
6. Use the data in communication only after checking the status and project.

An estimate reflects the plan. A report is an actual expense or accrual. A transfer is a real movement of money. An income is incoming money. Do not merge these meanings into one "payment".

## Practical scenarios

### A project after the contract

After a deal moves to the approved stage, the pipeline creates a 101 project and adds the prepared expense categories. The person responsible opens 101 and checks the counterparty, members, and estimate before work begins.

### A document in the deal chat

A manager selects a project and period, generates a PDF, checks it, and inserts it into the deal chat. The working context of the communication is preserved in the CRM history, while the source data stays in 101.

### Project status from the CRM

A manager views the available projects and events of the counterparty in the deal in order to answer the customer. In case of a disputed balance or amount, they open the details in 101 and verify the confirmed events.

## Security

- Connect the integration from the official 101 or amoCRM interface.
- Do not send a password, sign-in code, or tokens to a deal chat.
- Use separate employee accounts, not a shared login.
- Regularly check which 101 user is connected to amoCRM.
- Restrict the right to change the digital pipeline and templates.
- Check the counterparty before linking and the project before generating a document.
- Do not send a PDF before checking personal and financial data.
- When an employee leaves, revoke access in both systems.

## Common problems

| Symptom | Possible cause | What to do |
| --- | --- | --- |
| Status did not update after sign-in | The authorization window was not completed or the browser blocked the return | Finish the confirmation in 101, return to amoCRM, and refresh the integration |
| The wrong user is connected | Another 101 session was active in the browser | Use user switching and sign in with the needed account |
| No documents | Insufficient role, no project selected, or no suitable data | Check user permissions, the link between deal and counterparty, the project, and the period |
| Counterparty not found | The record is missing or the data differs | Search by name, then verify the phone, email, and company details of the available card; rule out a duplicate before creating |
| Project was not created at the stage | The trigger is not configured, conditions are not met, or data is missing | Check the digital pipeline on a test deal and the action log |
| Two projects were created | The deal entered the stage again | Stop the scenario and add protection against repeated runs |
| The PDF contains wrong amounts | Another project is selected or the source events are wrong | Correct the data in 101 and generate the document again |

## How to disconnect or change the user

### Changing the user

1. Open the integration settings.
2. If user switching is available, select it. If there is no such action, ask integration support how to change the connected account.
3. End the current authorization.
4. Sign in with the needed 101 account.
5. Check the company, role, and a test deal.

### Full disconnection

1. Stop the 101 actions in digital pipelines.
2. Record the active links and created projects.
3. In 101, open **Products and solutions** and click **Disconnect** (Отключить) next to amoCRM. This button starts the disconnection immediately; there may be no separate confirmation window. Wait for the page to refresh and check the status.
4. Remove the widget using amoCRM tools, if required.
5. Check that access has been revoked in 101.

Disconnecting the widget does not mean that projects, counterparties, events, and documents already created are automatically deleted.

## Related materials

- [How to connect an AI assistant to 101 via MCP](mcp.md)
- [How to get started with the 101 public API](public-api.md)
- [How to connect 101 to Bitrix24](bitrix24.md)

## Official sources and help

- [Guide to the 101 widget for amoCRM](https://sync.101-app.com/amo-widget/widget/guide)
- [Integration announcement in the official 101 channel](https://t.me/app_101/2371)
- [Update of templates and events in the official 101 channel](https://t.me/app_101/2375)
- [Answer about connecting in the official 101 chat](https://t.me/app_101_chat/33841)
- [101 products and solutions](https://101-app.com/product)
- [101 support and contacts](https://101-app.com/contacts)
- [101 technical support in Telegram](https://t.me/TechSupport101Bot)

## Related guides

- Previous: [How to connect telephony](telephony.md)
- Next: [How to connect and use Bitrix24](bitrix24.md)
- Chapter: [14. Integrations and API](README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../workflows/02-lead-to-deal.md)
- Workflow: [Automate with AI and integrations: assistant, MCP, ChatGPT, API, CRM and 1C](../workflows/09-ai-and-integrations.md)
- [All workflows, from lead to profit](../workflows/README.md) · [Interface index: buttons and sections](../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/connections/amocrm). Updated 2026-12-15. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
