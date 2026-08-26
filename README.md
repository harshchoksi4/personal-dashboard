# Personal Dashboard

A collection of small, static personal tools published with GitHub Pages.

## Live site

- Dashboard: https://harshchoksi4.github.io/personal-dashboard/

## Tools

| Tool | Description | Live URL |
| --- | --- | --- |
| NYC Bus Planner | Plans an Academy Bus Route 36 commute between Airport Plaza, Hazlet and Port Authority, NYC. | https://harshchoksi4.github.io/personal-dashboard/nyc-bus-planner/ |

## Project structure

```text
personal-dashboard/
├── index.html                    # Dashboard landing page
├── nyc-bus-planner/
│   └── index.html                # NYC Bus Planner
└── README.md
```

## Add a new tool

1. Create a folder with a short lowercase name, for example `race-planner`.
2. Add an `index.html` file inside that folder.
3. Commit the new file to the `main` branch.
4. Add a card and link for the new tool in the root `index.html`.
5. GitHub Pages will publish it at:

   ```text
   https://harshchoksi4.github.io/personal-dashboard/race-planner/
   ```

## GitHub Pages

This repository is configured to publish from the `main` branch and the root folder. Check **Settings → Pages** if the site does not update after a few minutes.

## NYC Bus Planner schedule note

The Bus Planner contains Academy Bus Route 36 timetable data based on schedules effective September 1, 2026. Scheduled times are approximate and can change; always check Academy Bus service notices before travel.
