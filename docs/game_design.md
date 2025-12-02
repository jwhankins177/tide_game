# Tides - Game Design Document
Core Concept
Type: Roguelite, Farming, Card Collector. Core Loop: Build defenses during low tide -> Survive high tide -> Collect scrap from destroyed buildings -> Upgrade -> Repeat.

The World
Main Character: A Crab.

Setting: A beach with dynamic water levels.

Goal: Survive as long as possible; "beat" the tide stages.

Zones (The Map)
Subtidal Zone: Always submerged. Hard difficulty.

Intertidal Zone: Wet/Dry cycles. Main building area.

Spray Zone: Safe zone (mostly). Storage area.

Mechanics
Persisting Parts: When buildings are destroyed by the tide, they break into parts (Scrap).

Tide Cycle: Low Tide (Build phase) -> Flood Tide (Warning) -> High Tide (Survival phase) -> Ebb Tide (Collection phase).

## Coding Rules
**Variable Names**: Use `snake_case` for GDScript (e.g., `tide_level`, `crab_position`).

**Comments**: Explain the "Why", not the "How".

**Context**: Always reference this game design document when creating game logic.

## Game Specifics
- When implementing "Tide Logic", refer to the 4 stages: Low, Flood, High, Ebb.
- The "Crab" cannot swim; he walks on the bottom of the ocean.

# Tides - Game Design Document

## 1. High-Level Concept
**Title:** Tides
**Genre:** Roguelite / Farming / Card Collector / Tower Defense
**Platform:** Mobile (POC via Web App)
**Protagonist:** A Crab living on the beach.

## 2. The Core Loop
The game is played in "Days." Each day follows the Tidal Cycle.
1.  **Low Tide (Prep Phase):** The beach is accessible. The player places structures (Sandcastles, Walls, Resource Collectors) on the grid.
2.  **Flood Tide (The Threat):** The water level rises. The playable grid shrinks.
3.  **High Tide (The Event):** The tide attacks structures.
    * *Mechanic:* Logic check: `Structure Defense` vs `Tide Power`.
    * *Outcome:* If Defense < Tide, the structure is destroyed.
4.  **Ebb Tide (The Harvest):** The water recedes.
    * **Critical Mechanic:** Destroyed structures do not vanish; they turn into **Scrap**.
    * Player collects Scrap to buy better cards/upgrades for the next day.

## 3. The World (The Grid)
The map is a grid divided into vertical zones:
* **Spray Zone (Top Rows):** Safe from most tides. Used for storage/base.
* **Intertidal Zone (Middle Rows):** The main gameplay area. Cycles between wet (dangerous) and dry (buildable).
* **Subtidal Zone (Bottom Rows):** Always dangerous. High risk, high reward resources.

## 4. The Prototype (POC) Goal
* A simple HTML/JS grid (10x10).
* Click to place a "Building" (Brown square).
* A button to "Start Tide".
* "Water" (Blue squares) moves up the grid.
* If Water hits Building -> Building turns into "Scrap" (Gray square).
* Click Scrap to collect +1 Resource.