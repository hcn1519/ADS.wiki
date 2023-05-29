# Key protocol buffer data type 

```proto
// A point in the map reference frame. The map defines an origin, whose
// coordinate is (0, 0, 0).
// Most modules, including localization, perception, and prediction, generate
// results based on the map reference frame.
// Currently, the map uses Universal Transverse Mercator (UTM) projection. See
// the link below for the definition of map origin.
//   https://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system
// The z field of PointENU can be omitted. If so, it is a 2D location and we do
// not care its height.
message PointENU {
    optional double x = 1 [default = nan];  // East from the origin, in meters.
    optional double y = 2 [default = nan];  // North from the origin, in meters.
    optional double z = 3 [default = 0.0];  // Up from the WGS-84 ellipsoid, in
                                            // meters.
  }
  
message LaneWaypoint {
    optional string id = 1;
    optional double s = 2;
    optional apollo.common.PointENU pose = 3;
    // When the developer selects a point on the dreamview route editing
    // the direction can be specified by dragging the mouse
    // dreamview calculates the heading based on this to support construct lane way point with heading
    optional double heading = 4;
  }

message RoutingRequest {
    optional apollo.common.Header header = 1;
    // at least two points. The first is start point, the end is final point.
    // The routing must go through each point in waypoint.
    repeated LaneWaypoint waypoint = 2;
    repeated LaneSegment blacklisted_lane = 3;
    repeated string blacklisted_road = 4;
    optional bool broadcast = 5 [default = true];
    optional apollo.hdmap.ParkingSpace parking_space = 6 [deprecated = true];
    optional ParkingInfo parking_info = 7;
    optional DeadEndInfo dead_end_info = 8;
  }
  
```


# Pose

- src ref: `/apollo/modules/dreamview/frontend/src/components/Navigation/index.js`

```javascript

export default class Navigation extends React.Component {
  constructor(props) {
    super(props);

    this.scriptOnLoadHandler = this.scriptOnLoadHandler.bind(this);

    if (!MAP_NAVIGATOR.mapAPILoaded) {
      let onLoad = () => {
        console.log('Map API script loaded.');
      };
      if (PARAMETERS.navigation.map === 'BaiduMap') {
        // For Baidu Map, the callback function is set in the window Object level
        window.initMap = this.scriptOnLoadHandler;
      } else if (PARAMETERS.navigation.map === 'GoogleMap') {
        // For Google Map, the callback function is set from the <Script>
        onLoad = this.scriptOnLoadHandler;
      }

      loadScriptAsync({
        url: PARAMETERS.navigation.mapAPiUrl,
        onLoad,
        onError: () => {
          console.log('Failed to load map api');
        },
      });
    }
  }
```

- src ref: `/apollo/modules/dreamview/frontend/dist/parameters.json`

```json
{
    "navigation": {
        "map": "BaiduMap",
        "mapAPiUrl": "https://api.map.baidu.com/api?v=3.0&ak=0kKZnWWhXEPfzIkklmzAa3dZ&callback=initMap"
    }
}
```