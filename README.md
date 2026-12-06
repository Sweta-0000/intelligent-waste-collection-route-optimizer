# EcoRoute — Intelligent Waste Collection Route Optimizer

A responsive academic prototype for monitoring waste-bin fill levels and planning a collection sequence. Built with plain HTML, CSS and JavaScript, so it runs locally without installing packages or configuring a server.

## Features
- Operations dashboard with bin count, priority count and average fill level
- Bin register: add locations, update fill percentage and remove bins
- Automatic priority detection at **75% fill**
- Route planner using a nearest-neighbour heuristic and sample coordinates
- Estimated route distance, suggested stop order and print support
- Fill-level report with CSV export
- Responsive layout for desktop and mobile

## Run in VS Code
1. Download or clone this repository.
2. Open the project folder in VS Code.
3. Open `index.html` in a browser. Recommended: use the **Live Server** extension and click **Go Live**.
4. No npm, Python packages, API keys or database are required.

## Project structure
```
intelligent-waste-collection-route-optimizer/
├── index.html
├── README.md
└── LICENSE
```

## Route algorithm
The demo selects bins with fill level >= 75%, starts at the selected depot, repeatedly visits the nearest unvisited priority bin, and returns to the depot. Distance is calculated from illustrative planar coordinates. This is a transparent baseline heuristic, not a guaranteed globally shortest route.

## Important limitations / next steps
- Data is held in browser memory and resets on refresh.
- Locations and coordinates are illustrative, not live sensor or GPS data.
- Distance is an estimate based on straight-line distance, not road distance.
- For deployment, add a persistent database, authenticated roles, validated GPS coordinates, a road-routing service, vehicle capacity constraints and live sensor integration.
- Do not use the demo's illustrative map or distance for real-world dispatch.

## License
MIT
