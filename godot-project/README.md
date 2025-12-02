# Godot Project - Away with the Tide

This directory will contain the final game implementation using **Godot 4.x**.

## Setup Instructions

### Prerequisites
1. Install [Godot 4.x](https://godotengine.org/download) (4.2 or later recommended)
2. Ensure GDScript knowledge or refer to [official docs](https://docs.godotengine.org/)

### First-Time Setup
1. Open Godot Engine
2. Click **"Import"**
3. Navigate to this `godot-project/` folder
4. Select `project.godot` file (once created)
5. Click **"Import & Edit"**

## Expected Project Structure

```
godot-project/
├── project.godot        # Godot project file
├── scenes/              # All game scenes
│   ├── main/           # Main game scene
│   ├── tide_manager/   # Tide cycle controller
│   ├── crab/           # Player character
│   ├── buildings/      # Building prefabs
│   └── ui/             # User interface
├── scripts/            # GDScript files
│   ├── tide_logic.gd   # Tide cycle mechanics
│   ├── crab.gd         # Player movement & interaction
│   ├── building.gd     # Building base class
│   └── scrap.gd        # Scrap collection system
├── assets/             # In-game assets (or symlink to ../assets/)
└── README.md           # This file
```

## Game Architecture

### Core Systems

#### 1. **Tide Manager** (`tide_logic.gd`)
Handles the 4-stage tide cycle:
- `LOW_TIDE` - Building phase
- `FLOOD_TIDE` - Warning phase
- `HIGH_TIDE` - Survival phase
- `EBB_TIDE` - Collection phase

#### 2. **Crab Controller** (`crab.gd`)
- Ground-based movement (no swimming!)
- Building placement
- Scrap collection

#### 3. **Building System** (`building.gd`)
- Health tracking
- Tide damage calculation
- Converts to scrap on destruction

#### 4. **Scrap Management** (`scrap.gd`)
- Persistent resource tracking
- Collection mechanics

## Development Guidelines

### GDScript Coding Standards

```gdscript
# Good: snake_case variables
var tide_level: float = 0.0
var crab_position: Vector2

# Bad: camelCase or PascalCase for variables
var tideLevel: float = 0.0
var CrabPosition: Vector2

# Good: Explain WHY, not HOW
# Prevent building in subtidal zone because crab needs stable ground
if zone == SUBTIDAL:
    return false

# Bad: Obvious comment
# Check if zone equals subtidal
if zone == SUBTIDAL:
    return false
```

### Scene Naming
- Use `PascalCase` for scene names: `TideManager.tscn`, `CrabPlayer.tscn`
- Use `snake_case` for script files: `tide_manager.gd`, `crab_player.gd`

## Development Checklist

### Phase 1: Core Mechanics
- [ ] Create project structure and base scenes
- [ ] Implement tide cycle state machine
- [ ] Add crab movement (ground-based only)
- [ ] Basic building placement system

### Phase 2: Building System
- [ ] Create building prefab template
- [ ] Implement building health & destruction
- [ ] Add scrap spawning on destruction
- [ ] Building collision with tide

### Phase 3: Zone System
- [ ] Define 3 zones (Subtidal, Intertidal, Spray)
- [ ] Zone-specific building rules
- [ ] Visual zone indicators

### Phase 4: Progression
- [ ] Card collection system
- [ ] Resource persistence between runs
- [ ] Upgrade mechanics

## Testing

Run the game by pressing **F5** or clicking the **Play** button in Godot.

For scene-specific testing:
- Press **F6** to run current scene
- Use debug mode for tide cycle testing

## Resources

- [Godot 4.x Docs](https://docs.godotengine.org/en/stable/)
- [GDScript Style Guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html)
- [Game Design Doc](../docs/game_design.md)

---

*This project is currently in planning phase. Check back after prototype completion!*
