# CLAUDE.md

Guidance for Claude Code (claude.ai/code) when working with this repository.

## What this is

The GitHub repository `sair-lab/AirVO` now redirects to and holds **AirSLAM**
(T-RO 2025): point-line visual (-inertial) SLAM with PLNet (a joint keypoint
and line CNN), LightGlue matching, map refinement and relocalization, all
accelerated with NVIDIA TensorRT.

The IROS 2023 paper **"AirVO: An Illumination-Robust Point-Line Visual
Odometry"** (Xu, Hao, Yuan, Wang, Xie) corresponds to the upstream branch
`airvo_iros` (last commit `75f39fb`, ROS package `air_vo`): stereo VO with
SuperPoint keypoints, SuperGlue matching, LSD-style line detection with
point-line association, and g2o optimisation of points and Plücker lines.
The Docker replication builds that branch.

## Build (master = AirSLAM, native)

ROS Noetic catkin package `air_slam`; needs OpenCV 4.2, Eigen 3, g2o
(tag 20230223_git), gflags, glog, yaml-cpp, Boost, CUDA and TensorRT 8.6
(`nvinfer`, `nvonnxparser`).

```
cd ~/catkin_ws/src && git clone https://github.com/sair-lab/AirSLAM.git
cd .. && catkin_make -j3
```

## Run (master)

- `launch/visual_odometry/vo_*.launch`: VO / VIO mapping (EuRoC, OIVIO, UMA-VI, TartanAir).
- `launch/map_refinement/mr_*.launch`: offline map optimisation.
- `launch/relocalization/reloc_*.launch`: relocalization in a saved map.
- `scripts/run_batch_*.py`, `scripts/evaluation.py`: batch runs and evo-based evaluation.

Data are read in ASL layout (`cam0/data`, `cam1/data`, optional `imu0/data.csv`).
TensorRT engines are built from `output/*.onnx` on first run and cached next to them.

## Architecture (master)

- `demo/`: executables (`visual_odometry`, `map_refinement`, `relocalization`, `test_feature`).
- `src/plnet.cpp`, `src/super_point.cpp`, `src/light_glue.cpp`, `src/super_glue.cpp`: TensorRT inference.
- `src/feature_detector.cc`, `src/line_processor.cc`, `src/point_matcher.cc`: front end.
- `src/map_builder.cc`, `src/map.cc`, `src/g2o_optimization/`: tracking, keyframes, BA, IMU.
- `src/map_refiner.cc`, `src/map_user.cc`, `src/bow/`, `3rdparty/DBoW2`: loop/map refinement and relocalization.
- `3rdparty/tensorrtbuffer`: TensorRT buffer helpers.

## Architecture (airvo_iros, the paper's code)

- `main.cpp`: reads a stereo ASL folder, feeds `MapBuilder`, writes the keyframe
  trajectory (TUM format: `t x y z qx qy qz qw`) to `traj_path`.
- `src/super_point.cpp`, `src/super_glue.cpp`: TensorRT SuperPoint/SuperGlue (FP16).
- `src/line_processor.cc`: line detection, merging, point-line association.
- `src/map_builder.cc`, `src/map.cc`, `src/g2o_optimization/`: tracking and local BA with lines.
- `launch/*.launch`, `configs/*.yaml`: per-dataset settings (OIVIO, UMA-VI, EuRoC, RealSense).

## Docker (replication)

- `Dockerfile`: `nvidia/cuda:11.6.2-cudnn8-devel-ubuntu20.04` + ROS Noetic (packages.ros.org)
  + TensorRT 8.4.3 from the public CUDA apt repository + g2o 20230223_git, then
  clones `airvo_iros` at commit `75f39fb` and builds it with `catkin_make -j3`.
- `docker/fetch_umavi.sh <data> [sequence]`: parallel, md5-checked download of a
  UMA-VI sequence from Zenodo (record 7809282, CC-BY-4.0).
- `docker/run_demo.sh <sequence dir>`: converts the sequence to the layout AirVO reads,
  runs AirVO headless with the authors' UMA-VI config, evaluates ATE with
  `evo_ape tum -a` (as in the authors' `run_batch.py`) and prints `[demo] RESULT: PASS|FAIL`.
- `docker/prepare_umavi.py`, `docker/airvo_uma.launch`: helpers used by the demo.

```
docker build --progress=plain -t osrr/sair-lab__airvo:demo .
docker/fetch_umavi.sh <data> third-floor-csc2
docker run --rm --gpus all --cpus=3 -v <data>:/data:ro -v <cache>:/cache \
  osrr/sair-lab__airvo:demo /opt/airvo/docker/run_demo.sh /data/third-floor-csc2_2019-03-04-20-32-22_IllChange
```

A GPU is required (TensorRT); there is no CPU path.

- Keep TensorRT 8.4.3 / CUDA 11.6 (upstream README versions). With TensorRT 8.6.1 the
  FP16 SuperGlue engine outputs only NaN, giving 0 stereo matches and no trajectory; an
  FP32 engine (drop `kFP16` in `src/super_glue.cpp`) avoids that on 8.6.1.
- Engines in `<cache>` belong to one TensorRT version; the first build takes 10+ minutes.
- The ATE varies between runs of the same image and data (csc2: 0.17-0.35 m over 10 runs; cause not investigated), and
  only 11-12 keyframes match the start/end ground truth: repeat runs before comparing.
