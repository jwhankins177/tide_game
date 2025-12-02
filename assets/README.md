# Assets Directory

This directory contains all visual and audio assets for **Away with the Tide**.

## Expected Structure

```
assets/
├── sprites/          # Sprite sheets and individual sprites
│   ├── crab/        # Crab character animations
│   ├── buildings/   # Structures and defenses
│   ├── environment/ # Beach, water, sand, etc.
│   └── ui/          # UI elements and icons
├── sounds/          # Sound effects
│   ├── ambient/     # Ocean, waves, wind
│   ├── sfx/         # Building, destruction, collection
│   └── ui/          # Button clicks, notifications
├── music/           # Background music tracks
└── fonts/           # Custom fonts (if needed)
```

## Asset Guidelines

### Sprites
- **Format**: PNG with transparency
- **Resolution**: Design for 1920x1080, scale down as needed
- **Style**: Pixel art or hand-drawn (TBD based on prototype)
- **Naming**: Use `snake_case` (e.g., `crab_walk_01.png`)

### Sounds
- **Format**: OGG (Godot-optimized) or WAV
- **Sample Rate**: 44.1kHz
- **Bit Depth**: 16-bit minimum
- **Naming**: Descriptive with action (e.g., `wave_crash_01.ogg`)

### Music
- **Format**: OGG (loopable)
- **Length**: 1-3 minutes per track
- **Mood**: Coastal, calming with tense elements for high tide

## Asset To-Do List

### Priority 1 (Prototype)
- [ ] Crab placeholder sprite
- [ ] Simple building sprites (3-4 types)
- [ ] Water/tide visual indicator
- [ ] Beach background

### Priority 2 (Full Game)
- [ ] Animated crab walk cycle
- [ ] Building destruction animations
- [ ] Scrap piece sprites
- [ ] Particle effects (water splashes, debris)

### Priority 3 (Polish)
- [ ] Background music (4 tracks for each tide phase)
- [ ] Sound effects library
- [ ] UI animations
- [ ] Seasonal/weather variants

## Tools & Resources

### Recommended Software
- **Sprite Creation**: Aseprite, GIMP, Photoshop
- **Sound Effects**: Audacity, SFXR
- **Music**: LMMS, FL Studio, Reaper

### Free Asset Resources
- [OpenGameArt.org](https://opengameart.org/)
- [Kenney.nl](https://kenney.nl/) (sprite packs)
- [Freesound.org](https://freesound.org/) (sound effects)

## Licensing

All custom assets created for this project are under the [MIT License](../LICENSE).

Third-party assets must be properly attributed in `CREDITS.md` (to be created).

---

*Note: This directory is currently empty. Assets will be added during development phases.*
