# Planning

## File Information

### Command 

```
cyber_record info -f gen_143_sce_4.00000
```

### Result

```
record_file: gen_143_sce_4.00000
version:     1.0
begin_time:  2023-05-08 02:12:21.770457
end_time:    2023-05-08 02:12:51.788994
duration:    30.02 s
size:        27.26 MByte
message_number: 1257
channel_number: 12

/apollo/perception/obstacles          , apollo.perception.PerceptionObstacles , 272
/apollo/routing_request               , apollo.routing.RoutingRequest         , 1
/apollo/perception/traffic_light      , apollo.perception.TrafficLightDetection, 28
/apollo/monitor                       , apollo.common.monitor.MonitorMessage  , 1
/apollo/routing_response              , apollo.routing.RoutingResponse        , 1
/apollo/routing_response_history      , apollo.routing.RoutingResponse        , 25
/apollo/planning                      , apollo.planning.ADCTrajectory         , 107
/apollo/planning/learning_data        , apollo.planning.PlanningLearningData  , 0
/apollo/prediction                    , apollo.prediction.PredictionObstacles , 224
/apollo/prediction/perception_obstacles, apollo.perception.PerceptionObstacles , 0
/apollo/localization/pose             , apollo.localization.LocalizationEstimate, 299
/apollo/canbus/chassis                , apollo.canbus.Chassis                 , 299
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

Trajectory

```
trajectory {
    probability: 0.8443279534838359
    trajectory_point {
      path_point {
        x: 592235.2324960942
        y: 4134416.090533902
        z: 0.0
        theta: -1.3908578336481399
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 0.0
    }
    trajectory_point {
      path_point {
        x: 592235.4043700228
        y: 4134415.10657855
        z: 0.0
        theta: -1.390087518948811
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 0.1
    }
    trajectory_point {
      path_point {
        x: 592235.576304037
        y: 4134414.122634272
        z: 0.0
        theta: -1.3893172042494821
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 0.2
    }
    trajectory_point {
      path_point {
        x: 592235.748295608
        y: 4134413.1387007465
        z: 0.0
        theta: -1.3885468895501532
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 0.30000000000000004
    }
    trajectory_point {
      path_point {
        x: 592235.9203422087
        y: 4134412.154777643
        z: 0.0
        theta: -1.3877765748504551
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 0.4
    }
    trajectory_point {
      path_point {
        x: 592236.0924413127
        y: 4134411.1708646235
        z: 0.0
        theta: -1.3870062601511262
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 0.5
    }
    trajectory_point {
      path_point {
        x: 592236.2645903955
        y: 4134410.1869613426
        z: 0.0
        theta: -1.3862359454517972
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 0.6000000000000001
    }
    trajectory_point {
      path_point {
        x: 592236.4367869335
        y: 4134409.2030674466
        z: 0.0
        theta: -1.3854656307524684
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 0.7000000000000001
    }
    trajectory_point {
      path_point {
        x: 592236.6090284041
        y: 4134408.2191825747
        z: 0.0
        theta: -1.3846953160531394
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 0.8
    }
    trajectory_point {
      path_point {
        x: 592236.7813122867
        y: 4134407.235306357
        z: 0.0
        theta: -1.3839250013534414
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 0.9
    }
    trajectory_point {
      path_point {
        x: 592236.9536360612
        y: 4134406.2514384184
        z: 0.0
        theta: -1.3831546866541125
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 1.0
    }
    trajectory_point {
      path_point {
        x: 592237.1259972093
        y: 4134405.267578373
        z: 0.0
        theta: -1.3823843719547835
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 1.1
    }
    trajectory_point {
      path_point {
        x: 592237.2983932141
        y: 4134404.2837258303
        z: 0.0
        theta: -1.3816140572554547
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 1.2000000000000002
    }
    trajectory_point {
      path_point {
        x: 592237.4708215597
        y: 4134403.299880389
        z: 0.0
        theta: -1.3808437425561257
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 1.3
    }
    trajectory_point {
      path_point {
        x: 592237.6432797317
        y: 4134402.3160416414
        z: 0.0
        theta: -1.3800734278564275
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 1.4000000000000001
    }
    trajectory_point {
      path_point {
        x: 592237.8157652172
        y: 4134401.3322091736
        z: 0.0
        theta: -1.3793031131570987
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 1.5
    }
    trajectory_point {
      path_point {
        x: 592237.9882755046
        y: 4134400.348382562
        z: 0.0
        theta: -1.3785327984577698
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 1.6
    }
    trajectory_point {
      path_point {
        x: 592238.1608080835
        y: 4134399.3645613757
        z: 0.0
        theta: -1.3777624837584408
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 1.7000000000000002
    }
    trajectory_point {
      path_point {
        x: 592238.3333604452
        y: 4134398.380745176
        z: 0.0
        theta: -1.376992169059112
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 1.8
    }
    trajectory_point {
      path_point {
        x: 592238.5059300826
        y: 4134397.3969335174
        z: 0.0
        theta: -1.3762218543597675
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 1.9000000000000001
    }
    trajectory_point {
      path_point {
        x: 592238.6785144894
        y: 4134396.4131259453
        z: 0.0
        theta: -1.375451539660085
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 2.0
    }
    trajectory_point {
      path_point {
        x: 592238.8511111614
        y: 4134395.4293219987
        z: 0.0
        theta: -1.374681224960756
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 2.1
    }
    trajectory_point {
      path_point {
        x: 592239.0463283537
        y: 4134394.4497278477
        z: 0.0
        theta: -1.3730750425160676
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 2.2
    }
    trajectory_point {
      path_point {
        x: 592239.2417444526
        y: 4134393.470173375
        z: 0.0
        theta: -1.3714617668639055
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 2.3000000000000003
    }
    trajectory_point {
      path_point {
        x: 592239.4371650739
        y: 4134392.4906224166
        z: 0.0
        theta: -1.36984849121178
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 2.4000000000000004
    }
    trajectory_point {
      path_point {
        x: 592239.632587714
        y: 4134391.511074482
        z: 0.0
        theta: -1.368235215559618
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 2.5
    }
    trajectory_point {
      path_point {
        x: 592239.8280098718
        y: 4134390.531529067
        z: 0.0
        theta: -1.366621939907456
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 2.6
    }
    trajectory_point {
      path_point {
        x: 592240.0234290499
        y: 4134389.55198565
        z: 0.0
        theta: -1.3650086642553305
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 2.7
    }
    trajectory_point {
      path_point {
        x: 592240.2188427543
        y: 4134388.572443694
        z: 0.0
        theta: -1.3633953886031684
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 2.8000000000000003
    }
    trajectory_point {
      path_point {
        x: 592240.4142484943
        y: 4134387.5929026445
        z: 0.0
        theta: -1.3617821129510064
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 2.9000000000000004
    }
    trajectory_point {
      path_point {
        x: 592240.6096437828
        y: 4134386.6133619337
        z: 0.0
        theta: -1.3601688372988445
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 3.0
    }
    trajectory_point {
      path_point {
        x: 592240.805026136
        y: 4134385.6338209747
        z: 0.0
        theta: -1.358555561646719
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 3.1
    }
    trajectory_point {
      path_point {
        x: 592241.0003930742
        y: 4134384.6542791664
        z: 0.0
        theta: -1.356942285994557
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 3.2
    }
    trajectory_point {
      path_point {
        x: 592241.1957421212
        y: 4134383.674735892
        z: 0.0
        theta: -1.3553290103431326
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 3.3000000000000003
    }
    trajectory_point {
      path_point {
        x: 592241.3910708041
        y: 4134382.6951905168
        z: 0.0
        theta: -1.3537157346910071
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 3.4000000000000004
    }
    trajectory_point {
      path_point {
        x: 592241.5863766546
        y: 4134381.7156423912
        z: 0.0
        theta: -1.352102459038845
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 3.5
    }
    trajectory_point {
      path_point {
        x: 592241.7816572079
        y: 4134380.7360908506
        z: 0.0
        theta: -1.3504891833866832
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 3.6
    }
    trajectory_point {
      path_point {
        x: 592241.9769100029
        y: 4134379.756535213
        z: 0.0
        theta: -1.3488759077345212
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 3.7
    }
    trajectory_point {
      path_point {
        x: 592242.1721325829
        y: 4134378.7769747805
        z: 0.0
        theta: -1.3472626320823957
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 3.8000000000000003
    }
    trajectory_point {
      path_point {
        x: 592242.3673224952
        y: 4134377.7974088406
        z: 0.0
        theta: -1.3456493564302336
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 3.9000000000000004
    }
    trajectory_point {
      path_point {
        x: 592242.5624772913
        y: 4134376.8178366637
        z: 0.0
        theta: -1.3440360807780716
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 4.0
    }
    trajectory_point {
      path_point {
        x: 592242.7575945267
        y: 4134375.838257504
        z: 0.0
        theta: -1.3424228051259461
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 4.1000000000000005
    }
    trajectory_point {
      path_point {
        x: 592242.9526717614
        y: 4134374.8586706016
        z: 0.0
        theta: -1.340809529473784
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 4.2
    }
    trajectory_point {
      path_point {
        x: 592243.1477065596
        y: 4134373.8790751793
        z: 0.0
        theta: -1.339196253821622
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 4.3
    }
    trajectory_point {
      path_point {
        x: 592243.3426964899
        y: 4134372.899470444
        z: 0.0
        theta: -1.3375829781694601
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 4.4
    }
    trajectory_point {
      path_point {
        x: 592243.5376391253
        y: 4134371.919855587
        z: 0.0
        theta: -1.3359697025180723
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 4.5
    }
    trajectory_point {
      path_point {
        x: 592243.7325320437
        y: 4134370.940229784
        z: 0.0
        theta: -1.3343564268659103
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 4.6000000000000005
    }
    trajectory_point {
      path_point {
        x: 592243.9273728272
        y: 4134369.9605921954
        z: 0.0
        theta: -1.3327431512137482
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 4.7
    }
    trajectory_point {
      path_point {
        x: 592244.1609540117
        y: 4134368.9895004514
        z: 0.0
        theta: -1.331142169561401
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 4.800000000000001
    }
    trajectory_point {
      path_point {
        x: 592244.3966634455
        y: 4134368.018877266
        z: 0.0
        theta: -1.3295418803933454
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 4.9
    }
    trajectory_point {
      path_point {
        x: 592244.6323135194
        y: 4134367.048239679
        z: 0.0
        theta: -1.3279415912253336
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 5.0
    }
    trajectory_point {
      path_point {
        x: 592244.867933113
        y: 4134366.077594593
        z: 0.0
        theta: -1.3263413020580472
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 5.1000000000000005
    }
    trajectory_point {
      path_point {
        x: 592245.1035527068
        y: 4134365.106949507
        z: 0.0
        theta: -1.3247410128899915
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 5.2
    }
    trajectory_point {
      path_point {
        x: 592245.3391723004
        y: 4134364.136304421
        z: 0.0
        theta: -1.3231407237227049
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 5.300000000000001
    }
    trajectory_point {
      path_point {
        x: 592245.5747918942
        y: 4134363.1656593345
        z: 0.0
        theta: -1.3215404345546493
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 5.4
    }
    trajectory_point {
      path_point {
        x: 592245.8104114878
        y: 4134362.1950142486
        z: 0.0
        theta: -1.3199401453873627
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 5.5
    }
    trajectory_point {
      path_point {
        x: 592246.0460310816
        y: 4134361.224369162
        z: 0.0
        theta: -1.3183398562193072
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 5.6000000000000005
    }
    trajectory_point {
      path_point {
        x: 592246.2816506752
        y: 4134360.2537240763
        z: 0.0
        theta: -1.3167395670520206
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 5.7
    }
    trajectory_point {
      path_point {
        x: 592246.5172702689
        y: 4134359.28307899
        z: 0.0
        theta: -1.315139277884009
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 5.800000000000001
    }
    trajectory_point {
      path_point {
        x: 592246.7528898626
        y: 4134358.312433904
        z: 0.0
        theta: -1.3135389887166782
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 5.9
    }
    trajectory_point {
      path_point {
        x: 592246.9885094563
        y: 4134357.3417888177
        z: 0.0
        theta: -1.3119386995486666
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 6.0
    }
    trajectory_point {
      path_point {
        x: 592247.22412905
        y: 4134356.3711437318
        z: 0.0
        theta: -1.310338410381336
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 6.1000000000000005
    }
    trajectory_point {
      path_point {
        x: 592247.4597486437
        y: 4134355.4004986454
        z: 0.0
        theta: -1.3087381212133244
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 6.2
    }
    trajectory_point {
      path_point {
        x: 592247.6953682374
        y: 4134354.429853559
        z: 0.0
        theta: -1.307137832045269
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 6.300000000000001
    }
    trajectory_point {
      path_point {
        x: 592247.9309878311
        y: 4134353.459208473
        z: 0.0
        theta: -1.3055375428779823
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 6.4
    }
    trajectory_point {
      path_point {
        x: 592248.1666074248
        y: 4134352.4885633867
        z: 0.0
        theta: -1.3039372537099267
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 6.5
    }
    trajectory_point {
      path_point {
        x: 592248.4022270185
        y: 4134351.517918301
        z: 0.0
        theta: -1.3023369645426401
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 6.6000000000000005
    }
    trajectory_point {
      path_point {
        x: 592248.6378466121
        y: 4134350.5472732144
        z: 0.0
        theta: -1.3007366753746283
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 6.7
    }
    trajectory_point {
      path_point {
        x: 592248.8734662059
        y: 4134349.5766281285
        z: 0.0
        theta: -1.2991363862072978
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 6.800000000000001
    }
    trajectory_point {
      path_point {
        x: 592249.1090857995
        y: 4134348.605983042
        z: 0.0
        theta: -1.2975360970392862
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 6.9
    }
    trajectory_point {
      path_point {
        x: 592249.3447053933
        y: 4134347.6353379562
        z: 0.0
        theta: -1.2959358078719556
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 7.0
    }
    trajectory_point {
      path_point {
        x: 592249.580324987
        y: 4134346.66469287
        z: 0.0
        theta: -1.294335518703944
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 7.1000000000000005
    }
    trajectory_point {
      path_point {
        x: 592249.8159445807
        y: 4134345.694047784
        z: 0.0
        theta: -1.2927352295366135
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 7.2
    }
    trajectory_point {
      path_point {
        x: 592250.0578637809
        y: 4134344.72507026
        z: 0.0
        theta: -1.291387945898969
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 7.300000000000001
    }
    trajectory_point {
      path_point {
        x: 592250.3333291127
        y: 4134343.764972699
        z: 0.0
        theta: -1.291387945898969
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 7.4
    }
    trajectory_point {
      path_point {
        x: 592250.6087944446
        y: 4134342.8048751373
        z: 0.0
        theta: -1.291387945898969
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 7.5
    }
    trajectory_point {
      path_point {
        x: 592250.8842597764
        y: 4134341.844777576
        z: 0.0
        theta: -1.291387945898969
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 7.6000000000000005
    }
    trajectory_point {
      path_point {
        x: 592251.1597251083
        y: 4134340.884680015
        z: 0.0
        theta: -1.291387945898969
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 7.7
    }
    trajectory_point {
      path_point {
        x: 592251.4351904403
        y: 4134339.9245824534
        z: 0.0
        theta: -1.291387945898969
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 7.800000000000001
    }
    trajectory_point {
      path_point {
        x: 592251.7106557721
        y: 4134338.9644848923
        z: 0.0
        theta: -1.291387945898969
        lane_id: "lane_385"
      }
      v: 9.98833557817637
      a: 0.0
      relative_time: 7.9
    }
  }
  priority {
    priority: NORMAL
  }
  is_static: false
  interactive_tag {
    interactive_tag: NONINTERACTION
  }
}
`
``