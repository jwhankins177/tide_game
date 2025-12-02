# Copilot Instructions for Tides

## Tech Stack for Prototype
- **Language:** Vanilla JavaScript (ES6+), HTML5, CSS3.
- **Structure:** Single `index.html` file containing CSS and JS for rapid iteration.
- **Styling:** CSS Grid for the game map. CSS Variables for colors (Sand, Water, Scrap).

## Coding Style
- **Clarity:** Code should be simple and commented. We are prototyping logic, not production graphics.
- **State Management:** Use a simple global state object `gameState` to track:
  - `tideLevel` (0 to 10)
  - `resources` (Scrap count)
  - `grid` (Array of objects)

## Game Logic Rules (Refer to docs/game_design.md)
- **Grid System:** The board is a 10x10 grid. Rows 0-2 are Subtidal, 3-7 are Intertidal, 8-9 are Spray Zone.
- **Tide Logic:** When the tide rises, it covers rows starting from the bottom (Row 0) moving up.
- **Destruction:** If a "Building" node overlaps with a "Water" node, update the node state to "Scrap".