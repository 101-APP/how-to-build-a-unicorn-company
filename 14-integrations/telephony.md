---
title: "How to Connect MTS Exolve Telephony to 101"
description: "How to connect an MTS Exolve application to your company in 101, check the number and set up call notifications. Number and call costs and how to top up."
keywords: "101, construction ERP, renovation business software, Integrations and API, How to connect telephony"
section: "Integrations and API"
source: https://101-app.com/help/app/connections/telephony
updated: 2026-12-20
lang: en
---

# How to Connect MTS Exolve Telephony to 101

[Contents](../README.md) › [Integrations and API](README.md)

> How to connect an MTS Exolve application to your company in 101, check the number and set up call notifications. Number and call costs and how to top up.

Connect MTS Exolve to the [101 ERP system](../01-foundation/first-steps/overview.md) to call clients from your company number and receive incoming calls. The call history in a deal helps a manager continue the conversation with a customer, for example to confirm the date of a measurement visit before preparing an estimate. If you do not have an Exolve account yet, [submit a connection request](calls/request-telephony.md). If you already have an account, prepare the application key. Prices and payment terms are in the section ["How much telephony costs"](telephony.md).

You need access to the Exolve account and the **Configure telephony** (Настраивать телефонию) permission in the relevant company. The company creator and the company head always have this permission.

**Check call forwarding before you connect.** On the first connection, 101 tries to turn on incoming calls. 101 skips numbers that have their own forwarding. If you later connect such a number to receive calls in 101, the previous forwarding changes. It is not restored automatically when you turn incoming calls off.

## On a computer

### 1. Get the key in MTS Exolve

In your Exolve account, open **Applications** (Приложения) and select the company's application. If you do not have one yet, [create an application by following the MTS Exolve instructions](https://docs.exolve.ru/docs/ru/instructions/creating-app/). Open **API keys** (API-ключи) and copy the key, which is the code 101 uses to connect to the application. Paste the key only into the telephony settings in 101.

### 2. Open telephony in 101

Select the relevant company in 101. In the top right, click **Products and solutions** (Продукты и решения). In the **Integrations** (Интеграции) group, find **Telephony** (Телефония) and click **Connect** (Подключить).

![On a computer the Telephony card is shown, on a phone the Products and solutions item](https://articles-api.101-app.com/api/media/files/a280c1e9-7d26-47d4-a0f2-ffb3b5ab98e6/original)

If you see **Configure** (Настроить) instead of **Connect**, open the existing connection. You do not need to enter the same key again.

### 3. Connect the application

Click **Enter API key** (Ввести API-ключ). Paste the Exolve application key you copied and click **Connect**.

![The "Submit a request" and "Enter API key" buttons in the Telephony window](https://articles-api.101-app.com/api/media/files/65f59c58-0d6d-48a8-abe3-80607cf709fe/original)

After connecting, check the balance and the list of numbers. If the key is not accepted, make sure you copied it in full from the correct Exolve application.

### 4. Check the company number

On the first connection, 101 adds the application's available numbers. If a number is marked **Connected to another company** (Подключён к другой компании), this company will need a different number.

If there is no suitable number, you can [choose and buy a number in 101](calls/choose-phone-number.md) or [buy it in the Exolve account](https://docs.exolve.ru/docs/ru/instructions/buying-number/). In Exolve, specify the same application. For an available number that was not connected automatically, 101 has a **Connect** button.

![The "Buy a number" window with number types, filters and prices](https://articles-api.101-app.com/api/media/files/95d7f5ac-62ba-474a-a473-81b6c653f97e/original)

If 101 connects several numbers at once, a number with outgoing calls is made primary first. To call from another one, select **Make primary** (Сделать основным) in the menu of a suitable number.

### 5. Set up call notifications

In the telephony settings in 101, copy the **Notification address** (Адрес уведомлений). 101 needs it to receive the status of a call made through an employee's phone.

In Exolve, open the same application → **Settings** (Настройки). In the **Event notifications** (Уведомления о событиях) block, enter the copied address, turn on notifications for calls and save the settings. [Detailed MTS Exolve instructions](https://docs.exolve.ru/docs/ru/instructions/events/).

101 checks the address using calls made through an employee's phone. If no notification arrives from Exolve, the lack of communication with the provider at this address can be checked five minutes after the call.

### 6. Test the connection

To return to the settings, click the handset icon **Calls** (Звонки) in the top bar, then the gear icon.

![The Calls panel and the gear icon in the top right corner](https://articles-api.101-app.com/api/media/files/192d93cf-fdd4-4574-85cb-891a8009a3ac/original)

**Outgoing call.** The company needs a connected number with outgoing calls. The employee needs the **Make outgoing calls** (Совершать исходящие) permission and a phone number in their profile. Arrange the test with a colleague. Outgoing calls are paid from the Exolve balance.

In a deal with your colleague's number, click **Call** (Позвонить). If only calling from the app is available, the call may start immediately. Such a call does not check the notification address.

To check the address, select **Call via my phone** (Позвонить через мой телефон). If only calling via phone is available, confirm it with the **Call** button. Exolve calls you first. Answer so that Exolve dials the other party. Check which number they saw and what status was recorded in the deal history.

**Incoming call.** Check whether **Receive incoming calls in 101** (Принимать входящие в 101) is turned on. If receiving did not turn on during the first connection, the key may still have been saved. Make sure the number supports incoming calls and the employee has permission to receive them. Call the company number from another phone and check who answers.

## On a phone

### 1. Get the key in MTS Exolve

In your Exolve account, open **Applications** (Приложения) and select the company's application. If you do not have one yet, [create an application by following the MTS Exolve instructions](https://docs.exolve.ru/docs/ru/instructions/creating-app/). Open **API keys** (API-ключи) and copy the key, which is the code 101 uses to connect to the application. Paste the key only into the telephony settings in 101.

### 2. Open telephony in 101

Select the relevant company in 101. At the bottom of the screen, tap **More** (Ещё) → **Products and solutions** (Продукты и решения). In the **Integrations** (Интеграции) group, find **Telephony** (Телефония) and tap **Connect** (Подключить).

![On a computer the Telephony card is shown, on a phone the Products and solutions item](https://articles-api.101-app.com/api/media/files/a280c1e9-7d26-47d4-a0f2-ffb3b5ab98e6/original)

If you see **Configure** (Настроить) instead of **Connect**, open the existing connection. You do not need to enter the same key again.

### 3. Connect the application

Tap **Enter API key** (Ввести API-ключ). Paste the Exolve application key you copied and tap **Connect**.

![The "Submit a request" and "Enter API key" buttons in the Telephony window](https://articles-api.101-app.com/api/media/files/65f59c58-0d6d-48a8-abe3-80607cf709fe/original)

After connecting, check the balance and the list of numbers. If the key is not accepted, make sure you copied it in full from the correct Exolve application.

### 4. Check the company number

On the first connection, 101 adds the application's available numbers. If a number is marked **Connected to another company** (Подключён к другой компании), this company will need a different number.

If there is no suitable number, you can [choose and buy a number in 101](calls/choose-phone-number.md) or [buy it in the Exolve account](https://docs.exolve.ru/docs/ru/instructions/buying-number/). In Exolve, specify the same application. For an available number that was not connected automatically, 101 has a **Connect** button.

![The "Buy a number" window with number types, filters and prices](https://articles-api.101-app.com/api/media/files/95d7f5ac-62ba-474a-a473-81b6c653f97e/original)

If 101 connects several numbers at once, a number with outgoing calls is made primary first. To call from another one, select **Make primary** (Сделать основным) in the menu of a suitable number.

### 5. Set up call notifications

In the telephony settings in 101, copy the **Notification address** (Адрес уведомлений). 101 needs it to receive the status of a call made through an employee's phone.

In Exolve, open the same application → **Settings** (Настройки). In the **Event notifications** (Уведомления о событиях) block, enter the copied address, turn on notifications for calls and save the settings. [Detailed MTS Exolve instructions](https://docs.exolve.ru/docs/ru/instructions/events/).

101 checks the address using calls made through an employee's phone. If no notification arrives from Exolve, the lack of communication with the provider at this address can be checked five minutes after the call.

### 6. Test the connection

To return to the settings, open **More** → **Calls** (Звонки) and tap the gear icon.

![The Calls panel and the gear icon in the top right corner](https://articles-api.101-app.com/api/media/files/192d93cf-fdd4-4574-85cb-891a8009a3ac/original)

**Outgoing call.** The company needs a connected number with outgoing calls. The employee needs the **Make outgoing calls** (Совершать исходящие) permission and a phone number in their profile. Arrange the test with a colleague. Outgoing calls are paid from the Exolve balance.

In a deal with your colleague's number, tap **Call** (Позвонить). If only calling from the app is available, the call may start immediately. Such a call does not check the notification address.

To check the address, select **Call via my phone** (Позвонить через мой телефон). If only calling via phone is available, confirm it with the **Call** button. Exolve calls you first. Answer so that Exolve dials the other party. Check which number they saw and what status was recorded in the deal history.

**Incoming call.** Check whether **Receive incoming calls in 101** (Принимать входящие в 101) is turned on. If receiving did not turn on during the first connection, the key may still have been saved. Make sure the number supports incoming calls and the employee has permission to receive them. Call the company number from another phone and check who answers.

## How much telephony costs

The number and calls are paid from the MTS Exolve balance at its rates. The 101 subscription does not include these amounts. The prices below include VAT for the Exolve "Basic" plan as of December 20, 2026. Before buying, check them against [the rates on the MTS Exolve website](https://exolve.ru/tariffs/) and your contract.

### Number

| Number type | One-time connection | Monthly maintenance |
| --- | --- | --- |
| Mobile | 600 ₽ | 155 ₽ |
| Landline (city) | 990 ₽ | 210 ₽ |
| 8-800 | 990 ₽ | 990 ₽ |

The table shows numbers without a category. Vanity numbers usually cost more; their prices are listed in the [number rates](https://exolve.ru/tariffs/api/phones/). Until February 28, 2027, a bronze mobile number costs the same as a regular one; this is an [MTS Exolve promotion](https://exolve.ru/news/akcziya-bronza-2027-na-mobilnye-nomera/).

Exolve charges the connection fee immediately and in full. For the first month of maintenance it charges only for the remaining days, and after that on the 1st of each month for the full month.

An 8-800 number only receives calls. To call clients, you need a mobile or landline number.

### Calls

| Call | Price per minute |
| --- | --- |
| Outgoing to a Russian mobile number | 1,76 ₽ |
| Outgoing to a Moscow or Saint Petersburg landline | 0,85 ₽ |
| Incoming, answered in 101 | 0,25 ₽ |
| Incoming, forwarded to an employee's mobile | 1,76 ₽ |
| Any incoming call to an 8-800 number | 3,05 ₽ additionally |

Prices for other cities and countries are in the [full Exolve list](https://exolve.ru/uploads/VOIP_Exolve_01_01_2026_ea93fe2f76.pdf). Outgoing call time is counted from the moment of answer. A partial minute is billed as a full one, and a conversation shorter than 3 seconds is not counted.

When you call from the 101 app, Exolve connects you directly with the client. If you select **Call via my phone**, Exolve dials you first and then the client. These are two outgoing connections, and Exolve may charge for each. Budget for both, and after the first call check the charge in the Exolve account.

**Example.** In a month, a manager had 100 full minutes of conversations with clients on mobile numbers from the app. The calls cost 176 ₽, mobile number maintenance is 155 ₽, for a total of 331 ₽ per month. The number connection fee of 600 ₽ is paid once. If the same 100 minutes are made through the manager's phone and both connections are billed, the calls will cost about 352 ₽.

### Contract and payment

- **Who the contract is with.** Calls from the 101 app require an Exolve contract with a legal entity or sole proprietor. Exolve does not allow individuals, or accounts in a trial period, to create a SIP ID, the account used for such calls. 101 creates one SIP ID per company, and Exolve serves up to three free of charge.
- **How to top up the balance.** Legal entities and sole proprietors can issue themselves an invoice in the account for any amount. Exolve accepts the first payment only from the bank account specified in the contract. Card payment becomes available on the 31st day after it. See the [Exolve help on topping up](https://exolve.ru/faq/sposoby-popolneniya-balansa/) for details.
- **Minimum payment.** Exolve may set a minimum monthly charge for calls; it is described in the [terms of communication services](https://exolve.ru/faq/conditions-for-provision/). The published "Basic" plan prices do not include its amount. Check your contract or ask Exolve whether it applies to you and from what date it is charged.
- **If the money runs out.** When the balance is not enough for number maintenance, Exolve restricts services, and after 30 days it disconnects the numbers and unlinks them from the account. The balance is shown in the telephony settings in 101.
- **How to stop paying for a number.** Cancel it in the Exolve account. If you only disconnect the number in 101, maintenance charges will continue.

### Are messengers included

No, this connection works only for calls. You cannot chat in Telegram, MAX and other messengers through it. If the service where you receive messages can send data to an address over HTTPS, you can [send requests from it to the 101 CRM via a webhook](../03-sales-and-crm/sources/webhook.md). Check the price of such a service with its provider.

## Who receives the calls

- [Configure telephony permissions](calls/telephony-permissions.md) if you need to allow someone to call, receive incoming calls, see the whole call log or manage telephony.
- [Check the team and working hours](calls/incoming-calls-and-working-hours.md) if someone is missing from the list or misses calls.
- [Set up incoming call routing](calls/incoming-call-routing.md) to distribute calls by time and check the flow before saving.

If the status of a call made through an employee's phone does not change in the deal history, compare the notification address in 101 with the address in the Exolve application. Check that call events specifically are turned on.

## Related guides

- Previous: [How to connect 1C](1c-accounting.md)
- Next: [How to connect and use amoCRM](amocrm.md)
- Chapter: [14. Integrations and API](README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../workflows/02-lead-to-deal.md)
- Workflow: [Automate with AI and integrations: assistant, MCP, ChatGPT, API, CRM and 1C](../workflows/09-ai-and-integrations.md)
- [All workflows, from lead to profit](../workflows/README.md) · [Interface index: buttons and sections](../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/connections/telephony). Updated 2026-12-20. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
