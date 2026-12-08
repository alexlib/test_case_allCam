# test_case_allCam
Test case for the allCam from Si Chen

## openptv2

`parameters_Run1.yaml` is the legacy `parameters/` set converted with openptv2's `ParameterManager` (image names given
as `img/camN.%d`). Run:

```bash
openptv2-batch parameters_Run1.yaml 152934 152938    # results in res/run.zarr (not tracked)
openptv2-gui -w .
```

With the original cameras openptv2 reproduced the 2018 result in `res/rt_is.*` exactly (536, 535, 528, 538, 532 points;
positions within 13-16 um median).

The cameras in `cal/` were then corrected from the particles with openptv2's volume self-calibration (`vsc.run`,
exterior orientation and principal point, the calibration target holding the volume; 4 frames fitted, 1 checked):
reprojection of the matched particles 0.91 -> 0.60 px, matches with every camera within 1 px 19 -> 46 %; the target's
points fit a little worse (38 -> 59 um). The original camera files are in the git history (commit 59e9128). Keep
`criteria.eps0` at 0.03: the cameras still need a band of about 3.4 px.
