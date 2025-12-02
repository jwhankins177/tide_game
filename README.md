# Away with the Tide

> A roguelite farming card collector where you play as a crab building defenses against the relentless tide.

## Game Concept

**Away with the Tide** is a unique blend of roguelite progression, resource management, and strategic building. You play as a crab trying to survive on a dynamic beach where the tide constantly threatens your creations.

### Core Loop
1. **Low Tide (Build)** - Construct defenses and structures
2. **Flood Tide (Warning)** - Prepare for the incoming water
3. **High Tide (Survival)** - Watch your buildings get battered
4. **Ebb Tide (Collection)** - Salvage scrap from destroyed structures

The twist? Your destroyed buildings become **scrap** that you can collect and reuse—nothing is truly wasted!

## Project Structure

```
Away-with-the-tide/
├── assets/              # Art, sounds, and other game assets
├── docs/                # Game design documentation
├── godot-project/       # Final game implementation (Godot 4.x)
├── prototypes/          # Early prototypes and proof-of-concepts
│   └── web-poc/         # HTML5/JS prototype
└── README.md            # You are here!
```

## Development Roadmap

### Phase 1: Prototype (Current)
- [ ] Build web-based proof-of-concept with HTML5/Vanilla JS
- [ ] Implement basic tide cycle mechanics
- [ ] Test core gameplay loop
- [ ] Validate "scrap" persistence system

### Phase 2: Godot Implementation
- [ ] Set up Godot 4.x project
- [ ] Port prototype mechanics to GDScript
- [ ] Create sprite-based graphics
- [ ] Implement card collection system

### Phase 3: Content & Polish
- [ ] Design building cards
- [ ] Add roguelite progression
- [ ] Sound effects and music
- [ ] Balancing and playtesting

## Tech Stack

- **Prototype**: HTML5, Vanilla JavaScript, CSS Grid
- **Final Game**: Godot 4.x, GDScript
- **Version Control**: Git

## Getting Started

### For Prototyping
Navigate to `prototypes/web-poc/` and open `index.html` in your browser (once created).

### For Godot Development
1. Install [Godot 4.x](https://godotengine.org/download)
2. Open the `godot-project/` folder in Godot
3. Read `godot-project/README.md` for setup instructions

## Documentation

- **[Game Design Document](docs/game_design.md)** - Full game mechanics and design philosophy
- **[Copilot Instructions](.github/copilot-instructions.md)** - AI coding guidelines

## Key Game Features

- **The Crab** - Your character can't swim! He walks on the ocean floor
- **Dynamic Tide** - 4-stage cycle affects gameplay
- **Building Destruction** - Structures break into collectible scrap
- **Zone-Based Map**:
  - **Subtidal Zone**: Always underwater (hard mode)
  - **Intertidal Zone**: Main building area (wet/dry cycles)
  - **Spray Zone**: Safe storage area

## Contributing

This is a personal/educational project, but suggestions are welcome! Please open an issue to discuss major changes.

## License

[MIT License](LICENSE) - Free to use and modify.

## Credits

Created by [SunnyVue-Labs](https://github.com/SunnyVue-Labs)

---

*"The tide waits for no crab."*
