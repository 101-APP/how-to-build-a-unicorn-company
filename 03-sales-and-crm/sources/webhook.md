---
title: "Webhook source: how to receive requests from external services"
description: "How to connect the Webhook source in 101 CRM: when to choose it, how to paste the URL into a service, map fields, set up rules and check the log."
keywords: "101, construction ERP, renovation business software, Sales and CRM, Lead sources, Webhook"
section: "Sales and CRM / Lead sources"
source: https://101-app.com/help/app/sales/sources/01a22cd1-50a1-7684-a37e-17c6aff20eac
updated: 2026-12-02
lang: en
---

# Webhook source: how to receive requests from external services

[Contents](../../README.md) › [Sales and CRM](../README.md) › Lead sources

> How to connect the Webhook source in 101 CRM: when to choose it, how to paste the URL into a service, map fields, set up rules and check the log.

The **Webhook** (Вебхук) source accepts requests from any external service that can send data to a URL over HTTPS: a website builder, an online booking or payment service, Zapier, Make and similar. You paste the connection URL from 101 into the service settings, specify which fields of the incoming data to write to the deal, and 101 CRM creates or updates deals in the right pipeline on its own. You do not need to choose a data format: the webhook accepts both JSON and form data, and 101 detects on its own which format has arrived.

## When to choose "Webhook"

The pipeline settings offer several source types. Choose based on who passes the data and in what form.

| Source type | When it fits | Who configures the data format |
| --- | --- | --- |
| Webhook | A third-party service can only send data to a URL — with a POST request containing JSON or form data. The service sets the data format, and you cannot change it. | You, in 101: you map webhook fields to deal fields without programming. |
| API | Your own code or developer sends deals directly with a source key. | The code adapts to the fixed 101 format. The general principles of programmatic access are in "[101 public API](../../14-integrations/public-api.md)". |
| Website form | You need a ready-made request form from 101 that you embed on your website. | The form fields are configured in 101. See "[Website forms](website-forms.md)". |

In short: if a third-party service has a "Webhook" or "Notification URL" setting or a "Send HTTP request" action, choose **Webhook**.

## What you need beforehand

- Permission to edit the pipeline. Only those who can edit the pipeline see the connection URL.
- A service that sends data to a URL with the POST or PUT method. Both JSON and form data work: there is no need to configure the format in 101. Details are in the section "Which formats the webhook accepts" below.
- At least one sample event from this service. It is convenient to send it from the service itself with a button like "Test" or "Send test webhook".
- Configured [distribution rules](../settings/distribution.md): they assign the deal owner for a new deal. Rules can have a condition on the source type or a specific source.

## The example we will walk through

A construction company accepts renovation requests from its website. When the form is submitted, the website sends this JSON:

```
{
  "event": "lead",
  "form": "Заявка на ремонт",
  "data": {
    "name": "Анна Смирнова",
    "phone": "8 (999) 123-45-67",
    "email": "Anna.Demo@Example.com",
    "message": "Ремонт ванной, 6 м²"
  }
}
```

The goal: turn each such request into a deal on the "Incoming" stage of the "Renovation and fit-out" pipeline. Write the name, phone and email to the contact, and the request text to the comment. Accept only `event = lead` events, and do not turn a repeated request with the same phone number into a new deal.

## How to connect

## On a computer

### 1. Create the source

1. Open CRM and the pipeline you need.
2. Click **Edit pipeline** (Редактировать воронку) and select the **Sources** (Источники) section.
3. Click the **Source** (Источник) button.
4. In the **New source** (Новый источник) window, select **Webhook** in the **Source type** (Тип источника) field.
5. Enter a clear name, for example "Website requests", and click **Create** (Создать).

![List of 101 CRM source types with the Webhook option](https://articles-api.101-app.com/api/media/files/121153a1-1fb9-41ec-9cf0-a7d109702e8f/original)

The source type cannot be changed after creation. A new webhook is created disabled and marked **Inactive** (Неактивен) in the source list. A four-step setup opens: **1. Connection** (1. Подключение), **2. Fields** (2. Поля), **3. Rules** (3. Правила), **4. Check** (4. Проверка). A completed step is marked with a checkmark.

### 2. Paste the URL into the service and send a sample

1. On the **1. Connection** step, click **Copy** (Скопировать) next to the **Connection URL** (Адрес подключения) field.
2. Paste the URL into the webhook settings of the external service and save them there.
3. Send a test event or one test request from the service.
4. Return to 101. The received sample appears as a list of fields like "data.name → Name". The **JSON** button shows the whole sample.

![The Connection step of the Webhook source with the URL and test event fields](https://articles-api.101-app.com/api/media/files/b229c964-cdf8-4e4d-8404-27e7bf2e723c/original)

While there are no events, the step says that the source is waiting for incoming webhooks. If the sample has not arrived within a minute, check that the URL is saved in the service and the service actually sent an event. A disabled source also accepts events and updates the sample, but does not create deals.

### 3. Map the fields

1. Click **Configure fields** (Настроить поля) or open the **2. Fields** step.
2. Check the **Webhook field** (Поле из вебхука) → **Deal field** (Поле сделки) rows. 101 suggests mapping the name, phone and email automatically.
3. Click **Add field** (Добавить поле) to write one more value. In the example, `data.message` is written to **Comment** (Комментарий).
4. On the right of each row you can see exactly what will be written to the deal.

![Mapping webhook fields to deal fields in 101 CRM](https://articles-api.101-app.com/api/media/files/c68a6330-d0cc-4044-a3c8-c586aa4eb7a8/original)

What you need to know about fields:

- You can write the contact's name, phone and email, a comment and the pipeline's active custom fields to a deal.
- Nested fields are specified with a dot: `data.phone`. If the service sent form data, brackets in a field name also turn into dots: `leads[update][0][id]` becomes `leads.update.0.id`. An array is written as a single comma-separated string.
- One deal field is filled from one row only.
- An empty value does not erase a deal field that is already filled.
- In the **Value processing** (Обработка значения) menu you can choose: **Write as is** (Записывать как есть), **Replace with custom value** (Заменять на своё значение), **Normalize phone** (Приводить телефон к одному виду) or **Normalize email** (Приводить почту к одному виду). In the example, the phone "8 (999) 123-45-67" is written as `+79991234567`, and the email in lowercase.

### 4. Set up the rules

1. Open the **3. Rules** step.
2. In the **Which webhooks to accept** (Какие вебхуки принимать) block, click **Add condition** (Добавить условие) and specify the field `event` and the value `lead`. Without conditions all events are accepted. If there are several conditions, only events where all values match are accepted.
3. In the **If the deal already exists** (Если сделка уже есть) block, choose what to do: **Update this deal** (Обновить эту сделку), **Create another deal** (Создать ещё одну сделку) or **Do nothing** (Ничего не делать).
4. Turn on **Search for deal by phone** (Искать сделку по телефону) and, if needed, **Search for deal by email** (Искать сделку по почте). A deal is not searched by name alone.
5. In the **New deal** (Новая сделка) block, select the stage. By default it is the first stage of the pipeline, in the example "Incoming".
6. Click **Check setup** (Проверить настройку).

![Webhook intake rules: the event = lead condition and searching for a deal by phone](https://articles-api.101-app.com/api/media/files/e3419aca-01ba-475d-b81e-9a4cfd0387de/original)

Updating an existing deal does not change its name or deal owner. If **Update this deal** is selected and several deals match by phone or email, the event goes to the log with the status **Needs review** (Нужна проверка).

### 5. Check the result and create a test deal

1. On the **4. Check** step, look at the **What the example will produce** (Что получится из примера) block: whether the webhook will be accepted, what will happen to the deal and which values will go into its fields. The check saves nothing in CRM.
2. If problems are shown, fix them on the previous steps. When there are no problems, the message **All set — you can enable the source** (Всё готово — можно включать источник) appears.
3. Click **Create test deal** (Создать тестовую сделку). 101 saves the settings, creates a new deal from the sample (even for a disabled source) and opens the log.

![Checking the webhook setup: what the example will produce](https://articles-api.101-app.com/api/media/files/fdac2c15-452d-4c8e-960f-a80abb53ac94/original)

### 6. Enable the source and watch the log

1. Click **Save** (Сохранить).
2. Return to the **Sources** section and enable the source with the toggle on its card. While the **Check** step shows problems, the source cannot be enabled.
3. The **Log** (Журнал) button in the setup header shows every event from the service and what happened to it. The button next to an entry opens the deal.

![Event log of the Webhook source with a test deal](https://articles-api.101-app.com/api/media/files/99141280-3e68-4428-b238-a3fb7a2c5019/original)

### 7. Change the URL if it has reached outsiders

The connection URL is the only key of the source: anyone who knows it can send events. If the URL may have reached outsiders, on the **1. Connection** step click **Change URL** (Сменить адрес) and confirm. The old URL stops accepting webhooks immediately, and the new one must be pasted into the service. The sample event, settings and log are kept.

![The "Change URL?" confirmation window of the Webhook source](https://articles-api.101-app.com/api/media/files/f6117303-a69c-454f-8054-f77017616b43/original)

## On a phone

### 1. Create the source

1. Open CRM and the pipeline you need.
2. Tap **Pipeline actions** (Действия воронки) and select **Settings** (Настройки).
3. Open the **Sources** section. If another settings section opened right away, go back to the list of sections.
4. Tap the **Source** button.
5. In the **New source** window, select **Webhook** in the **Source type** field.
6. Enter a clear name, for example "Website requests", and tap **Create**.

![List of 101 CRM source types with the Webhook option](https://articles-api.101-app.com/api/media/files/121153a1-1fb9-41ec-9cf0-a7d109702e8f/original)

The source type cannot be changed after creation. A new webhook is created disabled and marked **Inactive** in the source list. A four-step setup opens: **Connection**, **Fields**, **Rules**, **Check** — the step switcher is at the top of the screen. A completed step is marked with a checkmark.

### 2. Paste the URL into the service and send a sample

1. On the **Connection** step, tap **Copy** next to the **Connection URL** field.
2. Paste the URL into the webhook settings of the external service and save them there.
3. Send a test event or one test request from the service.
4. Return to 101. The received sample appears as a list of fields like "data.name → Name". The **JSON** button shows the whole sample.

![The Connection step of the Webhook source with the URL and test event fields](https://articles-api.101-app.com/api/media/files/b229c964-cdf8-4e4d-8404-27e7bf2e723c/original)

While there are no events, the step says that the source is waiting for incoming webhooks. If the sample has not arrived within a minute, check that the URL is saved in the service and the service actually sent an event. A disabled source also accepts events and updates the sample, but does not create deals.

### 3. Map the fields

1. Tap **Configure fields** or open the **Fields** step.
2. Check the **Webhook field** → **Deal field** rows. 101 suggests mapping the name, phone and email automatically.
3. Tap **Add field** to write one more value. In the example, `data.message` is written to **Comment**.
4. Under each row you can see exactly what will be written to the deal.

![Mapping webhook fields to deal fields in 101 CRM](https://articles-api.101-app.com/api/media/files/c68a6330-d0cc-4044-a3c8-c586aa4eb7a8/original)

What you need to know about fields:

- You can write the contact's name, phone and email, a comment and the pipeline's active custom fields to a deal.
- Nested fields are specified with a dot: `data.phone`. If the service sent form data, brackets in a field name also turn into dots: `leads[update][0][id]` becomes `leads.update.0.id`. An array is written as a single comma-separated string.
- One deal field is filled from one row only.
- An empty value does not erase a deal field that is already filled.
- In the **Value processing** menu you can choose: **Write as is**, **Replace with custom value**, **Normalize phone** or **Normalize email**. In the example, the phone "8 (999) 123-45-67" is written as `+79991234567`, and the email in lowercase.

### 4. Set up the rules

1. Open the **Rules** step.
2. In the **Which webhooks to accept** block, tap **Add condition** and specify the field `event` and the value `lead`. Without conditions all events are accepted. If there are several conditions, only events where all values match are accepted.
3. In the **If the deal already exists** block, choose what to do: **Update this deal**, **Create another deal** or **Do nothing**.
4. Turn on **Search for deal by phone** and, if needed, **Search for deal by email**. A deal is not searched by name alone.
5. In the **New deal** block, select the stage. By default it is the first stage of the pipeline, in the example "Incoming".
6. Tap **Check setup**.

![Webhook intake rules: the event = lead condition and searching for a deal by phone](https://articles-api.101-app.com/api/media/files/e3419aca-01ba-475d-b81e-9a4cfd0387de/original)

Updating an existing deal does not change its name or deal owner. If **Update this deal** is selected and several deals match by phone or email, the event goes to the log with the status **Needs review**.

### 5. Check the result and create a test deal

1. On the **Check** step, look at the **What the example will produce** block: whether the webhook will be accepted, what will happen to the deal and which values will go into its fields. The check saves nothing in CRM.
2. If problems are shown, fix them on the previous steps. When there are no problems, the message **All set — you can enable the source** appears.
3. Tap **Create test deal**. 101 saves the settings, creates a new deal from the sample (even for a disabled source) and opens the log.

![Checking the webhook setup: what the example will produce](https://articles-api.101-app.com/api/media/files/fdac2c15-452d-4c8e-960f-a80abb53ac94/original)

### 6. Enable the source and watch the log

1. Save the setup.
2. Return to the **Sources** section and enable the source with the toggle on its card. While the **Check** step shows problems, the source cannot be enabled.
3. The log icon with a clock next to the **Save** (Сохранить) button shows every event from the service and what happened to it. The button next to an entry opens the deal.

![Event log of the Webhook source with a test deal](https://articles-api.101-app.com/api/media/files/99141280-3e68-4428-b238-a3fb7a2c5019/original)

### 7. Change the URL if it has reached outsiders

The connection URL is the only key of the source: anyone who knows it can send events. If the URL may have reached outsiders, on the **Connection** step tap **Change URL** and confirm. The old URL stops accepting webhooks immediately, and the new one must be pasted into the service. The sample event, settings and log are kept.

![The "Change URL?" confirmation window of the Webhook source](https://articles-api.101-app.com/api/media/files/f6117303-a69c-454f-8054-f77017616b43/original)

## What you get

When the website from the example sends a request, 101 creates a deal on the "Incoming" stage, usually within a second: name "Anna Smirnova", phone `+79991234567`, email `anna.demo@example.com`, comment "Bathroom renovation, 6 m²". The deal owner is assigned by the pipeline's distribution rules. If the same customer submits a request from the same phone number a week later, 101 does not create a duplicate but updates her deal. An event with an `event` other than `lead` goes to the log as skipped.

## Which formats the webhook accepts

Services send events in different ways: some as JSON, others as form data, like amoCRM, Bitrix24 and Tilda. In 101 you do not select the format anywhere: the server detects on its own what has arrived and converts the data to a single form — a list of fields. So the sample event, field mapping, rules, check and log work the same for any format. One URL accepts events in different formats intermixed.

| Format | How 101 recognizes it |
| --- | --- |
| JSON | By the request body itself. The `Content-Type` header does not matter: JSON is accepted with the `text/plain` type and with a form type too. |
| Form data `application/x-www-form-urlencoded` | By the `Content-Type` header. Without it — by the body, if it consists entirely of encoded "key=value" pairs. |
| Multipart form `multipart/form-data` | By the `Content-Type` header. Text fields are taken, files are skipped. |

A body that starts with `{` or `[` is read only as JSON.

How 101 reads form data:

- Brackets in a field name mean nesting: `leads[update][0][id]=25` gives the field `leads.update.0.id`. A number in brackets is as much a part of the path as a name.
- A repeated name (`tag=a&tag=b`) and empty brackets (`tags[]=a&tags[]=b`) give one field with comma-separated values: "a, b".
- All values arrive as strings.
- The encoding is UTF-8. If `Content-Type` names another encoding, for example `charset=windows-1251`, and the body cannot be read as UTF-8, 101 reads it in the named encoding.

Example: amoCRM sends a deal change as form data. For readability, the example is shown without encoding:

```
leads[update][0][id]=25399013&leads[update][0][name]=Иван Петров&leads[update][0][custom_fields][0][name]=Телефон&leads[update][0][custom_fields][0][values][0][value]=+7 999 123-45-67&account[subdomain]=example
```

In 101 this sample appears as the following fields for mapping:

```
leads.update.0.id = 25399013
leads.update.0.name = Иван Петров
leads.update.0.custom_fields.0.name = Телефон
leads.update.0.custom_fields.0.values.0.value = +7 999 123-45-67
account.subdomain = example
```

What to keep in mind if a service sends form data, using amoCRM as an example:

- The event kind is in the field name: `leads[add]`, `leads[update]`, `leads[status]`. Field paths differ between events, so map the fields of the event you want to accept. An event that contains none of the mapped fields does not create a deal and goes to the log with the status **Skipped** (Пропущено).
- Custom fields arrive as an ordered list, and the list contains only filled ones. The path `custom_fields.0` points to a position in the list, not to a specific field: in one deal it holds a phone number, in another a city.
- One webhook may contain several deals: `leads.update.0`, `leads.update.1`. The one whose number is in the path is mapped.

Limits: request body up to 256 KB, up to 5,000 "key=value" pairs in form data, up to 1,000 fields in a multipart form, field name nesting up to 32 levels.

If the data could not be read as either JSON or a form — plain text, an empty body, a JSON array or number, malformed JSON or a form exceeding the limits arrived — the service still receives a `200` response. The event goes to the log with the status **Not processed** (Не обработано) and the reason **Could not read the data** (Данные не удалось прочитать), and the sample event on the **Connection** step does not change.

## Request requirements for developers and AI agents

You need this section if the webhook is sent by your code, an automation scenario or an AI agent.

- The URL has the form `https://app.101-group.ru/api/crm-101/v1/webhooks/<key>/`. The key in the URL is the only authorization: no headers or signature are needed. Keep the URL secret.
- The method is `POST` or `PUT`. The body is a JSON object or form data. For JSON the `Content-Type` header does not matter; 101 recognizes a form by it. All the rules are in the section "Which formats the webhook accepts" above.
- `GET` and `HEAD` requests to this URL respond with `200` — this is how services check that the URL is available.
- Body size — no more than 256 KB. Rate — no more than 120 events per minute per source.
- The deal is created in the background after the response, usually within a second. An identical event body received again within 10 minutes is treated as a repeat and does not change the deal.

Example of sending a test request from the command line:

```
curl -X POST "https://app.101-group.ru/api/crm-101/v1/webhooks/<ключ>/" \
  -H "Content-Type: application/json" \
  -d '{"event":"lead","form":"Заявка на ремонт","data":{"name":"Анна Смирнова","phone":"8 (999) 123-45-67","email":"Anna.Demo@Example.com","message":"Ремонт ванной, 6 м²"}}'
```

| Response | What it means | What to do |
| --- | --- | --- |
| `200 {"ok":true}` | The event is accepted. | See the processing result in the source log. |
| `404 unknown_address` | The URL has been changed, the source has been deleted or it has a different type. | Copy the current URL on the Connection step. |
| `413 too_large` | The request body is larger than 256 KB. | Send only the fields you need. |
| `429 rate_limited` | More than 120 events per minute. | Resend after the time in the `Retry-After` header. |

A `200` response means the event has been received, but does not guarantee that a deal is created. The log shows whether a deal was created.

## Statuses in the log

Log entries are kept for 90 days. Each entry has a status, and unprocessed ones have a reason.

| Status | What happened |
| --- | --- |
| Deal created | A new deal was created from the event. |
| Deal updated | An existing deal was found by phone or email, and its fields were updated. |
| Test deal | The deal was created with the Create test deal button. |
| Duplicate — no changes | The service sent the same event again within 10 minutes, or the deal already exists and the rules are set to Do nothing. |
| Skipped | The event does not meet the intake conditions, or it contains neither a contact nor a comment. |
| Needs review | Several deals match. Remove the extra ones and click Retry (Повторить). |
| Not processed | The data could not be read, the source is not configured, the pipeline has no stages, there is no one to assign the deal to, or processing failed. Fix the cause and click Retry. An event whose data could not be read cannot be retried — send it from the service again. |

If the value in a phone field does not look like a phone number, the entry gets a warning, and the value goes into the request text.

## Common mistakes

- **The sample does not arrive.** The URL is not saved in the service, was copied incompletely, or the service has not sent any event yet. Send a test event from the service.
- **"The service sent data that could not be read".** Plain text, an empty body, a JSON array instead of an object or malformed JSON arrived. Configure the service to send a JSON object or form data, and send the event again.
- **The source cannot be enabled.** There are problems on the **Check** step, for example "The name does not get into the deal". Fix them and check again.
- **Duplicate deals are created.** The phone or email is not mapped, searching by them is turned off, or **Create another deal** is selected.
- **Deals do not appear although the response is 200.** First check that the source is enabled: a disabled source does not create deals, and there will be no reason in the log. If the source is enabled, open the log: the event may not have met the intake conditions, or there is no one to assign the deal to.
- **Requests disappeared after the URL was changed.** The old URL responds with `404`. Paste the new URL into the service.

## Related guides

- Previous: [Website forms](website-forms.md)
- Next: [API](api-source.md)
- Chapter: [3. Sales and CRM](../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../workflows/02-lead-to-deal.md)
- Workflow: [Automate with AI and integrations: assistant, MCP, ChatGPT, API, CRM and 1C](../../workflows/09-ai-and-integrations.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/sources/01a22cd1-50a1-7684-a37e-17c6aff20eac). Updated 2026-12-02. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
