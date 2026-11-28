# Glovebox CAD reconstruction

A part-by-part CAD model of the glovebox interior that the two Exfoliation
Overhead cameras (Amcrest, `192.168.3.150` and `.151`) look into, placed with
those cameras' joint calibration. Coordinates are in mm in the measured
chamber model's frame: x along the box from the antechamber-end wall, y from
the open side, z up from the deck.

**Inputs from outside this directory:**

- `../vision/lensmodel.py`: the cameras' division-model lens distortion.
- `../vision/out/cameras.json`: the joint two-camera calibration (poses,
  focal length, distortion).
- `../vision/out/chip_tray.json`: the chip tray read from both views.
- `../vision/inside_masks.json`, `../vision/masks/inside_cam0.png`,
  `inside_cam1.png`, `robot_cam0.png` and `robot_cam1.png`: the
  glovebox-interior and Epson masks.
- `../vision/robotseg/epson_render.py`: draws the Epson CAD through a
  calibrated camera, for `fit_epson_cad.py`.
- `../captures/2026-11-19_1822Z_cam0_192.168.3.150.jpg` and
  `../captures/2026-11-19_1822Z_cam1_192.168.3.151.jpg`: the published
  (blurred) 18:22 UTC stills.

## CAD reconstruction

This directory models the glovebox interior as
individual parts in the same frame. Each part takes its size from a
datasheet or standard size where one exists, its position from the two
calibrated cameras, and its colour from the frames. It is built in two
layers:

- [`scene.py`](scene.py) holds the
  positions, sizes and sources of every part (the first, primitive-only
  model is still there as `build_outline`).
- [`scene_detail.py`](scene_detail.py) draws
  each part in detail at those positions, from the part library in
  [`detail.py`](detail.py), and gives it a
  finish ([`materials.py`](materials.py)) and
  its printed marks ([`decals.py`](decals.py)).

[`out/parts.json`](out/parts.json) lists each
part with its finish, bounds, face count and source.

![The model from the open side (ceiling and open-side window hidden), Blender Cycles](out/render_open_side.jpg)

| Overhead 1: published frame, and the model through the same camera and lens | Overhead 2 |
|---|---|
| ![](out/view_cam0.jpg) | ![](out/view_cam1.jpg) |

| Inside, towards the Epson and microscope | Inside, towards the gantry and exfoliator |
|---|---|
| ![](out/render_epson.jpg) | ![](out/render_gantry.jpg) |

From the far end: [`render_far_end.jpg`](out/render_far_end.jpg);
from above: [`render_top.jpg`](out/render_top.jpg). The model
blended over each frame, with its edges in yellow (the geometric check):
[Overhead 1](out/overlay_cam0.jpg),
[Overhead 2](out/overlay_cam1.jpg). The camera views apply the
cameras' measured lens distortion
([`build_reconstruction.py`](build_reconstruction.py)),
so they compare pixel for pixel with the photos. Each view has its own
exposure, as the cameras' auto exposure does: the camera views are 0.3 stop
brighter than the outside views, the views with the ceiling removed 0.8 to
1.2 stops darker.

**Detail (2026-11-24):**

- **Epson T6-B602S:** Epson's own STEP (base with the controller box, both
  arms, the shaft and the user duct), meshed finely by gmsh
  (`epson_cad.links(hi=True)`: about 200k faces), on a machined aluminium
  riser. The STEP models the EPSON wordmark in relief on both sides of arm 2
  (81 x 18 mm); those faces get the print's blue. A badge, the warning
  triangle and a rating label on the base are decals, placed by eye from
  Overhead 1 (within about 40 px of the photo).
- **Breadboards:** a skin with every M6 hole cut (25 mm grid, 12.5 mm from
  the edges), 2 mm corner radii, steel posts.
- **Steppers:** NEMA 17/23 to the flange drawings: chamfered die-cast end
  caps, the laminated stack with its grooves, the boss, a D-flat shaft, the
  four mounting holes, the cable exit with four leads, and the round labels
  on the motors that show one.
- **Linear axes:** threaded SFU1605 screws (16 mm, 5 mm lead, a rounded
  groove), flanged ball nuts, BK12/BF12 end supports, HGR15 rails with
  their profile and four blocks with end seals, the carriage plate, and
  couplings to the motors.
- **Drag chains:** link by link (side plates and crossbars, 17 mm pitch)
  along the old paths.
- **Ducts:** Panduit Type G with its base, finger walls on a 12.7 mm pitch
  and cover lips, cover off as in the frames.
- **Tape reels:** revolved flanges and tape, the hub with a 12-spline bore.
- **Exfoliator:** machined housing with screws, the Teknic ClearPath servo
  (Teknic's CAD since 2026-11-25, with its label rectified from Overhead 1),
  the EXFOLIATOR label on its stage.
- **Microscope:** revolved objective (front lens, taper, green 20x band,
  knurled grip), nosepiece, the BX3-URA filter drum with its scale, filleted
  module housings, the camera, the ASI stage as two carriages with the
  acrylic insert and its screws, the mounting plate with its relief cut,
  the light source's fins, the THORLABS mark on the Thorlabs box, slotted
  docking fixtures with cap screws.
- **Chip tray:** 60 real pockets, each chip as a thin chamfered square
  (rotated where `chip_tray.json` says so), and the handwritten edge as a
  texture rectified from Overhead 1.
- **Shell:** window panes, flanges, outer clamp bars and acorn nuts on the
  studs (every ~95 mm, from the chamber model), the dished antechamber
  door with its hub, clamp bar and centre screw, and the QR sign's visible
  lower part as a texture rectified from Overhead 2.
- **Cameras:** both Amcrest balls at their calibrated poses (mounts not
  modelled).
- **Finishes:** brushed stainless (deck, walls, frames, door),
  bead-blasted and machined aluminium, ground steel, black oxide and
  anodising, painted housings, plastics, rubber, glass. They are PBR
  materials in the glTF; Blender adds the brushed grain and the glass.
- **Printed marks:** the arm's EPSON wordmarks are Epson's own relief. The
  badge, THORLABS and EXFOLIATOR are typeset in Liberation Sans, which is
  close to the printed lettering but not the vendors' logo artwork. Marks
  too small or specific to typeset (the QR sign, the handwriting, the
  servo's label) are textures taken from the published stills through the
  calibrated camera and lens.

**What the detail changed:**

- **The Epson's pose.** Fitted to Overhead 1's silhouette alone, Epson's CAD
  reaches IoU 0.78 (`../vision/out/epson_pose.json`, used for the segmentation
  training data), but that pose parks J3 at x = 1416 mm, past the far end of
  the 1200 mm box: Overhead 1 looks along the box and can't see the arm's
  depth. `fit_epson_cad.py` keeps J2 and J3 near the two-view fit of the
  outline (which also used Overhead 2's view of arm 2) and refits: IoU 0.633
  in Overhead 1 (the outline had 0.64), base underside at 182 mm, J3 at
  (1188, 359) mm, 81 mm from the outline's J3. The segmentation training
  data (`../vision/robotseg/`) was rendered on the base pose in
  `epson_pose.json`, which sits 34 mm (across) and 47 mm (in height) from
  this one.
- **No glove ports.** The chamber model assumes 8-inch ports at x = 348 and
  852 mm, z = 400 mm on both long sides. All four spots show the room through
  clear window in the unblurred 00:23 UTC frames, so none are modelled.

**Still approximate:** the stage and docking fixtures are built to their
sizes and the frames, not from vendor CAD (the BX3 microscope modules use
Evident's CAD since 2026-11-25, below); the backs of parts no camera sees are
inferred. Cables and tubing traced by colour were
added on 2026-11-25 (below); black and grey cables are still missing.

**How each part is placed:**

- **Two views:** the chip tray (its lattice in both views, with every chip
  drawn in its pocket from `chip_tray.json`: 3 empty, 1 rotated) and the two
  tape reels (ray intersections).
- **Silhouette fit, two views:** the Epson T6-B602S. The first model's shape
  was a hand-built outline from Epson's dimensioned T-B drawing (T-B manual
  Rev.13, pp. 43, 45, 52 and 162; kept as `scene.build_outline`):
  - base flange and sloped column
  - controller box (226 x 130 x 193 mm, underside at 272 mm), fixed to the
    base on a rear column, with its top-rear chamfer
  - arm 1, 103 mm wide, from 60 mm behind J1 to 51 mm past J2
  - arm 2, 135.5 mm wide, its top falling towards the tip
  - the ø20 J3 shaft (410 mm long, 200 mm stroke)
  - the 32 mm corrugated duct between fittings over J1 and J2, flattened to
    stay under the ceiling

  J1's position, the base's facing and height, the riser height and both arm
  angles are fitted to the robot's SAM 2.1 masks in both frames
  ([`silhouette.py`](silhouette.py)), within
  J1 ±132° and J2 ±150°. Overlap: IoU 0.64 in Overhead 1 and 0.82 in
  Overhead 2. The fit puts the base's underside at 161 mm (the chamber model
  reads 150 to 180) and parks J3 63 mm from the microscope objective.
  - **Epson's own CAD:** the detailed model draws the robot from Epson's
    STEP instead (below), posed by
    [`fit_epson_cad.py`](fit_epson_cad.py).
  - **The black object in Overhead 2:** this fit identifies the out-of-focus
    black object at its lower right. The model alone matches Overhead 2's
    white housing plus that object at IoU 0.77, so the object rides on
    arm 2. It is modelled as a black unit on arm 2; its make is not known.
- **Datasheet modules:**
  - the microscope is Olympus/Evident BX3 modules on a custom plate: a
    BX3-URA illuminator (drum 180 mm, body 402.5 mm long with the lamp port),
    a U-DP dual port (88 x 151 x 57 mm) and a U-TLU tube (ø60 x 57.6 mm).
    Since 2026-11-25 all three are Evident's own CAD (`evident_cad.py`)
  - a 20x objective (green ring)
  - the stage is probably an ASI OE-1250 (228.6 x 215.9 x 45.1 mm)
  - the large black THORLABS box has no connectors, so it is drawn as a
    breadboard platform rather than a controller
- **One view, onto a known plane:** the breadboards (edges back-projected at
  their heights), the gantry's posts, plate, screws and motors (Overhead 2),
  the exfoliator housing, stage and motors, the microscope's elevated
  breadboard, the Thorlabs platform and the two black docking fixtures
  (Overhead 1), and the tape measure on the deck.
- **Standard sizes:** M6 holes on a 25 mm grid (12.5 mm from the edge) on
  12.7 mm Thorlabs breadboards; NEMA 23 (57.2 mm) and NEMA 17 (42.3 mm)
  steppers; 16 mm ball screws; Panduit Type G 1 x 2 in slotted duct
  (32 x 54 mm).
- **The shell** is the chamber model's: 1200 x 1120 x 790 mm, sloped long
  windows. The far end is drawn as a window frame, because the room shows
  through it in Overhead 1.

**Accuracy:**

- **Parts placed from both views** reproject closely in both frames. The tray
  is within 0.4 px, and the two reels within 2 and 9 px.
- **The Epson** overlaps its masks at the IoU above (0.64 and 0.82) as the
  outline. Epson's CAD overlaps Overhead 1's mask at IoU 0.633; Overhead 2's
  mask of arm 2 wasn't kept, so the CAD isn't scored there.
- **Parts placed from one view** sit right in that view, but their depth along
  the ray rests on an assumed height. In the other view they can be off by 20
  to 50 mm.
- **Hidden geometry is inferred:** the breadboards' extents behind equipment,
  the far end, and the backs of parts.
- **Cables:** blue cables, green tubing and red wires traced in the stills since
  2026-11-25 (below); black and grey cables are not modelled.

**Files:** `out/glovebox.glb` (every part as its own node, with PBR
finishes and textured decals; opens in any glTF viewer),
`out/stl/<group>.stl` (one per group, decimated to at most 40k faces for
GitHub's STL viewer), the renders above and `out/parts.json`. The GLB and
`stl/epson.stl` contain a tessellation of Epson's published T6-B602S CAD, and
the GLB and `stl/exfoliator.stl` one of Teknic's ClearPath CAD; both STEP files
are downloaded at build time and not stored here. Rebuild with

```
cd design/aurora-security-cams/reconstruction
python fit_epson_cad.py                    # optional: refit the Epson (writes out/epson_cad_pose.json)
xvfb-run -a python cables.py               # optional: re-trace the cables (out/cables.json)
BLENDER=/path/to/blender-4.2/blender xvfb-run -a python build_reconstruction.py
python motion.py                           # the Epson's allowable motion (out/epson_motion.*)
# the AURORA video (frames dumped as FRAMES/NNNN.jpg, from a residential IP):
xvfb-run -a python video_register.py FRAMES          # out/video_cameras.json, about 15 min on 4 cores
BLENDER=... xvfb-run -a python build_reconstruction.py --renders-only --video-frames FRAMES \
    --views video_transfer_612 video_transfer_640    # needs out/video_robot_poses.json
```

(numpy, opencv, trimesh, shapely, pyvista, scipy, scikit-image, gmsh,
fast-simplification; torch and kornia for LoFTR in `video_register.py`;
Blender 4.2 LTS for the Cycles renders, about 15 minutes on 4 CPU cores.
Without Blender the build still writes the model and the overlays.)

## Refinement from the AURORA video, vendor CAD and motion (2026-11-25)

**The video.** The [AURORA video](https://www.youtube.com/watch?v=moBCWzP9Izw)
(2026-07-22, 60 s, 1080p at 29.97 fps) was downloaded again through the Pi 5
at 800 KB/s (YouTube blocks the runner) and gone through frame by frame. Two
shots show this glovebox:

- **Sample Transfer, frames 600 to 662:** the Epson carries the chip tray past
  the docking fixtures, under a handheld camera.
- **Exfoliation, frames 675 to 746:** a close-up of the exfoliator head: a
  Montalvo X-series load cell (50 N / 10 lb), a blue tape reel, STEPPERONLINE
  NEMA 23 steppers, a ball-screw stage marked "400mm", a drag chain, and blue
  tubing in yellow printed clips.

The other shots are other stations: the Utah sample-retrieval T6, optical
cataloging on an ASI stage, archival, and the Arkansas 2D-QMaP glovebox.

**Structure from motion doesn't work on this footage.** COLMAP 4.2 (pycolmap)
was run on every frame of both shots:

- The default mapper finds no initial pair.
- With relaxed thresholds, the self-calibrated focal length runs off: fx 3700
  against fy 1460 px with an OPENCV model, and 2500 to 17,000 px with
  SIMPLE_RADIAL.
- The handheld camera pans more than it moves, so the scene gives too little
  parallax to calibrate itself.

**Registration against the calibrated cameras instead**
([`video_register.py`](video_register.py)).
Each frame is placed in the chamber frame through the published stills, whose
cameras are calibrated:

1. LoFTR (kornia, outdoor weights) matches the frame against the Overhead 1
   still. On frame 604 it finds 108 consistent matches. SIFT finds 31, nearly
   all on the Epson's base labels: the change of viewpoint and scale is too
   large for it.
2. MAGSAC on the fundamental matrix keeps the consistent matches.
3. Each matched still pixel is lifted to 3D through Overhead 1's pose and lens
   onto the model's depth.
4. PnP with RANSAC places the frame.
5. One focal length and one radial term for the shot (SIMPLE_RADIAL,
   principal point at the centre) and every frame's pose are refined together
   by robust least squares over all frames.

| Shot | Frames | Placed | Focal length (px) | k1 | Horizontal FOV | Median error | Inliers a frame |
|---|---|---|---|---|---|---|---|
| Sample Transfer | 63 | 63 | 1064 ± 4 | −0.008 | 84.1° | 4.4 px | 79 |
| Exfoliation | 72 (every sixth tried) | 0 | | | | | |

- **The video camera** has a focal length of 1064 px at 1920 x 1080 (about 21 mm full-frame equivalent).
  - **Distortion:** almost none is left (k1 −0.008 ± 0.004), as expected of a phone's corrected video.
  - **Position:** about (375, 185, 531) mm, 185 mm in from the open side and 531 mm above the deck. The open-side window must have been off in July.
  - **Movement:** 134 mm between the first and last frame, mostly a pan. Per-frame positions scatter by about 13 mm around a 9-frame mean.
  - **The first pass,** on every third frame, agrees: 1072 ± 6 px.
- **The Exfoliation shot doesn't register.** None of the 12 frames tried (every sixth) could be placed. LoFTR finds only 23 to 30 matches a frame against both stills, against about 130 a frame in the transfer shot. That is too few for PnP, which needs 25 inliers.
  The head has been rebuilt since July: the reels are red in November, not
  blue.
- **What the 3D points rest on:** the model. Parts that moved between July and
  November drop out as outliers rather than bending the pose, which is why
  only about 60 % of the matches are inliers.

The model from two registered frames, rendered with Cycles through the video
camera (its focal length and radial term), with the robot posed as in each
frame. The pose comes from the shaft collar and J2 picked in the frame, then
inverse kinematics on the fitted base
([`out/video_robot_poses.json`](out/video_robot_poses.json)).
The frame is on the left. The chip tray stays on the gantry in the model,
while in the video the gripper is carrying it:

![Frame 612 of the AURORA video (left) and the model through the registered camera (right)](out/video_transfer_612.jpg)

![Frame 640 (left) and the model (right)](out/video_transfer_640.jpg)



**What the video and the references added to the model:**

- **Teknic ClearPath servo.** The pin-fin unit with the QR label is a Teknic
  ClearPath CPM NEMA 23 integrated servo. The evidence:
  - its pin-fin rear cap, QR label and green status LED in the video
  - Teknic's own CAD has the same rear cap

  The scene now uses Teknic's STEP for the CPM-231x (keyed shaft), from
  [teknic.com](https://teknic.com/files/downloads/CPM-231x.zip) without a login
  ([`clearpath_cad.py`](clearpath_cad.py), meshed by gmsh,
  60k faces). Its rear cap faces Overhead 1, as in the still. The stack length
  is assumed. The STEP is fetched at build time and not stored here.
- **The Epson's end effector,** from the Sample Transfer shot and a
  [Borys lab photo](https://www.boryslab.com/) of this T6:
  - a dark-blue collar where the shaft leaves arm 2
  - a stainless body on the shaft end, with a loop of clear-green tubing
  - a black parallel gripper with finger plates
  - three teal tubes from arm 2 into the hollow shaft's top
  - the orange status lamp on the base

  Sizes are scaled from the ø20 mm shaft. The November stills don't show the
  tool.
- **Cables and tubing**
  ([`cables.py`](cables.py), `out/cables.json`).
  They were the most visible gap in both views.
  - **Traced by colour** in both published stills, inside the glovebox mask:
    21 runs of blue cable, 6 runs of green tubing, 5 runs of red wire.
  - **Lifted onto the model's depth:** the nearest surface behind each run,
    less the cable's radius.
  - **Limit:** a cable is right in the view it was traced from, and lies on
    the surfaces under it from any other view.
  - **Not traced:** black cables, which can't be told from black anodised
    parts by colour, and grey ones.

**Equipment identified** (desk research; vendor CAD only where it downloads
without a login):

| Part | Identification | CAD or drawing |
|---|---|---|
| Pin-fin servo | Teknic ClearPath CPM NEMA 23 (medium confidence on the frame size; stack length unknown) | STEP, no login; [dimensional drawing](https://teknic.com/files/downloads/23xx%20CPM%20Dimensional%20Drawing.pdf): 59.1 mm flange, ø38.10 mm pilot, ø9.53 mm keyed shaft |
| Load cell | Montalvo X-series, Size 0, standard mount, 50 N / 10 lb (high confidence on series and size) | Body ø55 x 50 mm, M12 4-pin connector (datasheet X-US-12); Montalvo's CAD needs an account |
| Steppers | StepperOnline NEMA 23 and NEMA 17 | Datasheet PDFs without a login: NEMA 23 flange 57.3 mm, NEMA 17 42.3 mm; STEP needs an account |
| "400mm" stage | Low confidence: FUYU FSK40/FSL40 (40 mm wide) or a generic SFU1605 stage (80 mm wide) | Measuring the base width would settle it |
| "THORLABS" box | Probably a Thorlabs Nexus breadboard seen edge-on | STEP per item without a login (found later the same day, see [Vendor CAD](#vendor-cad-what-downloads-freely-and-what-needs-a-sign-in)) |
| Glovebox | LC Technology Solutions, custom; 15 in round antechamber | No public drawings; LC Tech provides SolidWorks models on request |
| Amcrest turret | IP5M-T1179EW-AI-V3: ø109.9 x 100.9 mm, mounting holes on ø84 mm | Manual drawing |

Further references, not used yet: the
[MonArk Foundry site](https://www.monarkfoundry.org/) has photos of the
exfoliator outside the box and of the optical cataloger. Montana State's
YouTube video `LR3gITOB_OI` ("Shaping the Future of Science at the MonArk
Quantum Foundry") may show the hardware.

**Allowable motion**
([`motion.py`](motion.py),
[`out/epson_motion.json`](out/epson_motion.json)):

- **Method:** every (J1, J2) pair within the manual's limits (J1 ±132°,
  J2 ±150°), on a 2° grid, is posed with Epson's CAD on the fitted base, with
  the shaft up.
- **Collision test:** points on arm 1, arm 2, the unit on arm 2 and the shaft
  are tested against the box (walls, sloped windows, ceiling) and against a
  10 mm voxel grid of every other part.
- **Left out:** the user duct, which flexes with J2.

- **Result** (re-run on 2026-11-25 with Evident's microscope CAD): 25 % of the manual's J1 x J2 range is free. 56 % puts the arm through a wall, a window or the ceiling, and 19 % through equipment, mostly with the gripper, which hangs to 234 mm above the deck with the shaft up.
- **J1** is usable from −98° to +50° of its ±132°. Beyond that range, the arm runs into a wall or a window.
- **The J3 shaft can reach** x = 337 to 1128 mm and y = 275 to 1013 mm (the green area below).

![Epson joint space and J3 reach inside the box](out/epson_motion.png)

**Checked against the video.** The two robot poses read off the video
(below), frames 612 (J1 −48.6°, J2 81.6°) and 640 (J1 −33.0°, J2 42.5°), are
within Epson's limits:

- **Frame 612** is collision-free in the model.
- **Frame 640** puts arm 2 through the November supply reel (z = 386 to
  460 mm). That fits the head having been rebuilt since July.

**A conflict in the model, found by the sweep.** At the parked pose fitted to
Overhead 1 (J1 25.1°, J2 34.2°), arm 2:

- reaches x = 1245 mm, 45 mm past the far-end window of the 1200 mm box
- overlaps the microscope's U-DP dual port and camera

Arm 2 and the shaft really do sit by the microscope, so one of these is off:
the base pose, the box length, or the microscope's placement. A tape-measured
inside length of the box would decide between the first two.

## Vendor CAD: what downloads freely and what needs a sign-in

Checked on 2026-11-25. Two corrections to the table above: Thorlabs offers
STEP files on each item page without a login, and Evident's BX3 modules
download directly too.

**Needs a free account:**

| Part | Product page | CAD | Sign-up |
|---|---|---|---|
| Montalvo X-series load cell (10 lb / 50 N) | [X-series](https://montalvo.com/products/narrow-web-pulley-load-cells-x-series/) | [standard-mount drawings](https://montalvo.com/download/x-series-load-cell-drawings-standard-mount/), [flange-mount](https://montalvo.com/download/x-series-load-cell-drawings-flange-mount/) (PDF, DWG, SLDPRT) | [create an account](https://montalvo.com/create-an-account/) |
| StepperOnline NEMA 23, e.g. 23HS22-2804S | [23HS22-2804S](https://www.omc-stepperonline.com/nema-23-bipolar-1-8deg-1-26nm-178-4oz-in-2-8a-2-5v-57x57x56mm-4-wires-23hs22-2804s), [all NEMA 23](https://www.omc-stepperonline.com/nema-23-stepper-motor) | STEP on the product page's Download tab | [register](https://www.omc-stepperonline.com/register) |
| StepperOnline NEMA 17, e.g. 17HS19-2004S1 | [17HS19-2004S1](https://www.omc-stepperonline.com/nema-17-bipolar-59ncm-84oz-in-2a-42x48mm-4-wires-w-1m-cable-connector-17hs19-2004s1), [all NEMA 17](https://www.omc-stepperonline.com/nema-17-stepper-motor) | same | same |
| HIWIN HGR15 rail, HGH15CA block | [HG series](https://hiwin.com/products/linear-guideways/hg-series/) | [configurator](https://configure.hiwin.com/?pl=Linear%20Guideways) (or [hiwinsupport.com](https://www.hiwinsupport.com/cad_download/linear_guideway.aspx)) | sign-up at the end of the configurator |
| FUYU FSK40 stage (one candidate for the "400mm" stage) | [FSK40 in FUYU's CAD library](https://catalogs.fuyumotion.com/#/pages/product/detail?id=10004) | Download button on that page | email or QR-code login |

The motor models are typical ones: which StepperOnline motors these are isn't
known. The StepperOnline pages refuse automated access, so those two links
come from a search index and weren't opened.

**On request:** LC Technology Solutions builds its gloveboxes in SolidWorks
and shares the models per project
([contact form](https://lctechinc.com/contact/); the
[LC-1 page](https://lctechinc.com/lc-1-standard-glovebox-systems/) for the
standard boxes).

**No sign-in:**

| Part | CAD | Status |
|---|---|---|
| Evident BX3-URA, U-DP, U-TLU | [BX3-URA](https://adobeassets.evidentscientific.com/content/dam/mis/3d-objectives/BX3-URA.zip), [U-DP](https://adobeassets.evidentscientific.com/content/dam/mis/3d-objectives/U-DP.zip), [U-TLU](https://adobeassets.evidentscientific.com/content/dam/mis/3d-objectives/U-TLU.zip) (from [OEM downloads](https://evidentscientific.com/en/downloads/oem)) | used, below |
| Thorlabs breadboards, e.g. [MB3030/M](https://www.thorlabs.com/item/mb3030_m), Nexus [B3030A](https://www.thorlabs.com/item/B3030A) | STEP on each item page | not used: the boards in the box are cut to other sizes, and the THORLABS box isn't identified |
| ASI OE-1250 stage | [technical drawings](https://www.asiimaging.com/support/technical-drawings/) ("OE-1250 ASSEMBLY (CATALOG MODEL).zip") | not fetched: the site's bot check blocks the runner |
| Panduit G1X2 duct | 2D only (DWG, DXF, PDF on the [product page](https://www.panduit.com/en/products/wire-routing-management-protection/wiring-duct-accessories/wiring-duct-duct-covers/g1x2lg6.html)) | the duct is already built to it |

**Evident's CAD in the model** ([`evident_cad.py`](evident_cad.py)).
The hand-built BX3-URA, U-DP and U-TLU are replaced by Evident's own STEP
files: appearance models, meshed by gmsh at build time and not stored here.

- **Placement:** stacked on the optical axis that the hand-built modules
  used, with the illuminator's body on the nosepiece mount (z = 325 mm).
  - The BX3-URA is turned so its filter drum points towards the Epson, as in
    Overhead 1.
  - The U-DP's quarter turn was chosen by its outline over Overhead 1: at 0°
    and 180° it is wider than the white block under the tube, at 90° and 270°
    it matches it, and 270° fits the block's right edge slightly better.
- **Height:** the vendor stack is 17 mm taller than the hand-built one
  (215 mm against 198), so the camera on top moved up by that much.
- **Not changed:** the objective, nosepiece, camera, ASI stage and mounting
  plate.

## Photo textures, a cross-view check, reach and an articulated model (2026-11-25)

**Photo textures** ([`phototexture.py`](phototexture.py),
`out/glovebox_photo.glb`). Every static part now carries the colours the two
cameras saw on it: labels, wear, stains, the microscope drum's scale, and the
cables lying on surfaces.

- **How:**
  - each group of parts gets texture coordinates from xatlas, at 1.5 mm per texel
  - a ray through every pixel of each published 18:22 UTC still (lens distortion undone) is cast into the model with Embree, with the windows left out so rays pass through the glass
  - the first surface each ray hits takes the pixel's colour, weighted by how squarely and how closely the camera saw it
- **Pixels left out:**
  - outside the glovebox-interior mask (the blurred room)
  - on the robot (its SAM mask: the robot moves)
  - the burned-in clock and title
  - next to a jump in depth, where a pose error of a few mm would move one part's colour onto its neighbour
  - views more oblique than 63° (they fade in between 63° and 41°)
- **Where the cameras disagree:** where both cameras saw a texel and their colours differ by more than about 35 levels, one of them is looking at something the model lacks, and the texel falls back towards the part's finish. The deck takes only texels both cameras saw and agree on, because cables lying above it would otherwise be painted far from where they are.
- **White balance:** Overhead 2's colours are scaled to Overhead 1's over the texels both saw (gains B 1.15, G 1.05, R 0.99).
- **Not textured:** the robot, the cables, the camera housings and the decals keep their finishes. The robot's fitted pose (IoU 0.63) isn't tight enough to carry a projected texture.
- **Unseen surfaces** keep their own finish: the texture's metallic-roughness map holds each part's finish where no camera saw it and turns matte where the photo covers it. Its spare red channel carries the photo coverage, which `blender_render.py` uses to emit the photo's colour there instead of lighting it a second time.
- **Limit:** anything the model lacks (black cables, clutter) is painted onto the surface behind it. From the cameras' own viewpoints that looks right; from elsewhere it shows as flat streaks.

| From the open side (Cycles) | Inside, towards the Epson and the microscope |
|---|---|
| ![](out/photo_open_side.jpg) | ![](out/photo_epson.jpg) |

Towards the gantry: [`photo_gantry.jpg`](out/photo_gantry.jpg);
from above: [`photo_top.jpg`](out/photo_top.jpg). Through the
cameras, published frame on the left:
[Overhead 1](out/photo_view_cam0.jpg),
[Overhead 2](out/photo_view_cam1.jpg). Those two reproduce the
photos by construction wherever the model has a surface, so they test
nothing; the cross-view check below does.

**Cross-view check** (`phototexture.py --check`, `out/crossview.jpg`,
`out/crossview.json`). This tests the geometry without any textures:

1. Each pixel of one camera is traced to the model's surface.
2. That surface point is looked up in the other camera's photo, if that camera sees it.
3. With perfect geometry and matte surfaces, the result reproduces the first camera's photo.

The score is the median local normalised cross-correlation (NCC, 15 x 15 px) over textured pixels, per part:

| Parts | Overhead 1 into 2 | Overhead 2 into 1 |
|---|---|---|
| Chip tray, holder and chips (placed from both views) | 0.47 to 0.51 | 0.49 to 0.51 |
| Thorlabs platform | -0.06 | -0.16 |
| Exfoliator stage carriage | -0.15 | -0.11 |
| Main breadboard | -0.02 | -0.04 |
| Exfoliator breadboard | 0.16 | 0.05 |
| All overlapping pixels | -0.01 | 0.08 |

![Cross-view check: each camera's photo carried through the model into the other camera](out/crossview.jpg)

Only the parts placed from both views pass. The parts placed from one view
are off in depth by enough that the other camera sees something else where
the model puts them, which fits the 20 to 50 mm this README already allowed
for them.

**Can the two photos place those parts?** [`refine.py`](refine.py)
slides each of the 11 parts or groups placed from one view along its source
camera's ray, ±100 mm in 10 mm steps. Sliding along that ray keeps the part
where it is in the source frame and moves it in the other one. At each step
the script scores how well the two photos agree on the part's pixels, both ways.
An offset is accepted only if it beats zero by 0.08 and is a single clear
peak.

- **None is accepted,** so every part stays where it was (`out/refine.png`, `out/refine.json`).
- **Five can't be tested:** the docking fixtures, the gantry's Y axis, the printed carriage, the tape measure and the loose breadboard. The other camera doesn't see enough of them.
- **The six tested give jagged curves.** Four have a second peak within 0.06 of the best one, 40 to 180 mm away (the Thorlabs platform's best is -40 mm at 0.20, its rival +90 mm at 0.14). The two breadboards gain less than 0.08 over zero.
- **Why:** the two cameras look at the deck from nearly opposite ends, so few surfaces look alike in both. A third viewpoint, or a few tape readings, would pin these parts.

![Two-camera agreement against the offset along the source camera's ray](out/refine.png)

**Where the Epson can pick and place** ([`reach.py`](reach.py),
`out/epson_reach.json`). This adds the vertical axis and the stations to
`motion.py`'s sweep:

- **Height map:** a ray cast straight down every 5 mm gives the top of whatever is on the deck.
- **Reach map:** inverse kinematics gives both elbow configurations for every 5 mm cell. A configuration counts when:
  - it is within Epson's limits
  - the arm clears the box and every part with the shaft up
  - it lies in the largest free region of joint space (1° grid), so the arm can get there without a collision

  The map then shows how low the gripper's fingertips get coming straight down: the 200 mm stroke, or the tallest part within 35 mm of the shaft, whichever is higher.
- **Fingertips:** 234 mm above the deck with the shaft up, 34 mm at the end of the stroke.

![Epson reach map and joint space](out/epson_reach.png)

What it finds:

- **Reachable area:** 0.27 m² of the deck. Over the free deck towards the far window, the fingertips get down to 34 mm.
- **The chip tray, where the stills show it,** is 610 mm from J1, 10 mm beyond the arm's 600 mm reach. The gantry moves the tray. Assuming its carriages keep 70 mm from the ends of their screws, the tray's travel is x = 350 to 605 mm, y = 342 to 432 mm. Of that travel, 10 % is a hand-off zone the J3 axis can reach with the arm clear: x = 535 to 605 mm, y = 377 to 432 mm. The nearest point of it is 12 mm from where the gantry parked the tray. For this check, the tray and its carriage don't count as obstacles, because the gripper takes the tray by its fork at the tray's height.
- **The ASI stage's sample insert** sits under the microscope, so the gripper can't come down onto it. The stage has to move the insert out first.
- **The docking fixtures conflict with the model.** Their tops (282 mm) are above the fingertips with the shaft up (234 mm), so the arm can't pass over them. The AURORA video shows the tray carried past them. So either the fixtures are lower than the 280 mm read off Overhead 1, or the tool is shorter than the length scaled from the video. A tape reading of the fixtures' height would settle it.
- **The AURORA video's poses:**
  - frame 612 is free, with 10 mm clearance
  - frame 640 hits the supply reel, as `motion.py` found: the head was rebuilt after July

**Articulated model** ([`urdf_export.py`](urdf_export.py),
`out/urdf/aurora_glovebox.urdf`). The cell as a URDF, which simulators and motion planners (ROS, MoveIt, PyBullet, Isaac) load directly:

| Link | Joint | Range |
|---|---|---|
| `glovebox` | fixed | every static part, one mesh |
| `epson_base` | fixed, at the fitted base pose | |
| `epson_arm1` | J1, revolute about z | ±132° |
| `epson_arm2` | J2, revolute, 325 mm out | ±150° |
| `epson_shaft` | J3, prismatic, down, 275 mm out | 0 to 200 mm |
| `epson_tool` | J4, revolute about the shaft | ±360° |

- **Joint values:** the same convention as `epson_cad.py`, so a pose read off the robot's controller can be set directly.
- **Velocity limits:** Epson's maximum operating speeds from the T-series manual's specification table (T6-602S: J3 1000 mm/s, J4 1800°/s). J1 and J2 have only a composite tool speed there (4180 mm/s), so they carry J4's value as a loose bound.
- **Check:** the script loads the URDF with yourdfpy and poses it at the parked pose and the two video poses. Every Epson link lands within 0.0001 mm of `epson_cad.posed()`.
- **Not modelled:** the gantry, exfoliator and stage axes are fixed in the URDF. Which carriage moves what is inferred, not known.

Rebuild (after `build_reconstruction.py`):

```
cd design/aurora-security-cams/reconstruction
BLENDER=... xvfb-run -a python phototexture.py --check --render   # out/glovebox_photo.glb, out/crossview.*, out/photo_*.jpg
python refine.py                             # out/refine.json, out/refine.png
python reach.py                              # out/epson_reach.*  (~3 min)
python urdf_export.py                        # out/urdf/
```

(xatlas and embreex in addition to the packages above, and yourdfpy for the URDF check.)
