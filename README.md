# Smart Building Planner Pro

A standalone Civil Engineering / Building Planning dashboard built with vanilla HTML, CSS and JavaScript. It runs locally and stores your data in browser LocalStorage.

## Live Demo
https://anishsahgal2010.github.io/smart-building-planner-pro/

## Run it
1. Extract the ZIP.
2. Open the folder in VS Code.
3. Install/use **Live Server** (recommended) and open `index.html` with Live Server.
4. No npm install, backend, API key, or database setup is required.

## Features
- Dashboard: project KPIs, recent projects, status chart, activity log, quick calculators.
- Project CRUD: create, edit, delete, search, filter by status, sort by cost/area/date/name, progress tracking.
- Floor-plan designer: grid canvas, draw rooms by click-drag, room library, room selection/movement, properties editor, room color/label, delete, doors/windows markers, zoom, grid/label toggles, undo/redo, plan summary, SVG export, room CSV report.
- Cost estimator: area, floors, construction quality, location multiplier, contingency, GST, detailed cost breakup, saved estimate history.
- BOQ: quantity calculations and saved BOQ rows with CSV export.
- Project tasks: add tasks, assignee, due date, status, priority; toggle completion and delete.
- Material inventory: add/edit/delete, search, category filtering, sort, low-stock filtering, stock valuation.
- Civil calculators: unit converter, concrete mix quantities, brick quantity, paint, plaster, steel weight.
- Reports: projects, inventory, tasks, plan report, print, JSON backup/restore.
- Light/dark appearance, settings, autosave preference.

## Data and limitations
- Data is local to this browser/device. Use Backup JSON to move or protect it.
- The floor plan is a **conceptual 2D planner**, not a structural/architectural CAD package. Calculations are preliminary and use simplified assumptions. Verify dimensions, codes, load calculations, soil conditions, structural design, approvals and rates with qualified professionals before construction.
- Browser visual testing may be restricted by managed environments. The JavaScript syntax and project file integrity were checked; use Live Server on your machine for a full interactive test.
