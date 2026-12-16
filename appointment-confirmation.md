# Designing Appointment Confirmations That Staff Can Trust

*Clinic operations · GoviStudio knowledge library*

A confirmation workflow should answer one question clearly — is the slot reserved, requested or still awaiting approval? Patients and reception need the same answer.

## Separate request from confirmation
When a patient chooses a time, check the scheduling system for availability. If staff approval is required, send a message saying the request is pending. Send the confirmation only after the booking is accepted. Include the date, local time and a simple way to request a change.

## Handle changes deliberately
If the patient changes the appointment, update the original booking or cancel it before creating a replacement. Store the booking reference with each message. This makes it possible to explain which appointment a reminder refers to.

## Test awkward cases
Try a slot taken by another patient, a rejected request and a reschedule after a reminder has been queued. The expected result is one current booking and no reminder for the old slot. Review exceptions with reception before expanding the workflow.

## Worked example

A patient requests Tuesday at 10:00, but the practitioner has not approved the slot. Send a request acknowledgement. When reception approves, send the confirmed time. If approval fails, offer a staffed contact route rather than leaving the request in limbo.

---

Explore [GoviStudio’s business systems and custom automation](https://www.govistudio.com/what-we-build/).

*This article was prepared with AI assistance. Examples are illustrative.*
