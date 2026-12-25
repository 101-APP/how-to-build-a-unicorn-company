---
title: "How to Set Up Incoming Call Routing in 101"
description: "How to send business-hours calls to a chosen employee, set the answer wait time, and test the route without a real call before saving the map."
keywords: "101, construction ERP, renovation business software, Integrations and API, Telephony, Incoming call routing"
section: "Integrations and API / Telephony"
source: https://101-app.com/help/app/connections/calls/01a27b3f-5e93-7102-89d9-99a0fba6c86b
updated: 2026-12-15
lang: en
---

# How to Set Up Incoming Call Routing in 101

[Contents](../../README.md) › [Integrations and API](../README.md) › Telephony

> How to send business-hours calls to a chosen employee, set the answer wait time, and test the route without a real call before saving the map.

Let's set up a rule for the sales department. During business hours, calls from any number will go to a chosen employee. At other times, 101 will follow the regular order. Before saving, we will check who can answer.

Select a company with [telephony connected](../telephony.md). You need the **Configure telephony** (Настраивать телефонию) permission. The **Incoming call routing** (Маршрутизация входящих) row is visible only when **Receive incoming calls in 101** (Принимать входящие в 101) is turned on for the company. Before turning it on, agree on replacing the previous forwarding in Exolve.

First check the [team and working hours](incoming-calls-and-working-hours.md). When the map is on, an employee without a schedule will not receive a call, even if they are selected in a rule.

## On a computer

### 1. Understand the regular order

In the top bar of 101, open **Calls** (Звонки) and click the gear. Next to **Incoming call routing**, click **Configure** (Настроить). The map appears on the left and the settings of the selected block on the right.

![Diagram from an incoming call to the deal owner and management](https://articles-api.101-app.com/api/media/files/4e47f96c-d192-480d-a747-4f68e8ae5702/original)

Initially, 101 looks for the owner of the caller's latest deal, then turns to the company manager and creator. If the map has already been changed, go by the blocks in your **Regular order** (Обычный порядок) branch.

### 2. Set the wait time

Click **Incoming call** (Входящий звонок). On the right, in the **How long to wait for an answer** (Сколько ждать ответа) section, check the intervals for the app and the mobile phone. This is the wait time at each step. 101 immediately skips anyone who is already on a call.

![Who receives calls section with overall hours and the schedules of two members](https://articles-api.101-app.com/api/media/files/a3b4f350-0cd8-4869-9b03-3a9023ad0aca/original)

In the example, 20 seconds is chosen for the app and 25 for the mobile phone. Keep the values that suit you.

### 3. Add a rule for business hours

Click **+** right below the **Incoming call** block. Here you can split calls by time or by whether the company knows the caller. For our example, in the **Ready-made scenarios** (Готовые сценарии) section, select **All selected at once** (Всем выбранным сразу).

![Menu for adding a condition and ready-made scenarios for an incoming call](https://articles-api.101-app.com/api/media/files/9efea1ac-5026-42a4-92d7-c8d9473b01c4/original)

If the scenario is not in the menu, check whether there is already a branch with the **During business hours** (В рабочее время) condition for any number. The same condition cannot be added twice. If there is such a branch, first check whom it sends calls to.

Open the **Selected people** (Выбранные люди) block in the new branch. For the example, we will choose one recipient.

![Settings of the Selected people step and the Add member button](https://articles-api.101-app.com/api/media/files/0059bf67-064e-4749-92ec-a9c1a757deaf/original)

### 4. Specify whom to call

In the **Whom to call** (Кому звонить) section, click **Add member** (Добавить участника). Select the person responsible for incoming calls during business hours.

![In the Add member list, two people are marked as not receiving incoming calls](https://articles-api.101-app.com/api/media/files/6f74748e-6679-4695-bb98-a4c6fa58372a/original)

If you selected a person marked **Does not receive incoming calls** (Не принимает входящие), check the caption under their name. Saving the map may change their [telephony permissions](telephony-permissions.md).

![Anastasia Krylova now has the caption saying reception will be turned on after saving](https://articles-api.101-app.com/api/media/files/457e44e0-c069-4d13-b53d-7d484648d97b/original)

Check what is set in the **If no answer** (Если не ответит) field. In this example, the call stays missed.

### 5. Check the condition

Click the **During business hours** block above the selected employee. Check two fields on the right. For **Call time** (Время звонка), select **During business hours**; for **Who is calling** (Кто звонит), select **Any number** (Любой номер).

![Call time and Who is calling fields for the During business hours condition](https://articles-api.101-app.com/api/media/files/8b511222-ec91-46d8-8e8a-0d36310c2ca9/original)

101 applies the first matching enabled rule. If none matches, the call follows the regular order. Even in this branch, 101 takes the recipients' working hours into account.

### 6. Test the call before saving

Click **Test call** (Проверить звонок). Select **Now** (Сейчас) or **Another time** (В другое время). In the **Who is calling** field you can enter a customer's number. Leave the field empty to test a call from an unknown number. Click **Check** (Проверить).

![A test call from an unknown number showed that there is no one to answer](https://articles-api.101-app.com/api/media/files/d76f8164-0433-4820-b5f3-fb03275b2566/original)

In the screenshot it is outside business hours, and the recipient has no schedule. The map shows that there is currently no one to answer. Check the working hours and repeat the test for a time within a shift. Then test a time after the shift ends.

The test does not call anyone, does not save changes, and does not determine who is already on a call.

### 7. Save the working version

Close the test window. If during business hours the call goes to the right employee and the off-shift result suits you, click **Save** (Сохранить) at the bottom of the map.

If you close a changed map with the cross, 101 asks what to do with the changes.

![Save map changes prompt with two answer options](https://articles-api.101-app.com/api/media/files/dd6c09a4-4a8a-4f2e-ad2c-acea519ce4b0/original)

Choose **Save** to apply the rule, or **Don't save** (Не сохранять) to keep the previous scheme.

## On a phone

### 1. Understand the regular order

At the bottom of the screen, open **More** (Ещё) → **Calls** (Звонки). Tap the gear, find **Incoming call routing** (Маршрутизация входящих), and tap **Configure** (Настроить). To go to the settings, tap a block on the map.

![Diagram from an incoming call to the deal owner and management](https://articles-api.101-app.com/api/media/files/4e47f96c-d192-480d-a747-4f68e8ae5702/original)

Initially, 101 looks for the owner of the caller's latest deal, then turns to the company manager and creator. If the map has already been changed, go by the blocks in your **Regular order** (Обычный порядок) branch.

### 2. Set the wait time

Tap **Incoming call** (Входящий звонок). In the **How long to wait for an answer** (Сколько ждать ответа) section, check the intervals for the app and the mobile phone. This is the wait time at each step. 101 immediately skips anyone who is already on a call.

![Who receives calls section with overall hours and the schedules of two members](https://articles-api.101-app.com/api/media/files/a3b4f350-0cd8-4869-9b03-3a9023ad0aca/original)

In the example, 20 seconds is chosen for the app and 25 for the mobile phone. Keep the values that suit you. Tap the arrow at the top left to return to the map.

### 3. Add a rule for business hours

Tap **+** right below the **Incoming call** block. Here you can split calls by time or by whether the company knows the caller. For our example, in the **Ready-made scenarios** (Готовые сценарии) section, select **All selected at once** (Всем выбранным сразу).

![Menu for adding a condition and ready-made scenarios for an incoming call](https://articles-api.101-app.com/api/media/files/9efea1ac-5026-42a4-92d7-c8d9473b01c4/original)

If the scenario is not in the menu, check whether there is already a branch with the **During business hours** (В рабочее время) condition for any number. The same condition cannot be added twice. If there is such a branch, first check whom it sends calls to.

Open the **Selected people** (Выбранные люди) block in the new branch. For the example, we will choose one recipient.

![Settings of the Selected people step and the Add member button](https://articles-api.101-app.com/api/media/files/0059bf67-064e-4749-92ec-a9c1a757deaf/original)

### 4. Specify whom to call

In the **Whom to call** (Кому звонить) section, tap **Add member** (Добавить участника). Select the person responsible for incoming calls during business hours.

![In the Add member list, two people are marked as not receiving incoming calls](https://articles-api.101-app.com/api/media/files/6f74748e-6679-4695-bb98-a4c6fa58372a/original)

If you selected a person marked **Does not receive incoming calls** (Не принимает входящие), check the caption under their name. Saving the map may change their [telephony permissions](telephony-permissions.md).

![Anastasia Krylova now has the caption saying reception will be turned on after saving](https://articles-api.101-app.com/api/media/files/457e44e0-c069-4d13-b53d-7d484648d97b/original)

Check what is set in the **If no answer** (Если не ответит) field. In this example, the call stays missed.

### 5. Check the condition

Use the arrow to return to the map and tap the **During business hours** block above the employee's name. In the window that opens, check two fields. For **Call time** (Время звонка), select **During business hours**; for **Who is calling** (Кто звонит), select **Any number** (Любой номер).

![Call time and Who is calling fields for the During business hours condition](https://articles-api.101-app.com/api/media/files/8b511222-ec91-46d8-8e8a-0d36310c2ca9/original)

101 applies the first matching enabled rule. If none matches, the call follows the regular order. Even in this branch, 101 takes the recipients' working hours into account. Tap the arrow to return to the diagram.

### 6. Test the call before saving

Tap **Test call** (Проверить звонок). Select **Now** (Сейчас) or **Another time** (В другое время). In the **Who is calling** field you can enter a customer's number. Leave the field empty to test a call from an unknown number. Tap **Check** (Проверить).

![A test call from an unknown number showed that there is no one to answer](https://articles-api.101-app.com/api/media/files/d76f8164-0433-4820-b5f3-fb03275b2566/original)

In the screenshot it is outside business hours, and the recipient has no schedule. The map shows that there is currently no one to answer. Check the working hours and repeat the test for a time within a shift. Then test a time after the shift ends.

The test does not call anyone, does not save changes, and does not determine who is already on a call.

### 7. Save the working version

Close the test window. If during business hours the call goes to the right employee and the off-shift result suits you, tap **Save** (Сохранить) at the bottom of the map.

If you close a changed map with the cross, 101 asks what to do with the changes.

![Save map changes prompt with two answer options](https://articles-api.101-app.com/api/media/files/dd6c09a4-4a8a-4f2e-ad2c-acea519ce4b0/original)

Choose **Save** to apply the rule, or **Don't save** (Не сохранять) to keep the previous scheme.

## How to make sure calls get through

After saving, call a connected company number from another phone during business hours. Ask the chosen employee to answer. If the call did not arrive, check the permission for incoming calls, the schedule, a pause in receiving, and which rule applied to that number.

## Related guides

- Previous: [Team and working hours](incoming-calls-and-working-hours.md)
- Chapter: [14. Integrations and API](../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../workflows/02-lead-to-deal.md)
- Workflow: [Automate with AI and integrations: assistant, MCP, ChatGPT, API, CRM and 1C](../../workflows/09-ai-and-integrations.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/connections/calls/01a27b3f-5e93-7102-89d9-99a0fba6c86b). Updated 2026-12-15. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
