---
title: "Construction estimate from a 3D model: from project PDF to priced quantities with ChatGPT"
description: "How to get a construction or renovation estimate from a 3D model: ChatGPT with the 101 plugin reads the project PDF, builds an IFC model, takes off quantities and prices them from your price list."
keywords: "construction estimate from 3D model, 3D estimating, quantity takeoff from PDF, BIM estimate, IFC quantity takeoff, AI construction estimating, ChatGPT construction estimate, renovation estimate from design project, 101, construction ERP"
lang: en
permalink: /workflows/estimate-from-3d-model/
---

# Construction estimate from a 3D model: from project PDF to priced quantities with ChatGPT

[Contents](../README.md) › [Workflows](README.md) · [Русская версия](11-estimate-from-3d-model.ru.md)

> Give ChatGPT the project drawings. With the 101 plugin it builds a 3D model of the site, takes areas, lengths, volumes and counts off that model, matches them with your own price list and creates the estimate in 101.

**[Open the 101 plugin in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_697254461bb0819199d9f896114e1b98?q=101)** · [How to connect it](../14-integrations/chatgpt-plugin.md) · [Get 101](../GET-101.md)

## Who does it

The estimator or the project manager. The assistant reads the drawings and counts; a person answers its questions and accepts the quantities and the estimate.

## Result

An estimate in 101, split into stages if you choose so, where every quantity can be traced: element of the model → quantity and source sheet → price list item → price → amount. The 3D model in the open IFC format, the quantity schedule and the source project are attached to the estimate.

## Why count from a 3D model

- **Openings are deducted.** Wall finishes, skirting and partitions are counted net of doors and windows, from geometry and not by eye.
- **The same room is not measured twice.** Floors, ceilings, walls and skirting come from one set of room outlines.
- **Mistakes show up early.** Room areas in the model are compared with the room schedule in the project; a difference above 3% is resolved before anything is priced.
- **Changes are cheaper.** When the project changes, the model is rebuilt and the assistant shows which quantities changed.

## What you need

- **A project with dimensions**, as PDF or images: measured plan, demolition and new walls, floors, ceilings, wall elevations, electrical and plumbing sheets, schedules. A rendering without dimensions is not enough.
- **Your price list in 101.** [Create it](../05-pricing-and-estimates/price-lists/price-lists.md), [import it from Excel](../05-pricing-and-estimates/price-lists/import.md) or start from the [ready-made one](../05-pricing-and-estimates/price-lists/ready-made.md).
- **A project in 101 with a customer assigned**: [create a project](../04-projects/project-settings/create.md), [add a customer](../04-projects/project-settings/add-customer.md).
- **ChatGPT with the 101 plugin** and a balance of [101 AI tokens](../13-ai/ai-balance.md).
- **An environment where the assistant can run Python.** The model is built with the open `ifcopenshell` library; if it is missing, the assistant asks before installing it. If your chat cannot run code or install the library, the assistant says so and offers to calculate from quantities you dictate.

## Steps

1. **Connect the plugin.** Open the [101 plugin in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_697254461bb0819199d9f896114e1b98?q=101), install it and sign in to 101: [step-by-step instructions](../14-integrations/chatgpt-plugin.md).
2. **Attach the project and set the task.** Say what the estimate covers: finishing works and materials, electrics, plumbing, furniture. Use the [prompt below](#prompts).
3. **Let the assistant read the sheets and build the model.** It takes dimensions from dimension chains, level marks and schedules, and keeps the source sheet for every value. Demolition is built as a separate model.
4. **Check the model before prices.** The assistant stops and shows the plan, the comparison of room areas, the quantity schedule by section and a list of questions: contradictions in the project and its own assumptions. Answer them; the model is rebuilt and checked again.
5. **Add electrics and plumbing if needed.** They are built as separate layers on top of the rooms. If the project shows only sockets or fixtures without routes, the assistant can add cable and pipe routes by rules and lists them separately from the project's own data.
6. **Match quantities with your price list.** Each row gets an item in the same unit of measure. Quantities are net; a waste allowance is added only by your rule and shown separately.
7. **Agree the structure and create the estimate.** Choose stages by expense category or one stage for everything, check the plan with amounts, then let the assistant create the estimate: [what an estimate consists of](../05-pricing-and-estimates/estimates/create-estimate.md).
8. **Open it in 101 and approve it yourself.** Check quantities, units and prices. The assistant cannot confirm an event: [Review, confirm or reject](../06-operations-and-accounting/event-basics/approve.md).
9. **Use it.** Download the [combined estimate](../05-pricing-and-estimates/estimates/combined-estimate.md) for the customer, put the work on the [Gantt chart](../07-planning/gantt/gantt-estimate.md) and [report completed work from the same items](../05-pricing-and-estimates/estimates/estimate-to-report.md).

## Prompts

Project and price list names are examples.

```
Use 101. The design project of the apartment is attached. Build a 3D model from it, take off the quantities for finishing works and prepare an estimate from our price list "Finishing works" for the project "Apartment on Lesnaya Street". First show the plan, the room area comparison, the quantity schedule and your questions. Do not create anything until I confirm.
```
```
Add the electrics and plumbing from the same project. Show what the project contains and what you added by rules in separate lists.
```
```
The project has changed, the new version is attached. Rebuild the model and show which quantities changed.
```

## What 3D files and projects are supported

| What you have | What to do |
|---------------|------------|
| Project PDF or images with dimensions | Attach them: the assistant builds the 3D model from the drawings |
| A finished IFC, Revit, ArchiCAD or SketchUp model | The assistant does not take quantities off a ready-made model yet. Export dimensioned plans, elevations and schedules to PDF and attach them |
| A quantity table exported from a design program | [Transfer the items from XLSX, CSV or PDF](../05-pricing-and-estimates/estimates/insert-file.md) and check the recognition |
| No project, the site is accessible | Measure it, including [with the LiDAR sensor of a compatible iPhone](../05-pricing-and-estimates/estimates/lidar.md), and dictate the quantities |
| A rendering without dimensions | Ask for dimensions or a measured plan first |

## Limits worth knowing

- Quantities are taken from the project, not verified on site. Check control dimensions before you buy materials.
- Added cable and pipe routes are a layout for pricing, not an electrical or plumbing design.
- Heating, ventilation and air conditioning are counted by the points shown in the project; routes are not built yet.
- If an item is missing from your price list, it stays an open question, not an invented price.

## Questions

**Can ChatGPT make a construction estimate from a 3D project?** Yes, with the 101 plugin and a dimensioned project. ChatGPT builds the model and counts quantities; prices come from your price list in 101, not from market averages.

**Do I need BIM software?** No. The model is built by the assistant in the IFC format. You work in the chat and in 101.

**Is it only for apartments?** The method fits sites described by rooms, walls, openings, finishes, electrics and plumbing. The more complete the drawings, the fewer assumptions in the estimate.

**Can I use Claude or another assistant?** Connect it to 101 through [MCP](../14-integrations/mcp.md) to work with the same price lists and estimates. It also needs an environment that can run Python to build the model.

## Check yourself

- Every room in the model matches the room schedule, or the difference is explained.
- Assumptions are listed separately and confirmed by a person.
- Units in the quantity schedule match the units in the price list.
- No work is counted twice: once as its own row and once inside a composite price.

Method in more detail: [calculating a construction estimate with an AI assistant](https://101-app.com/en/blog/ai-construction-estimate-excel-pdf-101).

## Next

[Price the work: price list, templates and stage estimates](04-price-and-estimate.md) · [Plan and assign](05-plan-and-assign.md)

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../GET-101.md)
