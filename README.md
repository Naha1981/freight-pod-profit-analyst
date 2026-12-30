# Paperwork-to-Profit — freight POD and load margin analyst

A single-page analyser for a Gauteng freight operator. It answers four questions from two CSV exports, in the browser, with no server and no login:

1. Which loads have a signed POD but no invoice, and what are they worth?
2. Which loads cost more than the rate we quoted, and who is driving it?
3. What is each route making after diesel, tolls, standing time and subcontractor bills?
4. Which scanned documents were read badly and need someone to check them?

## Inputs

- `shipments_revenue.csv` — waybill_id, dispatch_date, corridor, client_type, quoted_rate_zar, pod_received, billed_status, invoice_amount_zar, carrier_or_driver
- `extracted_pdf_costs.csv` — doc_id, waybill_id, source_doc_type, supplier_name, extracted_diesel_zar, extracted_tolls_zar, extracted_subcontractor_zar, extracted_standing_time_zar, extraction_confidence

Load your own files with "Load your own exports". Files are read with the browser's FileReader and never uploaded anywhere.

## Calculation rules

- A load's cost = diesel + tolls + subcontractor + standing time, summed from every extracted document carrying its waybill number. Nothing is spread across loads.
- Revenue for a load = the invoice amount where one exists, and the quoted rate where it does not. Both are shown separately.
- Net per route = revenue − extracted costs, only for loads with at least one extracted document. Loads without a document are excluded and counted.
- "Over the quoted rate" compares a load's extracted costs with the rate quoted to the client on that same waybill, not with an invoice.
- Unbilled value uses the quoted rate, because no invoice exists yet.
- Fleet loads carry diesel and tolls only, so a fleet route's margin here is higher than its real profit. It is margin on the paperwork, not company profit.
- Nothing is estimated or modelled. Where a figure cannot be calculated, the page names the missing field.

## What this does not do

Turning scanned PODs and supplier invoices into the two CSVs needs a Python service running [Docling](https://github.com/docling-project/docling). That step cannot run on free static hosting, so it is not faked here: this page starts from the CSVs the extractor produces.

## Deployment

Static HTML, one file. `index.html` is the whole app. Served from GitHub Pages; no build step, no dependencies.

## Note on the confidence cut-off

The page flags documents below 0.85 extraction confidence because that is the field the export carries. Docling's own documentation says its numeric confidence is informational and may change between versions, and that the document-level quality grade (poor, fair, good, excellent) is the field to act on. A production pipeline should store the grade as well.

Built by NahaLabs from the Docling + Lumen freight build spec. The sample data is fictional.
