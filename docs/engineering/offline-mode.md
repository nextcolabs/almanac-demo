# Offline mode

## Goal
Field crews can see and change the day's events with no signal, and their changes sync when they're back online.

## Plan

1. Keep the next 14 days of events on the device.
2. Save offline changes in order, on the device.
3. When the device is back online, send the saved changes to the sync engine in order.
4. If someone else changed the same event, keep both and ask the person which one to keep.

## Open questions
- How many days should the phone keep? 7 may be too few for weekly planners.
