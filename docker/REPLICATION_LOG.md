---
venue: IROS
year: 2023
repo: sair-lab__AirVO
url: https://github.com/sair-lab/AirVO
commit: d126577
paper: "AirVO: An Illumination-Robust Point-Line Visual Odometry"
languages: C++, Python
ros: ROS 1 Noetic
upstream_docker: "none in the repo (README points to prebuilt xukuanhit/air_slam images, not used)"
replication_files: CLAUDE.md, Dockerfile, docker/run_demo.sh, docker/fetch_umavi.sh, docker/prepare_umavi.py, docker/evaluate_ate.py, docker/airvo_uma.launch
base_image: nvidia/cuda:11.6.2-cudnn8-devel-ubuntu20.04
gpu_required: "yes"
data: downloaded UMA-VI third-floor-csc2 (3.4 GB) and third-floor-csc1 (3.3 GB) from Zenodo 7809282 (CC-BY-4.0)
demo: AirVO (airvo_iros branch, commit 75f39fb) on UMA-VI third-floor-csc2 with the authors' UMA config, TensorRT SuperPoint/SuperGlue, ATE with evo against the dataset's start/end ground truth
run_command: "docker build -t osrr/sair-lab__airvo:demo . && docker run --rm --gpus all --cpus=3 -v <data>:/data:ro -v <cache>:/cache osrr/sair-lab__airvo:demo /opt/airvo/docker/run_demo.sh /data/third-floor-csc2_2019-03-04-20-32-22_IllChange"
result: partial
result_detail: "TensorRT 8.4.3 / CUDA 11.6 (README stack), unmodified AirVO code, UMA-VI: third-floor-csc2 ATE RMSE median 0.274 m over 10 runs (0.165-0.346; paper 0.1312), only 4/10 within the preset 2x threshold of 0.262 m; third-floor-csc1 median 0.114 m over 5 runs (0.075-0.314; paper 0.1760), 5/5 within 0.352 m; the earlier zero-match failure was the TensorRT 8.6.1 FP16 SuperGlue engine returning all NaN; only 11-12 keyframes match the ground truth; conference-csc1/2 and OIVIO (offline) not run"
fixes: repo master is now AirSLAM, so the IROS code is fetched from branch airvo_iros at 75f39fb; TensorRT 8.4.3 + CUDA 11.6 from the public CUDA apt repo (no NGC); 8.6.1 tried first, its FP16 SuperGlue engine gives NaN; ROS Noetic from packages.ros.org; g2o built with apps+examples+OpenGL because FindG2O.cmake requires those libraries; -DG2O_USE_VENDORED_CERES; libnvinfer-plugin-dev; pip upgraded so numpy>=1.20 for evo; set +u around ROS setup; ROS_HOME in output dir; OIVIO data offline so UMA-VI used; parallel range download for slow Zenodo; rosbags pinned to 0.9.16 because evo 1.25.2 cannot import with 0.9.23
image_size: 13.5 GB
build_minutes: 12
work_minutes: 220
date: "2026-12-21"
---

## Summary

**Update: the result is now partial. This summary and the sections up to the reviewer note describe the
first session (TensorRT 8.6.1, failed); see "Resumed run (2026-12-21)" at the end.**

The GitHub repository `sair-lab/AirVO` now holds AirSLAM (T-RO 2025) on `master`;
the IROS 2023 AirVO code is on branch `airvo_iros` (commit `75f39fb`). The Docker
image builds that branch with ROS Noetic, OpenCV 4.2, g2o 20230223_git and
TensorRT 8.6.1.6 (public CUDA apt repository, no NGC account). The paper's OIVIO
data (Table I) is offline, so the demo uses UMA-VI (Table II), which is on Zenodo.

The build works, the authors' ONNX weights convert to TensorRT engines, and AirVO
reads all 986 stereo pairs of third-floor-csc2. SuperPoint returns 500 keypoints
per frame, but SuperGlue's left-right matching returns zero matches, so the
stereo initialisation (`stereo_point_match >= 100`) never succeeds: 0 keyframes,
empty trajectory, `[demo] RESULT: FAIL`. The obvious next test (TensorRT 8.4 +
CUDA 11.6, the README's tested versions) could not be run because another user's
training job took 23 of the GPU's 24 GB at 10:23 and was still holding it at
the end of the session. Result: **failed**, with the SuperGlue zero-match problem
as the blocker.

## Repository

- `master` (HEAD `d126577`, 2025-11-19): AirSLAM, package `air_slam` (PLNet, LightGlue,
  map refinement, relocalization). Not built here.
- `airvo_iros` (`75f39fb`, 2024-08-20): AirVO, package `air_vo`: `main.cpp` reads an ASL
  stereo folder, `MapBuilder` runs SuperPoint (TensorRT), SuperGlue (TensorRT, FP16),
  line detection and point-line association, g2o optimisation, and writes the keyframe
  trajectory in TUM format. Launch/config files for OIVIO, UMA-VI, EuRoC, RealSense.
  `run_batch.py` evaluates with `evo_ape tum <gt> <traj> -a`.
- Weights: `output/superpoint_v1_sim_int32.onnx`, `superglue_indoor_sim_int32.onnx`,
  `superglue_outdoor_sim_int32.onnx` (bundled, no download needed). No training code
  in either branch's C++ part; nothing was trained.

## Steps

1. Pass criterion, fixed before any run (09:20): AirVO on UMA-VI third-floor-csc2,
   translational ATE RMSE (evo_ape tum -a, SE(3) alignment, the authors' run_batch.py call)
   within 2x the paper's Table II value, i.e. <= 0.262 m (paper: 0.1312 m). If third-floor-csc1
   is also run: <= 0.352 m (paper 0.1760 m). OIVIO (Table I) is not available (see below).
   Ground-truth frame (decided before the first run, 09:38): UMA-VI's imu0_trajectory.csv is the
   IMU pose; AirVO outputs left-camera poses. The primary check converts the GT to the cam0 frame
   with T_cam_imu and the 9.1 ms time shift from the dataset's camchain-imu-bumblebee.yaml; the
   unconverted IMU-frame GT is reported too, as a secondary number (no verdict). The authors'
   own GT conversion (their traj_gt/uma folder) is not published.
2. Paper (arXiv 2212.07595): Table I OIVIO (9 sequences, AirVO 0.0537–0.1009 m), Table II
   UMA-VI (conference-csc1 0.5236, conference-csc2 0.1607, third-floor-csc1 0.1760,
   third-floor-csc2 0.1312 m), Table III ablation.
3. Data. OIVIO: arpg.github.io/oivio redirects to arpg.colorado.edu/oivio, which says
   "Trajectory downloads are temporarily unavailable"; its one Google Drive link and the 36
   per-sequence Drive links from the archived page (web.archive.org, 2020/2023) all return
   HTTP 404. UMA-VI: the sequences are on Zenodo record 7809282 (CC-BY-4.0, open). A single
   connection ran at 40–100 kB/s, so `docker/fetch_umavi.sh` fetches 32 byte ranges in
   parallel with resume and checks `checksum.md5`: third-floor-csc2 md5 OK
   (9f158f8d…), third-floor-csc1 md5 OK (ed6d7173…). Layout is ASL: cam0/cam1 = Bumblebee2
   1024x768 at 12.5 Hz (986 pairs for csc2), cam2/cam3 = uEye, imu0, and
   `imu0_trajectory.csv` = pseudo ground truth only for the first 10.2 s and last 8.9 s
   (240 poses, 59.8 s gap), as the paper notes.
4. Dockerfile (build logs `build1.log` … `build8.log` in the scratch folder):
   - Base `nvidia/cuda:11.8.0-cudnn8-devel-ubuntu20.04` (Docker Hub, public); TensorRT
     `libnvinfer8/-dev 8.6.1.6-1+cuda11.8`, `libnvonnxparsers8/-dev` from the CUDA apt repo
     already configured in the image; ROS Noetic from packages.ros.org with the current key.
   - build1: evo install left numpy 1.17 (old pip 20.0) → pip upgraded first (build2+).
   - build1/2: `FindG2O.cmake` marks `G2O_CLI_LIBRARY`, `G2O_VIEWER_LIBRARY`,
     `G2O_EXT_FREEGLUT_MINIMAL_LIBRARY`, … NOTFOUND → g2o built with apps (build2), then also
     examples (parser, interface, interactive, incremental; build3) and OpenGL/QGLViewer.
   - build3: `fatal error: ceres/internal/fixed_array.h` → `-DCMAKE_CXX_FLAGS=-DG2O_USE_VENDORED_CERES`
     (g2o was built with its vendored Ceres headers).
   - build4: `fatal error: NvInferPlugin.h` → `libnvinfer-plugin-dev` (+ `libnvinfer-headers-plugin-dev`, build5/6).
   - build6: success, all with `catkin_make -j3` / `cmake --build -j3`, `MAKEFLAGS=-j3`.
   - AirVO source: `git fetch --depth 1 … 75f39fb` (a full clone of the repo took > 4 min).
   - Image `osrr/sair-lab__airvo:demo`, 16.1 GB, non-root user `airvo`.
5. Run 1 (10:13, container `--cpus=3 --gpus all`, GPU free): first run aborted with
   `ROS_DISTRO: unbound variable` (my `set -u`; fixed). Second try at 10:13 with the GPU
   occupied by another user's process (23.2 GB of 24 GB): `Error in SuperPoint building`.
   A `trtexec` check in a throwaway container showed `OutOfMemory` and
   `Could not find any implementation for node Conv_2 + Relu_3`: GPU memory, not the model.
6. Run 1 again at 10:17 after that process ended (GPU 95 MiB used): engines built
   (`superpoint_v1_sim_int32.engine`, `superglue_indoor_sim_int32.engine`), 986 frames fed
   (`i ===== 985`, mean 32 ms per frame in main's loop), then
   `_keyframe_ids.size = 0`, `terminate called without an active exception`, empty
   `traj.txt` → `[demo] RESULT: FAIL (no trajectory written)` (`run_tf2_1.log`, `out/tf2_run1/airvo.log`).
7. Diagnosis (debug copy of the source with prints in `MapBuilder::Init`, built only in the
   scratch folder, upstream files untouched; `dbg/dbg.sh`): every frame gives
   `DBG feature_num 500 lines 67–86` and `DBG stereo_point_match 0`: SuperPoint works,
   left-right matching gives nothing, and `Init` needs >= 100 stereo matches
   (`src/map_builder.cc:254`). A second debug run, meant to print the raw SuperGlue match count
   before the epipolar filter (`src/frame.cc:140-149`), started after another training job of the same
   user took the GPU again (10:23, 23.2 GB, pid started 10:23:26): there even SuperPoint
   returned 0 keypoints (inference without enough memory), so it says nothing about SuperGlue.
8. CPU check of the stereo geometry (`dbg/rectcheck.py`, CPU-only container): rectifying
   5 pairs of third-floor-csc2 with the authors' `uma_bumblebee.yaml` (fisheye K, D, R, P) and
   matching ORB features gives 443, 468, 509, 531 matches that pass AirVO's stereo filter
   (median |dy| 0.00–0.15 px), and 0 on a frame with the lights off (mean intensity 2).
   So the rectification and the filter are fine; the zero stereo matches come from the
   SuperGlue stage (TensorRT 8.6.1, FP16 engine).
9. Started a TensorRT 8.4.3 / CUDA 11.6 variant (the README's tested stack;
   `trt84/Dockerfile.trt84`, scratch only). Stopped it while it was still pulling the base
   image: the GPU stayed occupied by the other job, so the variant could not have been
   tested in this session.

## Result

```
NVIDIA GeForce RTX 3090, 595.112.07
[demo] sequence third-floor-csc2_2019-03-04-20-32-22_IllChange, output /out
[demo] prepared 986 stereo pairs, 240 ground-truth poses
[demo] AirVO processed 986 frames, 0 keyframes in 198 s
[demo] RESULT: FAIL (no trajectory written; see /out/airvo.log)
```

Debug build (same engines, GPU free):

```
DBG feature_num 500 lines 75
DBG stereo_point_match 0
DBG feature_num 500 lines 67
DBG stereo_point_match 0
...
```

| Sequence (UMA-VI) | Paper Table II AirVO RMSE | Ours |
| --- | --- | --- |
| third-floor-csc2 | 0.1312 m | no trajectory (VO never initialised) |
| third-floor-csc1 | 0.1760 m | not run (downloaded, GPU unavailable) |

## How to reproduce

```
git clone -b osrr-replication https://github.com/OpenSourceRoboticsRepos/sair-lab__AirVO.git
cd sair-lab__AirVO
docker build --progress=plain -t osrr/sair-lab__airvo:demo .
docker/fetch_umavi.sh <data> third-floor-csc2      # 3.4 GB from Zenodo, md5-checked
mkdir -p <cache> && chmod 777 <cache>
docker run --rm --gpus all --cpus=3 -v <data>:/data:ro -v <cache>:/cache \
  osrr/sair-lab__airvo:demo \
  /opt/airvo/docker/run_demo.sh /data/third-floor-csc2_2019-03-04-20-32-22_IllChange
```

The first run builds the TensorRT engines into `<cache>/models` (about 3 minutes on an
RTX 3090); the GPU needs a few GB of free memory for that.

## Limitations / notes

- Result `failed`: the paper's method could be built and run end to end, but on this
  stack it does not initialise on the paper's UMA-VI data because SuperGlue stereo
  matching returns no matches. The rectification and the stereo filter are not the cause
  (ORB check, Step 8). Is it the TensorRT version (8.6.1 here, 8.4 in the README) with the FP16
  SuperGlue engine (`src/super_glue.cpp:132`)? Not confirmed: the TensorRT 8.4 test and a
  print of the raw SuperGlue match count could not run because of GPU memory.
- GPU sharing: another user's JAX training job (`openpi … train`) took 23.2 of 24 GB from
  10:23 until the end of the session; TensorRT cannot build or run AirVO's networks in the
  remaining 1.2 GB. Nothing of that job was touched.
- OIVIO (Table I, the paper's main benchmark) is offline: all known download links return 404.
- `master` (AirSLAM) was not built or run; the Dockerfile fetches `airvo_iros` at a pinned
  commit, because that is the paper's code.
- No CPU path: SuperPoint/SuperGlue run only through TensorRT.
- The upstream `CMakeLists.txt` hard-codes `CMAKE_BUILD_TYPE release` and adds `-w`; no
  `-march=native`.
- Data kept in the scratch folder (`data/umavi`, 6.3 GB unpacked) for a rerun.

## Reviewer note (main session, 2026-12-21)

Checked: `run_tf2_1.log` ends with `AirVO processed 986 frames, 0 keyframes in 198 s` and `RESULT: FAIL (no trajectory written …)`. The `DBG feature_num 500` / `DBG stereo_point_match 0` lines are quoted in this log, but the debug output file kept in the scratch dir (`dbg2.out`) is from a later attempt that stopped at a missing `setup.bash`, so those counts are on record only as quoted here. At review time another user's process held 23.2 of 24 GB of GPU memory, as the agent reports.

On hold, not final: the remaining test (the TensorRT 8.4 / CUDA 11.6 stack the README names, and a SuperGlue match-count print on the existing image) was blocked by GPU memory held by another user's job, not by the code. To be resumed when the GPU is free.

## Resumed run (2026-12-21)

GPU free (about 100 MiB used, 30-38 °C) at each check before a run. Criterion unchanged from Step 1: csc2 <= 0.262 m,
csc1 <= 0.352 m, camera-frame ground truth.

1. **Diagnostic on TensorRT 8.6.1** (image rebuilt; `dbg/sgdiag.sh`, a scratch copy of the source with prints,
   freshly built engines). Inputs are sane (500 + 500 keypoints, descriptor norm 1), but all 251,001 values of the
   501x501 SuperGlue score matrix are NaN in every frame printed. So the scores are neither below
   threshold nor mis-indexed; `decode()` turns the NaNs into 0 matches.
2. **FP32 on TensorRT 8.6.1.** FP16 is hard-coded (`src/super_glue.cpp:132`), not a config switch. Removing that line
   for SuperGlue only (scratch copy) gives 0 NaN, 409 raw / 394 filtered stereo matches on the first printed frame,
   240 keyframes, and csc2 ATE 0.2183 m (one run).
3. **Evaluator fix.** `evaluate_ate.py` had never been reached before and could not import evo:
   `No module named 'rosbags.serde.serdes'` (evo 1.25.2 with rosbags 0.9.23). 0.9.20 also fails, 0.9.16 works;
   pinned. `evo_ape tum -a` gives the same value as our script (0.218339 m).
4. **TensorRT 8.4.3 / CUDA 11.6 build.** The first attempt failed in the apt step for `libnvinfer-plugin*`: the
   certificate presented for developer.download.nvidia.com did not match the host name. Later the same host verified
   normally, and the unchanged Dockerfile built. Certificate checks were never disabled.
5. **Diagnostic on 8.4.3, upstream FP16:** 0 NaN, 412 raw / 396 filtered stereo matches on the first printed frame.
6. **Runs on 8.4.3, unmodified upstream code**, engines built separately from the 8.6 ones. The first two csc2 runs
   gave one PASS and one FAIL, so the total was then fixed at 10 csc2 and 5 csc1 runs before
   running the rest. All runs are listed.

| Sequence | Paper | Ours, median | Mean ± SD | Range | Within criterion |
| --- | --- | --- | --- | --- | --- |
| third-floor-csc2 (10 runs) | 0.1312 m | 0.2737 m | 0.261 ± 0.055 m | 0.165-0.346 m | 4/10 |
| third-floor-csc1 (5 runs) | 0.1760 m | 0.1141 m | 0.141 ± 0.098 m | 0.075-0.314 m | 5/5 |

csc2, in order: 0.1653, 0.2932, 0.2860, 0.1793, 0.2823, 0.2495, 0.2961, 0.3462, 0.2650, 0.2504.
csc1, in order: 0.0825, 0.1209, 0.0749, 0.3135, 0.1141.

**Result: partial.** AirVO now runs end to end on the paper's data. csc1 is within the criterion in every run and
its median is below the paper's error. csc2, the primary sequence, misses the criterion by its median and in
6 of 10 runs, and no run reaches the paper's 0.1312 m.

Notes:

- `run_demo.sh` judges a single run, so on csc2 it can print PASS or FAIL with the same image and data.
- The ATE rests on 11 (csc2) or 12 (csc1) keyframes matched to the start/end ground truth.
- Not established: why the runs differ, and why csc2 is worse than the paper. The authors' ground-truth files,
  frame convention and number of runs are not published.
- Not run: conference-csc1 and conference-csc2 (Table II), Table III's ablation, OIVIO (offline).
- The repo Dockerfile is now the 8.4.3 one; CLAUDE.md is updated. No 8.6 Dockerfile is kept in the repo.
- The 8.4.3 image built in about 11 minutes plus the base image pull (`build_minutes`).
- The first run on 8.4.3 took 710 s including engine building; later runs took 34-55 s.
- Evidence (scratch): `out/diag86`, `out/diag86_fp32`, `out/diag84`, `out/full84`, `out/repeats84.log`,
  `build_trt84_tlsfail.log`, `build_trt84_resume.log`.

## Reviewer note on the resumed run (main session, 2026-12-21)

This replaces the "On hold, not final" line of the reviewer note above. Checked: `repeats84.log` holds csc2 runs 3-10 and csc1 runs 3-5 with the values listed; the medians (0.274 m over 10 csc2 runs, 0.114 m over 5 csc1 runs) and the 4/10 and 5/5 counts recompute from the listed values. Table II of the paper gives AirVO 0.1312 m (third-floor-csc2) and 0.1760 m (third-floor-csc1). The TensorRT 8.6.1 debug log shows 251001 of 251001 SuperGlue outputs as NaN, the 8.4.3 log 412 stereo matches on the first frame, and `src/super_glue.cpp` sets `BuilderFlag::kFP16` unconditionally at commit 75f39fb.

The result is `partial`: AirVO runs unmodified on the paper's UMA-VI data with the README's TensorRT version and csc1 lies within the pre-set threshold (median below the paper's value), but on csc2 the median is about twice the paper's and only 4 of 10 runs meet the criterion. The ATE is measured only against the dataset's start/end ground truth (11-12 keyframes), conference-csc1/2 and the ablation were not run, and OIVIO is offline.
