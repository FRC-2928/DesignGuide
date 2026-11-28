# Laguna CNC Router

Running a job on the Laguna from stock to finished part.

!!! warning "Sign-off required"
    You must be signed off by a mentor on the router before you run it. For your first several jobs, a signed-off operator stays at the machine with you. Read [Shop Safety](../general/safety.md) first.

## When you need this

When a released part needs to be cut from sheet or tube. A **CNC router** is a machine with a fast spindle that moves a cutter in X (left-right), Y (front-back) and Z (up-down) under computer control. It cuts our plates, gussets and panels much more accurately than we can by hand.

![Parts of a CNC router](images/cnc-router-parts.jpg)

*A generic router, not a Laguna. replace photo with actual router later*

Our Laguna has been upgraded with a **MASSO G3 controller**, so it runs differently from a stock Laguna. Ignore Laguna's own controller instructions. The MASSO has a touch screen with numbered screens (F1, F2, F3 and so on), and you can also use a keyboard or a handheld jog pendant (MPG). The steps below follow the [MASSO documentation](https://docs.masso.com.au/).

!!! question "fill in"
    Which Laguna model do we have, and what spindle (air or water cooled, collet size)

## How a part gets to the router

1. **Release in Onshape.** The part is released in Onshape. The release defines the stock material, the quantity and which parts are being made.
2. **CAM in Fusion 360.** A mentor or student who knows CAM exports the released parts as a STEP file and brings it into Fusion 360. There they set up the stock, pick cutters and create the toolpaths. See [CAM in Fusion](cam-fusion.md).
3. **Cut on the Laguna.** The G-code is run on the router:
    - **Plates** are cut out of a sheet of aluminum or polycarbonate held down on the **vacuum table**.
    - **Tubing** is clamped in the **tube jig** that sits on top of the table. The router cuts one side of the tube at a time, and the tube is rotated in the jig between operations.

## Before you start

**Safety rules for the router:**

- Safety glasses and hearing protection. Routing aluminum is loud.
- No gloves, loose sleeves or jewelry near the spindle. Hair tied back.
- **Never reach over the table or into the gantry's path while the machine is powered.** The gantry moves fast and without warning.
- **Press the E-stop and turn off the power before you change a cutter** or touch the spindle.
- **Never leave the router running unattended.** Aluminum chips and a stuck cutter can start a fire, and a part that breaks loose needs someone at the stop button.
- Know where the **E-stop** (big red button) is. For a normal stop, the stop or cancel button on the controller is the better choice. Use the E-stop in an emergency.
- Keep the dust collection running whenever the router is cutting. The hose connects to the dust shoe around the spindle.

**Check before you power on:**

1. You have the right G-code file on a USB drive, and you know which cutter, which origin corner and which stock thickness it was programmed for.
2. The spoilboard is in good shape. The **spoilboard** is a sacrificial board on top of the machine table. Through cuts go slightly into it, so it protects the real table.
3. The collet and cutter are clean and the cutter isn't chipped.

## Steps

### Turning on and homing

1. Twist the E-stop clockwise to release it, then turn on the main power.
2. Check that no alarms (like E-STOP) are flashing at the top of the MASSO screen. Make sure the cutter is clear of the stock and anything on the table. If it isn't, jog it clear on the **F3 - Jog** screen.
3. **Home** the machine: double-tap the flashing **HOME** indicator at the top left of the screen (or press **CTRL + ALT + HOME** on the keyboard). Homing drives each axis to its limit switch so the machine knows where it is. The MASSO won't run a program until it's homed. Home it after every power-on, and again after any E-stop press.

### Fixturing plates: the vacuum table

**Fixturing** (or workholding) is holding the stock down so it can't move or lift. If the sheet shifts even a little mid-job, every part after that is wrong.

For plates, the sheet is held down by the **vacuum table**. The spoilboard is **porous**: the vacuum pulls air down through it, which sucks the sheet flat. Any part of the spoilboard the sheet doesn't cover leaks air and weakens the hold, so we **cover the unused areas with sheets of wood**.

![Our Laguna cutting a sheet of aluminum on the vacuum table](images/laguna-vacuum-table-in-use.png)

*An aluminum sheet on the vacuum table. The wood sheets around it cover the rest of the porous spoilboard so the vacuum holds the aluminum. The dust shoe around the spindle is connected to the dust collection hose.*

1. Clean chips off the spoilboard.
2. Measure the sheet thickness with calipers. Make sure it matches what the CAM was set up for.
3. Place the sheet so the origin corner in the CAM is where your setup says.
4. Cover every open area of the spoilboard around the sheet with the wood cover sheets. Butt them up against the aluminum and each other so there are no big gaps.
5. Turn on the vacuum and check the sheet is pulled down. Push on it in several places. It should not rock, slide or bow. Aluminum sheet that bows up in the middle will cut too deep at the edges and not through in the middle.

!!! question "fill in"
    How do we turn on the vacuum table? Where are the wood cover sheets kept? Is there a minimum sheet size that holds well?

### Fixturing tubes: the tube jig

For tubing, the **tube jig** goes on top of the table and clamps the tube in place. The router cuts one side of the tube at a time.

1. Set the tube jig on the table in its locating position.
2. Clamp the tube in the jig, with the end of the tube against the stop so it lines up with the CAM.
3. Run the program for the first side. Each side of the tube has its own setup and program in the CAM, named for the face that points up (for example "2 inch more holes" or "1 inch side 2and4"). See [Tube setups](cam-fusion.md#tube-setups).
4. Wait for the spindle to stop. Unclamp the tube, rotate it so the next named face points up, and clamp it again.
5. Load and run the next program. Some programs are run on two sides, like a "side 2and4" program that cuts both 1" sides.
6. Repeat until every side is cut.

!!! question "2928: fill in"
    How is the tube jig located on the table, and how is it zeroed? Which way is the tube rotated between operations, and how is each operation labeled in the G-code?

!!! tip "Photo needed"
    A photo of the tube jig on the table with a tube clamped in it.

### Loading the tool

Router cutters are held in a **collet**, a slotted sleeve that squeezes the cutter shank when the nut is tightened.

![ER collet](images/er-collet.jpg)

1. Press the E-stop and turn off the power before touching the spindle.
2. Pick the cutter the G-code was programmed for, and the collet that matches its shank size (1/4" shank goes in a 1/4" collet). Never put a shank in the wrong size collet.
3. Wipe the collet, nut and spindle taper clean. Sawdust or chips in the collet slots stop it from gripping evenly.
4. Snap the collet into the nut first, then thread the nut onto the spindle (or the tool holder) by hand.
5. Slide the cutter shank into the collet. Insert it far enough that most of the shank is gripped, but don't push the cutting flutes into the collet.
6. Tighten the nut with the two provided wrenches. Firm, not crazy tight.
7. Spin the cutter by hand (power off) to check it runs straight.

!!! question "2928: fill in"
    What collet size do we have, and which cutters live in which holders?

### Zeroing X, Y and Z

**Zeroing** tells the machine where the origin you picked in CAM actually is on the sheet. Getting this wrong is the most common way to ruin a sheet or crash a cutter.

1. Power on again, clear the E-stop alarm, and home the machine again.
2. Load the program: plug in the USB drive, go to **F6 - Load File** and select the file. The MASSO runs the file straight from the USB drive, so leave it plugged in until the job is done.
3. Make sure you're in the work offset the program uses (usually **G54**).
4. **X and Y:** on the **F3 - Jog** screen, jog the spindle until the center of the cutter is exactly over the origin corner from your CAM setup. Set X and Y zero for the work offset. The X and Y readouts go to zero.
5. **Z:** our plate programs put Z zero on the **bottom of the sheet**, which is the **top of the spoilboard**. Touch off on the spoilboard next to the sheet, not on top of the sheet. Set the jog speed to slow. Slide a sheet of paper back and forth on the spoilboard under the cutter while you jog Z down in small steps. When the cutter just catches the paper, it's about one paper thickness (about 0.004") above the spoilboard. Set Z zero.
6. Jog Z up to a safe height.

We also have a **zeroing puck** (a tool setter) on the table. The cutter touches down on it to measure its length, so the machine knows where the tip of each new tool is. It's used every time a tool is swapped (see **Tool change** below). Before it runs, touch the puck to the cutter and check that the probe indicator at the top of the screen turns green, so you know the puck is working.

!!! question "2928: fill in"
    The exact MASSO buttons we use to set X, Y and Z zero, and which origin corner we use (still to be confirmed). Do we set the first Z zero with paper or with the puck? A screenshot of the F3 - Jog screen with those buttons circled would help.

Your Z zero must match the CAM. Because our through cuts go exactly to Z0, zeroing on the spoilboard means the cutter goes all the way through the sheet even if the sheet is a little thicker or thinner than nominal. If you zero on top of the sheet instead, the cutter will plunge a full sheet thickness into the spoilboard.

### Running the job

1. Check one more time: right cutter, stock held down, nothing in the gantry's path, jig clamps clear of the toolpath.
2. Safety glasses and hearing protection on. Dust collection on. **Compressed air** on and aimed at the cutter. We don't use coolant. The air blows chips out of the cut so the cutter doesn't re-cut them and clog.
3. Press **Rewind**, then **Cycle Start**. Always press Rewind after loading a file, before Cycle Start.
4. Watch the first cut closely with your hand near the stop button. If the cutter goes somewhere you didn't expect, or the cut sounds wrong (loud screaming, heavy chatter), stop the machine.
5. **Tool change.** Our plate programs start with the 1/4" roughing cutter (T69) and switch to the 1/8" cutter (T1) partway through. Tools are swapped by hand:
    1. When the program reaches the tool change, the spindle stops and Z goes up. Wait for the spindle to stop completely before you reach in.
    2. Swap the cutter by hand (see [Loading the tool](#loading-the-tool)).
    3. The machine touches the new cutter off on the **zeroing puck** to measure its length, so Z stays correct for the new tool.
    4. Continue the program.
6. You can slow the feed rate during the job with the **Feed Override** slider on the **Overrides** tab (or F11, then the + and - keys on the keyboard). Only do this if a mentor has shown you.
7. Stay at the machine for the whole job. Watch for chips piling up in the cut, parts lifting, and smoke.
8. When the job ends, wait for the spindle to stop completely. The program lifts Z and returns the gantry to its home position.

!!! question "2928: fill in"
    What does the MASSO show at a tool change, and which buttons do we press to touch off on the puck and continue? How is the compressed air turned on, and does the program's coolant command (M7) switch it, or is it turned on by hand? Do we even have compressed air aimed at the cutter???

## Removing parts and cleanup

1. Press the E-stop or power off before reaching onto the table.
2. Vacuum or brush away chips. Don't blow aluminum chips around with compressed air, and don't sweep them with your hand.
3. Turn off the vacuum table and lift out the sheet, or unclamp the tube from the jig.
4. Break the parts free. Cut the tabs with a deburring blade, flush-cut snips or a hacksaw. Don't bend the part back and forth to snap tabs since that can bend the part.
5. File off the tab stubs and [deburr](deburring.md) every edge.
6. Vacuum the spoilboard and the machine. Put the leftover sheet back in stock with its thickness written on it.
7. Write down anything that went wrong (broken cutter, wrong size) so the CAM can be fixed.

## Common mistakes

- Zeroing on the wrong corner, or Z on the wrong surface.
- Not homing after power-on or after an E-stop.
- Pressing Cycle Start without pressing Rewind first.
- Pulling the USB drive out while the job is running.
- Using a different cutter than the one in the CAM.
- A jig clamp in the toolpath. The cutter hits it and breaks.
- Sheet not pulled flat by the vacuum, so parts don't cut through in the middle.
- Leaving parts of the spoilboard uncovered, so the vacuum leaks and the sheet shifts.
- Rotating the tube the wrong way between operations, so features end up on the wrong side.
- Leaving the machine during a job.
- Reaching onto the table while the machine is powered.

## Learn more

- [MASSO: homing the machine](https://docs.masso.com.au/getting-started-guides/machining-with-masso/keyboard-and-key-shortcuts/homing-the-machine)
- [MASSO: loading and running G-code](https://docs.masso.com.au/getting-started-guides/machining-with-masso/loading-and-running-g-code)
- [MASSO: work offsets](https://docs.masso.com.au/getting-started-guides/machining-with-masso/work-offsets)
- [MASSO: probe and touch plate](https://docs.masso.com.au/wiring-and-setup/probe-touch-plate)
- [MASSO: feed override](https://docs.masso.com.au/getting-started-guides/machining-with-masso/keyboard-and-key-shortcuts/feed-override)
