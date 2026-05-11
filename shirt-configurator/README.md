# Shirt Configurator

React + Fabric.js + Three.js (R3F + Drei) apparel configurator.  
Each panel has its own live Fabric canvas that feeds directly into Three.js as a CanvasTexture on the corresponding GLB mesh.

---

## Setup

```bash
npm install
npm run dev
```

Place your GLB at:
```
/public/models/shirt.glb
```

---

## GLB Requirements

Your `shirt.glb` must have **named mesh objects** that exactly match:

| Mesh name in GLB | Panel |
|---|---|
| `front`        | Front panel |
| `back`         | Back panel  |
| `left_sleeve`  | Left sleeve |
| `right_sleeve` | Right sleeve |

To verify mesh names in Blender:
- Open GLB → Outliner → check object names
- Rename if needed, re-export

To verify in code:
```js
scene.traverse(child => {
  if (child.isMesh) console.log(child.name)
})
```

---

## UV Map setup (optional but recommended)

Export UV layout images from Blender for each mesh:
```
UV Editor → UV → Export UV Layout → PNG
```

Place them at:
```
/public/uv/front.png
/public/uv/back.png
/public/uv/left_sleeve.png
/public/uv/right_sleeve.png
```

These are shown as faint guides behind the Fabric canvas so users can see where seams are.

---

## Architecture

```
shirt.glb
  └── mesh: front        ←── THREE.CanvasTexture(fabricCanvas_front)
  └── mesh: back         ←── THREE.CanvasTexture(fabricCanvas_back)
  └── mesh: left_sleeve  ←── THREE.CanvasTexture(fabricCanvas_left_sleeve)
  └── mesh: right_sleeve ←── THREE.CanvasTexture(fabricCanvas_right_sleeve)

Each fabric canvas:
  - Lives permanently in the DOM (hidden when not the active panel)
  - Has its own safe-area guide
  - Fires texture.needsUpdate = true on every edit (60ms debounce)
  - Users can add text (IText), images (PNG/SVG/JPG), and manipulate layers

Three.js / R3F:
  - Loads GLB via useGLTF (Drei)
  - On mount, traverses scene → finds each named mesh
  - Creates new THREE.CanvasTexture(fabricCanvas.getElement())
  - Sets mesh.material.map = canvasTexture
  - flipY = false (GLB UV origin differs from canvas origin)
  - OrbitControls with auto-rotate
  - Environment preset="studio" for realistic PBR lighting
```

---

## Sync flow

```
User edits on Fabric canvas
  → fabric canvas 'object:modified' fires
  → 60ms debounce
  → texture.needsUpdate = true
  → R3F render loop picks it up next frame
  → Three.js re-samples the canvas into GPU texture
  → 3D preview updates
```

No polling. No toDataURL(). Pure `CanvasTexture` — the GPU reads directly from the HTML canvas element.

---

## Adding more panels

Edit `src/utils/constants.js` → `PANELS` array:

```js
{
  id:       'collar',          // unique id
  label:    'Collar',          // display label
  meshName: 'collar',          // mesh name in GLB — must match exactly
  uvSize:   { w: 256, h: 256 },// Fabric canvas resolution (match UV island density)
  safeArea: { x: 28, y: 28, w: 200, h: 200 }, // safe print area in px
}
```

---

## Adding more product types (jacket, pants, etc.)

1. Add GLB to `/public/models/jacket.glb`
2. Add panel definitions to `PANELS` (or create separate `JACKET_PANELS`)
3. In `ShirtViewer.jsx`, switch GLB path based on `productType` prop
4. `useGLTF.preload()` each model

---

## File structure

```
src/
  components/
    Configurator.jsx   ← main layout + orchestration
    ShirtViewer.jsx    ← R3F canvas, GLB loader, CanvasTexture setup
    FabricPanel.jsx    ← all Fabric canvases (kept alive simultaneously)
    LayersPanel.jsx    ← layer list UI
    TextTool.jsx       ← text tool UI
    UploadTool.jsx     ← file upload UI
    ColorTool.jsx      ← garment color picker
  hooks/
    useFabricCanvases.js ← manages all Fabric instances + texture sync
  utils/
    constants.js       ← panels, colors, fonts, product types
```

---

## Key decisions

**Why keep all canvases alive simultaneously?**  
Three.js `CanvasTexture` holds a live reference to the HTML canvas element.  
If the canvas is removed from the DOM or destroyed, the texture breaks.  
By keeping all canvases always in the DOM (just hidden), all textures remain valid.

**Why `flipY = false` on CanvasTexture?**  
GLB/GLTF UV coordinates have Y=0 at bottom. HTML Canvas has Y=0 at top.  
`flipY = false` corrects this so artwork appears right-side up on the mesh.

**Why 60ms debounce instead of per-event?**  
`texture.needsUpdate = true` triggers a GPU upload on the next frame.  
Firing it every mouse-move event during drag causes excessive GPU uploads.  
60ms gives smooth visual feedback without thrashing.
