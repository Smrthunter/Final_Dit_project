HOUSEHOLD WATER MONITOR - GITHUB PAGES PROTOTYPE

Open index.html in a modern browser to run locally. No XAMPP, PHP or SQL database is needed.

To publish:
1. Sign in to GitHub and create a new PUBLIC repository, e.g. household-water-monitor.
2. Upload index.html to the repository root.
3. Open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait for GitHub Pages to publish and open the URL shown there.

Features: tank registration (cylinder/rectangle), capacity estimate, manual water-height readings, estimated volume, possible supply/consumption classification, low-water warnings, daily allocation estimate, CSV export.

Limitations: readings are manual, not from a physical IoT sensor. Data is stored only in this browser/device using localStorage; it is not shared across users or devices and can be lost if browser data is cleared. The event classification uses a 2% tank-capacity tolerance and must be tested.

Academic note: confirm with the supervisor whether a manually entered software prototype is acceptable while the approved title says IoT-based. Do not describe manual readings as automatic sensor readings.
