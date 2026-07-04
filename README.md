# Starling Bank CSV to QIF converter

A small local browser-based tool for converting Starling Bank CSV statements into QIF files for import into Microsoft Money.

The converter runs entirely in your browser. Your CSV file is not uploaded anywhere.

## What it does

This tool allows you to:

- select a Starling Bank CSV statement from your computer
- convert the CSV transactions into QIF format
- download the converted file with a `.qif` file extension
- import the QIF file into Microsoft Money

The generated QIF file starts with:

    !Type:Bank

## CSV to QIF mapping

The converter currently maps the Starling CSV fields as follows:

| Starling CSV heading | QIF code | Description |
|---|---:|---|
| Date | D | Transaction date |
| Counter Party | P | Payee |
| Reference | M | Memo |
| Amount (GBP) | T | Transaction amount |
| Spending Category | L | Category |
| Type |  | Ignored |
| Balance (GBP) |  | Ignored |
| Notes |  | Ignored |

## How to use it

1. Download your statement CSV file from Starling Bank.
2. Open `starling-csv-to-qif.html` in your web browser.
3. Select your CSV file.
4. Click **Convert to QIF**.
5. Save the downloaded `.qif` file.
6. Import the `.qif` file into Microsoft Money.

## Filename

The downloaded QIF file uses the same base filename as the uploaded CSV file.

For example:

    StarlingStatement_2026-06.csv

will be converted to:

    StarlingStatement_2026-06.qif

## Privacy

The converter runs locally in your browser using JavaScript.

No bank data is uploaded to a server.

## Notes

This tool was created for Starling Bank CSV statements and tested against a sample Starling export.

The output format is intended for import into Microsoft Money 2005.

Future improvements may include:

- custom category mapping for Microsoft Money categories
- previewing the converted QIF before download
- better validation of CSV data
- support for multiple bank CSV formats

## Disclaimer

Use this with a test Microsoft Money file first before importing into your main accounts.

Check the imported transactions carefully before relying on the converted data.