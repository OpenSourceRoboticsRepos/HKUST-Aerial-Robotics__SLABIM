# CLAUDE.md

## What this is

SLABIM (Huang, Qiao, Yu, Liu, Shen, Zhang, Yin, "SLABIM: A SLAM-BIM Coupled Dataset in HKUST Main Building",
ICRA 2025, arXiv 2502.16856): a dataset, not a method. It pairs 12 handheld LiDAR (Livox Mid-360) + camera + IMU
sessions in the HKUST main building (`<X>F_Region<Y>`, X = 1,3,4,5, Y = 1,2,3) with the building's BIM
(meshes per storey and semantic class, plus CAD .dxf) and ground-truth poses from LiDAR scans, submaps and maps to
the BIM frame. The paper validates it on three tasks: global LiDAR-to-BIM registration (Table III: Pose Hough
Transform and 3D-BBS recall/time per session), pose tracking on BIM (qualitative only) and semantic mapping with
FM-Fusion (Table IV, IoU).

## Layout

- `README.md` - download links (SharePoint, now dead: "Sorry, you cannot access this document") and the dataset
  tree (`BIM/<X>F/{CAD,mesh}`, `calibration_files/`, `sensor_data/<session>/{images,points,map,submap,rosbag}`).
- `tutorial/` - placeholders only: `misc/config.py` (EasyDict YAML loader + Logger), `registration/eval.py`
  (`RegEval` with empty `evaluate`/`print_result`), `pose_tracking/eval.py` and `semantic_mapping/eval.py`
  (empty classes). No runnable evaluation code.
- `config/5F/5f_region_01.yaml` - parameters of the LiDAR-to-BIM registration method, which lives in the separate
  repo HKUST-Aerial-Robotics/LiDAR2BIM-Registration (C++, built for the older LiBIM-UST layout).
- `assets/` - figures and GIFs.

## Data

Public mirror without login: https://huggingface.co/datasets/BobH62/SLABIM (`BIM.zip` 96 MB,
`calibration_files/`, `sensor_data/<session>.zip` 5.9-40.6 GB each; smallest is 4F_Region3). It is the
February 2025 upload: per issue #4 the scans are stored in the map frame, so every line of `pose_frame_to_bim.txt`
holds the same pose (equal to `pose_map_to_bim.txt` and `pose_submap_to_bim.txt`, one 4x4 matrix).
Formats: `pose_frame_to_bim.txt` = `t x y z qx qy qz qw` per scan; submaps / scans are PCD; BIM meshes are PLY.

## Docker (replication)

- `Dockerfile` (`python:3.10-slim-bookworm` + Open3D 0.18, CPU only, non-root user `slabim`).
- `docker/fetch_sample.sh <dest> [session]` - downloads BIM, calibration files and one session from Hugging Face,
  drops rosbags and camera images after unzipping.
- `docker/slabim_demo.py` (default CMD) - for `SLABIM_SESSION` (default 4F_Region3) under `SLABIM_ROOT` (/data):
  checks counts against paper Tables II/III, moves every submap to the BIM frame with the GT pose and measures
  the fraction of points within 0.1 / 0.2 m of points sampled from the storey's BIM meshes (with a 1 m / 5 deg
  perturbed pose as a control); `SLABIM_GLOBAL_REG=1` adds a stand-in Open3D FPFH+RANSAC global registration
  (not the paper's methods). Writes `<session>_check.json` to `SLABIM_OUT` (default: a tempfile dir) and
  prints `[demo] RESULT: PASS|FAIL`.

```bash
docker build -t osrr/hkust-aerial-robotics__slabim:demo .
docker run --rm -v <data>:/data osrr/hkust-aerial-robotics__slabim:demo bash /slabim/docker/fetch_sample.sh /data
docker run --rm -v <data>:/data:ro osrr/hkust-aerial-robotics__slabim:demo
```
