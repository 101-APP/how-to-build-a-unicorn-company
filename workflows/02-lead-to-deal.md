---
title: "From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI"
description: "How to build a sales process in the 101 CRM: pipeline and stages, forms, webhook and API as lead sources, automatic deal distribution, telephony and manager KPI."
keywords: "101, construction ERP, construction CRM, sales pipeline, lead distribution, manager KPI, website form"
lang: en
---

# From lead to deal: set up the CRM pipeline, lead sources, distribution and KPI

[Contents](../README.md) › [Workflows](README.md)

> How to build a sales process in the 101 CRM: pipeline and stages, forms, webhook and API as lead sources, automatic deal distribution, telephony and manager KPI.

## Who does it

The head of sales sets it up once; managers then work in the pipeline every day.

## Result

Every lead lands in a pipeline automatically, gets an owner by rule, moves through stages, and every manager action is scored.

## Steps

1. **Create the pipeline.** Open **Pipelines**, click **Add pipeline**, enter a name and click **Create**. Guide: [Create and open a sales pipeline](../03-sales-and-crm/deals/pipelines.md).
2. **Open the pipeline settings.** In the pipeline click the gear **Edit pipeline**; everything below lives in its left menu. Guide: [Pipeline settings](../03-sales-and-crm/settings/pipeline-settings.md). Add your own deal fields if the standard ones are not enough: [Deal fields](../03-sales-and-crm/settings/deal-fields.md).
3. **Connect lead sources.** Add a source record ([Lead sources](../03-sales-and-crm/settings/sources.md)) and choose the channel: [Website forms](../03-sales-and-crm/sources/website-forms.md) for a form on your site, [Webhook](../03-sales-and-crm/sources/webhook.md) for external services, [API](../03-sales-and-crm/sources/api-source.md) for your own system.
4. **Distribute deals by rule, not by hand.** **Edit pipeline** → **Deal distribution** → **+ Rule**: name it, add conditions with **Add condition** (source, stage, weekday and others), choose a strategy (one owner, in turn, by shares, least loaded), add owners and click **Save rule**. Guide: [Deal distribution](../03-sales-and-crm/settings/distribution.md).
5. **Connect telephony** so calls are attached to deals: [Telephony](../14-integrations/telephony.md), [permissions](../14-integrations/calls/telephony-permissions.md), [incoming call routing](../14-integrations/calls/incoming-call-routing.md).
6. **Work a deal.** In the **Columns** view click **Add deal** in the **Incoming** column, fill in the title, contact and owner, click **Create**: [Create a deal](../03-sales-and-crm/deals/deals.md). Move it by choosing a value in the **Stage** field and clicking **Save**: [Change the deal stage](../03-sales-and-crm/deals/stages.md). Contact data and linked meetings: [Contact context](../03-sales-and-crm/deals/contact-context.md).
7. **Score the work.** **Edit pipeline** → **Performance (KPI)** → **Add metric**: pick the **Action**, optional conditions in the **Only if** block, the scale, the **Type** (**Reward** or **Penalty**) and the points, then **Save**. Guides: [How KPI works](../03-sales-and-crm/settings/kpi/how-kpi-works.md), [Score scales](../03-sales-and-crm/settings/kpi/kpi-score-scales.md), [Metric conditions](../03-sales-and-crm/settings/kpi/kpi-metric-conditions.md). Typical metrics: [Deal created](../03-sales-and-crm/settings/kpi/actions/deal-created.md), [Call with a customer](../03-sales-and-crm/settings/kpi/actions/call-with-customer.md), [Meeting held](../03-sales-and-crm/settings/kpi/actions/meeting-held.md), [Deal moved to stage](../03-sales-and-crm/settings/kpi/actions/deal-moved-to-stage.md), [Task overdue](../03-sales-and-crm/settings/kpi/actions/task-overdue.md).

## Check yourself

- Send a test request from the form: the deal appears in the pipeline with the right owner.
- A deal created by hand keeps the owner you chose; distribution rules do not override it.
- A universal rule with no conditions sits below the specific ones.

## Next

When the deal is won: [Open a project](03-open-a-project.md). Already using another CRM: [Bitrix24](../14-integrations/bitrix24.md), [amoCRM](../14-integrations/amocrm.md).

---
Buttons are named as in the linked guides, where each label is also given in the original Russian. Full list: [Interface index](../appendix/interface/README.md).

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
