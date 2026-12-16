# Make Spreadsheet Handoffs Safer

*Business workflows · GoviStudio knowledge library*

Spreadsheets often sit between teams because they are easy to change. Trouble starts when a free-text cell becomes an unofficial instruction to another system.

## Define the columns
Give each row a stable reference, status, owner and last-updated time. Use a small set of allowed statuses. Separate a customer's original wording from the normalized value used by automation.

## Validate at the boundary
Before importing a row, check required fields and formats. Place invalid rows in a review sheet with a reason. Do not silently discard them or replace missing identifiers with a default.

## Reconcile the import
Compare accepted, rejected and total rows after each run. Store the import batch reference so a corrected row can be retried without creating duplicates. Give one owner responsibility for resolving rejects.

## Worked example

An import contains 100 rows, of which four lack an order reference. Accept 96 valid rows and retain the four rejects with reasons. After correction, retry only those four using the original batch reference.

---

See [how GoviStudio approaches custom workflow automation](https://www.govistudio.com/what-we-build/).

*This article was prepared with AI assistance. Examples are illustrative.*
