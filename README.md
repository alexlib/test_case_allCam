# test_case_allCam

Test case for the allCam from Si Chen: four cameras looking through a glass wall into water, 5 frames
(152934-152938) of 2048 x 1536 px images, processed in 2018 with the legacy OpenPTV. This folder is now an
[openptv2](https://github.com/alexlib/openptv2) (OpenPTV 2.0) working folder.

![Trajectories found by openptv2](docs/trajectories_3d.png)

Interactive 3D view: [docs/trajectories_3d.html](docs/trajectories_3d.html) (download and open in a browser, or
[view it online](https://htmlpreview.github.io/?https://github.com/alexlib/test_case_allCam/blob/master/docs/trajectories_3d.html)):
drag to rotate, scroll to zoom, hover over a point for its trajectory, frame and speed; the cameras can be switched on in
the legend.

## Run it

With [openptv2](https://github.com/alexlib/openptv2) installed (or from an openptv2 checkout with `uv run`):

```bash
openptv2-batch parameters_Run1.yaml 152934 152938    # detection, correspondences, tracking -> res/run.zarr
openptv2-gui -w .                                     # the GUI
```

The results go to `res/run.zarr` (not tracked by git). From an openptv2 checkout, the trajectories in 3D:

```bash
uv run --extra viz marimo run src/openptv2/gui/trajectories_3d_nb.py -- --yaml /path/to/test_case_allCam/parameters_Run1.yaml
```

## What was done to make it an openptv2 working folder

1. **One parameter file.** openptv2 keeps all settings in a single YAML file, which is the source of truth for a run.
   `parameters_Run1.yaml` was made from the legacy `parameters/*.par` with openptv2's `ParameterManager`
   (`from_directory("parameters")`, then `to_yaml("parameters_Run1.yaml")`). The `.par` files stay, for the record.
2. **Image names with a frame number.** The legacy base names `img/cam1.` became `img/cam1.%d`, so that frame 152934
   reads `img/cam1.152934`.
3. **Results in a run store.** openptv2 writes detections, correspondences and trajectories to `res/run.zarr` instead of
   `rt_is.*`/`ptv_is.*` text files; the 2018 files in `res/` stay for comparison. `res/run.zarr/` and `run_log.jsonl`
   are in `.gitignore`.
4. **Check against 2018.** With the original cameras openptv2 found exactly the 2018 numbers of 3D points (536, 535, 528,
   538, 532 in the five frames), at positions a median 13-16 um (at most 80 um) from those in `res/rt_is.*`.

Settings worth knowing: all four cameras must see a particle (`ptv.allcam_flag: true`); the epipolar band is
`criteria.eps0: 0.03` mm (8.7 px); air - glass (8.8 mm, n = 1.49) - water (n = 1.33).

## How the calibration was checked and improved

**The calibration dots are numbered right.** Each camera sees 77-93 of the 351 dots of the staircase target
(`cal/target_on_largepart.txt`, depth 0 to 37.5 mm); every numbered dot is the detected blob nearest to where the other
cameras put it (checked with openptv2's disparity viewer, `src/openptv2/gui/disparity_nb.py`).

**But the cameras agreed only loosely on the particles.** A matched particle's blobs lay a median 0.88 px from the
epipolar lines of its partners, and the band they needed was about 4 px (a well-calibrated rig needs well under 1 px).
The original calibration was made from three plate positions (`multi_planes.par`), whose images are not in this folder,
and the target lies partly outside the measured volume (z -20 to 20 mm).

**Correction from the particles.** openptv2's volume self-calibration (`python -m openptv2.vsc.run`) fitted the cameras
and the particle positions together, with the calibration target's points holding the volume in place (5 % of the
weight). The camera model was chosen by leaving frames and target points out: exterior orientation and principal point
(lens distortion did not help). Four frames were fitted, the fifth kept for checking.

| | original cameras | corrected cameras |
|---|---|---|
| reprojection error of the matched particles, median | 0.91 px | 0.60 px |
| matched particles with every camera within 1 px | 19 % | 46 % |
| consistent matches at a 1 px band, on the frame not fitted | 12 | 67 |
| 3D points per frame | 536, 535, 528, 538, 532 | 539, 539, 530, 543, 535 |
| trajectories over all five frames | 433 | 430 |
| target points left out of the fit, distance from their known position | 38 um | 59 um |

The particle positions are now much more consistent between the cameras; the target's points fit a little worse. The
numbers of points and trajectories hardly change, because the wide band and the four-camera rule already found these
particles. The correction is well determined (5.9 standard errors over random halves of the data) and changes velocities
by less than 0.5 %. A remaining error of about 0.3 px, the same for neighbouring particles, is something the camera model
cannot describe; the cameras still need a band of about 3.4 px, so `criteria.eps0` stays at 0.03 mm.

The original camera files are in the git history (commit 59e9128).

## The camera setup (corrected)

![Cameras, glass wall, calibration target and particles](docs/camera_setup.png)

The four cameras stand about 430-455 mm from the centre of the volume, above the glass wall (z = 91 mm), in a rectangle:
two at y = +145 to +155 mm, two at y = -67 mm, at x = -170 to -210 mm and +176 to +200 mm. Each looks down at about
31-33 degrees from the z axis.

| camera | position x, y, z [mm] | viewing direction | from the z axis | focal length | principal point xh, yh [mm] |
|---|---|---|---|---|---|
| 1 | -169.8, 143.8, 366.7 | +0.405, -0.368, -0.837 | 33.2 deg | 54.13 mm | -0.763, -0.047 |
| 2 | 176.3, 153.2, 391.2 | -0.407, -0.360, -0.839 | 32.9 deg | 57.46 mm | +0.103, +0.403 |
| 3 | -209.8, -68.3, 380.2 | +0.505, +0.163, -0.848 | 32.0 deg | 58.18 mm | +0.032, -0.432 |
| 4 | 199.6, -66.7, 385.9 | -0.484, +0.175, -0.858 | 31.0 deg | 58.24 mm | -0.337, +0.476 |

Angles between the cameras' viewing axes: 1-2 48.0, 1-3 31.3, 1-4 62.8, 2-3 63.4, 2-4 31.4, 3-4 59.3 degrees.

What the correction changed: camera 1 most (its axis turned by about 2 degrees, its principal point moved from -2.56,
+1.09 to -0.76, -0.05 mm, its position by 2 mm); cameras 2-4 by fractions of a degree and of a millimetre. The focal
lengths, the lens terms (none) and the glass wall were not changed.
