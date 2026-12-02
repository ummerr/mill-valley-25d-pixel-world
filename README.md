# Mill Valley 2.5D — Cozy Pixel World

An interactive, self-contained 2.5D pixel-art world of **Mill Valley, California** modeled directly from real landmark photographs and faithful local geography beneath **Mount Tamalpais**.

## Landmarks Included (with Side-by-Side Real Photos)

1. **The Depot Café & Bookstore** (`87 Throckmorton Ave`) — 1929 terracotta-roofed Mission train depot with its five iconic burgundy arched dome awnings and brick Depot Plaza.
2. **Lytton Square & 1929 Firemen's Clock** (`Throckmorton & Miller Ave`) — Triangular redwood island, working live-time vintage street clock, and Dipsea Race starting line.
3. **Mill Valley City Hall & Fire Station** (`26 Corte Madera Ave`) — 1936 Tudor Revival white stucco bell tower with copper-domed cupola and red-brick firehouse housing Engine #6.
4. **Sweetwater Music Hall** (`19 Corte Madera Ave`) — 1903 Masonic Lodge facade with slate-gray parapet brackets, black script awning, stone-walled patio, and Edison string lights.
5. **Mill Valley Market** (`12 Corte Madera Ave`) — Tudor Revival family market (est. 1929) with hunter-green & gold signage and sidewalk heirloom produce baskets.
6. **The Outdoor Art Club** (`1 W. Blithedale Ave`) — Bernard Maybeck's 1904 redwood-shingle clubhouse with three eyebrow dormers, seafoam-teal French doors, and wisteria pergola.
7. **Old Mill Park & 1834 Reed Sawmill** (`64 Cascade Dr`) — Hand-hewn timber sawmill reconstruction beside Cascade Creek, twin coast redwoods, and arched wooden footbridge.
8. **The Dipsea Stairs & Mt. Tam Overlook** (`Cascade Dr & Marion Ave`) — Climbable timber steps ascending through redwoods to `Elev 414 ft` overlooking Mount Tamalpais.
9. **Mill Valley Public Library** (`375 Throckmorton Ave`) — 1966 redwood-and-glass lodge with glowing floor-to-ceiling grid windows, fireplace hearth, and creekside reading deck.
10. **Mill Valley Lumber Yard** (`129 Miller Ave`) — Restored 1892 barn-red lumber shed, sunlit courtyard with honey-wood Adirondack chairs, white umbrellas, and Edison fairy lights.

## Controls & Interactive Features

| Control | Action |
|---|---|
| `WASD` / Arrows / Click / Touch D-Pad | Walk & explore Mill Valley |
| `Shift` | Sprint |
| `Space` | Jump (2.5D Z-gravity & elevation physics) |
| `E` or Click Landmark | Open Side-by-Side Real Photo vs. Pixel Art Field Guide & trigger landmark interaction |
| `B` | Toggle Marin Gravel Bike mode |
| `R` | Ring brass bicycle bell (waves locals & scatters sparrows) |
| `F` | Launch floating paper boats in Old Mill Creek or toss sourdough crumbs to birds |
| `M` | Open Field Guide Passport & Fast-Travel Map |

Also includes a kickable 2.5D physics ball in Depot Plaza, the Dipsea Race Sprint Timer, a procedural Web Audio soundscape (with live Sweetwater acoustic jam), and 4 Marin atmosphere presets (**Fog**, **Sun**, **Dusk**, **Night**).

## Run Locally

Because `index.html` is completely self-contained (with embedded compact WebP reference photos and procedural pixel-art sprites), just open `index.html` directly in any modern browser or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
