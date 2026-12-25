---
title: "API source: how to send deals from your own system"
description: "How to connect the API source in 101 CRM: get the URL and key, send a deal with a request, avoid duplicates and handle responses and errors. With use cases."
keywords: "101, construction ERP, renovation business software, Sales and CRM, Lead sources, API"
section: "Sales and CRM / Lead sources"
source: https://101-app.com/help/app/sales/sources/01a233e6-1e82-7139-84dc-2a6be77cae15
updated: 2026-12-02
lang: en
---

# API source: how to send deals from your own system

[Contents](../../README.md) › [Sales and CRM](../README.md) › Lead sources

> How to connect the API source in 101 CRM: get the URL and key, send a deal with a request, avoid duplicates and handle responses and errors. With use cases.

The **API** source creates deals in a 101 CRM pipeline on a request from your system: a website, chatbot, calculator, accounting program or script. 101 issues an intake URL and a source key. Your code sends the request data to this URL, and a deal with a contact, request text, source and deal owner appears in the pipeline.

## When to choose "API"

The pipeline settings offer several source types. Choose based on who sends the data and whether its format can be changed.

| Source type | When it fits | Who is responsible for the data format |
| --- | --- | --- |
| API | You have your own code or a developer: a website, bot, script or a service you can modify. | Your code. It sends data in the 101 format and receives the created deal in response. |
| Webhook | A third-party service sends data to a URL on its own, and you cannot change its format. | You, in 101: you map the fields without programming. See "[Webhook](webhook.md)". |
| Website form | You need a ready-made request form that you embed on your website. | 101: the form fields are configured in the builder. See "[Website forms](website-forms.md)". |

In short: if your own code sends the request, choose **API**. This source only accepts new deals. To read and change 101 data from your system, use the [101 public API](../../14-integrations/public-api.md).

## Use cases

These are training scenarios. They show how to apply the source and do not describe specific customers.

| Situation | What your system sends | What you get in 101 |
| --- | --- | --- |
| The website has its own form or cost calculator | The visitor's name and phone, the calculation result in `comment`, the request number on the website in `externalId`. | The deal appears on the first stage right after the form is submitted. If the website sends the same request again, there will be no second deal. |
| A messenger chatbot collects requests | The contact and the person's answers as a single text in `comment`, the conversation ID in `externalId`. | The manager sees in the deal what the person asked and continues the conversation without asking again. |
| Requests come from several channels | Each channel sends requests with its own key: separate sources are created for advertising, partners and the website. | The source is visible in the deal. In [distribution rules](../settings/distribution.md) you can assign a deal owner by source. |
| You need to move deals from a spreadsheet or a previous CRM | A script goes through the rows and sends one deal at a time, with the row ID in `externalId`. | The migration can be interrupted and restarted: deals already created are not duplicated. The script must send no more than 120 requests per minute. |
| A new user or order appears in your service | The server sends the contact and a short description of the event right after registration or payment. | The sales department receives a deal without transferring data manually. |
| Urgent requests must go to a separate stage | The code adds `funnelId` — the ID of the required stage, and in `fields` — the values of deal fields, for example the budget. | The deal is created directly on the required stage with the fields filled in. |

## What you need beforehand

- Permission to edit the pipeline. Only someone who can edit the pipeline can create a source and issue, reissue and revoke a key.
- A developer or service that sends a POST request with a JSON body and its own header.
- A secure place for the key: a password manager or protected server settings. 101 shows the full key once.
- At least one stage in the pipeline and a member who can be assigned the deal. The deal owner is assigned by [distribution rules](../settings/distribution.md).

## The example we will walk through

A construction company accepts renovation requests through a calculator on its website. The data in the example is made up. After the calculation, the website's server sends this request body to 101:

```
{
  "name": "Заявка с калькулятора",
  "contact": {
    "name": "Иван Петров",
    "email": "ivan@example.com",
    "phone": "+79991234567"
  },
  "comment": "Ремонт кухни, 12 м²",
  "externalId": "lead-0001"
}
```

The goal: each request becomes a deal on the "Incoming" stage of the "Renovation and fit-out" pipeline. Sending the same request again does not create a second deal.

## How to connect

## On a computer

### 1. Create the source

1. Open CRM and the pipeline you need.
2. Click the gear button **Edit pipeline** (Редактировать воронку) and select the **Sources** (Источники) section.
3. Click the **Source** (Источник) button.
4. In the **New source** (Новый источник) window, select **API** in the **Source type** (Тип источника) field.
5. Enter a clear name, for example "Website calculator", and click **Create** (Создать).

![The New source window in 101 pipeline settings with the API source type and the name field](https://articles-api.101-app.com/api/media/files/3ed93154-092f-4f8b-b5e0-2c991812224f/original)

Managers see the name in the deal, so name the source after the request channel. A new source is enabled right away. In the source list it is labeled **API connection** (Подключение по API).

### 2. Save the URL and key

1. After creation, the source page opens with the **API source connection** (Подключение API-источника) block.
2. Copy the **Deal intake URL** (Адрес приёма сделок) with the **Copy** (Скопировать) button in the field.
3. Copy the **Source key** (Ключ источника) and save it in a secure place right away.

Below the key it says: **Copy the key now. After you leave the page it will be hidden** (Скопируйте ключ сейчас. После ухода со страницы он будет скрыт). When you return to the page, only the beginning of the key remains, and the caption changes to **The full key is shown only when issued. Use the saved key or reissue it** (Полный ключ показывается только при выпуске. Используйте сохранённый ключ или перевыпустите его).

![API source page in 101: deal intake URL, hidden source key and a cURL request example](https://articles-api.101-app.com/api/media/files/5c5e7ff1-ee8f-4d33-aaf0-bda3da267590/original)

### 3. Send the first request

1. In the **Request example** (Пример запроса) block, select the **cURL** view — the complete command — or **JSON** — only the request body.
2. Click **Copy code** (Копировать код) and give the example to your developer together with the URL and key.
3. Click **How to send deals** (Как отправлять сделки) to open a short reference on fields, responses and the limit.
4. Send the request from your system.

Right after the key is issued, it is already inserted into the command. Later, `<API_KEY>` appears in its place with the hint **Insert the saved full key instead of the placeholder in the Authorization header** (Вставьте сохранённый полный ключ вместо подстановки в заголовке Authorization). If the pipeline has required deal fields, 101 adds them to the example.

![Request body example as JSON and the expanded How to send deals reference on the API source page](https://articles-api.101-app.com/api/media/files/08caf60c-4f8a-486e-84e4-3f729c328373/original)

### 4. Check the deal in the pipeline

1. Return to the pipeline board.
2. Find the new deal on the first stage, in the example "Incoming".
3. Open the deal and check the contact and the **Deal source** (Источник сделки) field: it contains the source name.

![Deal window in 101 CRM for a deal created via API: contact name, phone and email, the Incoming stage and the deal source](https://articles-api.101-app.com/api/media/files/2048e3ec-c10a-46b1-8c5a-f37988eacc30/original)

On a successful request the server responds with code 201 and returns the created deal. The name, email and phone from the request are also appended to the request text.

### 5. Pause intake if needed

1. Open the **Sources** section.
2. Turn the source off with the toggle in its row. **Inactive** (Неактивен) is added to the label.

The page of a disabled source says: **Source is disabled: deal intake is paused, the key is kept** (Источник выключен: приём сделок приостановлен, ключ сохранён). Requests receive a 403 response and no deals are created. When you enable the source, the previous key works again.

![Page of a disabled API source with the message "Source is disabled: deal intake is paused, the key is kept"](https://articles-api.101-app.com/api/media/files/46e1045b-ed75-42f3-b8a5-0de4cb85e908/original)

### 6. Reissue or revoke the key

1. If the key is lost or may have reached outsiders, open the source page.
2. Click **Reissue key** (Перевыпустить ключ) — the button with a circular arrow in the key field — and confirm.
3. Copy the new key and replace the old one in all systems that send deals.

![The "Reissue key?" window warning that the previous key will stop working immediately](https://articles-api.101-app.com/api/media/files/64666a4a-6fe2-42b3-a9ba-9973d8e1d3b3/original)

The previous key stops working immediately after reissue. The trash button **Revoke key** (Отозвать ключ) disables the key without a replacement and also asks for confirmation. The page then shows **No key issued. Deal intake is unavailable** (Ключ не выпущен. Приём сделок недоступен) and the **Issue key** (Выпустить ключ) button.

## On a phone

### 1. Create the source

1. Tap **More** (Ещё) and select **Pipelines** (Воронки).
2. Open the pipeline you need.
3. Tap the gear button **Edit pipeline** and select the **Sources** section.
4. Tap the **Source** button.
5. In the **New source** window, select **API** in the **Source type** field.
6. Enter a clear name, for example "Website calculator", and tap **Create**.

![The New source window in 101 pipeline settings with the API source type and the name field](https://articles-api.101-app.com/api/media/files/3ed93154-092f-4f8b-b5e0-2c991812224f/original)

Managers see the name in the deal, so name the source after the request channel. A new source is enabled right away. In the source list it is labeled **API connection**.

### 2. Save the URL and key

1. After creation, the source page opens with the **API source connection** block.
2. Copy the **Deal intake URL** with the **Copy** button in the field. A long URL is cut off on the screen, but it is copied in full.
3. Copy the **Source key** and save it in a secure place right away.

Below the key it says: **Copy the key now. After you leave the page it will be hidden**. When you return to the page, only the beginning of the key remains, and the caption changes to **The full key is shown only when issued. Use the saved key or reissue it**.

![API source page in 101: deal intake URL, hidden source key and a cURL request example](https://articles-api.101-app.com/api/media/files/5c5e7ff1-ee8f-4d33-aaf0-bda3da267590/original)

### 3. Send the first request

1. Scroll the page to the **Request example** block.
2. Select the **cURL** view — the complete command — or **JSON** — only the request body.
3. Tap **Copy code** and give the example to your developer together with the URL and key.
4. Tap **How to send deals** to open a short reference on fields, responses and the limit.
5. Send the request from your system.

Right after the key is issued, it is already inserted into the command. Later, `<API_KEY>` appears in its place with the hint **Insert the saved full key instead of the placeholder in the Authorization header**. If the pipeline has required deal fields, 101 adds them to the example.

![Request body example as JSON and the expanded How to send deals reference on the API source page](https://articles-api.101-app.com/api/media/files/08caf60c-4f8a-486e-84e4-3f729c328373/original)

### 4. Check the deal in the pipeline

1. Return to the pipeline board with the **Back** (Назад) button.
2. Find the new deal on the first stage, in the example "Incoming".
3. Open the deal and check the contact. Scroll the window to the **Deal source** field: it contains the source name.

![Deal window in 101 CRM for a deal created via API: contact name, phone and email, the Incoming stage and the deal source](https://articles-api.101-app.com/api/media/files/2048e3ec-c10a-46b1-8c5a-f37988eacc30/original)

On a successful request the server responds with code 201 and returns the created deal. The name, email and phone from the request are also appended to the request text.

### 5. Pause intake if needed

1. Open the **Sources** section.
2. Turn the source off with the toggle in its row. **Inactive** is added to the label.

The page of a disabled source says: **Source is disabled: deal intake is paused, the key is kept**. Requests receive a 403 response and no deals are created. When you enable the source, the previous key works again.

![Page of a disabled API source with the message "Source is disabled: deal intake is paused, the key is kept"](https://articles-api.101-app.com/api/media/files/46e1045b-ed75-42f3-b8a5-0de4cb85e908/original)

### 6. Reissue or revoke the key

1. If the key is lost or may have reached outsiders, open the source page.
2. Tap **Reissue key** — the button with a circular arrow in the key field — and confirm.
3. Copy the new key and replace the old one in all systems that send deals.

![The "Reissue key?" window warning that the previous key will stop working immediately](https://articles-api.101-app.com/api/media/files/64666a4a-6fe2-42b3-a9ba-9973d8e1d3b3/original)

The previous key stops working immediately after reissue. The trash button **Revoke key** disables the key without a replacement and also asks for confirmation. The page then shows **No key issued. Deal intake is unavailable** and the **Issue key** button.

## What you get

- Each accepted request creates one deal. Without `funnelId` it goes to the first stage of the pipeline.
- The deal name is taken from `name`. If it is missing, the contact name is used, then the email, then the phone.
- If the email or a verified phone number matches the account of a person who is already in your company in 101, the deal is linked to that account. Otherwise the contact is saved in the deal with the mark **No 101 account** (Без аккаунта в 101).
- The text from `comment` becomes the request text. The name, email and phone from the request are appended to it.
- The deal owner is assigned by [distribution rules](../settings/distribution.md). A rule condition can specify the source type **API** or a specific source. If no rule matches, the deal goes to the default deal owner.
- The deal source is the one whose key signed the request. It cannot be changed in the deal.

## Request requirements for developers and AI agents

The request is sent with the POST method to the **Deal intake URL** from the source page. The body is a single JSON object, with the header `Content-Type: application/json`.

The key is passed only in a header: `Authorization: Bearer <key>` or `X-Api-Key: <key>`. The second option is needed when the `Authorization` header is taken by a gateway or proxy. Do not add the key to the request URL.

| Field | Type | What to pass |
| --- | --- | --- |
| `name` | String up to 255 characters | Deal name. Optional. |
| `contact` | Object | Contact: `name` up to 255 characters, `email` — a valid address, `phone` up to 32 characters. Each field is optional. |
| `comment` | String up to 10,000 characters | Request text. |
| `externalId` | String up to 255 characters | Unique request number in your system. Protects against duplicates. |
| `funnelId` | Integer from 1 | ID of a stage in this pipeline. It is not the ordinal number on the board: it does not change when stages are reordered. Without it the deal goes to the first stage. |
| `fields` | Object | Deal field values as "field code — value", no more than 100 fields. |

- A non-empty `contact` or `comment` is required. Without both, the server returns error 400.
- An unknown field at any level is error 400 with the name of that field. For example, `phone` at the top level instead of `contact.phone`.
- Leading and trailing spaces are trimmed from strings. An empty string is treated as a missing value.
- Required deal fields must be passed in `fields`, except fields of the "Page" type: a manager fills them in within the deal. A field of the "Page" type cannot be filled through a request.
- `fields` values are simple: text, a number, `true` or `false`, an option code for a select field, a phone number or an image link. A phone number is converted to international format: "8 (999) 123-45-67" is saved as +79991234567.

### Where to get the stage ID and field codes

- 101 inserts the codes of required fields into the request example on the source page.
- Stage IDs, the codes of other fields and select option codes are in the pipeline data. You can get them through a [connected AI assistant](../../14-integrations/mcp.md): ask it to show the stage IDs and field codes of the pipeline you need.
- The stage ID is also in the response to a request: the `funnelId` field shows the stage on which the deal was created.

### Server response

Code 201 means the deal was created, code 200 means a repeat with the same `externalId`. In both cases the response contains the deal:

```
{
  "created": true,
  "deal": {
    "pipelineUuid": "…",
    "funnelId": 1,
    "dealId": 7,
    "name": "Заявка с калькулятора",
    "preLead": "Ремонт кухни, 12 м²\n\nИмя: Иван Петров\nEmail: ivan@example.com\nТелефон: +79991234567",
    "contact": {"name": "Иван Петров", "email": "ivan@example.com", "phone": "+79991234567"},
    "sourceUuid": "…",
    "externalId": "lead-0001",
    "fields": {},
    "isDeleted": false,
    "apiPath": "/api/crm-101/pipelines/…/funnels/1/deals/7/",
    "createdAt": 1796167434
  }
}
```

A deal in a pipeline is identified by three values together: `pipelineUuid`, `funnelId` and `dealId`. After a move to another stage, `funnelId` and `dealId` change. The `createdAt` time is given in Unix seconds.

### Duplicate protection

- A repeat with the same `externalId` returns the already created deal: code 200, `"created": false`. New data from the repeated request is not applied.
- `externalId` is unique within one source. The same number in another source creates a different deal.
- A deal deleted in CRM is not restored by a repeat: the response comes with `"isDeleted": true`.
- Without `externalId`, every request creates a new deal.

### Errors

An error arrives as an object with a numeric `code` and a text `message`. For a data error, `data.errors` lists the fields with reasons.

| Response | Code | Cause | What to do |
| --- | --- | --- | --- |
| 401 | 5050 | No key passed. | Add the `Authorization: Bearer` or `X-Api-Key` header. |
| 401 | 5051 | The key is wrong, reissued or revoked, or the source or pipeline has been deleted. | Take the current key or reissue it. |
| 403 | 5052 | The source is disabled. | Enable the source in the **Sources** section. |
| 400 | 5053 | Data error: an extra field, no contact and comment, stage not found, invalid deal field value, malformed JSON. | Fix the fields listed in `data.errors`. |
| 429 | 5054 | More than 120 requests per minute with one key. | Retry after the number of seconds in the `Retry-After` header. |
| 409 | 5056 | The pipeline has no stages or there is no one to assign the deal to. | Add a stage or a member who can edit deals. |

The key is checked before the data: with a wrong key the server always responds with 401 and does not parse the request body.

## Common mistakes

- **The key is embedded in the website page code.** Any visitor can see it. Send the request from a server and store the key in its settings.
- **The key was not saved when issued.** It cannot be viewed again. Reissue the key and update it in all connected systems.
- **Deals are duplicated.** The system resends after a connection failure. Pass the request number from your system in `externalId`.
- **After a reissue, requests get 401.** The previous key is still somewhere. Check every system that sends deals through this source.
- **One key for all channels.** Then deals do not show where a request came from, and revoking the key stops all channels at once. Create a separate source for each channel.
- **The deal is created but the deal owner is wrong.** Check the order and conditions of the [distribution rules](../settings/distribution.md).

## Related guides

- Previous: [Webhook](webhook.md)
- Chapter: [3. Sales and CRM](../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../workflows/02-lead-to-deal.md)
- Workflow: [Automate with AI and integrations: assistant, MCP, ChatGPT, API, CRM and 1C](../../workflows/09-ai-and-integrations.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/sources/01a233e6-1e82-7139-84dc-2a6be77cae15). Updated 2026-12-02. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
