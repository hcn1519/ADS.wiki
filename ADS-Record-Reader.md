ADS Record Converter is a tool that supports reading records from `Apollo` and `Autoware` and outputting them as `JSON` or `YAML`.

# Installation

It does not support any package deployment yet. So, you need to clone the repository to use it.

## Dependency

### Apollo Cyber Record

If you want to use it for Apollo Cyber Record, all you need is [poetry](https://python-poetry.org).

```shell
pipx install poetry
poetry install
```

### Autoware Rosbag2

You can use it where Autoware is installed. 
#### Source Installation

If you install Autoware directly in your system, all you need is [poetry](https://python-poetry.org).

```shell
pipx install poetry
poetry install
```

#### Docker Installation

1. If your Autoware is installed in docker container, you need to mount this project to the docker container.

```shell
docker run -it --mount type=bind,source=./ADSRecordConverter,target=/ads_record_converter <container-id>
```

2. Install poetry inside of the docker container and install dependencies.

```shell
pipx install poetry
poetry install
```

# Usage

## 1. Read a record and output certain channel/topic into both JSON and YAML file format.

### Apollo

```
poetry run python3 src/main.py apollo --recordpath=<your_cyber_record_path> --channel="target channel"
```

### Autoware

```
poetry run python3 src/main.py autoware --recordpath=<your_rosbag2_directory_path> --prefix="target topic's prefix"
```

### Example

```shell
poetry run python3 src/main.py autoware --recordpath=./samples/scenario_rec/ces2024_wo_obs_1/ --prefix="/planning/scenario_planning/trajectory"
```