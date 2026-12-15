# 📐 FEM cantilever beam in AR

![FreeFEM](https://img.shields.io/badge/FreeFEM-4.15-2C2D72?style=flat-square)
![ParaView](https://img.shields.io/badge/ParaView-6.2-1a1b27?style=flat-square)
![Blender](https://img.shields.io/badge/Blender-4.5-F5792A?style=flat-square&logo=blender&logoColor=white)
![model-viewer](https://img.shields.io/badge/model--viewer-AR-4285F4?style=flat-square&logo=google&logoColor=white)

**▶ Live demo:** <https://infiinity.github.io/ar-mes-gorczyca/> — open it on a phone and tap **View in AR**.

A cantilever beam computed with the finite element method and shown in augmented reality in the browser.
Made for the *Virtual and Augmented Reality Lab* at Rzeszów University of Technology (PRz).

## 🔁 Pipeline

```
FreeFEM (3D linear elasticity)  →  ParaView (surface + von Mises colours)  →  Blender (scale, material, scene, animation)  →  <model-viewer> (web AR)
```

| Step | Tool | Result |
|---|---|---|
| 1. FEM model | FreeFEM | 100 × 10 × 10 mm steel beam, fixed at x = 0, load at the free end — 7381 nodes, 36 000 tetrahedra |
| 2. Post-processing | ParaView | outer surface (5200 triangles) coloured by von Mises stress → `wynik_01.ply` |
| 3. Preparation | Blender | scale to metres, vertex colours as material → `wynik_02.glb` |
| 4. Scene | Blender | wall at the fixed end and a force arrow → `wynik_03_scena.glb` |
| 5. Animation | Blender | deflection animated with shape keys → `wynik_04_animacja.glb` |
| 6. Web AR | model-viewer | `index.html` on GitHub Pages, Android (Scene Viewer) and iPhone (`.usdz`, Quick Look) |

## 📊 Results

| | FEM | Theory (Euler–Bernoulli) |
|---|---|---|
| Tip deflection | 0.894 mm | 0.952 mm |
| Max. stress (von Mises) | 287.6 MPa | 300 MPa |

The highest stress is at the fixed end, on the top and bottom edges, where the bending moment is the largest.

![ParaView screenshot](zajecia1_zrzut.png)

## 📁 Files

- `index.html` — page with the AR viewer, legend, description and hotspot
- `wynik_01.ply` — surface exported from ParaView
- `wynik_02.*`, `wynik_03_scena.*`, `wynik_04_animacja.*` — Blender files and GLB / USDZ exports
- `legenda.png` — stress colour scale

---

<sub>Patryk Gorczyca · Laboratorium rzeczywistości wirtualnej i rozszerzonej · PRz</sub>
