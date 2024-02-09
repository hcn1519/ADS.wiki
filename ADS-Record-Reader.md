ADS Record Converter is a tool that supports reading records from `Apollo` and `Autoware` and outputting them as `JSON` or `YAML`.

# Installation

It does not support any package deployment yet. So, you need to clone the repository and use it.

## Dependency

### Apollo

If you want to use it for Apollo Cyber Record, you don't need to 

### Autoware

You can use it where Autoware is installed. 
- Source Installation: If you install Autoware directly in your system, you can use it without additional settings.
- Docker Installation: If your Autoware is installed in docker container, you need to mount this project to the docker.

```shell
docker run -it --mount type=bind,source=./ADSRecordConverter,target=/ads_record_converter <container-id>
```
 

```shell
poetry run python3 src/main.py autoware --recordpath=./samples/scenario_rec/ces2024_wo_obs_1/ --prefix="/planning/scenario_planning/trajectory"
```