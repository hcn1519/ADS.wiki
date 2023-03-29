# Pruning docker

https://docs.docker.com/config/pruning/

# DOC

https://tier4.github.io/scenario_simulator_v2-docs/user_guide/QuickStart/

# Autoware

https://github.com/autowarefoundation/autoware/blob/main/docker/README.md
https://husarion.com/tutorials/ros2-tutorials/autoware-auto-sim-demo/#start-ade

```
rocker --nvidia --x11 --user --volume ./autoware_map \
 -- ghcr.io/autowarefoundation/autoware-universe:humble-latest-prebuilt
```

## Build Failure Troubleshooting

```
MAKEFLAGS="-j1" colcon build --executor sequential --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```




```
rocker --nvidia --x11 --user --volume ./autoware --volume ./autoware_map \
-- ghcr.io/autowarefoundation/autoware-universe:latest-cuda
```

```
source ./install/setup.bash
ros2 launch autoware_launch planning_simulator.launch.xml \
map_path:=../autoware_map/sample-map-planning \
vehicle_model:=sample_vehicle sensor_model:=sample_sensor_kit
```

```
colcon build --symlink-install --executor sequential --cmake-args -DCMAKE_BUILD_TYPE=Release
```

