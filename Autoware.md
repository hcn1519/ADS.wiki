Pruning docker

https://docs.docker.com/config/pruning/


https://github.com/autowarefoundation/autoware/blob/main/docker/README.md

```
sudo rocker -e LIBGL_ALWAYS_SOFTWARE=1 --x11 --user --volume ./autoware -- ghcr.io/autowarefoundation/autoware-universe:latest
```
```
sudo rocker -e LIBGL_ALWAYS_SOFTWARE=1 --x11 --x11 --user \
  --volume ./autoware_map \
  -- ghcr.io/autowarefoundation/autoware-universe:latest-prebuilt
sudo rocker -e LIBGL_ALWAYS_SOFTWARE=1 --x11 --user --volume ./autoware -- ghcr.io/autowarefoundation/autoware-universe:humble-latest-prebuilt
```

```
ros2 launch autoware_launch planning_simulator.launch.xml map_path:=/data/disk02/changnah/autoware_map/sample-map-planning vehicle_model:=sample_vehicle sensor_model:=sample_sensor_kit
```