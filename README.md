# NYC Bus Planner

A personal static GitHub Pages dashboard for planning an Academy Bus Route 36 commute between Airport Plaza in Hazlet and Port Authority in New York City.

## What it includes

- Morning planning based on a latest desk-arrival time
- Normal (12-minute) and conservative (15-minute) drive profiles from home to Airport Plaza
- Configurable parking/walk, walking, and bus-arrival buffers
- Return planning from either an office-departure time or a target home-arrival time
- Separate Monday–Thursday and Friday schedules
- Settings stored locally in the browser

## Enable GitHub Pages

1. Open repository **Settings** → **Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`.
4. Click **Save**.

## Schedule source

The built-in timetable is based on Academy Bus Route 36 PDF schedules effective September 1, 2026. Times are approximate and may change. Check Academy service notices before travel.

- Monday–Thursday: https://academybus.com/Uploads/CommuterPDFs/Route36toPort_Sept1_2026.pdf
- Friday: https://academybus.com/Uploads/CommuterPDFs/Route36toPort_Friday_Sept1_2026.pdf

## Updating schedules

Edit the `schedules` object in `index.html`. Northbound entries are `[Airport Plaza departure, Port Authority arrival]`; southbound entries are Port Authority departure times.