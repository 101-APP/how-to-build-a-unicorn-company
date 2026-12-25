---
title: "How to Connect and Use Bitrix24"
description: "The 101 app for Bitrix24 links CRM cards with 101 counterparties and projects, generates documents, and lets a robot create projects."
keywords: "101, construction ERP, renovation business software, Integrations and API, How to connect and use Bitrix24"
section: "Integrations and API"
source: https://101-app.com/help/app/connections/bitrix24
updated: 2026-12-15
lang: en
---

# How to Connect and Use Bitrix24

[Contents](../README.md) › [Integrations and API](README.md)

> The 101 app for Bitrix24 links CRM cards with 101 counterparties and projects, generates documents, and lets a robot create projects.

The [101 ERP system](../01-foundation/first-steps/overview.md) has its own CRM (sales management system). You can manage requests and deals in 101 without Bitrix24. If your sales department already works in Bitrix24, the integration helps hand an order over to the team that runs the project, estimate, and settlements in 101.

The 101 app for Bitrix24 links CRM cards with 101 counterparties and projects. An employee can see available 101 information in Bitrix24, generate the provided documents, use expense templates, and trigger project creation with a robot.

## In the web version

The integration is installed by a Bitrix24 administrator. To sign in, you need an active 101 account with access to the company you need. Having the app does not extend the user's permissions inside 101.

## What the integration gives you

According to the current app listing in Bitrix24 Market, the integration supports:

- linking a Bitrix24 contact or deal to a 101 counterparty;
- viewing available 101 projects, events, and documents from the CRM;
- generating the provided documents;
- setting up expense category templates;
- a 101 robot for deals and business processes;
- creating a 101 project through a robot scenario and applying prepared templates.

The public 101 announcement separately shows acceptance certificates, reports, and estimates. The exact list of available documents depends on the current context and project data.

## What the integration does not promise

- This is not a confirmation of two-way synchronization of all CRM and 101 fields.
- Viewing 101 events does not mean creating or editing any event from Bitrix24.
- The integration does not eliminate the need to set up the pipeline, robot, and templates.
- A feature's availability cannot be assumed for any plan without checking the current Bitrix24 and 101 terms.
- The CRM does not automatically become the source of truth for 101 financial data.

## What you will need

- a Bitrix24 portal where you can install apps;
- Bitrix24 administrator rights for the initial installation;
- a 101 account and access to the company you need;
- contacts or deals to be linked with 101 counterparties;
- a configured pipeline or business process, if you plan to use the robot;
- expense category templates agreed in advance, if new projects need them.

## How to install and connect the app

1. Open the [official 101 app listing in Bitrix24 Market](https://www.bitrix24.ru/apps/app/app101.bitrix/).
2. Install the app as a portal administrator.
3. After installation, open the 101 item in the left menu of Bitrix24.
4. Open the **Integration settings** (Настройки интеграции) tab.
5. Click **Sign in with 101** (Войти через 101).
6. Sign in to 101 and complete the permitted connection.
7. Return to Bitrix24 and make sure the integration shows a connected state.
8. If you need expense templates, set them up before enabling automatic project creation.

If the wrong 101 user signs in, stop the setup and connect an account with the correct company and role. Do not continue just because the technical status became "connected".

## What permissions the app requests

The app requests full access to CRM, business processes, and app embedding, as well as reading of minimal user information. These are needed to place the interface in cards, link entities, and run the robot.

Before installing, the administrator should check the current list of permissions directly in the Market and compare it with company policy. If the permissions have changed or look excessive for your scenario, do not install the app until support has clarified.

## How to link a contact or deal to 101

1. Open the contact or deal you need in Bitrix24.
2. Go to the 101 tab.
3. Find an existing 101 counterparty or create a new one, if the interface offers this action and the user has permission.
4. Before saving, verify the name, phone, email, and company. Do not link entities only by a similar name.
5. Save the link.
6. Open the counterparty block and make sure the data shown is from the correct 101 record.

If one name has several matches, confirm the company details with the responsible employee. A wrong link may lead to the wrong project being shown or a document being generated for the wrong deal.

## How to view projects and events

1. Open a card already linked to a 101 counterparty.
2. On the 101 tab, go to the projects section.
3. Select a project by name and available context.
4. Open the project's events or documents.
5. Verify the project, period, and record type before using the information in work on the deal.

The integration shows data within the permissions of the 101 user. If a project is available to a colleague but missing for you, first check your membership and role in 101.

## How to generate a document

1. Open the linked contact or deal card.
2. Go to the 101 tab and open documents.
3. Select an available document type.
4. Specify the project, event, or period, only the parameters requested by the current form.
5. Before generating, check the counterparty, project, dates, and amounts.
6. Create the document and open the result.
7. Check the file before sending it to a customer or attaching it to a deal.

A generated file does not replace checking the primary data. If an amount or party in it is wrong, correct the source in 101 and generate the document again.

## How to prepare expense templates

A template defines the set of expense categories that the robot can add when creating a project. Before automating:

1. open the 101 integration settings;
2. create or select an expense template;
3. add only the necessary categories;
4. check names, sources, markup rules, and distribution, if these fields are available;
5. save the template;
6. test it on one controlled deal before a mass launch.

Changing a template should not be treated as an automatic change to already created projects unless the interface explicitly says otherwise.

## How to set up the 101 robot

1. Open the automation of the needed pipeline or Bitrix24 business process.
2. Add the 101 robot at the stage where a project really should appear.
3. Set up the mapping between the deal and the counterparty.
4. Select an expense template, if required.
5. Check that a deal moving to the stage again will not create an unwanted duplicate.
6. Save the automation.
7. Move a test deal through the stage and make sure exactly one correct project is created.

Do not launch the robot on the whole flow at once. First check one test deal, then several real deals under the supervision of the person responsible.

## Practical scenarios

### From sale to project

When a deal reaches the agreed stage, the robot creates a 101 project and applies a template. The manager checks the link to the counterparty, and the project manager continues the work in 101.

### 101 context inside the CRM

A manager opens a client card and sees linked projects and available events without switching between tabs. Financial conclusions should still be drawn from confirmed 101 data.

### A document for a deal

An employee selects a linked project and generates an available document. Before sending, they check the party, period, and amounts, and then attach the verified file to the agreed channel.

## How to check the connection

- The 101 app opens from the left menu without a repeated sign-in error.
- A 101 tab has appeared in a test card.
- An existing counterparty is found and linked unambiguously.
- The correct project and available events are displayed.
- A test document is generated for the selected project.
- The robot on a test deal creates one project and applies the expected template.

## Security

- Install the app only from the official Bitrix24 Market listing.
- Connect a working 101 account with the minimum necessary permissions.
- Do not give your 101 password to employees or publish it in instructions.
- Check the exact counterparty before linking.
- Restrict the right to change robots and business processes.
- Check documents before sending them outside the company.
- When an employee leaves, revoke their access in both systems.

## Common problems

| Symptom | Possible cause | What to do |
| --- | --- | --- |
| The app is not in the menu | Installation is not finished or the item is hidden by portal settings | Check the app in the installed solutions section and the user's rights |
| Cannot sign in with 101 | Wrong session, blocked window, or no access to the company | Allow the sign-in window and check the account directly in 101 |
| No 101 tab in the card | The app did not embed into the entity type or rights are insufficient | Check the installation, permissions, and card type |
| Counterparty not found | No record in 101 or the data differs | Search by several attributes; when creating, rule out a duplicate first |
| Project is not displayed | A different counterparty is linked or the user has no access | Check the link and membership in the 101 project |
| The robot created a duplicate | A repeated stage run was not accounted for | Stop the mass flow, check the trigger conditions, and handle the duplicate manually |
| The document contains wrong data | Erroneous source data or the wrong project is selected | Correct the source in 101 and generate the file again |

## How to disable the integration

1. First stop the 101 robots in active pipelines and business processes.
2. Record which deals are already linked and which projects have been created.
3. In 101, open **Products and solutions** (Продукты и решения) and click **Disconnect** (Отключить) next to Bitrix24. The action disconnects the link immediately. After a successful disconnection, the app shows a message and opens the app page in Bitrix24.
4. Remove the app using Bitrix24 tools only after checking the consequences.
5. Check in 101 that unnecessary access has been revoked.

Removing the app should not be treated as deleting the created projects, counterparties, or documents. That data is checked and handled separately.

## Related materials

- [How to connect an AI assistant to 101 via MCP](mcp.md)
- [How to get started with the 101 public API](public-api.md)
- [How to connect 101 to amoCRM](amocrm.md)

## Official sources and help

- [101 app in Bitrix24 Market](https://www.bitrix24.ru/apps/app/app101.bitrix/)
- [Integration announcement in the official 101 channel](https://t.me/app_101/2387)
- [CRM integration capabilities in the official 101 channel](https://t.me/app_101/2393)
- [101 products and solutions](https://101-app.com/product)
- [101 support and contacts](https://101-app.com/contacts)

## Related guides

- Previous: [How to connect and use amoCRM](amocrm.md)
- Next: [Claude (Anthropic), Grok (xAI) и другие нейросети](mcp.md)
- Chapter: [14. Integrations and API](README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../workflows/02-lead-to-deal.md)
- Workflow: [Automate with AI and integrations: assistant, MCP, ChatGPT, API, CRM and 1C](../workflows/09-ai-and-integrations.md)
- [All workflows, from lead to profit](../workflows/README.md) · [Interface index: buttons and sections](../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/connections/bitrix24). Updated 2026-12-15. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
