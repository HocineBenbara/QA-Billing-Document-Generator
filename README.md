[English](#english) | [Français](#francais)

<a id="english"></a>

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


---

<a id="francais"></a>

# Français — QA Billing Document Generator

**Génération de factures et de tickets de caisse synthétiques pour les tests logiciels, la validation OCR et le traitement documentaire.**

## Présentation

Version actuelle : V5.

Cet outil léger fonctionne dans le navigateur et s'adresse aux ingénieurs QA, aux testeurs et aux développeurs de systèmes de gestion documentaire, de facturation, d'OCR et d'extraction automatisée de données. Ses deux modes permettent de créer des documents de test sans utiliser de véritables données clients, sans serveur ni base de données.

## Fonctionnalités

### Générateur de factures PDF

- Personnalisation de l'entreprise, de la couleur, du pied de page, du créateur et du client.
- Quatre articles préremplis et modifiables ; ajout, suppression et génération aléatoire reproductible de 1 à 10 articles.
- Quantités, prix unitaires, totaux par ligne et calcul automatique du sous-total.
- Régimes fiscaux modifiables : sans taxes, Québec (TPS/TVQ), Canada (TPS/TVH), France (TVA), Algérie (TVA) et taxes personnalisées.
- Aperçu des taxes et du total en temps réel ; chaque taxe est arrondie séparément au centime.
- Génération de 1 à 200 factures dans un PDF multipage, avec variation reproductible facultative des prix.
- Date de référence et graine aléatoire (Random Seed).
- Export JSON facultatif des valeurs attendues : articles, taxes et totaux.
- Mention réservant chaque facture aux tests QA.
- Numéro, date et heure de facture automatiques.
- Téléchargement PDF direct avec jsPDF.
- Protection facultative par mot de passe et restrictions de modification, de copie et d'impression combinables.
- PDF sans restrictions lorsqu'aucune protection n'est sélectionnée.

### Générateur de tickets de caisse

- Personnalisation du magasin, du numéro, de la date et du mode de paiement.
- Articles manuels ou aléatoires avec quantités et prix.
- TPS/TVQ ou taxe unique configurable.
- Devises multiples, symbole personnalisé, séparateurs décimaux et position du symbole.
- Génération par lots avec variation facultative des tickets.
- Saisie libre du total pour simuler des données financières incohérentes ou malformées.
- Aperçu, impression ou export PDF via le navigateur et export HTML autonome.
- Génération reproductible et export JSON des valeurs attendues.

### Tests de robustesse OCR et documentaire

- Zones horizontales effacées et traces verticales d'impression.
- Grain du papier, bruit, inclinaison et simulation de papier froissé.
- Intensité réglable et régénération reproductible des défauts ; 0 % désactive les défauts thermiques simulés.
- Annotations manuscrites simulées au recto, en transparence inversée ou sur une page verso distincte.
- Couleur, opacité et position des annotations configurables, avec déplacement par glisser-déposer.
- Rotation de -180° à +180°.

## Cas d'utilisation QA

| Domaine | Exemple de scénario |
| --- | --- |
| Import documentaire | Importer un PDF sans restrictions. |
| Mot de passe | Tenter d'importer une facture protégée. |
| Permissions PDF | Vérifier le comportement face aux restrictions de copie ou d'impression. |
| Extraction OCR | Extraire les totaux, dates, numéros et taxes. |
| Robustesse OCR | Traiter des tickets effacés, bruités, tournés ou annotés. |
| Validation financière | Détecter un total incompatible avec le sous-total et les taxes. |
| Tests négatifs | Traiter des montants malformés comme `59.4O` ou `59 40`. |
| Localisation | Comparer les séparateurs décimaux et la position des devises. |
| Traitement par lots | Importer des PDF multipages et des lots de tickets. |
| Validation fiscale | Comparer les totaux par ligne, sous-totaux, taxes et totaux finaux. |
| Assertions OCR automatisées | Comparer les champs extraits aux valeurs attendues du JSON. |
| Régression | Réutiliser les documents exportés entre les versions d'une application. |

## Prise en main

### Prérequis

- Navigateur web moderne.
- Connexion Internet pour charger jsPDF depuis le CDN en mode facture.
- Aucune installation, aucun gestionnaire de paquets, serveur ou base de données nécessaire.

### Exécution locale

1. Télécharger ou cloner le dépôt.
2. Ouvrir `QA_Invoice_Generator_v5.html` dans le navigateur.
3. Sélectionner **Invoice (PDF)** ou **Cash register receipt (roll)**.
4. Configurer les données et options de test.
5. Générer et exporter les documents.

### Générer une facture

Modifier les articles préremplis ou utiliser **Generate items (random prices)** pour remplacer la liste. Ajouter ou supprimer des lignes, choisir les taxes, vérifier les montants et configurer les protections PDF. Définir le nombre de factures, la date de référence et la graine aléatoire. Activer **Export expected values (JSON)** si nécessaire, puis cliquer sur **Generate PDF**.

### Générer des tickets

Configurer les articles, les taxes, la devise, le nombre de tickets et les défauts visuels. Cliquer sur **Generate roll**. Utiliser **Re-roll the same defects (new draw)** pour régénérer les défauts sans reconstruire les données.

Cliquer sur **Print / Export to PDF**, puis choisir l'enregistrement en PDF dans le navigateur. Activer les graphiques d'arrière-plan si nécessaire. **Download this roll (.html)** permet également de sauvegarder la présentation générée.

### Reproductibilité des données OCR

Conserver la même graine, la même date de référence, les mêmes entrées et options. Exporter le JSON des valeurs attendues avec les documents pour comparer les champs extraits lors des tests automatisés. La reproductibilité concerne les données et les choix de défauts, et non des PDF identiques octet par octet ou un rendu identique entre navigateurs.

## Technologies

| Technologie | Rôle |
| --- | --- |
| HTML5 | Interface et structure documentaire |
| CSS3 | Mise en page, impression et simulation des défauts |
| JavaScript natif | Génération, calculs et interactions |
| [jsPDF 2.5.1](https://github.com/parallax/jsPDF) | Génération PDF et options de chiffrement |
| API d'impression du navigateur | Impression et export PDF des tickets |

L'application tient dans un seul fichier HTML. L'interface des tickets est chargée à la demande dans une iframe afin d'isoler ses styles et scripts.

## Structure du dépôt

```text
QA-Billing-Document-Generator/
├── QA_Invoice_Generator_v5.html
└── README.md
```

## Limitations

- Outil de données de test, et non logiciel comptable ou de facturation en production.
- Le respect des permissions PDF dépend du lecteur utilisé.
- L'export PDF des tickets dépend des paramètres d'impression ; le HTML exporté est un instantané statique.
- Le code-barres des tickets est décoratif et non encodé pour lecture automatique.
- Jusqu'à 10 articles et 200 pages par lot de factures ; jusqu'à 200 tickets et 40 articles générés automatiquement en mode ticket.
- Les factures utilisent le dollar ; les régimes fiscaux sont des configurations de test, non un moteur de conformité fiscale.
- Le comportement des navigateurs et lecteurs PDF doit être validé par des tests fonctionnels.
- Aucun moteur OCR ni suite de tests automatisés n'est inclus actuellement.

## Évolutions prévues

- Export CSV des valeurs attendues.
- Factures multidevises et configurations fiscales supplémentaires.
- PDF séparés ou export ZIP pour les lots de factures.
- Tests automatisés Playwright du générateur.
- Modèles documentaires et formats d'image supplémentaires.
- Validation des entrées améliorée et tableaux de factures plus longs.

## Utilisation responsable

Utiliser uniquement des données synthétiques. Les documents générés sont exclusivement destinés aux tests logiciels, aux démonstrations et à la formation. Ils ne doivent pas servir de factures authentiques, de reçus fiscaux, de preuves d'achat ou de pièces financières.

## Auteur

**Hocine Benbara** — Assurance qualité et automatisation des tests

Portfolio : [hocine.ca](https://hocine.ca/)

[Back to English / Retour à la version anglaise](#english)
