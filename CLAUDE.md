# CLAUDE.md

## What this is

sensor_calib_tas (Forkel, Berthold, Luettel, Maehlisch, IROS 2026): joint 6D extrinsic calibration of cameras,
LiDARs, radars and GNSS-based navigation systems with one multi-modal target (AprilTags, four holes, a radar
Doppler simulator, three RTK-GNSS antennas). All residuals are divided by their sigma and solved in one Ceres problem.
Branches: `itsc2025` (ROS 1, no GNSS), **`iros2026`** (this one, adds GNSS, ROS 1 and ROS 2), `master` (journal version,
adds camera intrinsics and uncertainties). One source tree, `ROS_VERSION` selects catkin or ament.

## Layout

- `extrinsic_sensor_calib/` - calibration node. `src/.../core/` is free of ROS: `sensor_calib.cpp` (measure, load/save,
  `calibrate()`), `sensors/{image_2d,cartesian_3d,polar_3d}.cpp` (cost functors; LiDAR and GNSS share `Cartesian3D`),
  `board.cpp`. `ros1/`, `ros2/` are wrappers. `config/` has the sensor lists and the target (`board_config.yaml`).
- `gnss_relative_measurement/` - antenna fixes to the INS frame (`navsat_to_ins_frame`) or to a local UTM frame
  (`navsat_to_local_utm`). `standstill_orientation_freezer` needs the unpublished `vehicle_msgs` and is skipped.
- `lidar_reference_point_detection/`, `radar_target_detection/`, submodule `apriltag_detection/` - detectors.
- `rqt_sensor_calib/` - GUI. `sensor_calib_msgs/` - messages.
- `demo/` (Git LFS) - `measurements_mucar3.bin` (21 recorded target poses) and a 5 s recording as ROS 1 and ROS 2 bag.
  Camera, LiDAR and radar only: **no GNSS data is published**.

The node is driven by topics `/sensor_calib/extrinsic_sensor_calib/requests/*` (load_from_file, solve, verify,
measure, reset_*), which is all the GUI does; results come back on latched topics next to them.

## Docker (replication)

- `Dockerfile` - ROS 2 Jazzy, CPU only, everything except the rqt plugin, demo measurements downloaded and checked.
- `docker/demo/run_demo.sh` - default command: A recorded measurements, B synthetic GNSS, C live detectors if the
  recording is mounted at `/bag`. `calib_demo.py` is the headless replacement of the GUI, `headless.launch.xml` the
  demo launch file without rviz2 and rqt.
- `docker/gnss_sim/` - C++ program on the upstream cores: simulates the three antennas for a known INS and vehicle
  pose on top of the real measurements, `SEEDS` noise draws (default 20), and prints the even/odd repeatability.

```bash
docker build --build-arg JOBS=3 -t osrr/unibwtas__sensor_calib_tas:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/unibwtas__sensor_calib_tas:demo
git lfs pull -I "demo/calibrate_mucar3/*"     # 1.1 GB, for part C
docker run --rm --cpus=3 -v "$PWD/demo/calibrate_mucar3:/bag:ro" osrr/unibwtas__sensor_calib_tas:demo
```
