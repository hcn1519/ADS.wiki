Pruning docker

https://docs.docker.com/config/pruning/


https://github.com/autowarefoundation/autoware/blob/main/docker/README.md

```
sudo rocker -e LIBGL_ALWAYS_SOFTWARE=1 --x11 --user --volume ./autoware -- ghcr.io/autowarefoundation/autoware-universe:latest
```