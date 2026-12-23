# Poolcraft

Pool design and construction sheets for residential pool builders. Draw the pool, deck and site in 2D, watch the takeoff update as you go, and print a full 11 × 17 construction set as one PDF.

This page holds the Windows installers and update files, and early test versions of Poolcraft for Android tablets. It doesn't hold the source code.

**Get it:** [Windows](#windows) · [Android (early test version)](#android-early-test-version)

## Windows

**[Download the latest Windows installer](https://github.com/DWalter13/poolcraft-releases/releases/latest)**, the file named `Poolcraft_<version>_x64-setup.exe`.

- The installer isn't code-signed yet, so Windows may show **"Windows protected your PC"** the first time. Click **More info**, then **Run anyway**.
- After that, Poolcraft checks for updates each time it opens and offers **Install now** or **Later**. You don't need to come back here.
- Designs save as `.poolcraft` files. Double-click one to open it in Poolcraft.

## Android (early test version)

**[Download Poolcraft for Android](https://github.com/DWalter13/poolcraft-releases/releases/tag/android)**, the file named `Poolcraft_<version>_android.apk`. Open this page on the tablet itself.

Poolcraft for Android is still in development. This early version is for testers, so expect rough edges and save your designs to files as you go.

**What you need**

- A tablet with Android 8 or newer and a 64-bit ARM processor, which current Samsung Galaxy Tabs and most other tablets have. It installs on a phone too, but the screen is too small to draw a pool on.
- Fingers are enough. A pen, like the S Pen, adds sketching and handwriting.
- Your tester key, the same kind the Windows version asks for.

**Install it**

1. On the tablet, open the download page above and tap the `.apk` file under **Assets**.
2. Open the file from the download notice, or from **Downloads** in your Files app.
3. The first time, Android asks you to allow installs from your browser. Allow it, go back and tap **Install**.
4. Open Poolcraft and enter your tester key.

**Update it**

The Android version doesn't update itself yet. When there's a new one, download it from the same page and install it right over the old one. Your key and the design you had open stay.

**What's in it**

It's the same Poolcraft as on Windows: the drawing tools, vinyl, gunite and fiberglass pools, liner replacements, takeoff, 3D view and the full PDF sheet set. A `.poolcraft` file opens on both. The tablet adds:

- **Sketch to shapes.** Draw a rough shape with a pen and it becomes a clean pool, steps, deck, house, fence or line.
- **Written sizes and notes.** Write `16'6"` beside a side and that side takes the size. Write a note and it becomes a typed callout. The first time, the tablet downloads its handwriting reader (about 20 MB); after that it works offline.
- **Touch.** Pinch to zoom, drag two fingers to pan, hold a finger still for Delete, Duplicate, Undo and Redo, and go full screen for more room to draw.

**Not there yet:** opening a design by tapping its file (use **File > Open**), reopening recent designs after Poolcraft closes, and updates on their own. The 3D view and photo renders can be slow on some tablets.

Something wrong? **Help > Report a problem…** sends us a note and the open design.

![Poolcraft on an Android tablet: a pool, steps and deck sketched with a pen, after writing 36 feet beside the deck made that side 36 feet](images/android-write-size.jpg)

![The 3D view of the sample project on an Android tablet: house, pergola, pool, loungers and trees](images/android-3d.jpg)

## The new look

In December 2026 Poolcraft got a complete redesign to look and work like professional CAD software.

### Before (early December 2026)

![Poolcraft before the redesign: a row of text buttons across the top, a light grid and one long settings column on the right](images/before-early-december.png)

### After (version 0.1.80, dark theme)

![Poolcraft after the redesign: menu bar, icon tool rail, options bar, rulers, dark drafting canvas, Properties and Layers on the right and sheet tabs along the bottom](images/after-dark.png)

What changed:

- **Menu bar and tool rail.** File, Edit, View, Draw, Annotate, Sheets and Help menus, plus an icon tool rail where every tool has a one-key shortcut. The rail shows its buttons two across, so every tool fits without scrolling (new in 0.1.171).
- **Options bar.** The selected object's length, width, corner radius and rotation, with Move, Rotate 90°, Mirror and Duplicate.
- **Drafting canvas.** CAD-style linework, hatched deck, rulers in feet, a heavier grid line every 20 ft, and grips to resize and reshape.
- **Zoom and pan.** Mouse-wheel zoom at the cursor, Space+drag or middle-drag to pan, and zoom to fit.
- **Side dock.** Properties, Project, Survey, Takeoff and Models tabs, with a Layers list where each kind of object can be hidden or locked.
- **Status bar.** Cursor X and Y, Snap, Grid, Object snap, Ortho and North toggles, grid size and sheet scale.
- **Sheet tabs.** Flip between the drawing and each print sheet along the bottom, like CAD layout tabs.
- **Start screen.** New design, Open, the example design, recent designs and what's new.
- **Dark and light themes.** Poolcraft follows your Windows setting by default, and the View menu can set it to dark or light.

### Light theme, with a fiberglass model

![Poolcraft in the light theme with a fiberglass model placed in the example design](images/after-light-fiberglass.png)

## Project files to open

**[Twelve finished designs](project-files/README.md)** you can download, open in Poolcraft and change: vinyl, gunite and fiberglass pools, a liner replacement, raised walls with sheer descents and a full backyard. Each one has a picture.

## What Poolcraft does

### New since 0.1.201

- **Raised walls with sheer descents:** stone, veneer, tile or stucco walls on the pool's edge, with a cap and sheers, on their own sheet, LP-104W.
- **Colors and finishes:** liner patterns, plaster, tile, fiberglass shell, water and deck colors, shown in 3D and listed on the takeoff and LP-107.
- **Coping stones and cover lids:** travertine, limestone, bluestone, granite, brick or pavers, and an automatic cover box that shows its motor side.
- **Saw cuts:** lay a grid over the concrete from the spacing you type, then drag or delete cuts. LP-101 prints the footage.
- **Concrete widths** off each pool edge fill in by themselves. Double-click one to change it.
- **Houses with doors, windows and real roofs** in 3D, five fence types, and a better-looking 3D view.
- **Fences** close on their first point, stay open with three sides, or attach to the house and follow it.
- **Settings:** your company name and logo on every sheet, which sheets a job has, and the depths, corners and coping new pools start with.
- **Radius corners** on new vinyl pools, drawn on LP-104 the way a liner drawing shows them.

### Draw

- Rectangle and freeform pools with curved sides and rounded corners, spas, steps, benches and tanning ledges. Steps, benches and ledges follow rounded pool corners.
- **Steps, ladders and rails** (new in 0.1.125): straight, diagonal and radius corner steps in either shallow corner, acrylic drop-in steps for vinyl pools (4', 6' and 8' straight, 6' and 8' French curve, or a 90° corner), and a Ladder / rail tool for ladders, an in-wall ladder (vinyl), handrails and grab rails.
- Concrete deck and wood deck, plus existing decks that print dashed and stay out of the concrete takeoff (new in 0.1.116), house, equipment pad and property line (drawn, or entered by bearing and distance from a survey).
- **Aerial backdrop** (new in 0.1.153): draw the pool over an aerial photo, drone shot or survey picture. Import it, then pick two points and type the real distance to put it at true scale. For an Indiana job, type the address and Poolcraft brings in the state's aerial photo of the lot at true scale, with the county parcel line marked for reference only, not as a survey. It shows on screen only, unless you tick it to print in light gray on LP-101. The backdrop lives in the **Survey** tab, under Property (moved there in 0.1.171), and Y still opens it.
- Fences with gates, gas, electric, water, sewer and septic lines, easements and setback lines, and plain lines.
- **What is it:** turn any outline or line into a pool, deck, house, pad, fence, utility line and more without drawing it again.
- **Coping on the pool** (new in 0.1.135): pick THREE·SIXTY·FIVE, poured, stone or paver, precast or brick coping, with its width, overhang and piece length. It draws around the pool with its pieces or joints and prints on LP-101. THREE·SIXTY·FIVE works on vinyl and fiberglass, is the fiberglass default, and draws 2" wide (new in 0.1.138).
- **Pool fittings on the drawing** (new in 0.1.141): the skimmers, returns, main drains, lights and cover box from LP-105 show on the drawing on their own layer, and print on LP-101 when you tick them. Their tags move clear of ladders, rails and steps (new in 0.1.142).
- **Diving boards, slides and water features** (new in 0.1.159): the Pool parts tool places 6', 8' and 10' diving boards and straight or curved slides with their clearance zone ahead, plus deck jets, bubblers and sheer descents. Boards and slides print on LP-101; water features have their own layer.
- **Pool covers** (new in 0.1.159): pick a safety cover and Poolcraft draws its anchors around the pool at your offset and spacing, or pick an autocover and it draws the tracks, the box and the lid.
- **Equipment pad detail** (new in 0.1.159): place the pump, filter, heater or heat pump and chlorinator on the pad, or let Lay out pad arrange them. They move with the pad and show on LP-105 Plumbing, and LP-107 Specs lists them.
- Dimensions and callouts with leaders.
- **Staking points** (new in 0.1.130): a numbered stake at every corner of the pool and spa and along each curve, each measured from two control points (the house corners nearest the pool, or two points you click), with a staking sheet for the layout crew.
- **Grading and drainage:** spot grades, flow arrows, area, pop-up and channel drains, and deck slope arrows, with elevations from the top of coping (new in 0.1.106). A Deck drain tool lays a channel drain along a deck edge or house wall in two clicks (new in 0.1.116).

### Work precisely

- Type exact feet and inches while drawing, or into any size field (`16'-6"`).
- Object snaps to corners, midpoints, centers, crossings and edges, plus Ortho.
- **Polar** (new in 0.1.119): lines lock to 90° and 45°, or turn square off the side you just drew, and stop exactly on another line they meet.
- Measure tool for distances and angles.
- Box select, Delete, and undo and redo for every change.
- New and Open ask before they replace a design with changes that aren't saved to a file (new in 0.1.146).
- **Quick tour and help** (new in 0.1.156): Help > Tutorial walks through the workspace in ten short steps, and Help > Help topics has a searchable page for every tool and sheet. Press F1, or the ? on the options bar, for help with the tool or sheet you're on. New installs see the tour once; skip it any time.
- **Report a problem** (new in 0.1.201): Help > Report a problem… sends a note and the design you have open to the Poolcraft team in one step. Add your email for an answer, or untick the design if you'd rather not send it.
- Designs saved by older versions keep opening: every update is checked against designs saved by each earlier version of Poolcraft (new in 0.1.201).

### Vinyl, gunite and fiberglass

- Vinyl pools get depth profiles with a hopper, sport or flat floor, plus pool kit, liner and A/B sheets. Sport bottoms and short hopper pools draw correctly on the dig sheet (new in 0.1.126).
- Gunite pools get a wall section, rebar schedule and standard details, and Live Takeoff lists the rebar to order (new in 0.1.114).
- Fiberglass: 35 fiberglass models built in. Pick one and the pool takes the model's real outline, steps, bench and tanning ledge, with the maker's gallons, depths and surface area. The model name prints in the middle of the pool, and the plan shows it as a shell with a bead line, radius steps and rounded benches (new in 0.1.116).
- Every built-in model's dig sheet comes with Poolcraft, so LP-106 shows the picked model's sheet with nothing to import (new in 0.1.116).

### Liner replacement

New in 0.1.149. **File > New liner replacement…**, or **Liner replacement** on the start screen, starts a job for an existing vinyl pool that needs a new liner. New design still starts a new build.

- Type the A/B tapes from the field form, or paste them in. Poolcraft draws the pool from them, lays it out with the shallow end on the left, and flags any mark that can't be plotted or is off the spacing.
- A drawn pool works too, for rectangles and other standard shapes.
- The set is just LP-104 Liner, LP-104A A/B (with the tapes your crew took) and the new LP-104B Liner order, which any liner maker can read.
- The Takeoff tab shows the liner area, perimeter, liner wall and the water to refill.

### 3D view (work in progress)

New in 0.1.163, and still a work in progress: some sizes are stand-ins.

- The **3D** tab next to **Model** (or **View > 3D view**) builds the job in 3D straight from the drawing, so it always matches the plan: pool walls and floor from your depths, steps, coping, decks, the house, the equipment pad, fences, rails, boards, slides, covers and fittings, all set in lawn.
- Drag to turn, right-drag to slide, wheel to zoom. **3D**, **Top**, **Front**, **Side** and **Steps** jump to those angles, **Water** shows or hides the water, and **Save picture…** saves the view as a PNG. Hiding a layer hides it in 3D too.
- Steps step down like the dig sheet, and a handrail is the classic 4-bend deck-mounted rail. **File > Open sample project** opens a real 18 × 36 vinyl job to look around (new in 0.1.182).
- **Photo renders** (new in 0.1.191): **Render…** turns the view into a photo-style picture with real sunlight and shadows, a blue sky and water you can see into. Pick the size, the quality and where the sun is, and save a PNG. No gaming graphics card needed: it runs on ordinary laptop graphics, and slower graphics just take longer.

![The 3D tab in the Poolcraft window, dark theme, with the sample project's 18 × 36 vinyl pool, steps, handrail, deck and lawn](images/3d-view.jpg)

![A photo render of the sample project: rippled blue water, broom-finish deck and poured coping, the handrail by the house, lawn and a blue sky](images/3d-photo-render.jpg)

### Models tab: trees, plants and furniture

New in 0.1.196.

- The **Models** tab in the side dock holds 115 models in 11 groups, among them trees, planting beds, rocks, patio furniture, pavilions, fireplaces, outdoor kitchens, lights and play sets. Search by name, then drag one onto the drawing, or click it and click where it goes.
- Models show as plan symbols on the drawing, on their own layer, and as the real thing in the 3D view and photo renders. Trees grow their own branches. Move, turn, resize and duplicate them like any box, and set a height in Properties.
- **Import model…** brings in your own models: `.glb`, `.gltf`, `.obj`, `.fbx` and `.dae`. From SketchUp, export as Collada (`.dae`) or glTF. Poolcraft asks what units the model was drawn in, and keeps it inside the `.poolcraft` file.
- The sample project now has its pergola over the patio, a table, loungers and a few trees.

![The 3D tab in the Poolcraft window, dark theme, with trees, a patio umbrella and a lounger placed from the Models tab, which is open on the right](images/3d-models-tab.jpg)

### Live takeoff

Concrete SF and CY (with deck thickness and waste), wood deck SF, gunite shell yards and rebar, gallons, interior and liner SF, excavation, lot coverage and a concrete price, all updating as you draw.

### Construction set

Every sheet carries the same title block with the client, address, pool size, depth, steps, concrete SF and gallons. Export the set as one multi-page 11 × 17 PDF.

| Sheet | What it shows |
| --- | --- |
| LP-101 Layout | Site plan with house, deck, coping, setbacks, fences, utilities, grading and drainage, dimensions and callouts, diving boards and slides with their clearance zones (new in 0.1.159), plus pool fittings, water features and covers when you tick them |
| LP-102 Dig | Depth zones and dig sections, with the depth labels taken from the pool's own depths (new in 0.1.126) |
| LP-103 Pool kit | Wall panel layout and parts list (vinyl), with acrylic steps, ladders and rails by part number (new in 0.1.125) |
| LP-103 Shell and steel | Typical wall section, rebar schedule with laps, sticks and pounds, and shell notes (gunite, new in 0.1.114) |
| LP-104 Liner | Liner drawing with hopper, steps and wall heights (vinyl) |
| LP-104 Gunite details | Skimmer, main drain, light niche, return, steps, and coping, tile and bond beam (gunite, new in 0.1.114) |
| LP-104A A/B | Field A/B measurement sheet at 18" or 24" spacing (vinyl); on a liner replacement, the tapes as measured |
| LP-104B Liner order | Liner order for any liner maker: the job, the liner, the pool as measured, the floor, steps and notes (liner replacement, new in 0.1.149) |
| LP-104W Raised walls | Each raised wall with its section, sheer descents and amounts (new in 0.1.272) |
| LP-105 Plumbing | Home runs from each fixture to the equipment pad, with the pump, filter, heater and chlorinator drawn on the pad (new in 0.1.159) |
| LP-106 Mfr dig sheet | The maker's dig sheet for a fiberglass model, for all 35 built-in models (new in 0.1.116), or imported from your own PDF |
| LP-107 Specs | Equipment schedule, finishes, safety items and general notes, filled from the design where it can (new in 0.1.93) |

**Add your own sheets** (new in 0.1.111): Sheets > Add sheet… or the + beside the sheet tabs adds a plan sheet, like LP-101A Grading and drainage, that shows the LP-101 plan at the same scale with only the layers you pick. Name it, number it and place it anywhere in the set, and leave that layer off LP-101 so it prints once. A **Staking plan** sheet (new in 0.1.130) shows the stakes and control points with a staking table: the tape from each control point, and how far along and out from the line between them.

![LP-101 Layout sheet shown in place in the Poolcraft window, dark theme](images/sheet-lp-101.png)

## Roadmap

### Next up

1. **Proposal from the same file.** A one-sheet customer proposal with the 3D picture, the layout, the options and the price, updated as the design changes.

The spec and equipment sheet (LP-107) shipped in 0.1.93, grading and drainage in 0.1.106, adding your own sheets in 0.1.111, the gunite sheet pack in 0.1.114, existing decks and built-in dig sheets in 0.1.116, polar snapping in 0.1.119, corner steps, acrylic steps and ladders in 0.1.125, dig sheet fixes for sport bottoms and short hoppers in 0.1.126, staking points in 0.1.130, coping on the pool in 0.1.135, pool fittings on the drawing in 0.1.141, the unsaved-changes question in 0.1.146, liner replacement mode in 0.1.149, the aerial backdrop in 0.1.153, the quick tour and help pages in 0.1.156, diving boards, slides, water features, covers and pad equipment in 0.1.159, the 3D view (still a work in progress) in 0.1.163, the two-column tool rail with the backdrop in the Survey tab in 0.1.171, photo renders in 0.1.191, the Models tab with your own model imports in 0.1.196, Report a problem in 0.1.201, and raised walls in 0.1.272.

### Later

- **Signed Windows installer**, so Windows stops showing the "protected your PC" warning.
- **Full release of Poolcraft for Android.** Early test versions are [here now](#android-early-test-version). Tools for the job site come later: the stake list, dig depths and A/B measurements from the saved design.
