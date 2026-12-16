# Design Webhook Receivers for Duplicate Events

*Engineering · GoviStudio knowledge library*

A webhook sender may deliver an event more than once, especially after a slow response. A receiver should tolerate retries while keeping business actions consistent.

## Validate the sender
Follow the provider's documented verification procedure and reject invalid requests. Limit payload size and avoid logging secrets.

## Record event identity
Store the provider's event identifier before processing. Where possible, make the record and business update atomic. A duplicate should not repeat the action.

## Handle order and delay
Events can arrive late. Compare versions or retrieve the current state from the source when needed. Test duplicate and out-of-order delivery with synthetic events.

## Worked example

Deliver the same signed test event twice. The first delivery updates the record and stores the event identifier. The second is acknowledged without repeating the update. Then deliver an older event and verify it cannot overwrite the current state.

---

For more on the publisher’s software work, visit [GoviStudio](https://www.govistudio.com/).

*This article was prepared with AI assistance. Examples are illustrative.*
