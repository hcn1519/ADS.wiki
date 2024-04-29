# Documentation Sources

- Autoware docker - [Autoware Docker Installation](https://autowarefoundation.github.io/autoware-documentation/main/installation/autoware/docker-installation/)
- simulator - [tier4 - quick start](https://tier4.github.io/scenario_simulator_v2-docs/user_guide/QuickStart/)

# Installation

- If your major task is running/replaying [scenario simulator v2](https://github.com/tier4/scenario_simulator_v2.git) on top of the Autoware, you can start with [prebuilt image](https://github.com/autowarefoundation/autoware/pkgs/container/autoware-universe) that Autoware release. You can save a lot of time by skipping many build issues.

## Tested Version

- ubuntu 22.04
- [ROS 2 humble](https://docs.ros.org/en/foxy/Releases.html)
- NVIDIA cuda

## Installation

1. Download docker image

```shell
docker pull ghcr.io/autowarefoundation/autoware-universe:humble-latest-prebuilt
```

2. Create `autoware_map` directory and download map data

> Note: You can create it anywhere. Just specify that directory as an additional volume when running docker.

```shell
mkdir autoware_map
```

3. Launch docker


```shell
cd username # move where autoware_map directory is located
rocker --nvidia --x11 --user --volume ./autoware_map \
-- ghcr.io/autowarefoundation/autoware-universe:humble-latest-prebuilt
```

```
rocker --nvidia --x11 --user --volume ./autoware_map \
-- hcn1519/humble-202402-prebuilt-cuda-with-simulator:latest
```

4. Create `src` directory in `autoware/` and import simulator source code

> If your repository does not have `simulator.repos` at `autoware/`, create one and import it.([simulator.repos](https://github.com/autowarefoundation/autoware/blob/main/simulator.repos))

```
echo 'repositories:
  simulator/scenario_simulator:
    type: git
    url: https://github.com/tier4/scenario_simulator_v2.git
    version: master' > simulator.repos
```

```
echo 'repositories:
  simulator/scenario_simulator:
    type: git
    url: https://github.com/tier4/scenario_simulator_v2.git
    version: master' | sudo tee simulator.repos > /dev/null
```

```shell
cd somePath/autoware/
mkdir src
vcs import src < simulator.repos
```

5. Update dependencies

```shell
sudo apt update
rosdep update
rosdep install -y --from-paths src --ignore-src --rosdistro $ROS_DISTRO
```

6. Build Autoware simulator package using colcon

```shell
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```

7. Source the workspace setup script

```shell
source install/setup.bash
```

8. Run sample planning

```shell
ros2 launch autoware_launch planning_simulator.launch.xml \
map_path:=../autoware_map/sample-map-planning \
vehicle_model:=sample_vehicle sensor_model:=sample_sensor_kit
```