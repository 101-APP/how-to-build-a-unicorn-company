---
title: "Price List Does Not Upload or File Is Not Recognized"
description: "Importing a price list in the web version uses an Excel spreadsheet. Start with the file format and upload template, then check the error message."
keywords: "101, construction ERP, renovation business software, Troubleshooting: when something does not work, Data, Price list does not upload or file is not recognized"
section: "Troubleshooting: when something does not work / Data"
source: https://101-app.com/help/app/troubleshooting/data/import-error
updated: 2026-09-22
lang: en
---

# Price List Does Not Upload or File Is Not Recognized

[Contents](../../../README.md) › [Troubleshooting: when something does not work](../README.md) › Data

> Importing a price list in the web version uses an Excel spreadsheet. Start with the file format and upload template, then check the error message.

## Choose what is not working

- **A price list from Excel does not upload.** If the error occurs on the **Import price list from Excel** (Импорт прайса из Excel) screen, run the file checks below.
- **A PDF or text is not recognized when adding items to an estimate or report.** This is a different scenario, **Paste items** (Вставить позиции). Open the guide ["How to transfer items from a file or text and check recognition"](../../../05-pricing-and-estimates/estimates/insert-file.md): it describes choosing a file, pasting text and checking the result. If the browser does not give access to the clipboard, use ⌘V on a Mac or Ctrl+V in the paste area, or choose a file. After recognition, check names, units, quantities, price and cost price against the source before saving the event.

Importing a price list in the web version uses an Excel spreadsheet. Start with the file format and upload template, then check the error message.

## Check the file in the web version

1. On the **Import price list from Excel** screen, click **Download Excel template (.xlsx)** (Скачать Excel-шаблон (.xlsx)) and compare the structure of your spreadsheet with it.
2. Save the file in .xlsx format. Upload one file at a time; the size must not exceed 10 MB.
3. Check headings, categories, units of measure and price columns against the template. Check for extra rows, columns, merged cells and formulas; prepare a copy of the file with the template structure.
4. Click **Choose file** (Выберите файл) or drag the spreadsheet into the upload area. Wait for processing to finish.
5. After a successful upload, check the categories, items, units and prices in the price list.

## If the error recurs

**The file must be in .xlsx format** (Файл должен быть в формате .xlsx), **File size is more than 10 MB** (Размер файла более 10 Мб) and **Only one file is allowed** (Разрешается только один файл) indicate what needs to be fixed before trying again. A Server Error (500) message does not in itself prove there is an error in the spreadsheet: the server could not process the request.

Give support the error text, the upload time and a description of the file. State whether the template downloads and whether the problem recurs with a file filled in from it. [How to contact support](../support/support.md).

## Example spreadsheet

To prepare the file, use the template downloaded from the current import screen.

### Illustrations: A price list does not upload in the web version

![Example of a price list for upload](https://101-app.com/img/help/posts/partner/faq/price-list/no-load-web/1.png)

![Example of a price list for upload](https://101-app.com/img/help/posts/partner/faq/price-list/no-load-web/1моб.png)

## Related guides

- Previous: [Data has not updated or differs between devices](refresh.md)
- Chapter: [Troubleshooting: when something does not work](../README.md)
- [All workflows, from lead to profit](../../../workflows/README.md) · [Interface index: buttons and sections](../../interface/README.md)

---
Translated from the Russian article in the [101 help center](https://101-app.com/help/app/troubleshooting/data/import-error). Updated 2026-09-22. Interface labels are given in English with the original Russian label in parentheses.

<!-- 101-footer -->
---
[101 — ERP for construction and renovation companies](https://101-app.com) · [Get 101](../../../GET-101.md)
