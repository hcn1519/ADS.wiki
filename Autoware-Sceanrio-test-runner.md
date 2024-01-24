
# Running predefined scenarios

```shell
ros2 launch scenario_test_runner scenario_test_runner.launch.py \
  architecture_type:=awf/universe \
  record:=false \
  scenario:='$(find-pkg-share scenario_test_runner)/scenario/sample.yaml' \
  sensor_model:=sample_sensor_kit \
  vehicle_model:=sample_vehicle
```

# TroubleShooting

1. `ModuleNotFoundError`

You can encounter error like below, once you run scenario runner.

```
[scenario_test_runner.py-1] import xmlschema [scenario_test_runner.py-1] ModuleNotFoundError: No module named 'xmlschema'
```

- In this case, Run below commands and execute scenario again.

```shell
sudo apt update
rosdep update
rosdep install -y --from-paths src --ignore-src --rosdistro $ROS_DISTRO
```