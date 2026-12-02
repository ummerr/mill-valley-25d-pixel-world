# Mill Valley HD-2D — Interactive 3D Diorama World

A self-contained **Octopath Traveler–inspired HD-2D WebGL2** interactive 3D diorama of **Mill Valley, California**, modeled directly from real landmark photographs beneath **Mount Tamalpais**.

## HD-2D Engine Features

- **Real 3D Perspective Diorama Camera**: Telephoto 31° FOV tilt-shift diorama lens with smooth player follow, camera yaw orbit (`Q` / `C` or mouse drag), and scroll zoom.
- **Multi-Pass WebGL2 Rendering Pipeline**:
  - Real-time `1024×1024` PCF soft directional shadow map
  - 20 simultaneous dynamic 3D warm point lights (streetlamps, Depot windows, Sweetwater Edison bulbs, City Hall cupola & flashing Engine #6 beacon, Library fireplace, Lumber Yard fairy lights)
  - Crisp `GL_NEAREST` pixel-art architectural textures with micro-bump normal relief and HDR emissive maps
  - Dual-scrolling reflective shimmering water shader for Old Mill Creek / Arroyo Corte Madera
  - Volumetric diagonal redwood sunbeams (god rays) and twinkling twilight fireflies
  - Half-res selective HDR bloom + **tilt-shift depth-of-field bokeh** + ACES filmic tone mapping
- **11 Photo-Accurate 3D Landmarks** (with embedded real reference photographs in the in-game Field Guide):
  1. **The Depot Café & Bookstore** (`87 Throckmorton Ave`)
  2. **Lytton Square & 1929 Firemen's Clock** (`Throckmorton & Miller Ave`)
  3. **Mill Valley City Hall & Fire Station** (`26 Corte Madera Ave`)
  4. **Sweetwater Music Hall** (`19 Corte Madera Ave`)
  5. **Mill Valley Market** (`12 Corte Madera Ave`)
  6. **The Outdoor Art Club** (`1 W. Blithedale Ave`)
  7. **Old Mill Park & 1834 Reed Sawmill** (`64 Cascade Dr`)
  8. **The Dipsea Stairs & Mt. Tam Overlook** (`Cascade Dr & Marion Ave`)
  9. **Mill Valley Public Library** (`375 Throckmorton Ave`)
  10. **Mill Valley Lumber Yard** (`129 Miller Ave`)
  11. **Mill Valley Golf Course & 1919 Clubhouse** (`280 Buena Vista Ave` — Warner Canyon striped fairways, Porch 1919 veranda, parked golf cart, Warner Creek footbridge, twin bunkers & playable 3D Hole #2 Par-3 golf!)

## Controls

| Input | Action |
|---|---|
| `WASD` / Arrows / Click / Touch D-Pad | Walk & explore Mill Valley |
| `Shift` | Sprint |
| `Space` | Jump (3D gravity & elevation physics) |
| `E` or Click Prompt | Inspect real reference photograph & trigger landmark interaction |
| `B` | Toggle Marin Gravel Bike mode |
| `R` | Ring brass bicycle bell |
| `F` | Launch paper boats in Old Mill Creek or toss sourdough crumbs to sparrows |
| `Q` / `C` or Mouse Drag | Orbit 3D diorama camera |
| Scroll Wheel | Zoom in/out |
| `M` | Open Field Guide & Fast-Travel Map |

## Run Locally

Open `index.html` directly in any WebGL2-capable browser, or serve locally:

```bash
python3 -m http.server 8000
```
