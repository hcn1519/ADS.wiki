# Planning

## 

```
header {
  timestamp_sec: 1683537142.6663911
  module_name: "planning"
  sequence_num: 32
}
decision {
  main_decision {
    not_ready {
      reason: "routing not ready"
    }
  }
}
```

## Routing

```
routing {
  header {
    timestamp_sec: 1683537146.6843748
    module_name: "routing"
    sequence_num: 0
  }
  road {
    id: "road_41"
    passage {
      segment {
        id: "lane_165"
        start_s: 1.4999999999041729
        end_s: 165.13902282714844
      }
      can_exit: true
      change_lane_type: FORWARD
    }
  }
  road {
    id: "road_433"
    passage {
      segment {
        id: "lane_942"
        start_s: 0.0
        end_s: 22.974119186401367
      }
      can_exit: true
      change_lane_type: FORWARD
    }
  }
  road {
    id: "road_153"
    passage {
      segment {
        id: "lane_613"
        start_s: 0.0
        end_s: 162.43585205078125
      }
      can_exit: true
      change_lane_type: FORWARD
    }
  }
  measurement {
    distance: 349.0489940644269
  }
  routing_request {
    header {
      timestamp_sec: 1683537129.7124841
      module_name: "scenoRITA_V3"
      sequence_num: 0
    }
    waypoint {
      id: "lane_165"
      s: 1.4999999999041729
      pose {
        x: 593033.3615068442
        y: 4134513.590822837
        z: 0.0
      }
      heading: -0.7625446934995891
    }
    waypoint {
      id: "lane_613"
      s: 162.43585205078125
    }
  }
  map_version: "1.500000"
  status {
    error_code: OK
    msg: "Success!"
  }
}
```


### Trajectory Points

```
trajectory_point {
  path_point {
    x: 593033.3615068442
    y: 4134513.590822837
    theta: -0.762544733896033
    s: 0.0
  }
  v: 0.0
  a: 0.0
  relative_time: 1.0999999999999999
}
trajectory_point {
  path_point {
    x: 593033.3615068442
    y: 4134513.590822837
    theta: -0.762544733896033
    s: 0.0
  }
  v: 0.0
  a: 0.0
  relative_time: 1.2
}
```