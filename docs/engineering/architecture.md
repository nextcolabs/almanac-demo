# Architecture

## Pieces
- **Web app:** React, served from the edge.
- **iPad and iPhone apps:** Swift, sharing one sync library.
- **Sync engine:** keeps every calendar in step across devices. Each change is a small event, applied in order.
- **Database:** one database per team, so no team can see another team's data.

## How a change travels
1. A person moves an event on their phone.
2. The app sends the change to the sync engine.
3. The sync engine saves it and sends it to every other device on the team within a second.
