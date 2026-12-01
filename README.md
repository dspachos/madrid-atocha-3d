# Madrid Puerta de Atocha — 3D Architectural Presentation

An interactive, single-file Three.js 3D architectural and engineering presentation of **Estación de Madrid-Puerta de Atocha-Almudena Grandes**.

**Live Preview:** https://dspachos.github.io/madrid-atocha-3d/

## Highlights

- **8-Chapter Historical & Engineering Deep Dive:**
  1. **1851 Origins (*Estación de Mediodía*)** — Madrid's first railway gateway
  2. **1892 Grand Brick & Iron Portal** — Neoclassical facade, glazed tympanum, and live animated clock
  3. **Alberto de Palacio's Iron Vault** — Hinged De Dion wrought-iron trusses with an animated load-path sweep
  4. **1992 Rafael Moneo Expansion** — Cylindrical brick rotunda, square campanile, and hypostyle "umbrella" canopy
  5. **Tropical Botanical Ecosystem** — 4,000 m² indoor conservatory with swaying royal palms, sunlit beams, and rippling pond
  6. **AVE Terminal & Radial Network** — Aerodynamic high-speed trains arriving, dwelling, and departing
  7. **Living Station Engineering** — Concourse galleries, walking passengers, and live cycling LED departure boards
  8. **Future *Atocha Pasante* & Twilight Finale** — Translucent ground cutaway revealing the subterranean tunnels linking Chamartín
- **Dynamic Lighting:** Smooth per-slide transitions (`Morning` → `Daylight` → `Golden Hour` → `Twilight`) plus manual overrides.
- **Zero Build Step:** Self-contained `index.html` loading Three.js via ES module `importmap`.

## Controls

| Input | Action |
| --- | --- |
| `←` / `→` or `Space` | Previous / Next chapter |
| `1` – `8` | Jump directly to a chapter |
| `O` | Toggle Free 3D Orbit exploration |
| `C` | Toggle Cinema Mode (hide HUD & callout pins) |
| `P` | Toggle Auto-Tour |

## Local Preview

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/`.
