# Project Cost Monitoring | English narration

## The finance question

Project cost monitoring starts with a simple question. Can finance see which costs have been recorded, and which payments still need attention, before the next recap? This independent case study uses public source data and synthetic examples to demonstrate the workflow.

## Import and clean in Excel

The Excel workbook first imports an invoice file and a payment file. Power Query makes the identifiers consistent, removes stray spaces, and sets the date and amount types. After the source files are saved, Refresh All reruns the recorded steps.

## Match at the right level

A direct payment matches one invoice. For installments, we add the payment amounts for the same invoice first. For a combined payment, we total the linked invoices and count the payment once. The three reports are then appended into one review table.

## Check the receipt total

Now take the public receipt example. The grand total is forty eight thousand rupiah. The other numbers are cash received and change. OCR proposes the total, and the operator checks it, along with the date, project, category, and description, before saving.

## Follow the example invoice

In the demo, saving the receipt adds an invoice for forty eight thousand rupiah. It appears in the review list with no payment recorded. After a separate payment is entered with the same invoice reference and amount, the status changes to matched.

## Read the dashboard

A manager starts by checking when the dashboard last read its sources. Next, they filter by project, category, and invoice date. The review list shows which records to investigate. In this example, a service invoice has a fifty thousand rupiah difference.

## Trace the difference

The invoice is eight hundred thousand rupiah. The recorded payment is seven hundred and fifty thousand. Finance can investigate whether that difference is a partial payment or a recording error. The system brings the records together and leaves the decision with the reviewer.

## Try the workflow

In the online system, Google Sheets holds the data, Supabase serves the reconciliation, and GitHub Pages hosts the interface. The dashboard checks for updates while open. To explore the workflow, try the public demo or open the management guide from the portfolio.

