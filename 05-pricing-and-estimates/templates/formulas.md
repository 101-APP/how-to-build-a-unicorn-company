---
title: "How to calculate a template with formulas and variables"
description: "A formula sets the quantity of work in a template. Parameters let you use one template for different volumes."
keywords: "101, construction ERP, renovation business software, Price lists, templates and estimates, Technologies and templates, Template formulas and variables"
section: "Price lists, templates and estimates / Technologies and templates"
source: https://101-app.com/help/app/prices/templates/formulas
updated: 2026-11-08
lang: en
---

# How to calculate a template with formulas and variables

[Contents](../../README.md) › [Price lists, templates and estimates](../README.md) › Technologies and templates

> A formula sets the quantity of work in a template. Parameters let you use one template for different volumes.

A formula sets the quantity of work in a template. Parameters let you use one template for different volumes.

## On a computer

### Set up a formula

1. Open the template in the price list. If it has no items, first add the work item you need.
2. In the item row, click the **Formula** (Формула) cell. The **Item quantity calculation formula** (Формула расчёта количества по позиции) window opens.
3. In the **Parameters** (Параметры) section, click **Add parameter** (Добавить параметр), enter "Wall area" and click **Save parameter** (Сохранить параметр).
4. Remove the initial **Base quantity** (Базовое количество) from the expression with the cross next to it. Click the "Wall area" parameter, then the × operator and type 2.
5. Make sure the expression reads "Wall area × 2" and click **Save** (Сохранить).

![Quantity formula: Wall area × 2](https://articles-api.101-app.com/api/media/files/004c369e-51bc-553e-a333-45afdd7c866e/variants/811b56f0-e355-5b10-aaef-9e7fa9ab9621)

### Check the calculation in an estimate

1. Attach this price list to a project. Create a project estimate and choose an expense category.
2. Click **Add items** (Добавить позиции) → **From price list** (Из прайса). Expand the category with the arrow and select the template.
3. In the **Specify parameters** (Укажите параметры) block, fill in both numeric fields. The upper field currently has no visible label: in this example enter 1 in it, and 10 in "Wall area". If you leave the upper field empty, the result stays zero.
4. Wait for the recalculation. For the expression "Wall area × 2", the item quantity should become 20 m². With a cost of 100 and a price of 150 per m², the totals are 2,000 and 3,000 respectively.
5. Click **Add template** (Добавить шаблон). Check the calculated items in the upper table and click **Done** (Готово).

The coefficient of 2 is here only to demonstrate the calculation. Choose the formula according to how you price the work: if the price already covers the whole package, extra multiplication may overstate the volume.

The button showing the number of parameters above the template table opens a list of their names. Values for a specific calculation are entered when the template is added to an event.

## Related guides

- Next: [Work templates](templates.md)
- Chapter: [5. Price lists, templates and estimates](../README.md)
- Workflow: [Price the work: price list, templates and stage estimates in 101](../../workflows/04-price-and-estimate.md)
- [All workflows, from lead to profit](../../workflows/README.md) · [Interface index: buttons and sections](../../appendix/interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/prices/templates/formulas). Updated 2026-11-08. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../GET-101.md)
