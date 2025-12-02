# App Icons

This directory contains the app icons for the Away with the Tide web prototype.

## Icon Source

The base icon is `icon.svg` - a vector graphic featuring the game's crab mascot.

## Generating PNG Icons

To generate all required PNG sizes from the SVG source, you can use tools like:

### Using ImageMagick (command line)
```bash
# Install ImageMagick if needed
# brew install imagemagick (macOS)
# apt-get install imagemagick (Linux)

# Generate all sizes
for size in 72 96 128 144 152 167 180 192 384 512; do
  convert -background none -resize ${size}x${size} icon.svg icon-${size}.png
done

# Generate Apple Touch Icons
convert -background none -resize 152x152 icon.svg apple-touch-icon-152.png
convert -background none -resize 167x167 icon.svg apple-touch-icon-167.png
convert -background none -resize 180x180 icon.svg apple-touch-icon-180.png
```

### Using Inkscape (command line)
```bash
for size in 72 96 128 144 152 167 180 192 384 512; do
  inkscape icon.svg --export-filename=icon-${size}.png -w ${size} -h ${size}
done
```

### Online Tools
- [RealFaviconGenerator](https://realfavicongenerator.net/)
- [PWA Asset Generator](https://progressier.com/pwa-icons-and-splash-screen-generator)

## Required Icon Sizes

### Standard PWA Icons
- `icon-72.png` - 72x72
- `icon-96.png` - 96x96
- `icon-128.png` - 128x128
- `icon-144.png` - 144x144
- `icon-152.png` - 152x152
- `icon-192.png` - 192x192
- `icon-384.png` - 384x384
- `icon-512.png` - 512x512

### Apple Touch Icons (iOS)
- `apple-touch-icon-152.png` - 152x152 (iPad)
- `apple-touch-icon-167.png` - 167x167 (iPad Pro)
- `apple-touch-icon-180.png` - 180x180 (iPhone)

## Splash Screens (Optional)

For iOS splash screens, generate images at these resolutions:
- `splash-640x1136.png` - iPhone 5
- `splash-750x1334.png` - iPhone 6/7/8
- `splash-1242x2208.png` - iPhone 6+/7+/8+
- `splash-1125x2436.png` - iPhone X/XS
- `splash-1170x2532.png` - iPhone 12/13/14

---

*Note: PNG files are not included in git. Generate them locally using the SVG source.*
