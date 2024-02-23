```
rocker --nvidia --x11 --user --volume ./autoware --volume ./scenarios --volume ./autoware_map \
-- ghcr.io/autowarefoundation/autoware-universe:latest-cuda
```

```
rocker --nvidia --x11 --user --volume ./autoware --volume ./scenarios --volume ./autoware_map \
-- ghcr.io/autowarefoundation/autoware-universe:latest-prebuilt-cuda
```