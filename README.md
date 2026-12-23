# Human Head • Persian interactive atlas

Open **index.html** directly in a modern WebGL 2 browser. The file embeds the Three.js renderer, OrbitControls, the Persian Vazirmatn variable font, geometry, lighting, catalogue and credits. It needs no runtime server or internet connection. External links in the credits open only on request.

The interface is Persian and right-to-left. The visual reference is [BuBBliK's Human Head preview](https://uidiscovery.com/motionsites/prompts/p167), which presents a still image and a prompt. The application is an independent implementation. Typography, placement of controls, grouping, colours and interactions reflect the Persian brief and the available data. The mobile layout uses a drawer.

## Use

- Select the moon or sun beside search to switch between light and dark themes. The atlas starts in light mode and remembers the selection when local storage is available. The wireframe and PNG background follow the theme. Anatomy colours and camera position stay unchanged.
- Drag to rotate. Use the wheel or pinch to zoom. Hold Shift while scrolling to change the separation level.
- Use the top left search field with Persian names or the source English IDs. Open a row on the right to explore its contents. Use the breadcrumb or parent button to go back. Switches change visibility. The opacity slider affects the current group.
- Click a mesh to inspect it, focus on it, hide it, isolate it or open its parent. Restore all returns to the complete head and clears visibility and opacity changes. Undo restores the previous atlas state. Camera drags are independent of undo.
- The inspector shows the Persian name, English name and a short Persian note on the function or anatomical role of each selectable structure. Notes for paired structures are shared. The glossary covers nerves and cortical structures using [OpenStax](https://openstax.org/books/anatomy-and-physiology/pages/13-4-the-peripheral-nervous-system) and [NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK542179/), with additional references for [head anatomy](https://www.kenhub.com/en/library/anatomy/head-anatomy), [the eye](https://www.kenhub.com/en/library/anatomy/eye-anatomy) and [venous sinuses](https://www.ncbi.nlm.nih.gov/books/NBK482257/).
- The lower slider moves through assembled, major group, subgroup and individual views. Each exploded cell is scaled for visibility. Page controls appear on large sets. The camera strip provides projection, orientation, zoom and labels.
- Use the cut controls for open sagittal, axial and coronal display cuts. These do not simulate scans. The display menu contains natural, porcelain, wireframe and transparent materials plus a PNG preview and download. The export captures the 3D view and attribution.
- The eight-step tour covers the head, main systems, brain, cerebrum, left hemisphere, frontal lobe, vessels and cranial nerves.

## Data

The included payload has 708 selectable source objects, 849,367 vertices and 1,679,723 triangles.

| Group | Parts |
| --- | ---: |
| Brain | 252 |
| Skull, hyoid and teeth | 51 |
| Blood vessels | 203 |
| Cranial nerves | 54 |
| Muscles and associated structures | 100 |
| Eyes and vision | 30 |
| Membranes and supporting tissues | 18 |

These are object counts. Bilateral pieces are counted separately. Source objects can depict overlapping structures or portions of a structure. The model includes 28 teeth. This educational viewer and its Persian terminology have not been clinically validated. It is unsuitable for diagnosis or measurements. The preview does not supply an authoritative object manifest or live interaction timings.

## Rebuild

Use Node.js 22.12 or later and npm in this directory. The supplied data files are enough for a normal build.

```sh
npm ci
npm run build
npm test
npm run dev
```

Open http://127.0.0.1:4173/ for the optional local preview. The PORT environment variable overrides the port. The preview serves only index.html. The build bundles src/page.html, src/style.css, src/app.js, src/view.js and src/core.js. The tests decode the payload, check triangle indices and area, group membership, hidden state and restoration, grid separation, and inline assets.

### Optional geometry regeneration

The source is [Z-Anatomy, Models of human anatomy](https://github.com/Z-Anatomy/Models-of-human-anatomy/tree/4a317a3b751835be3f4dcbc5550d3b7cd2cb8e97). Download the [pinned archive](https://raw.githubusercontent.com/Z-Anatomy/Models-of-human-anatomy/4a317a3b751835be3f4dcbc5550d3b7cd2cb8e97/Z-Anatomy.zip). The extractor checks SHA-256 e029688545627bd0214b269e1063143abb580aad72b2c2445d6d8a9a0d9da736. Use Python 3.11 in a virtual environment with the pinned packages below.

```sh
python -m pip install bpy==4.3.0 numpy==1.26.4
python scripts/extract.py Z-Anatomy.zip
node scripts/shade.mjs
npm run build
npm test
```

Each data/catalog.json row stores the exact object ID, Persian display name, system key, group path and source material. Keep IDs unique and in the same order as the packed geometry. Rerun extraction and lighting after adding, reordering or removing objects.

The extractor reads selected objects from the archive without installing the Blender template. It evaluates object transforms, triangulates surfaces, reduces curve tessellation and applies a shared change of coordinates. It trims descending anatomy at source height 1.480 m. Boundary triangles are truncated and unused vertices removed. Assembled coordinates are quantized at 1/180 mm with a common origin. The data stream contains a little-endian vertex and triangle count for each object, delta-coded int16 axes and delta-coded indices, then gzip compression. Lighting is a separate per-vertex visibility estimate generated from 72 directions. Colour, muscle shading, material settings and labels are viewer adaptations.

## Credits and distribution

- Human model by Kousaku Okubo and Gauthier Kervyn. Z-Anatomy derives from BodyParts3D, © The Database Center for Life Science. The underlying model archive was published in 2024. The adapted model and original atlas application are shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Keep attribution and the same license when distributing adaptations. See licenses/Z-Anatomy.txt and licenses/Z-LICENSE.txt for upstream terms and reference credits.
- The catalogue combines source object identifiers and Persian labels prepared for this viewer, with reference to the Z-Anatomy TA2 table and Persian translations credited to Shariar Ahmadpour. No medical definitions are reproduced.
- Visual reference by BuBBliK (@k1rallik), via UI Discovery. The preview image is excluded from the build.
- Three.js and fflate use the MIT license. Vazirmatn by the Vazirmatn project is embedded via Fontsource under SIL OFL 1.1. Retain the notices in licenses/ and inside the standalone file.
