---
title: "How to create a website form and receive leads in the 101 CRM"
description: "How to create a website form in the 101 CRM, set up fields, step conditions and time booking, embed it, and check the lead in your pipeline."
keywords: "101, construction ERP, renovation business software, Sales and CRM, Lead sources, Website forms"
section: "Sales and CRM / Lead sources"
source: https://101-app.com/help/app/sales/sources/01a217a4-1a4a-7229-b722-223379f4c660
updated: 2026-12-01
lang: en
---

# How to create a website form and receive leads in the 101 CRM

[Contents](../../README.md) › [Sales and CRM](../README.md) › Lead sources

> How to create a website form in the 101 CRM, set up fields, step conditions and time booking, embed it, and check the lead in your pipeline.

A website form collects a visitor's contact details and answers and passes them into a deal in the pipeline you choose. You can embed it on a page of your website. Each form has its own source in the pipeline, so the manager can see where a lead came from.

## Which form to build

| Goal | What to show the visitor | What the manager gets |
| --- | --- | --- |
| Request a callback | Name, phone and a "Call me back" button | A contact to call and an indication of which form the lead came from |
| Estimate renovation costs | Type of work, area, comment and contact details across several steps | Site details and contacts in a single deal |
| Learn a convenient time for a consultation | Contact details and a "When should we contact you?" field | The customer's preferred time, which the manager can confirm |
| Book a customer for a meeting or appointment | A calendar with the hosts' free time | A deal in the pipeline and a meeting for the host at the selected time |

Before you start, choose the pipeline in which your managers process requests. To set up a form, you need permission to edit that pipeline. Have the address of your website's privacy policy ready, along with a list of the fields you need for your first reply to a customer. To publish the form, you need access to a website editor that lets you insert HTML (web page markup).

## On a computer

## 1. Create a "Website form" source

On a computer, open **Pipelines** (Воронки). On the pipeline you need, click **Pipeline actions** (Действия воронки) and select **Edit** (Редактировать). In the settings, open **Sources** (Источники) and click **Add source** (Добавить источник). The button may appear as **+ Source** (+ Источник).

In the **New source** (Новый источник) window, check that **Website form** (Форма на сайт) is selected in the **Source type** (Тип источника) field. Enter a name, for example "Renovation estimate request", and click **Create** (Создать). The form builder opens. To return to the form later, open its card in this pipeline's list of sources.

![Window for creating a source of the Website form type](https://articles-api.101-app.com/api/media/files/bc7ecaa2-3a3f-47cc-a2f9-f580b72ae89f/original)

## 2. Build a short callback form

1. In **Builder** (Конструктор) mode, open the first step. A new form already has a heading, a name field and a phone field. Required fields of the selected pipeline may also appear.
2. Replace the heading with "Request a callback". Keep the name and phone fields. To get an address for replying to the customer, add an **Email** (Почта) field using the **Add** (Добавить) button at the right spot in the form. Check which fields are required using **Drag block or open actions** (Перетащить блок или открыть действия) on the corresponding block.
3. Use **Add a link to the privacy policy** (Добавить ссылку на политику конфиденциальности) to enter the working address of your website's policy. Check that the correct link is available to the visitor next to the consent.
4. Enter the text of the submit button, for example "Call me back". Go to **Result** (Итог) and write how you will respond. For example, "We have received your request. A manager will contact you during business hours."
5. Click **Preview** (Проверка), go through the form and make sure you can reach the result screen. This is a test run inside the builder. Deal creation is checked separately, by submitting from the website after you publish the form.

![New form with name and phone fields](https://articles-api.101-app.com/api/media/files/579d2464-27c0-4e3f-b322-1d56762b8e8b/original)

In a single-step form, the customer has one screen to fill in. **Result** opens after submission and serves as the confirmation. You can set the source name and the heading inside the form separately: the first helps you recognize the form in the CRM, and the second tells the visitor what they are filling in.

## 3. Build a multi-step renovation estimate form

Group questions by topic so that the visitor sees a short set of fields at a time. For example, first find out the type of work and collect contact details, then ask about the site and leave room for a comment before submission.

| Screen | What to add | Sample button text |
| --- | --- | --- |
| 1. What needs to be done | Name, phone and a "Type of work" field with the values "Renovation" and "Furnishing supply" | Next |
| 2. Tell us about the site | A numeric field "Site area, m²" | Next |
| 3. Additional requests | An optional "Comment" and a consent next to the submit button | Get an estimate |
| Result | "Thank you, we have received your request. We will clarify the details and contact you" | A button linking to your services page, if needed |

1. Click **Add step** (Добавить шаг) next to the step diagram. The new step appears before **Result**. Add as many input screens as the example requires.
2. In each step, click **Add** and place a heading and fields. The fields in the menu come from the current pipeline. For a new question, click **New deal field** (Новое поле сделки). In this example, "Type of work" is a "List" field with the options "Renovation" and "Furnishing supply", and "Site area, m²" is a "Number" field. Each field can be added to a form only once.
3. Keep the name and phone on the first step, which every visitor goes through. Check which fields are required: for example, "Site area" is needed for the estimate, while the comment can hold optional details.
4. Set the button texts. On the default route, the visitor goes through the steps in order. The button on the last input screen sends the answers, and then **Result** opens.

### How to skip a question that only some visitors need

Under the first step, find **Step conditions** (Условия перехода) and click **Add condition** (Добавить условие). Fill in four fields: **If field** (Если в поле) — "Type of work", **Condition** (Условие) — "equals", **Value** (Значение) — "Furnishing supply", **Go to** (Перейти на) — "Step 3". If the visitor selects "Renovation" or gives no answer, the form goes to the second step to ask for the site area. Make "Type of work" required if you want the visitor to always choose an option.

![Rule that jumps straight to the third step](https://articles-api.101-app.com/api/media/files/c5b0da4d-0e81-4e51-b2f9-deaf7e3dc154/original)

- Conditions are checked from top to bottom. The first matching one is applied. When none match, the form moves to the next step as usual.
- A condition can use answers from the current step and from steps already completed. The target is chosen from the steps further along in the form.
- A required field on a skipped step does not block submission. For example, a customer asking about furnishing supply can leave contact details and a comment without the site area.

In **Preview** mode, go through both routes to the result screen. On the "Renovation" route, leave the required area empty and make sure the form does not move on. On the "Furnishing supply" route, check that the comment and consent screen opens right after the first step.

![Sample contact details on the first step in Preview mode](https://articles-api.101-app.com/api/media/files/b84cd214-e8ef-4e8a-a76b-ecd756ded5a9/original)

![Comment and consent on the third step](https://articles-api.101-app.com/api/media/files/3808f01f-c63d-4168-8820-08f59b3a0f5a/original)

## 4. Set up time booking

A booking block lets the visitor pick the day and time themselves. There are two options: **Calendar booking** (Запись в календарь) closes the selected time to other bookings, and **Video meeting booking** (Запись на видеовстречу) also gives the visitor a link to the meeting. Submitting the form creates a deal in the pipeline and a meeting for the host. You can add one booking block per form.

1. Add a step before **Result** or select an existing input step, then click **Add → Calendar booking** or **Video meeting booking**.
2. Open the block's menu and select **Booking settings** (Настройки записи). Changes apply immediately; the check mark in the window header closes it.
3. Keep either a required phone or a required email in the form.

### What you choose

- **Host** (Кто проводит) — the pipeline members who can be booked: "All members" (Все участники) or specific people. Only a person with working hours set up in their profile can be booked: the form takes free time from their working hours and schedule.
- **Who to book** (К кому записаться) — this setting appears when there are several hosts. "Automatically" (Автоматически): the visitor picks only the time, and the meeting goes to the first host who is free then. "Visitor chooses" (Выбирает посетитель): the visitor first picks a person, then a free time in that person's calendar.
- **Booking duration** (Длительность записи), or **Video meeting duration** (Длительность видеовстречи) for a video meeting — 15, 30, 60, 90 minutes or a custom number. The form is saved with a duration from 5 to 480 minutes.

### What the form picks automatically

The second group of settings is called **Tuned for the most bookings** (Подобрано под максимум записей). The form tunes these settings to the duration by itself. Every option fits the same number of meetings into a day, so there is no need to change them to get more bookings.

- **Start times every** (Время начала каждые) — the interval between start times: with a 30-minute interval these are 10:00, 10:30, 11:00. The form offers only intervals that divide the duration evenly, so meetings run back to back. For a 90-minute booking the options are 10, 15 and 30 minutes. If only one interval fits, the setting is not shown in the window.
- **Preparation time** (Время на подготовку) — how many minutes before the start booking for that time closes. With 15 minutes, a visitor can book no later than 15 minutes before the start. "Right away" (Сразу) opens the nearest time. A custom number can be from 5 to 180 minutes. The setting closes only the nearest time: everything that starts later stays open.

![Booking settings window: host, 90-minute duration, number of bookings per day and the settings the form picks automatically](https://articles-api.101-app.com/api/media/files/985ae054-fb9a-40a2-922d-420f77f195d2/original)

At present, the interval, the preparation time and the fitting of times for the most bookings work only in the builder, including **Preview** mode. They do not yet apply on the website. The hosts, the booking method and the duration are saved with the form. The selected interval and preparation time are not saved: after the page reloads, they return to the automatically picked values. On the website, the visitor sees free times every 30 minutes from the start of the host's working hours, or at intervals equal to the duration if the booking is shorter than 30 minutes.

### Which times the builder shows

The builder shows the times at which the most meetings fit into a day. There is one rule: a time is offered if, after booking it, the free gap still holds as many meetings as it held before. A free gap runs from the start of working hours or the end of the previous meeting to the next meeting or the end of working hours. Today, the gap starts no earlier than the current time plus the preparation time.

In the builder, the working day is a placeholder, from 9:00 to 18:00, and the hosts' meetings are placeholders too. The form takes real working hours and schedules into account only on the website.

Example: a 90-minute booking, working hours from 9:00 to 18:00, start times every 30 minutes.

| Host's day | Times offered |
| --- | --- |
| No bookings | 9:00, 10:30, 12:00, 13:30, 15:00, 16:30 |
| A meeting from 9:00 to 10:00 | 10:00, 10:30, 11:30, 12:00, 13:00, 13:30, 14:30, 15:00, 16:00, 16:30 |

On a day without bookings there are six time options, not sixteen: a booking at 9:30 would leave half an hour before it in which no meeting fits, and the day would hold five meetings instead of six.

![Booking calendar in the builder: on a day without bookings, times from 09:00 are offered along with an Other time button](https://articles-api.101-app.com/api/media/files/fed455bc-9d03-4675-b77b-e6097e7705af/original)

The rest of the free time is opened by the **Other time** (Другое время) button next to the list. It is there while the host has no bookings that day: a booking at such a time reduces the number of meetings in the day by one. With several hosts and the "Automatically" option, a time is offered if it suits at least one of them.

### Where the number of bookings per day comes from

Under the duration, the window shows how many bookings fit into a day, with the calculation: working time divided by duration.

- "Up to 6 bookings per day" and "With a 9 h working day: 540 min ÷ 90 min = 6".
- If the working time is not divisible by the duration, the calculation shows the remainder: "540 min ÷ 100 min = 5, 40 min left over". No meeting can use those minutes; a 90-minute booking on the same day gives six meetings.
- With several hosts, the number is shown per host and for all of them: "Up to 6 bookings per day per host, up to 18 in total".

The window calculates for a 9-hour working day, from 9:00 to 18:00. How many bookings you actually get depends on the hosts' working hours and schedules.

### What changes when you change a setting

At present, "Start times every" and "Preparation time" change times only in the builder. On the website, the hosts, the booking method and the duration apply.

| Setting | What changes | Number of bookings per day |
| --- | --- | --- |
| Duration | How many meetings fit into the working hours. Interval and preparation options are picked again | Changes: working time ÷ duration |
| Start times every | Only the times at which meetings can start | Does not change |
| Preparation time | What the nearest time open for booking is | Does not change. There may be less free time in the next few hours |
| Host | Whose calendars take part in booking | In total: the number per host multiplied by the number of hosts |
| Who to book | Whether the visitor chooses the person | Does not change |

You can ask about your settings right from the window: the **?** button in the header opens a chat with 101 AI and sends a question with the current values.

### Test the booking

Open **Preview**. On the calendar step, choose a day and an available time. Click **Next** (Далее) if there is another step after the calendar. The time shown in preview illustrates the scenario and does not reserve the member's time.

In "Preview" mode, a calendar form may show the sample result "You're booked" (Вы записаны) even if the test route skipped the calendar itself. In every case, this is a demonstration screen.

![Sample You're booked confirmation in Preview mode](https://articles-api.101-app.com/api/media/files/09c88bb2-954d-4506-b8f4-66ac88f9ebc3/original)

After publishing the form, send one test booking from the website: a deal should appear in the pipeline, and a meeting at the selected time should appear for the host.

If you don't need a calendar, add a text deal field "When should we contact you?": the visitor writes a convenient time, and the manager confirms it after the request arrives.

## 5. Publish the form and check that a deal is created

1. In the builder, click **Save and copy code** (Сохранить и скопировать код). For a saved form, you can get the code again with **Copy website code** (Скопировать код для сайта). If the builder shows a warning, open the marked step and fix the problem before saving. When you change the same form, save your edits in the builder: the code already embedded loads the latest saved version.
2. Paste the entire code into an **HTML** block (markup embed) in your website editor and publish the page. If the website editor removed the script (the part of the code that loads the form), contact whoever manages the website: the script is required to display the form.
3. Open the published page on a computer and a phone in a private browser window. Go through every route you set up. Check the required fields, the policy link and the message shown after submission.
4. Send one test request with contact details meant for testing. Open the target pipeline and find the new deal on the first stage. Check the source, phone or email, field answers and the deal owner according to the pipeline's current conditions. Check the deal card before you send visitors to the page.

![Copy website code button on a saved form](https://articles-api.101-app.com/api/media/files/4c0f52a5-c8b5-42f8-90b8-a0e572a0d31d/original)

## If something doesn't work

| What you see | What to check |
| --- | --- |
| The builder does not save the form | Go to the marked step. Check the required contact method, the policy address, the pipeline fields and the parameters of the blocks you added. |
| An unexpected step opens after choosing an answer | Check the answer value, the target step and the order of conditions. The first matching condition determines the route. |
| The form is in the website editor but missing from the open page | Make sure the page is published, the code was copied in full, the editor kept the script, and the source is active in the pipeline. |
| The calendar is in the builder but not on the website | Check that the hosts have working hours set up in their profiles and are still pipeline members. If there is no one to book, the booking block is not shown on the website, and the form works as an ordinary request form. |
| The test deal can't be found | Check that the **Result** screen opened after submitting from the website, and that you are searching in the form's pipeline. Clear the filters and check the deal owner assignment settings. |

See also [how to open pipeline settings](../settings/pipeline-settings.md), [how to add a deal field](../settings/deal-fields.md) and [how deal distribution is set up](../settings/distribution.md).

## On a phone

## 1. Create a "Website form" source

On a phone, open **More → Pipelines** (Ещё → Воронки). Tap **Pipeline actions → Edit**. Open the **Sources** section if it is not already selected, and tap **Add source**.

Some of the screenshots on this tab were taken on a computer.

In the **New source** window, check that **Website form** is selected in the **Source type** field. Enter a name, for example "Renovation estimate request", and tap **Create**. The form builder opens. To return to the form later, open its card in this pipeline's list of sources.

![Window for creating a source of the Website form type](https://articles-api.101-app.com/api/media/files/bc7ecaa2-3a3f-47cc-a2f9-f580b72ae89f/original)

## 2. Build a short callback form

1. In **Builder** mode, open the first step. A new form already has a heading, a name field and a phone field. Required fields of the selected pipeline may also appear.
2. Replace the heading with "Request a callback". Keep the name and phone fields. To get an address for replying to the customer, add an **Email** field using the **Add** button at the right spot in the form. Check which fields are required using **Drag block or open actions** on the corresponding block.
3. Use **Add a link to the privacy policy** to enter the working address of your website's policy. Check that the correct link is available to the visitor next to the consent.
4. Enter the text of the submit button, for example "Call me back". Go to **Result** and write how you will respond. For example, "We have received your request. A manager will contact you during business hours."
5. Tap **Preview**, go through the form and make sure you can reach the result screen. This is a test run inside the builder. Deal creation is checked separately, by submitting from the website after you publish the form.

![New form with name and phone fields](https://articles-api.101-app.com/api/media/files/579d2464-27c0-4e3f-b322-1d56762b8e8b/original)

In a single-step form, the customer has one screen to fill in. **Result** opens after submission and serves as the confirmation. You can set the source name and the heading inside the form separately: the first helps you recognize the form in the CRM, and the second tells the visitor what they are filling in.

## 3. Build a multi-step renovation estimate form

Group questions by topic so that the visitor sees a short set of fields at a time. For example, first find out the type of work and collect contact details, then ask about the site and leave room for a comment before submission.

| Screen | What to add | Sample button text |
| --- | --- | --- |
| 1. What needs to be done | Name, phone and a "Type of work" field with the values "Renovation" and "Furnishing supply" | Next |
| 2. Tell us about the site | A numeric field "Site area, m²" | Next |
| 3. Additional requests | An optional "Comment" and a consent next to the submit button | Get an estimate |
| Result | "Thank you, we have received your request. We will clarify the details and contact you" | A button linking to your services page, if needed |

1. Tap **Add step** next to the step diagram. The new step appears before **Result**. Add as many input screens as the example requires.
2. In each step, tap **Add** and place a heading and fields. The fields in the menu come from the current pipeline. For a new question, tap **New deal field**. In this example, "Type of work" is a "List" field with the options "Renovation" and "Furnishing supply", and "Site area, m²" is a "Number" field. Each field can be added to a form only once.
3. Keep the name and phone on the first step, which every visitor goes through. Check which fields are required: for example, "Site area" is needed for the estimate, while the comment can hold optional details.
4. Set the button texts. On the default route, the visitor goes through the steps in order. The button on the last input screen sends the answers, and then **Result** opens.

### How to skip a question that only some visitors need

Under the first step, find **Step conditions** and tap **Add condition**. Fill in four fields: **If field** — "Type of work", **Condition** — "equals", **Value** — "Furnishing supply", **Go to** — "Step 3". If the visitor selects "Renovation" or gives no answer, the form goes to the second step to ask for the site area. Make "Type of work" required if you want the visitor to always choose an option.

![Rule that jumps straight to the third step](https://articles-api.101-app.com/api/media/files/c5b0da4d-0e81-4e51-b2f9-deaf7e3dc154/original)

- Conditions are checked from top to bottom. The first matching one is applied. When none match, the form moves to the next step as usual.
- A condition can use answers from the current step and from steps already completed. The target is chosen from the steps further along in the form.
- A required field on a skipped step does not block submission. For example, a customer asking about furnishing supply can leave contact details and a comment without the site area.

In **Preview** mode, go through both routes to the result screen. On the "Renovation" route, leave the required area empty and make sure the form does not move on. On the "Furnishing supply" route, check that the comment and consent screen opens right after the first step.

![Sample contact details on the first step in Preview mode](https://articles-api.101-app.com/api/media/files/b84cd214-e8ef-4e8a-a76b-ecd756ded5a9/original)

![Comment and consent on the third step](https://articles-api.101-app.com/api/media/files/3808f01f-c63d-4168-8820-08f59b3a0f5a/original)

## 4. Set up time booking

A booking block lets the visitor pick the day and time themselves. There are two options: **Calendar booking** closes the selected time to other bookings, and **Video meeting booking** also gives the visitor a link to the meeting. Submitting the form creates a deal in the pipeline and a meeting for the host. You can add one booking block per form.

1. Add a step before **Result** or select an existing input step, then tap **Add → Calendar booking** or **Video meeting booking**.
2. Open the block's menu and select **Booking settings**. Changes apply immediately; the check mark in the window header closes it.
3. Keep either a required phone or a required email in the form.

### What you choose

- **Host** — the pipeline members who can be booked: "All members" or specific people. Only a person with working hours set up in their profile can be booked: the form takes free time from their working hours and schedule.
- **Who to book** — this setting appears when there are several hosts. "Automatically": the visitor picks only the time, and the meeting goes to the first host who is free then. "Visitor chooses": the visitor first picks a person, then a free time in that person's calendar.
- **Booking duration**, or **Video meeting duration** for a video meeting — 15, 30, 60, 90 minutes or a custom number. The form is saved with a duration from 5 to 480 minutes.

### What the form picks automatically

The second group of settings is called **Tuned for the most bookings**. The form tunes these settings to the duration by itself. Every option fits the same number of meetings into a day, so there is no need to change them to get more bookings.

- **Start times every** — the interval between start times: with a 30-minute interval these are 10:00, 10:30, 11:00. The form offers only intervals that divide the duration evenly, so meetings run back to back. For a 90-minute booking the options are 10, 15 and 30 minutes. If only one interval fits, the setting is not shown in the window.
- **Preparation time** — how many minutes before the start booking for that time closes. With 15 minutes, a visitor can book no later than 15 minutes before the start. "Right away" opens the nearest time. A custom number can be from 5 to 180 minutes. The setting closes only the nearest time: everything that starts later stays open.

![Booking settings window: host, 90-minute duration, number of bookings per day and the settings the form picks automatically](https://articles-api.101-app.com/api/media/files/985ae054-fb9a-40a2-922d-420f77f195d2/original)

At present, the interval, the preparation time and the fitting of times for the most bookings work only in the builder, including **Preview** mode. They do not yet apply on the website. The hosts, the booking method and the duration are saved with the form. The selected interval and preparation time are not saved: after the page reloads, they return to the automatically picked values. On the website, the visitor sees free times every 30 minutes from the start of the host's working hours, or at intervals equal to the duration if the booking is shorter than 30 minutes.

### Which times the builder shows

The builder shows the times at which the most meetings fit into a day. There is one rule: a time is offered if, after booking it, the free gap still holds as many meetings as it held before. A free gap runs from the start of working hours or the end of the previous meeting to the next meeting or the end of working hours. Today, the gap starts no earlier than the current time plus the preparation time.

In the builder, the working day is a placeholder, from 9:00 to 18:00, and the hosts' meetings are placeholders too. The form takes real working hours and schedules into account only on the website.

Example: a 90-minute booking, working hours from 9:00 to 18:00, start times every 30 minutes.

| Host's day | Times offered |
| --- | --- |
| No bookings | 9:00, 10:30, 12:00, 13:30, 15:00, 16:30 |
| A meeting from 9:00 to 10:00 | 10:00, 10:30, 11:30, 12:00, 13:00, 13:30, 14:30, 15:00, 16:00, 16:30 |

On a day without bookings there are six time options, not sixteen: a booking at 9:30 would leave half an hour before it in which no meeting fits, and the day would hold five meetings instead of six.

![Booking calendar in the builder: on a day without bookings, times from 09:00 are offered along with an Other time button](https://articles-api.101-app.com/api/media/files/fed455bc-9d03-4675-b77b-e6097e7705af/original)

The rest of the free time is opened by the **Other time** button next to the list. It is there while the host has no bookings that day: a booking at such a time reduces the number of meetings in the day by one. With several hosts and the "Automatically" option, a time is offered if it suits at least one of them.

### Where the number of bookings per day comes from

Under the duration, the window shows how many bookings fit into a day, with the calculation: working time divided by duration.

- "Up to 6 bookings per day" and "With a 9 h working day: 540 min ÷ 90 min = 6".
- If the working time is not divisible by the duration, the calculation shows the remainder: "540 min ÷ 100 min = 5, 40 min left over". No meeting can use those minutes; a 90-minute booking on the same day gives six meetings.
- With several hosts, the number is shown per host and for all of them: "Up to 6 bookings per day per host, up to 18 in total".

The window calculates for a 9-hour working day, from 9:00 to 18:00. How many bookings you actually get depends on the hosts' working hours and schedules.

### What changes when you change a setting

At present, "Start times every" and "Preparation time" change times only in the builder. On the website, the hosts, the booking method and the duration apply.

| Setting | What changes | Number of bookings per day |
| --- | --- | --- |
| Duration | How many meetings fit into the working hours. Interval and preparation options are picked again | Changes: working time ÷ duration |
| Start times every | Only the times at which meetings can start | Does not change |
| Preparation time | What the nearest time open for booking is | Does not change. There may be less free time in the next few hours |
| Host | Whose calendars take part in booking | In total: the number per host multiplied by the number of hosts |
| Who to book | Whether the visitor chooses the person | Does not change |

You can ask about your settings right from the window: the **?** button in the header opens a chat with 101 AI and sends a question with the current values.

### Test the booking

Open **Preview**. On the calendar step, choose a day and an available time. Tap **Next** if there is another step after the calendar. The time shown in preview illustrates the scenario and does not reserve the member's time.

In "Preview" mode, a calendar form may show the sample result "You're booked" even if the test route skipped the calendar itself. In every case, this is a demonstration screen.

![Sample You're booked confirmation in Preview mode](https://articles-api.101-app.com/api/media/files/09c88bb2-954d-4506-b8f4-66ac88f9ebc3/original)

After publishing the form, send one test booking from the website: a deal should appear in the pipeline, and a meeting at the selected time should appear for the host.

If you don't need a calendar, add a text deal field "When should we contact you?": the visitor writes a convenient time, and the manager confirms it after the request arrives.

## 5. Publish the form and check that a deal is created

1. In the builder, tap **Save and copy code**. For a saved form, you can get the code again with **Copy website code**. If the builder shows a warning, open the marked step and fix the problem before saving. When you change the same form, save your edits in the builder: the code already embedded loads the latest saved version.
2. Paste the entire code into an **HTML** block (markup embed) in your website editor and publish the page. If the website editor removed the script (the part of the code that loads the form), contact whoever manages the website: the script is required to display the form.
3. Open the published page on a computer and a phone in a private browser window. Go through every route you set up. Check the required fields, the policy link and the message shown after submission.
4. Send one test request with contact details meant for testing. Open the target pipeline and find the new deal on the first stage. Check the source, phone or email, field answers and the deal owner according to the pipeline's current conditions. Check the deal card before you send visitors to the page.

![Copy website code button on a saved form](https://articles-api.101-app.com/api/media/files/4c0f52a5-c8b5-42f8-90b8-a0e572a0d31d/original)

## If something doesn't work

| What you see | What to check |
| --- | --- |
| The builder does not save the form | Go to the marked step. Check the required contact method, the policy address, the pipeline fields and the parameters of the blocks you added. |
| An unexpected step opens after choosing an answer | Check the answer value, the target step and the order of conditions. The first matching condition determines the route. |
| The form is in the website editor but missing from the open page | Make sure the page is published, the code was copied in full, the editor kept the script, and the source is active in the pipeline. |
| The calendar is in the builder but not on the website | Check that the hosts have working hours set up in their profiles and are still pipeline members. If there is no one to book, the booking block is not shown on the website, and the form works as an ordinary request form. |
| The test deal can't be found | Check that the **Result** screen opened after submitting from the website, and that you are searching in the form's pipeline. Clear the filters and check the deal owner assignment settings. |

See also [how to open pipeline settings](../settings/pipeline-settings.md), [how to add a deal field](../settings/deal-fields.md) and [how deal distribution is set up](../settings/distribution.md).

## Related guides

- Next: [Webhook](webhook.md)
- Chapter: [3. Sales and CRM](../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../workflows/02-lead-to-deal.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/sources/01a217a4-1a4a-7229-b722-223379f4c660). Updated 2026-12-01. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
