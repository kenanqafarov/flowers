# Botanical Point-Lines Studio 🌸

Interactive 3D WebGL botanical visualization featuring **100 flower species** rendered with point clouds, gossamer filaments, and animated cilia.

**Live Demo:** [https://ulip-point-lines-sable.vercel.app](https://ulip-point-lines-sable.vercel.app)

## Features
- **100 Botanical Species:** Includes Stargazer Lily, Garden Rose, Red Spider Lily, Sunflower, Lavender, Hydrangea, Tulip, White Phalaenopsis Orchid, Sacred Lotus, Cherry Blossom, Peony, Dahlia, Bearded Iris, Poppy, Magnolia, Hibiscus, Calla Lily, Bird of Paradise, Bleeding Heart, Wisteria, Passionflower, King Protea, Rafflesia, and 75+ more.
- **Searchable Picker (`All (100)`):** Quickly browse or search any flower by name.
- **Direct Flower Links:** Open any species directly via `?flower=<id>`, for example:
  - White Orchid: `/?flower=orchid`
  - Tulip: `/?flower=tulip` (or `/tulip`)
  - Electric Pink-Blue Lily: `/?flower=pinkblue` (or `/pinkblue`)
  - Sacred Lotus: `/?flower=lotus`
  - Cherry Blossom: `/?flower=sakura`
- **Organic Bloom Transitions:** Staggered spiral unfurling animation when switching between flowers.

## Controls
- **Rotate / Tilt:** Move mouse or drag with touch
- **Zoom:** Mouse wheel or two-finger pinch
- **Switch Flowers:** Bottom pill bar, `All (100)` grid drawer, or `←` / `→` arrow keys
- **Pause / Resume Wind:** `Space`
- **Quick Select (1–9):** Number keys `1`–`9`

## Files
- `botanical-point-lines.html` — Main 100-flower WebGL studio
- `tulip.html` — Standalone Tulip Point-Lines scene
- `pinkblue.html` — Standalone Electric Pink & Cobalt Blue Lily scene
- `vercel.json` — Clean URL rewrites for Vercel deployment
