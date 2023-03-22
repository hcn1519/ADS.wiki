# Pruning docker

https://docs.docker.com/config/pruning/

# DOC

https://husarion.com/tutorials/ros2-tutorials/autoware-auto-sim-demo/

# Autoware

https://github.com/autowarefoundation/autoware/blob/main/docker/README.md
https://husarion.com/tutorials/ros2-tutorials/autoware-auto-sim-demo/#start-ade

```
rocker --nvidia --x11 --user --volume ./autoware_map \
 -- ghcr.io/autowarefoundation/autoware-universe:humble-latest-prebuilt


sudo rocker -e LIBGL_ALWAYS_SOFTWARE=1 --x11 --user \
  --volume ./autoware_map \
  -- ghcr.io/autowarefoundation/autoware-universe:latest-prebuilt
```

```
ros2 launch autoware_launch planning_simulator.launch.xml \
map_path:=/data/disk02/changnah/autoware_map/sample-map-planning \ 
vehicle_model:=sample_vehicle sensor_model:=sample_sensor_kit
```