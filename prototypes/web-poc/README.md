# Web Prototype (Proof of Concept)

This directory contains the HTML5/JavaScript prototype for **Away with the Tide**.

## Purpose

The web prototype is a **rapid proof-of-concept** to test core gameplay mechanics before committing to full Godot development. It focuses on:

1. **Tide Cycle Mechanics** - Testing the 4-stage cycle timing
2. **Building Placement** - Grid-based construction system
3. **Scrap Persistence** - Validating the "destroyed buildings → scrap" loop
4. **Zone Rules** - Testing different zone behaviors

## Mobile Support (iOS & Android)

This prototype is optimized for mobile devices and can be installed as a Progressive Web App (PWA).

### iOS Setup (Add to Home Screen)

Follow these steps to run the prototype as a standalone app on your iPhone or iPad:

#### Quick Start
1. Open **Safari** on your iOS device
2. Navigate to the prototype URL (e.g., `http://localhost:8000` or hosted URL)
3. Tap the **Share** button (square with arrow pointing up) at the bottom of the screen
4. Scroll down and tap **"Add to Home Screen"**
5. Give it a name (default: "Away with the Tide") and tap **"Add"**
6. Find the app icon on your home screen and tap to launch!

#### Detailed Walkthrough

##### Step 1: Host the Prototype
Before adding to your home screen, you need to serve the files:

**Option A: Local Network (for testing)**
```bash
# On your computer, navigate to the web-poc folder
cd prototypes/web-poc

# Start a local server (Python 3)
python -m http.server 8000

# Or with Node.js
npx serve -p 8000

# Find your computer's local IP (e.g., 192.168.1.100)
# On macOS: ipconfig getifaddr en0
# On Windows: ipconfig | findstr IPv4
```

Then on your iOS device, open Safari and navigate to:
`http://YOUR_COMPUTER_IP:8000`

**Option B: GitHub Pages (for sharing)**
1. Push the prototype to a GitHub repository
2. Enable GitHub Pages in Settings → Pages
3. Access via `https://yourusername.github.io/repo-name/prototypes/web-poc/`

**Option C: Deploy to Netlify/Vercel**
Simply drag and drop the `web-poc` folder to deploy.

##### Step 2: Add to Home Screen
1. Open **Safari** (Chrome/Firefox don't support iOS home screen apps)
2. Navigate to your prototype URL
3. Wait for the page to fully load
4. Tap the **Share** button (bottom center on iPhone, top right on iPad)
5. Scroll the action sheet and tap **"Add to Home Screen"**
6. Optionally customize the app name
7. Tap **"Add"** in the top right corner

##### Step 3: Launch the App
- Find the "Away with the Tide" icon on your home screen
- Tap to launch—it runs fullscreen without Safari's browser UI!
- The app works offline once loaded

### Android Setup

1. Open **Chrome** on your Android device
2. Navigate to the prototype URL
3. Chrome will show an "Add to Home screen" banner, or:
   - Tap the **three-dot menu** → **"Add to Home screen"**
4. Confirm and the app will appear on your home screen

### Generating App Icons

The prototype includes placeholder icon references. To create actual icons:

1. Navigate to `icons/` folder
2. Edit `icon.svg` if you want to customize the design
3. Use the instructions in `icons/README.md` to generate PNGs
4. Recommended: Use [RealFaviconGenerator](https://realfavicongenerator.net/)

## Getting Started (Desktop)

### Option 1: Simple File Open
1. Open `index.html` directly in your web browser
2. No build tools or server required!

### Option 2: Local Server (Recommended)
If you encounter CORS issues or want hot-reloading:

```bash
# Python 3
python -m http.server 8000

# Node.js (if you have npm)
npx serve

# Then visit: http://localhost:8000
```

## File Structure

```
web-poc/
├── index.html       # Main HTML file (mobile-optimized)
├── manifest.json    # PWA manifest for home screen install
├── icons/           # App icons
│   ├── icon.svg     # Vector source icon
│   └── README.md    # Icon generation instructions
├── style.css        # Grid layout and tide visuals (planned)
├── game.js          # Core game logic (planned)
├── tide.js          # Tide cycle controller (planned)
├── buildings.js     # Building system (planned)
└── README.md        # This file
```

## Tech Stack

- **HTML5** - Semantic markup
- **CSS Grid** - Zone-based layout
- **Vanilla JavaScript** - No frameworks (keeps it simple)
- **LocalStorage** - Save scrap between sessions

## Planned Features

### MVP (Minimum Viable Prototype)
- [x] Display 3 zones (Subtidal, Intertidal, Spray)
- [x] Mobile-responsive layout
- [x] Touch event support for iOS/Android
- [x] PWA support (Add to Home Screen)
- [ ] Tide cycle timer (4 stages)
- [ ] Click to place buildings
- [ ] Buildings take damage during high tide
- [ ] Destroyed buildings drop scrap
- [ ] Collect scrap during ebb tide

### Nice-to-Have
- [ ] Building types (wall, tower, etc.)
- [ ] Visual tide animation
- [ ] Sound effects
- [ ] Save/load game state
- [ ] Haptic feedback on supported devices

## Development Notes

### Coding Guidelines
```javascript
// Good: snake_case for variables (matches GDScript convention)
let tide_level = 0;
let crab_position = { x: 0, y: 0 };

// Good: Meaningful comments explaining game logic
// Crab can't build in subtidal zone because it's always underwater
if (zone === 'subtidal') {
    return false;
}

// Bad: Obvious comment
// Check if zone is subtidal
if (zone === 'subtidal') {
    return false;
}
```

### Referencing Game Design
Always check `../docs/game_design.md` when implementing mechanics:
- Tide stages: LOW → FLOOD → HIGH → EBB
- Crab cannot swim (walks on ocean floor)
- Scrap is core mechanic (nothing is wasted)

## Testing the Prototype

### Test Cases
1. **Tide Cycle**: Verify all 4 stages occur in sequence
2. **Building Placement**: Ensure buildings can only be placed in valid zones
3. **Destruction**: Buildings should break at high tide and spawn scrap
4. **Collection**: Scrap should be collectable during ebb tide
5. **Persistence**: Closing and reopening should restore scrap count

### Known Limitations
- No graphics (placeholder colored divs)
- Simplified physics
- Single building type
- No card system (Godot-phase feature)

## Success Criteria

The prototype is successful if:
- The tide cycle feels engaging (not too fast/slow)  
- Building → Destruction → Scrap loop is satisfying  
- Zone-based gameplay makes strategic sense  
- Core mechanics are fun enough to justify full development  

## Next Steps

Once the prototype validates the core loop:
1. Document lessons learned
2. Create technical spec for Godot implementation
3. Archive prototype for reference
4. Begin Phase 2: Godot Development

---

*This is intentionally simple. Complexity comes later in Godot!*
