---
title: "Who Receives Incoming Calls in 101 and How Working Hours Count"
description: "Where the 101 telephony team comes from, who can be added to a call, and why an employee with incoming call permission may miss a call."
keywords: "101, construction ERP, renovation business software, Integrations and API, Telephony, Team and working hours"
section: "Integrations and API / Telephony"
source: https://101-app.com/help/app/connections/calls/01a27b3d-736e-7226-ad0d-da78d767bc5b
updated: 2026-12-15
lang: en
---

# Who Receives Incoming Calls in 101 and How Working Hours Count

[Contents](../../README.md) › [Integrations and API](../README.md) › Telephony

> Where the 101 telephony team comes from, who can be added to a call, and why an employee with incoming call permission may miss a call.

101 builds the team from people who are allowed to **Receive incoming calls** (Принимать входящие) in the selected company. The member list of a particular deal or pipeline is not used for this. By default, call reception is on for employees and partners. If permissions were changed manually, the chosen settings apply.

The incoming call permission makes it possible to answer. Who exactly gets a call is determined by the dialing order and people's availability. To see the team, you need [telephony connected](../telephony.md) and the **Configure telephony** (Настраивать телефонию) permission. The **Incoming call routing** (Маршрутизация входящих) row is visible only when **Receive incoming calls in 101** (Принимать входящие в 101) is turned on for the company. Before turning it on, agree on replacing the previous forwarding in Exolve.

## On a computer

### 1. Open the call map

In the top bar of 101, open **Calls** (Звонки) and click the gear. Next to **Incoming call routing**, click **Configure** (Настроить). The map appears on the left and the settings of the selected block on the right.

![Diagram from an incoming call to the deal owner and management](https://articles-api.101-app.com/api/media/files/4e47f96c-d192-480d-a747-4f68e8ae5702/original)

### 2. Check who is available

Select the top block **Incoming call** (Входящий звонок). On the right, find the **Who receives calls** (Кто принимает звонки) section. Look at the overall hours and the caption under each person's name.

![Who receives calls section with overall hours and the schedules of two members](https://articles-api.101-app.com/api/media/files/a3b4f350-0cd8-4869-9b03-3a9023ad0aca/original)

### 3. See why the lists differ

If a rule already has a **Selected people** (Выбранные люди) step, open it and click **Add member** (Добавить участника). See who has the **Does not receive incoming calls** (Не принимает входящие) note under their name.

![In the Add member list, two people are marked as not receiving incoming calls](https://articles-api.101-app.com/api/media/files/6f74748e-6679-4695-bb98-a4c6fa58372a/original)

In the example, Anna already receives calls, while Anastasia is so far only available for selection. If you select Anastasia, a warning appears.

![Anastasia Krylova now has the caption saying reception will be turned on after saving](https://articles-api.101-app.com/api/media/files/457e44e0-c069-4d13-b53d-7d484648d97b/original)

Saving such a map will turn on incoming call reception for Anastasia. If you did not plan to change access, remove Anastasia from the step before saving.

## On a phone

### 1. Open the call map

At the bottom of the screen, open **More** (Ещё) → **Calls**. Tap the gear, find **Incoming call routing**, and tap **Configure**. To go to the settings, tap a block on the map.

![Diagram from an incoming call to the deal owner and management](https://articles-api.101-app.com/api/media/files/4e47f96c-d192-480d-a747-4f68e8ae5702/original)

### 2. Check who is available

Tap the top block **Incoming call**. Below the answer wait time, find **Who receives calls**. Check the overall hours and the caption under each person's name. The arrow at the top left takes you back to the map.

![Who receives calls section with overall hours and the schedules of two members](https://articles-api.101-app.com/api/media/files/a3b4f350-0cd8-4869-9b03-3a9023ad0aca/original)

### 3. See why the lists differ

If a rule already has a **Selected people** step, open it and tap **Add member**. See who has the **Does not receive incoming calls** note under their name.

![In the Add member list, two people are marked as not receiving incoming calls](https://articles-api.101-app.com/api/media/files/6f74748e-6679-4695-bb98-a4c6fa58372a/original)

In the example, Anna already receives calls, while Anastasia is so far only available for selection. If you select Anastasia, a warning appears.

![Anastasia Krylova now has the caption saying reception will be turned on after saving](https://articles-api.101-app.com/api/media/files/457e44e0-c069-4d13-b53d-7d484648d97b/original)

Saving such a map will turn on incoming call reception for Anastasia. If you did not plan to change access, remove Anastasia from the step before saving.

## How 101 determines business hours

Each member has their own [schedule in their profile](../../08-tasks/working-hours.md). 101 takes into account the person's time zone and exceptions on specific dates. For the company, it is business hours as long as at least one member with call reception turned on is working according to their schedule.

For example, Anna works from 9:00 to 15:00, and Alexey from 13:00 to 19:00 in the same time zone. For the company, business hours last from 9:00 to 19:00. At 16:00, Alexey can receive a call. Anna's shift has already ended.

Until the map is saved for the first time, calls go without a schedule check. When a saved map is on, 101 skips those who have no working hours or whose shift has already ended. This applies to the manager too. 101 also skips a person who is busy on a call and a member who is on pause.

## If the person you need is missing

If the name is not even among the candidates, check that the person has [joined the company with their own account](../../02-team-and-access/contacts/add-contact.md). If they are in the list but do not receive calls, check their [telephony permissions](telephony-permissions.md) and working hours.

## Related guides

- Previous: [Telephony permissions](telephony-permissions.md)
- Next: [Incoming call routing](incoming-call-routing.md)
- Chapter: [14. Integrations and API](../README.md)
- Workflow: [Automate with AI and integrations: assistant, MCP, ChatGPT, API, CRM and 1C](../../workflows/09-ai-and-integrations.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/connections/calls/01a27b3d-736e-7226-ad0d-da78d767bc5b). Updated 2026-12-15. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
