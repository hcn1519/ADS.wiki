```
rocker --nvidia --x11 --user --volume ./autoware --volume ./scenarios --volume ./autoware_map \
-- ghcr.io/autowarefoundation/autoware-universe:latest-cuda
```

```
rocker --nvidia --x11 --user --volume ./autoware --volume ./scenarios --volume ./autoware_map \
-- ghcr.io/autowarefoundation/autoware-universe:latest-prebuilt-cuda
```

```
rocker --nvidia --x11 --user --volume ./scenarios --volume ./autoware_map \
-- 6f0050135292
```