---
title: "How to set up deal distribution in a 101 pipeline"
description: "How to set up automatic deal distribution in a 101 pipeline: create rules, set conditions and shares, order priorities and pick a default deal owner."
keywords: "101, construction ERP, renovation business software, Sales and CRM, Setup, Deal distribution"
section: "Sales and CRM / Setup"
source: https://101-app.com/help/app/sales/settings/distribution
updated: 2026-11-30
lang: en
---

# How to set up deal distribution in a 101 pipeline

[Contents](../../README.md) › [Sales and CRM](../README.md) › Setup

> How to set up automatic deal distribution in a 101 pipeline: create rules, set conditions and shares, order priorities and pick a default deal owner.

In the **Deal distribution** (Распределение сделок) section, configure who 101 assigns new deals to in a specific pipeline. For example, website leads can go to one manager, while other deals are distributed in turn. If you chose the deal owner manually when creating a deal, 101 keeps that choice.

You need permission to edit the pipeline to set this up. The list of possible deal owners includes members with permission to view this pipeline, plus the company owner. If a person does not appear when you choose, check the **Members** (Участники) section and their access to the pipeline.

## On a computer

### 1. Open deal distribution

In the 101 web version, go to **Pipelines** (Воронки) and open the pipeline you need. Click the **Edit pipeline** (Редактировать воронку) gear. In the settings on the left, select **Deal distribution**.

![Pipeline board with the Edit pipeline gear](https://articles-api.101-app.com/api/media/files/496745ea-605a-4694-8f91-c0620a03db43/original)

Click **+ Rule** (+ Правило) in the upper right corner. If the list is empty, you can click **Add rule** (Добавить правило) on the section screen.

### 2. Define which deals the rule covers

In the **Name** (Название) field, state what the rule distributes. For example, "Website leads". In the **Description** (Описании) you can note why it was created and who will receive the deals.

![New rule form with name and description fields and the Add condition button](https://articles-api.101-app.com/api/media/files/e3198a15-b922-4d40-a4ad-62b9f810e55d/original)

Click **Add condition** (Добавить условие) and choose what to check. For example, to check the title, select **Deal name** (Название сделки), choose **Contains** (Содержит) or **Matches** (Совпадает), and enter the text. Conditions are available for the source, stage, contact, creator and creation time of the deal. Your pipeline's custom fields also appear in the list.

![The Deal title condition with the Contains and Matches options](https://articles-api.101-app.com/api/media/files/a37ec957-47dd-4c9d-b23d-c856b494baf4/original)

- **Website leads only.** Select **Source** (Источник) and specify the form you need, for example "Website request". A deal created manually will not match a condition for a specific source.
- **Website leads at the initial stage only.** Add a second condition on the stage. In the standard form, all added conditions must be met at the same time.
- **Weekday leads.** Add the **Day off** (Выходной день) condition with the value **No** (Нет) and check the time zone. It determines which day and hour are used in the check.
- **All new deals.** Leave the condition list empty. If the pipeline has special rules, place the catch-all rule below them.

### 3. Choose who the deals are assigned to

In the **Assign to** (Кому назначать) block, choose a strategy and click **Add deal owner** (Добавить ответственного). Add each employee who should take part in this rule.

![List of four strategies for assigning a deal owner](https://articles-api.101-app.com/api/media/files/749fcbab-5e2c-4b12-9f0b-d29bd2f4684e/original)

| Strategy | How 101 chooses the deal owner | When it fits |
| --- | --- | --- |
| **One deal owner** | Every matching deal goes to one selected person. | One manager is responsible for a channel or line of business. |
| **In turn** | Deals under this rule alternate between the selected employees. | The team splits new requests equally. |
| **By shares** | An employee's share determines what part of the new deals under this rule they receive. | Managers need to receive different shares of the flow. |
| **To the least loaded** | 101 picks the employee with the fewest deals in this pipeline. Deleted deals are not counted. | You need to even out the number of deals per employee. |

In the **By shares** (По долям) strategy, fill in the **Share, %** (Доля, %) field for each deal owner. Enter whole numbers from 1 to 100. The shares must add up to 100%. If there is only one deal owner, enter 100%. With shares of 75% and 25%, one manager gets three deals out of four and the other gets one, as long as both keep access. If one of them loses access, 101 distributes deals among the remaining ones according to the ratio of their shares.

![The By shares strategy and the Share, % field in a distribution rule](https://articles-api.101-app.com/api/media/files/68098a5c-92df-48d4-bc6b-ce676aaecb9e/original)

### 4. Save the rule and check its position in the list

Check the condition and the deal owner. Click **Save rule** (Сохранить правило).

![A completed rule by deal title with the One deal owner strategy](https://articles-api.101-app.com/api/media/files/f29bd667-4b0f-4678-85a0-72d274dc1663/original)

Make sure the rule appears in the list and the toggle next to it is on.

![Rule list with the training rule's toggle on](https://articles-api.101-app.com/api/media/files/1445e9ac-0c31-45f3-8e10-34784ff70947/original)

101 checks active rules from top to bottom. The deal goes to the first matching rule that can assign a deal owner. If there are several rules, drag a row by the icon to the left of its name. Put narrow conditions above general ones.

**Example order for a sales department**

1. **Website leads** — a condition on a specific form, assigned to the manager for incoming requests.
2. **Other deals** — a rule without conditions, assigned to managers in turn.

With this order, a website lead goes to the manager for incoming requests. Another new deal for which automatic assignment is requested reaches the second rule. If you swap the rows, the catch-all rule will intercept the website lead.

To change a rule, open it by its name or click **⋯ → Configure** (Настроить). To remove a rule from the list, open **⋯ → Delete** (Удалить). To pause it temporarily, turn off the toggle next to the rule.

![Rule menu with the Configure and Delete commands](https://articles-api.101-app.com/api/media/files/605b476a-ce86-4f11-8dd7-cfadf31b886c/original)

If all the deal owners listed in a rule have lost access to the pipeline, 101 skips the rule and checks the next one. If an active rule above has no conditions or the same conditions and can assign a deal owner, the lower rule will not fire. If conditions overlap partially, the order still decides who gets a deal that matches both rules.

#### Choose a deal owner for leads with no matching rule

Below the rule list, find the **If no rule matched** (Если ни одно правило не подошло) block. In the **Deal owner** (Ответственный) field, select the company owner or a pipeline member with permission to edit deals. This person receives a deal from a connected source when the rules assign no one. For example, they get a request from a new form that does not have a rule yet.

![Rule list and the Deal owner field under the If no rule matched heading](https://articles-api.101-app.com/api/media/files/37d82eff-2adc-4b7d-ad6d-189e448f36ec/original)

If no default deal owner is set, 101 assigns the company creator. If the creator is unavailable, 101 picks the first pipeline member with permission to edit deals. When creating a deal manually with the **Deal owner** field visible, choose a person manually if there is no matching rule.

### 5. Check the assignment on a new deal

For a rule that matches manually entered deals, open the stage you need and click **Add deal** (Добавить сделку). Fill in the contact and the fields the rule checks. In the **Deal owner assignment** (Назначение ответственного) block, select **Automatically** (Автоматически) and click **Create** (Создать).

![Training deal creation form with the Automatically mode selected](https://articles-api.101-app.com/api/media/files/09d0d84e-31cd-432e-a356-ca81b8590aba/original)

Open the created deal. In the **Deal owner** block, check the name, the **Assigned automatically** (Назначен автоматически) mark and the strategy. In the training example, 101 assigned Goodman Alex using the **One deal owner** (Один ответственный) strategy.

![Deal card with the name Goodman Alex and the Assigned automatically mark](https://articles-api.101-app.com/api/media/files/e8e0d70a-4bad-4374-b967-ca89e94490a0/original)

To check a condition on the source, send a test request through that very source. For a website form, fill it in with test data, then find the new deal in the pipeline and check the source and deal owner. To check the in-turn or by-shares distribution, create a series of matching training deals with identical conditions and compare the assigned deal owners.

Changing a rule affects new deals. Deal owners in existing deals are kept.

## On a phone

### 1. Open deal distribution

In your phone's browser, open **More** (Ещё) → **Pipelines** (Воронки) and select the pipeline you need. Tap the **Edit pipeline** (Редактировать воронку) gear on the panel above the bottom menu.

![Pipeline board with the Edit pipeline gear](https://articles-api.101-app.com/api/media/files/496745ea-605a-4694-8f91-c0620a03db43/original)

Select **Deal distribution** (Распределение сделок). If the **Pipeline and deals** (Воронка и сделки) page opens and the section list is hidden, turn on the **desktop site** in your browser and open the pipeline settings again. Select **Deal distribution** in the menu on the left. After that you can return to the mobile view. To create a rule, tap **+** at the bottom left above the navigation bar.

### 2. Set the conditions

Enter the rule **Name** (Название). Fill in the **Description** (Описание) if needed. Tap **Add condition** (Добавить условие) and choose what to check. For example, open **Deal name** (Название сделки), select **Contains** (Содержит) or **Matches** (Совпадает) and enter the text. If the condition window closes before you enter a value, set up the condition on a computer.

![The Deal title condition with the Contains and Matches options](https://articles-api.101-app.com/api/media/files/a37ec957-47dd-4c9d-b23d-c856b494baf4/original)

![New rule form with name and description fields and the Add condition button](https://articles-api.101-app.com/api/media/files/e3198a15-b922-4d40-a4ad-62b9f810e55d/original)

For example, to route requests from a specific form, select **Source** (Источник) and specify the form you need, for example "Website request". Add **Stage** (Этап) as a second condition if the rule should apply only when a deal is created at that stage. All conditions of a standard rule must be met at the same time. For time conditions, check the time zone. If the rule should match all new deals, leave the condition list empty.

### 3. Choose the deal owners

In the **Assign to** (Кому назначать) block, open **Strategy** (Стратегия).

![List of four strategies for assigning a deal owner](https://articles-api.101-app.com/api/media/files/749fcbab-5e2c-4b12-9f0b-d29bd2f4684e/original)

- **One deal owner** (Один ответственный) passes all matching deals to the selected person.
- **In turn** (По очереди) alternates deal owners.
- **By shares** (По долям) distributes deals in proportion to the set shares.
- **To the least loaded** (Наименее загруженному) picks the deal owner with the fewest deals in this pipeline. Deleted deals are not counted.

Tap **Add deal owner** (Добавить ответственного) and specify the rule's participants. For the **By shares** strategy, fill in the **Share, %** (Доля, %) field with whole numbers from 1 to 100. The total must equal 100%. If there is only one deal owner, enter 100%. With shares of 75% and 25%, one manager gets three deals out of four and the other gets one, as long as both keep access. If someone loses access, deals are distributed among the remaining ones according to the ratio of their shares.

![The By shares strategy and the Share, % field in a distribution rule](https://articles-api.101-app.com/api/media/files/68098a5c-92df-48d4-bc6b-ce676aaecb9e/original)

Tap **Save rule** (Сохранить правило).

![A completed rule by deal title with the One deal owner strategy](https://articles-api.101-app.com/api/media/files/f29bd667-4b0f-4678-85a0-72d274dc1663/original)

### 4. Check the order and activity

Find the saved rule and check the toggle on the right. 101 checks enabled rules from top to bottom. If two rules match one deal, the first one that can assign a deal owner fires. Put conditions on a specific source or stage above a rule without conditions. To change the order, drag rules by the handles on the left. If the handles are hidden, open the wide version of the site.

![Rule list with the training rule's toggle on](https://articles-api.101-app.com/api/media/files/1445e9ac-0c31-45f3-8e10-34784ff70947/original)

To change a rule, open it by its name or tap **⋯ → Configure** (Настроить). To remove a rule from the list, open **⋯ → Delete** (Удалить). To pause it temporarily, turn off the toggle next to the rule.

![Rule menu with the Configure and Delete commands](https://articles-api.101-app.com/api/media/files/605b476a-ce86-4f11-8dd7-cfadf31b886c/original)

If all the deal owners listed in a rule have lost access to the pipeline, 101 skips the rule and checks the next one. If an active rule above has no conditions or the same conditions and can assign a deal owner, the lower rule will not fire. If conditions overlap partially, the order still decides who gets a deal that matches both rules.

#### Choose a deal owner for leads with no matching rule

Below the rule list, find the **If no rule matched** (Если ни одно правило не подошло) block. In the **Deal owner** (Ответственный) field, select the company owner or a pipeline member with permission to edit deals. This person receives a deal from a connected source when the rules assign no one. For example, they get a request from a new form that does not have a rule yet.

![Rule list and the Deal owner field under the If no rule matched heading](https://articles-api.101-app.com/api/media/files/37d82eff-2adc-4b7d-ad6d-189e448f36ec/original)

If no default deal owner is set, 101 assigns the company creator. If the creator is unavailable, 101 picks the first pipeline member with permission to edit deals. When creating a deal manually with the **Deal owner** field visible, choose a person manually if there is no matching rule.

### 5. Check automatic assignment

For a rule based on a source, send a test request through that source. For a rule that should apply to manual creation, open the stage you need and tap **Add deal** (Добавить сделку). If the stage button is covered by the header, open the wide version of the site. Fill in the contact and the required fields, select **Automatically** (Автоматически) in the **Deal owner assignment** (Назначение ответственного) section and tap **Create** (Создать).

![Training deal creation form with the Automatically mode selected](https://articles-api.101-app.com/api/media/files/09d0d84e-31cd-432e-a356-ca81b8590aba/original)

Open the created deal. In the **Deal owner** section, check the name, the **Assigned automatically** (Назначен автоматически) mark and the selected strategy.

![Deal card with the name Goodman Alex and the Assigned automatically mark](https://articles-api.101-app.com/api/media/files/e8e0d70a-4bad-4374-b967-ca89e94490a0/original)

To check the in-turn or by-shares distribution, create a series of matching training deals with identical conditions and compare the assigned deal owners.

## If a rule did not work

| What you see | What to check |
| --- | --- |
| There is no button to add a rule | The correct company and pipeline are open. Your account has permission to edit the pipeline. |
| The employee you need is not in the list | The employee has been added to **Members** of this pipeline and can view it. |
| The **Save rule** button is unavailable | The name, the parameters of every condition and at least one deal owner are filled in. With the **By shares** strategy, every share is a whole number and they add up to 100%. |
| The deal got a different deal owner | Compare the deal's actual fields with the conditions, check the time zone, the position of active rules and the assignment method. For a source rule, test with a request from that source. |
| When creating manually, automatic assignment is unavailable or does not work | Check that there is an enabled matching rule with an available deal owner. If the **Deal owner** field is visible in the form, choose a person manually. If the field is hidden and there is no matching rule, 101 assigns the deal's author, provided they have access to the pipeline. Otherwise 101 uses the default deal owner. |
| A deal arrived from a source but there is no matching rule | Open the **If no rule matched** block and check who is set in the **Deal owner** field. |

[How to open pipeline settings](pipeline-settings.md) · [How to create a deal](../deals/deals.md) · [How to set up a website form](../sources/website-forms.md)

## Related guides

- Previous: [How to add a text field in deal settings](deal-fields.md)
- Next: [How to open pipeline settings](pipeline-settings.md)
- Chapter: [3. Sales and CRM](../README.md)
- Workflow: [From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI](../../workflows/02-lead-to-deal.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/sales/settings/distribution). Updated 2026-11-30. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
