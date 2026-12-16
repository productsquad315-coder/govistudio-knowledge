# Preventing Double Bookings Across Clinic Calendars

*Clinic operations · GoviStudio knowledge library*

Two calendars can each appear correct while disagreeing about the same slot. The safest starting point is to decide which system owns the booking.

## Pick one source of truth
Document where a booking is created, changed and cancelled. Other calendars can display a copy. If staff can edit multiple systems, define how conflicts are resolved and who approves exceptions.

## Check before confirming
When a request arrives, recheck the authoritative calendar immediately before reserving the slot. Use a stable booking reference to match updates. If a sync fails, queue the update for retry and flag the booking for staff review.

## Test concurrent requests
Submit two requests for the same slot in a test environment. Only one should be confirmed. Also test cancellation and a delayed sync so an old event cannot recreate a cancelled appointment.

## Worked example

Two receptionists request the last available slot at the same time. The booking service accepts one reservation and rejects the other with a clear conflict. The second receptionist can then offer another time without issuing a false confirmation.

---

Explore [GoviStudio’s business systems and custom automation](https://www.govistudio.com/what-we-build/).

*This article was prepared with AI assistance. Examples are illustrative.*
