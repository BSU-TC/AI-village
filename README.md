# AI Village

An interactive 3D "future village" website for **IN-SPARK at Ball State Teachers College**. Each building is a section:

| Building | Section |
|---|---|
| Help Desk | Ask a Question |
| Town Square | About IN-SPARK |
| PLC Hall | Updates and Communities |
| Bridge Station | The IN-SPARK Network |

Four more sections (What Only Teachers Can Do, Assignment Remix Lab, Show Your Prompts, Human-in-the-Loop Feedback) are kept in the code but hidden for now. To bring one back, remove its id from the `HIDDEN` list near the top of the script in `index.html`. Their buildings stay in the village as scenery.

Built as a single `index.html` with three.js (loaded from a CDN). Drag to look around, zoom with scroll or pinch, and tap a building or its sign to open a section.

Prototype v0.2. Questions and bookings are saved only in the visitor's own browser for now.

## View it

Turn on GitHub Pages (Settings > Pages > Deploy from branch > `main`, folder `/ (root)`). The site will then be at `https://bsu-tc.github.io/AI-village/`.
