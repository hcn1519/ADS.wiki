# Documentation Sources

- Autoware docker - [Autoware Docker Installation](https://autowarefoundation.github.io/autoware-documentation/main/installation/autoware/docker-installation/)
- simulator - [tier4 - quick start](https://tier4.github.io/scenario_simulator_v2-docs/user_guide/QuickStart/)

# Launch Autoware Docker  

- Set up the volume for both autoware and autoware_map
- We cannot run simulator with docker for quick start

```shell
cd username # autoware, autoware_map directories are located
rocker --nvidia --x11 --user --volume ./autoware --volume ./autoware_map \
-- ghcr.io/autowarefoundation/autoware-universe:latest-cuda
```

---
# In Docker

1. Download Source codes from remote repositories

- create src directory in `autoware/`

```shell
mkdir src
vcs import src < autoware.repos  
vcs import src < simulator.repos
```

2. Build Autoware

```shell
MAKEFLAGS="-j1" colcon build --executor sequential --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```

- Default autoware builiding option need lots of memory(more than 32GB). Building Autoware will fail if the machine do not have enough memory especially building simulators. A workaround for this issue is to limit the memory usage of the build task.
- https://github.com/ros2/rosbag2/issues/872#issuecomment-1243003227

4. Running Simulator

- Simply running Autoware simulator with sample map

```shell
source ./install/setup.bash
ros2 launch autoware_launch planning_simulator.launch.xml \
map_path:=../autoware_map/sample-map-planning \
vehicle_model:=sample_vehicle sensor_model:=sample_sensor_kit
```

- Running predefined scenario

```
ros2 launch scenario_test_runner scenario_test_runner.launch.py \
  architecture_type:=awf/universe \
  record:=false \
  scenario:='$(find-pkg-share scenario_test_runner)/scenario/sample.yaml' \
  sensor_model:=sample_sensor_kit \
  vehicle_model:=sample_vehicle
```