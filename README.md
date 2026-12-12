# 🌸 flower-ks: 3D Botanical Point-Line Flowers

Interactive 3D flowers drawn from thousands of glowing points and fine lines, rendered in real time with WebGL. Each flower blooms open when you select it and sways gently in a soft breeze.

The whole thing is a single HTML file, with no libraries and no build step.

## 🌼 Flowers

| # | Flower |
|---|--------|
| 1 | **Peony** (soft coral-pink, cupped petals, orange stamens) |
| 2 | Lily |
| 3 | Rose |
| 4 | Red Spider Lily |
| 5 | Sunflower |
| 6 | Lavender |
| 7 | Hydrangea |
| 8 | Mixed Bouquet (with a peony in front) |

## ▶️ Run it

**Quickest:** open `botanical-point-lines.html` in a modern browser (Chrome, Edge, Firefox or Safari).

**With a local server** (recommended if the page shows up blank):

- **VS Code:** install the **Live Server** extension, open this folder, right-click `botanical-point-lines.html` and choose **Open with Live Server**.
- **Terminal:** run `npx serve .` (or `python -m http.server`) in this folder, then open the address it prints.

## 🎮 Controls

- **Switch flowers:** click the buttons at the bottom, use the **← / →** arrow keys, or press **1** to **8**
- **Look around:** move the mouse, or drag with one finger on a phone
- **Zoom:** scroll the mouse wheel, or pinch with two fingers
- **Pause / resume the wind:** **Space**

## 🛠️ How it works

Every flower is built in plain JavaScript from math-based petal surfaces. Thousands of points are scattered across each surface and shaded by a fixed light direction. Short "hair" lines along the petal edges and faint connecting lines add the sketch-like look. A WebGL vertex shader adds the blooming animation and the wind movement.

To add a new flower, write a `build…Scene()` function, register it in `FLOWER_META`, and add a button to the `#ui` nav.
