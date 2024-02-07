# Documentation Sources

- Autoware docker - [Autoware Docker Installation](https://autowarefoundation.github.io/autoware-documentation/main/installation/autoware/docker-installation/)
- simulator - [tier4 - quick start](https://tier4.github.io/scenario_simulator_v2-docs/user_guide/QuickStart/)

# Installation Using Autoware Prebuilt Docker Image

- If your major task is running/replaying simulator on top of the Autoware, you can start with [prebuilt image](https://github.com/autowarefoundation/autoware/pkgs/container/autoware-universe) that Autoware release. You can save a lot of time by skipping many build issues.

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

4. Create `src` directory in `autoware/` and import simulator source code

> If your repository does not have `simulator.repos` at `autoware/`, create one and import it.

```
echo 'repositories:
  simulator/scenario_simulator:
    type: git
    url: https://github.com/tier4/scenario_simulator_v2.git
    version: master' > simulator.repos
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

# Installation Using Autoware Development Docker Image

- If you want to modify Autoware source code and see the change of your modification, you need to use Autoware development image. Make sure that you need to use this image or not, because you can encounter several build issues.

## Tested Version

- ubuntu 22.04
- [ROS 2 humble](https://docs.ros.org/en/foxy/Releases.html)
- NVIDIA cuda

## Prerequisites

[Install dependencies](https://autowarefoundation.github.io/autoware-documentation/main/installation/autoware/docker-installation-devel/#installing-dependencies-manually) before you move on.

## Installation

1. Clone repository

```shell
cd username
git clone https://github.com/autowarefoundation/autoware.git
```

2. Create `autoware_map` and download map data

> Note: You can create it anywhere. Just specify that directory as an additional volume when running docker.

```shell
mkdir autoware_map
```

Download the map from [here](https://autowarefoundation.github.io/autoware-documentation/main/tutorials/ad-hoc-simulation/planning-simulation/) and locate them in the directory.

3. Pull docker image

```shell
docker pull ghcr.io/autowarefoundation/autoware-universe:latest-cuda
```

> Note: there is a `humble-latest-cuda` image, but this does not work. It sounds unwieldy, but `latest-cuda` works in `humble` ROS environment.

4. Launch docker

```shell
cd username # move where autoware, autoware_map directories are located
rocker --nvidia --x11 --user --volume ./autoware --volume ./autoware_map \
-- ghcr.io/autowarefoundation/autoware-universe:latest-cuda
```

5. Create src directory in `autoware/` and import autoware.universe, simulator source code

```shell
cd somePath/autoware/
mkdir src
vcs import src < autoware.repos  
vcs import src < simulator.repos
```

6. Update dependencies

```shell
sudo apt update
rosdep update
rosdep install -y --from-paths src --ignore-src --rosdistro $ROS_DISTRO
```

7. Build Autoware using colcon

```shell
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```

- [Troubleshooting](https://autowarefoundation.github.io/autoware-documentation/main/support/troubleshooting/#build-issues)

8. Source the workspace setup script

```shell
source install/setup.bash
```

7. Run sample planning

```shell
ros2 launch autoware_launch planning_simulator.launch.xml \
map_path:=../autoware_map/sample-map-planning \
vehicle_model:=sample_vehicle sensor_model:=sample_sensor_kit
```

# Tips for building Autoware

Command for running the simulator

- Simply running Autoware simulator with a sample map

```shell
source ./install/setup.bash
ros2 launch autoware_launch planning_simulator.launch.xml \
map_path:=../autoware_map/sample-map-planning \
vehicle_model:=sample_vehicle sensor_model:=sample_sensor_kit

ros2 launch autoware_launch planning_simulator.launch.xml \
map_path:=$HOME/Desktop/changnam/autoware_map/sample-map-planning \
vehicle_model:=sample_vehicle sensor_model:=sample_sensor_kit
```

# Trouble Shooting

1. Insufficient memory for building Autoware

Building Autoware will fail if the machine lacks memory, especially building simulators. A workaround for this issue is to limit the memory usage of the build task.- The default Autoware building option needs lots of memory(more than 32GB).
- https://github.com/ros2/rosbag2/issues/872#issuecomment-1243003227
- https://answers.ros.org/question/304300/compilling-ros2-on-rasperry-pi/?answer=304668#post-id-304668

```shell
MAKEFLAGS="-j4 -l3" colcon build --executor sequential --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```

2. Scenario simulator is unable to play ego car’s trajectory.

The sample scenario in Autoware (`sample.yaml`) reproduces three different scenarios. Autoware turns the simulator on and off each time it plays a new scenario. However, sometimes the simulator does not turn off correctly. In this case, you can use the command below to kill the remaining processes. (It will kill `ros` related processes.)
- https://github.com/tier4/scenario_simulator_v2/issues/974

```shell
ps aux | grep ros | head -n -1 | awk '{ print $2 }' | xargs kill -9
```

# AWSIM

- https://github.com/tier4/autoware-online-document/tree/main#how-to-set-up-a-development-environment

```shell
rocker --nvidia --x11 --user --privileged --network=host --volume ./nishishinjuku_autoware_map --volume ./autoware_map/ --volume ./AWSIM_v1.1.0 --volume /tmp -- ghcr.io/tier4/online:humble-awsim-stable-prebuilt-cuda
````

```shell
ros2 launch autoware_launch e2e_simulator.launch.xml \
vehicle_model:=sample_vehicle \
sensor_model:=awsim_sensor_kit \
map_path:=./nishishinjuku_autoware_map
```

## ROSbag

```shell
ros2 launch autoware_launch logging_simulator.launch.xml map_path:=../autoware_map/sample-map-rosbag vehicle_model:=sample_vehicle sensor_model:=sample_sensor_kit
```

