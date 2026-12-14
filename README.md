# Tide List

A to-do list that only shows your tasks when the tide is out in Sydney Harbour. One HTML file, no server, no API key.

## Rules of the beach
- Tasks can be ticked off from 90 minutes before low tide to 90 minutes after. The water then takes 30 minutes to cover them.
- Anything left undone washes back up at the next low tide, more weathered.
- Tasks can be added at any time. They are saved in that browser only.

## Testing
Add `?at=2026-12-14T18:00` to the address to pretend it is that moment. Tasks and ticks made this way are saved like real ones.

## Data
Sea level from the Open-Meteo marine model (hourly, free for non-commercial use, CC BY 4.0). It is a model, not an official tide table.

## Not built yet
- Hosting (GitHub Pages), needed to use it on a phone.
- "Message in a bottle" links to drop a task on a friend's beach.
