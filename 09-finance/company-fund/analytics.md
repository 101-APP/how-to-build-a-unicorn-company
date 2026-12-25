---
title: "How to analyze company expenses and profit and export data"
description: "To check expenses and profit, select a company and compare indicators for one period. Verify the event export separately: it may cover more data than the chart interval."
keywords: "101, construction ERP, renovation business software, Balances, profit and the company fund, Company Fund, Expense and profit analytics"
section: "Balances, profit and the company fund / Company Fund"
source: https://101-app.com/help/app/finance/company-fund/analytics
updated: 2026-09-21
lang: en
---

# How to analyze company expenses and profit and export data

[Contents](../../README.md) › [Balances, profit and the company fund](../README.md) › Company Fund

> To check expenses and profit, select a company and compare indicators for one period. Verify the event export separately: it may cover more data than the chart interval.

To check expenses and profit, select a company, then compare the indicators for the same period. Verify the event export separately: it can cover more data than the interval selected on the chart.

## In the web version

1. Open the Fund of the company you need and the **Analytics** (Аналитика) section.
2. On the expense chart, select a period: day, month, quarter, or year. If necessary, move to the adjacent time window.
3. Compare the values and the labels of the expense categories. For profit from projects, open the **Profit and loss** (Прибыли и убытки) section of the Fund.
4. For a detailed check, click **Export events** (Экспорт событий) in **Analytics**.
5. Open the downloaded company.zip archive and check the data set, dates, and rows before further calculations.

The export is requested for the selected company. The chart period does not automatically limit the export: filter the dates you need in the resulting data.

Finance sections are available within your permissions. An analytics loading error and a lack of data for a period are different states; if there is an error, first wait for a successful load.

## How to prepare data for analysis by stage

In 101, one stage is set up as one estimate within a project. For stage-by-stage analysis, take the plan from the stage's estimate and the actuals from reports whose items are linked to that estimate. Expense category names and tags do not replace this link.

If one report contains items from different estimates, allocate the amounts by the source items during analysis rather than assigning the whole report to one stage. Show transactions with no established link separately as unallocated; do not determine the stage just by a similar name or date.

You can give such an analysis to ChatGPT with 101 connected, if the necessary links are available through the connection. This is a principle of data preparation, not a promise of a separate stage filter in the standard report. The foundation of the records is [project → stage estimates → reports against them](../../05-pricing-and-estimates/estimates/create-estimate.md).

## If you need your own analytics view

Ready-made reports do not cover every management question. If you need to explore the data by your own logic (compare particular types of work, break down the result by stage, or find sources of profit), use the [101 plugin in ChatGPT for detailed analytics](../../14-integrations/chatgpt-plugin.md).

You are not limited to the templates of ready-made reports. Describe what you want to find out, for which projects, and for what period. Refine the analysis with follow-up questions: go from the total amount to expense categories, types of work, and individual transactions, if that level of detail exists in the records and is available through the connection.

You don't have to start such an analysis with a manual export: first give the task to ChatGPT with 101 connected. Exporting events remains a separate way to get data for your own checking or processing.

The completeness of the answer depends on the account data, your permissions, and the capabilities of the connection. If stages are not separated or different work is recorded as one amount, the assistant cannot reliably split them after the fact. Ask it to show the composition of the selection, the calculation method, and the missing information, not just the total.

## Related guides

- Next: [Fund balances and project profit](fund-balance.md)
- Chapter: [9. Balances, profit and the company fund](../README.md)
- Workflow: [Control money: balances, plan versus actual, profit and the Company Fund](../../workflows/07-control-money-and-profit.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/finance/company-fund/analytics). Updated 2026-09-21. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
