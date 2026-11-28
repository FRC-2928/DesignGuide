# CAM in Fusion 360

Turning a released Onshape part into a toolpath for the router.

## When you need this

Before any part can be cut on the [CNC router](laguna-cnc.md). **CAM** (computer-aided manufacturing) is the step between the CAD model and the machine. You tell the software what stock you have, which cutter to use and which edges to cut. It calculates the **toolpath** (the exact route the cutter follows) and writes it out as **G-code**, the text file of move commands the router reads.

We design in Onshape but do CAM in Autodesk Fusion (still often called Fusion 360), which has free CAM for students and educators.

CAM starts once a part has been **released in Onshape**. The release defines the stock material, the quantity and which parts are being made. A mentor or a student who knows CAM then takes it from there:

```mermaid
flowchart LR
    A["Onshape release<br/>material, qty, parts"] --> B["Export<br/>STEP"]
    B --> C["Fusion<br/>Manufacture workspace"]
    C --> D["Setup<br/>stock + origin"]
    D --> E["Toolpaths<br/>pocket, contour, holes"]
    E --> F["Simulate"]
    F --> G["Post process<br/>G-code file"]
    G --> H["Laguna<br/>vacuum table or tube jig"]
```

## Before you export: design for the router

A few things in the CAD make CAM easier. Fix them in Onshape, not in Fusion.

- **Inside corners need a radius.** A round cutter can't cut a sharp inside corner. The smallest inside radius is the cutter's radius (1/16" for a 1/8" cutter). Where a square part has to fit into a pocket, add **dogbones**. The Dogbone FeatureScript in [Getting Started](../cad/getting-started.md#step-3-add-the-recommended-featurescripts) does this.
- **Plates must be flat.** Router parts are 2D: one thickness, cut straight down. Pockets are fine if they're flat-bottomed.
- **Check the material thickness.** Measure the real sheet. If it's 0.236" instead of 0.250", the CAM needs to know.

## Exporting from Onshape

Always export from the **released** version of the part, so what gets cut matches what was released.

1. Open the released version of the Part Studio, and select the part (or the layout of parts) in the Parts list.
2. Right-click and choose **Export**. To export everything in the Part Studio, right-click the Part Studio tab instead.
3. Set **Format** to **STEP**. Check **Use custom units for export** and choose **Inch**, since STEP files default to meters.
4. Choose **Download** and click **Export**.

## Building a plate sheet in Fusion

Plates of the same material and thickness are cut together from one sheet. They're gathered into one Fusion file and arranged to fit the sheet.

1. Make a new Fusion design for the sheet. Name it by thickness and material, like **1_8AL_PartsSheet** for 1/8" aluminum.
2. Upload the STEP files to the Data Panel. Right-click each one and choose **Insert into Current Design**, so all the plates end up in the one design.
3. Check every plate is the same material and thickness. A plate from a different sheet goes in a different file.
4. Use the **Arrange** tool to lay the plates out flat. Set the envelope to the size of the sheet you're cutting from, like **24" x 36"**. Arrange packs the plates inside that envelope and makes an Arrange component (for example **Arrange1**). The setup uses that component as its model.
5. Switch the workspace dropdown (top left) from **Design** to **Manufacture**.

![Fusion browser for a 1/8" aluminum sheet: one setup with roughing, holes, bearing holes, bearing wall and cutout operations](images/fusion-plate-sheet-browser.png)

*A finished plate sheet. The operations run top to bottom. The tool number for each one is in brackets.*

!!! question "2928: fill in"
    What part spacing do we set in Arrange? Do we leave room at the edges of the sheet for the vacuum table to seal?

## Setup in Fusion

A **setup** tells Fusion where the stock is and where the origin is. Click **Setup > New Setup**. It has three tabs.

### Setup tab

![Setup tab](images/fusion-setup-tab.png){ align=right width="300" }

1. **Operation Type: Milling.**
2. **Work Coordinate System (WCS).** This is the origin, the point the router calls X0 Y0 Z0.
    - **Orientation: Z axis/plane & X axis.**
    - **Z Axis:** click the top face of one of the plates, so Z points straight up out of the sheet.
    - **X Axis:** click a straight edge that runs along the long side of the sheet, so X lines up with the router's X.
    - **Origin: Stock box point.** Click **Box Point** and pick a **bottom** corner of the stock box. Z zero is the bottom of the sheet, which is the top of the spoilboard, so through cuts end at Z0.
3. **Model:** select the Arrange component (**Arrange1**).

Whatever point you pick as the origin here is the point you'll touch off on the router. If they don't match, the part gets cut in the wrong place.

<div style="clear: both"></div>

### Stock tab

![Stock tab](images/fusion-stock-tab.png){ align=right width="300" }

1. **Mode: Relative size box.** The stock is a box drawn around the arranged plates.
2. **Stock Offset Mode: Add stock to sides and top-bottom.**
3. **Stock Side Offset: 0.500 in.** This adds a 1/2" margin around the plates.
4. **Stock Top Offset** and **Stock Bottom Offset: 0.** The stock is exactly the plate thickness.
5. Check **Stock Height (Z)** under Stock Dimensions. It should match the sheet thickness (0.125 in for 1/8" plate). Measure the real sheet, since it may not be exactly the nominal size.

<div style="clear: both"></div>

### Post Process tab

![Post Process tab](images/fusion-post-tab.png){ align=right width="300" }

1. **Program Name/Number:** a number for the program, like **1001**.
2. **WCS Offset: 0.** This posts as **G54**, the work offset you set zero in on the MASSO.
3. Leave **Multiple WCS Offsets** unchecked.

<div style="clear: both"></div>

### Plates and tubes

- **Plates** are cut from a sheet held down by the vacuum table. One setup covers the whole sheet.
- **Tubes** are clamped in the tube jig and cut **one side at a time**, with the tube rotated in the jig between operations. See [Tube setups](#tube-setups) below.

### Tube setups

Each tube gets its own Fusion file (for example **2_REV-001_2x1x1-8 Rectangular Aluminum Tube**, for a 2" x 1" x 1/8" wall tube). Inside it there is **one setup for each side of the tube** that gets cut. Each setup's WCS is on the face that points up for that side.

![Fusion browser for a 2x1 tube: four setups, one per side, each with an End and a holes operation on T1](images/fusion-tube-setups.png)

*A 2" x 1" tube. Each setup is one side of the tube, named for the face that points up. Every operation uses the 1/8" cutter (T1).*

In this example:

| Setup | Face up | Operations |
|---|---|---|
| 2 inch more holes | The 2" face with more holes | End, holes |
| 1 inch side 2and4 | A 1" face. The same setup is run on both 1" sides (sides 2 and 4). | End, holes |
| 2 inch less holes | The other 2" face | End, holes |
| Part 2 inch less holes | The 2" face with fewer holes, second part | holes |

- **End** cuts the end of the tube to length and shape.
- **holes** cuts that side's holes.
- Name each setup for the face that points up, so the operator knows how to rotate the tube.
- When two sides have the same holes, one setup can be run on both, like the 1" sides above. Say so in the setup name.

Each setup is posted as its own program, so the operator can stop, rotate the tube and run the next one.

### Tool library

Fusion needs to know the exact cutter. Open **Manage > Tool Library**.

- Each tool has its **geometry** (diameter, number of flutes, flute length, overall length) and its **cutting data** (spindle speed, feed rate, plunge rate).
- Use the team's library, not the sample libraries. The sample tools have speeds and feeds for big industrial mills, not our router.
- Single-flute **O-flute** carbide cutters are common for routing aluminum and plastic, because the one big flute clears chips well at router speeds.

Feed rate comes from **chip load**, the thickness of material each flute removes per turn:

**Feed rate (in/min) = RPM x number of flutes x chip load**

For a 1/8" single-flute cutter in sheet aluminum, published starting points are around 0.002" to 0.004" chip load ([BuildYourCNC, for Onsrud single-flute bits](https://buildyourcnc.com/products/endmill-singleflute-upcut-125-1-flute)). At 18,000 RPM and 0.002", that's 18,000 x 1 x 0.002 = 36 in/min. Too low a chip load makes dust and heat and melts plastic or welds aluminum onto the cutter. Too high breaks the cutter.

We use cutters made for aluminum. These are the tools and numbers from one of our 1/8" aluminum plate jobs:

| Tool | Cutter | Used for | Spindle | Cutting feed | Ramp / plunge feed |
|---|---|---|---|---|---|
| T69 | 1/4" flat end mill | Roughing the through-pockets | 12,000 RPM | 100 in/min | 33.3 in/min |
| T1 | 1/8" flat end mill | Holes, bearing holes, bearing walls, cutout | 12,000 RPM | 50.2 in/min | 16.7 in/min |

!!! question "2928: fill in"
    Brand and number of flutes for T1 and T69, and the depth per pass. Numbers for 1/4" aluminum and for polycarbonate. Where is the tool library file kept?

## Toolpaths

Contour, pocket and bore are in the **2D** menu. Our plate sheets usually run in this order, with the outside **cutout last** so each plate stays attached to the sheet as long as possible:

1. **Rough through holes with film bottom** (T69, 1/4"). Clears out the lightening pockets and big holes quickly, but stops **0.010" above the bottom** of the sheet. That thin film keeps the slugs attached so they don't come loose under the cutter.
2. **Through holes** (T1, 1/8"). Cuts the bolt holes and finishes the roughed holes through to the bottom.
3. **Bearing holes** (T1).
4. **Bearing wall contour** (T1). A finishing pass around the bearing bores so they come out to size.
5. **Cutout** (T1). The outside profile of each plate, with tabs holding each plate to the sheet.

The whole job runs in one program with one tool change, from T69 to T1, after the roughing.

Name each operation for what it cuts, like the example above, so anyone opening the file can tell what each one does.

!!! question "2928: fill in"
    Which toolpath type do we use for each operation above (2D adaptive, 2D pocket, 2D contour, bore)? How much stock do we leave on the bearing walls before the finishing pass?

For each operation, check the **Heights** tab. The **Bottom height** controls how deep the cut goes. Since Z zero is the bottom of the sheet, through cuts go to **Z0**, the top of the spoilboard. The roughing pass stops at 0.010" to leave the film. The cutter retracts to 0.6" above the sheet between cuts.

### 2D contour

Cuts along an edge. Use it for the outside profile and for holes bigger than the cutter.

1. **Tool** tab: pick the cutter.
2. **Geometry** tab: click the bottom edge of the part's outline. Check the red arrow shows the cutter on the **outside** of the part (or inside, for a hole). If it's on the wrong side, the part comes out a cutter-width too small.
3. **Heights** tab: Bottom height a little below the stock bottom.
4. **Passes** tab: turn on **Multiple depths** and set **Maximum roughing stepdown** so it cuts in several shallow passes.
5. **Linking** tab: use a ramp entry so the cutter spirals or slopes down into the material instead of plunging straight down.

### 2D pocket

Clears out an area inside the part to a set depth, like a lightening pocket that doesn't go all the way through, or a recess for a bearing. Select the bottom face or edge of the pocket. Use a ramp or helical entry so the cutter doesn't plunge straight down.

For through-pockets in thin plate, many teams use a 2D contour around the pocket edge instead, so the middle drops out as one slug. Add tabs to hold the slug (see below).

### Drilling

The **Drilling** menu has a **Drill** operation, but routers aren't great drills. Common choices on a router:

- **Holes larger than the cutter**: cut them with a 2D contour or the **Bore** operation (which spirals down around the hole).
- **Holes the same size as a drill bit**: use Drill with a spot drill to mark the location, then drill them to size on the [drill press](drill-press.md). This works well for tapped holes.

### Tabs

**Tabs** are small bridges of material the contour leaves uncut, so the part stays attached to the sheet until the end. Without them, a part that's cut free can shift, catch on the cutter and get thrown or ruined.

In the 2D contour, on the **Geometry** tab, turn on **Tabs**. You can set:

- **Tab shape**: rectangular or triangular.
- **Width** and **height**.
- **Tab positioning**: by distance (one every X inches) or by number of tabs per contour. You can also click on the contour to place them by hand.

Our tabs are **1/32" (0.031") tall**, with ramps on each side, on the cutout only. Put tabs on straight edges, not in corners or on curves, so they're easy to file off. After the job, cut the tabs with a deburring blade, flush-cut snips or a file. See [Deburring](deburring.md).

## Simulating and posting

1. Select the setup and click **Actions > Simulate**. Watch the stock being cut. Check for:
    - Red marks or collisions, where the tool holder or cutter hits something it shouldn't.
    - Cuts in the wrong spot or wrong depth.
    - Missing holes or pockets.
    - The tool going below the spoilboard much more than you intended.
2. Fix any problem in the operation and simulate again.
3. Select the setup and click **Actions > Post Process**. Choose the **MASSO** mill post processor. Our router runs a MASSO controller, and MASSO publishes its Fusion posts in the [Autodesk post library](https://cam.autodesk.com/hsmposts?search=vendor:hind%20technology%20australia). A **post processor** converts Fusion's toolpaths into G-code in the exact dialect the router understands. Using the wrong post can make the machine move in ways you don't expect.
4. Give the program a clear name (part name, material, thickness) and click **Post**. Save it as a **.nc** file (the format MASSO prefers) on a USB drive.

!!! question "2928: fill in"
    Which version of the MASSO post do we use, and where is it saved? Are there post settings we always change?

## Common mistakes

- Contour on the wrong side of the line, so the part is one cutter-width undersize.
- Origin in Fusion doesn't match the origin you set on the router.
- STEP exported in meters instead of inches, or stock thickness left at the CAD thickness instead of the measured one.
- Bottom height left at the top of the stock, so nothing cuts through.
- Forgetting tabs, so the part breaks free on the last pass.
- Sharp inside corners in the CAD that the cutter can't make.
- Mixing plates of different thickness or material on one sheet.
- Arrange envelope bigger than the real sheet, so plates land off the edge.
- Exporting from an unreleased version of the part, so the cut part doesn't match the release.
- Tube setups not labeled with which side faces up, so the operator rotates the tube the wrong way.
- Using sample library speeds and feeds meant for a different machine.
- Skipping the simulation.

## Learn more

- [Autodesk: 2D contour tabs reference](https://help.autodesk.com/cloudhelp/ENU/Fusion-CAM/files/MFG-REF-2D-CONTOUR-TABS.htm)
- [Autodesk: 2D contour reference](https://help.autodesk.com/cloudhelp/ENU/Fusion-CAM/files/GUID75B6821B-DE26-4E3B-AF10-4A54131CD9E4.htm)
- [Onshape: exporting files](https://cad.onshape.com/help/Content/exporting-files.htm)
- [Purdue BIDC: mill toolpath guide](https://www.purdue.edu/bidc/resources/metal-working/mill-toolpath-guide/), a plain-language guide to Fusion toolpath choices
