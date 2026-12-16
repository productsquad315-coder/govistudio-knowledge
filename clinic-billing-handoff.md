# Connecting Appointment and Billing Handoffs

*Clinic operations · GoviStudio knowledge library*

A completed appointment and a paid invoice are different events. Keeping their statuses separate helps a clinic reconcile work without asking reception to reconstruct the day.

## Define the handoff
When staff mark a visit complete, send its reference to the billing queue. The billing system should own invoice creation and payment status. If the visit is corrected, record the change against the same reference.

## Handle partial payments
Show the invoice total, amount received and outstanding balance in the billing system. Avoid marking a visit paid merely because a payment link was sent. Reconcile a payment only after the payment provider confirms it.

## Review mismatches
Create a daily list of completed visits without invoices and payments without matching invoices. Assign exceptions to a billing owner. Use test invoices to verify refunds and corrections before enabling automatic updates.

## Worked example

A visit is marked complete and an invoice is created for the approved amount. A partial payment arrives later. The billing record retains the outstanding balance while the appointment remains complete. The reconciliation queue flags a payment with no matching invoice.

---

Explore [GoviStudio’s business systems and custom automation](https://www.govistudio.com/what-we-build/).

*This article was prepared with AI assistance. Examples are illustrative.*
