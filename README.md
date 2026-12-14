# QA Billing Document Generator

**Synthetic invoice and receipt generation for software testing, OCR validation, and document processing.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![QA](https://img.shields.io/badge/Quality-Assurance-blue)

## Overview

Current release: V5.

QA Billing Document Generator is a lightweight, browser-based utility designed for QA engineers, software testers, and developers working with document management, billing, OCR, and automated data extraction systems.

It provides two complementary modes for creating synthetic test documents without relying on real customer invoices or receipts. All document generation takes place in the browser, with no backend or database required.

## Features

### Invoice PDF Generator

- Customizable company name, primary color, footer, creator, and customer.
- Four prefilled, editable items; add or remove items, or generate 1–10 items from a seeded catalogue.
- Quantities, unit prices, line totals, and automatic subtotal calculation.
- Editable tax presets: no tax, Quebec TPS/TVQ, Canada GST/HST, France TVA, Algeria TVA, and custom taxes.
- Live tax and total preview, with each invoice tax rounded separately to cents.
- Batch generation of 1–200 invoices in one PDF, with optional deterministic price variation.
- Reference date and random seed for reproducible test data.
- Optional JSON export of expected invoice values, including items, taxes, and totals.
- Explicit test-only notice on every invoice.
- Automatic invoice number, issue date, and time.
- Direct PDF download using jsPDF.
- Optional password protection for opening PDFs.
- Configurable editing, copying, and printing permissions.
- Combinable protection options for positive and negative test scenarios.
- Unrestricted PDF generation when no protection is selected.

### Cash Register Receipt Generator

- Customizable store information, receipt number, date, and payment method.
- Manual or randomized item generation with quantities and prices.
- Configurable GST/QST or single tax rate.
- Multiple currency symbols, custom currency, decimal separators, and symbol positioning.
- Batch receipt generation with optional variation between receipts.
- Free-text total override for malformed or inconsistent financial data.
- On-screen preview, printable PDF output through the browser, and standalone HTML export.
- Seeded generation and JSON export of expected receipt values.

### OCR and Document Robustness Testing

- Horizontal faded areas and vertical printing streaks.
- Paper grain, noise, slight skew, and simulated paper curl.
- Adjustable defect intensity and seeded defect regeneration; 0% disables simulated thermal defects.
- Simulated handwritten annotations on the front, mirrored ink bleed-through, or a separate reverse-side page.
- Configurable annotation color, opacity, and position, with drag-and-drop adjustment.
- Document rotation from -180° to +180°.

## QA Use Cases

| Area | Example scenario |
| --- | --- |
| Document ingestion | Upload an unrestricted invoice PDF. |
| Password protection | Attempt to import a password-protected invoice. |
| PDF permissions | Verify application behavior with printing or copying restrictions. |
| OCR extraction | Extract totals, dates, receipt numbers, and tax amounts. |
| OCR robustness | Process faded, noisy, rotated, or annotated receipts. |
| Financial validation | Detect a total that does not match the subtotal and taxes. |
| Negative testing | Process malformed amounts such as `59.4O` or `59 40`. |
| Localization | Compare decimal commas, decimal points, and currency positions. |
| Batch processing | Import multipage invoice PDFs and synthetic receipt batches. |
| Tax validation | Compare expected line totals, subtotal, tax amounts, and grand total. |
| Automated OCR assertions | Compare extracted fields against exported JSON ground truth. |
| Regression testing | Reuse exported test documents across application releases. |

## Getting Started

### Requirements

- A modern web browser.
- Internet access for loading the jsPDF dependency from the CDN in invoice mode.
- No installation, package manager, backend, or database required.

### Run locally

1. Download or clone this repository.
2. Open `QA_Invoice_Generator_v5.html` in your browser.
3. Select **Invoice (PDF)** or **Cash register receipt (roll)**.
4. Configure the test data and document options.
5. Generate and export your test documents.

### Generate an invoice

Edit the prefilled items or use **Generate items (random prices)** to replace the list. Add or remove lines as needed. Select a tax configuration, review the subtotal and total, and choose PDF protection options. Set the invoice count, reference date, and random seed. Enable **Export expected values (JSON)** if needed, then click **Generate PDF**.

### Generate receipts

Configure the items, taxes, currency, receipt count, and visual defects. Click **Generate roll**. Use **Re-roll the same defects (new draw)** to regenerate visual defects without rebuilding the receipt data.

Click **Print / Export to PDF** and select your browser's Save as PDF option. Enable background graphics if necessary to preserve visual effects. Alternatively, use **Download this roll (.html)** to save the generated receipt layout.

### Reproducible OCR test data

Keep the seed, reference date, inputs, and generation options unchanged to reproduce the same synthetic data. Export expected JSON alongside the documents and compare extracted fields against the manifest in your automated tests. Reproducibility refers to generated data and seeded defect choices, not byte-identical PDF files or identical rendering across browsers.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | User interface and document structure |
| CSS3 | Document layouts, print styles, and visual defect simulation |
| Vanilla JavaScript | Data generation, calculations, and user interactions |
| [jsPDF 2.5.1](https://github.com/parallax/jsPDF) | Invoice PDF generation and encryption options |
| Browser Print API | Receipt printing and PDF export |

The application is contained in a single HTML file. The receipt interface is loaded on demand in an iframe to isolate its styles and scripts from the invoice interface.

## Repository Structure

```text
QA-Billing-Document-Generator/
├── QA_Invoice_Generator_v5.html
└── README.md
```

## Limitations

- This is a test-data generator, not an accounting or production billing system.
- PDF permission enforcement depends on the PDF reader; these settings are not a guarantee against editing or copying.
- Receipt PDF export depends on browser print settings. The exported HTML is a static snapshot, not an editable generator.
- The receipt barcode is decorative and is not a machine-readable encoded barcode.
- Invoices support up to 10 items and 200 pages per batch; receipt batches support up to 200 receipts and automatic item generation up to 40 items.
- Invoice amounts use dollars; tax presets are editable test configurations, not a fiscal compliance engine.
- Browser and PDF reader behavior should be verified with functional tests.
- No automated test suite or OCR engine is included in the current application.

## Roadmap

- CSV export of expected extraction values.
- Multi-currency invoices and additional tax configurations.
- Separate PDF files or ZIP export for invoice batches.
- Automated Playwright tests for the generator itself.
- Additional document templates and image export formats.
- Improved input validation and support for longer invoice item tables.

## Responsible Use

Use synthetic data only. Generated documents are intended exclusively for software testing, demonstrations, and educational purposes. They must not be used as authentic invoices, fiscal receipts, proof of purchase, or financial records.

## Author

**Hocine Benbara** — QA & Test Automation

Portfolio: [hocine.ca](https://hocine.ca/)
