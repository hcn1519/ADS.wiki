### List all containers including stopped ones.

```shell
docker ps -a
```

### Remove Container

```shell
docker rm <container-id1> <container-id2> <container-id3>
```

### Remove image

```shell
docker rm image <container-id>
```

### Mount a directory to the container


```shell
docker run -it --mount type=bind,source="$(pwd)",target=/ads_record_reader 6f0050135292
docker run -it --mount type=bind,source=./ADSRecordConverter,target=/ads_record_converter 6f0050135292
```
