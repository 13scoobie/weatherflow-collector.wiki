## Getting Started

The project is typically deployed as a Docker container, which requires configurations based on how and where you want to collect and store the data.

## Prerequisites

- [Docker](https://docs.docker.com/install)
- [Docker Compose](https://docs.docker.com/compose/install)
- [InfluxDB V2](https://docs.influxdata.com/influxdb/v2/)
- [Grafana (11.1.0+)](https://grafana.com/oss/grafana/)

> [!NOTICE]
> Version 5.1 is the most recent release of the collector, and it has been completely rewritten. However, there are still some issues that I am working on resolving. If you come across something that isn't working as expected or if you have suggestions for new features, please open an issue, and I will address it. I'm also updating the documentation as quickly as possible, as there's quite a big difference between versions.

## Deploying the WeatherFlow Collector

Use the following [Docker container](https://hub.docker.com/r/lux4rd0/weatherflow-collector):

    lux4rd0/weatherflow-collector:5.1.55
    lux4rd0/weatherflow-collector:latest
    
The provided container has a multi-architecture supporting both Linux/amd64 and Linux/arm64.

Correct environmental variables are required for the application to function. Below are the required minimum settings to get started:

    WEATHERFLOW_COLLECTOR_API_TOKEN
    WEATHERFLOW_COLLECTOR_INFLUXDB_URL
    WEATHERFLOW_COLLECTOR_INFLUXDB_TOKEN
    WEATHERFLOW_COLLECTOR_INFLUXDB_ORG
    WEATHERFLOW_COLLECTOR_INFLUXDB_BUCKET


#### `docker-compose.yml`

A minimal compose.yaml file would look like:

    name: weatherflow-collector-lux4rd0
    services:
      weatherflow-collector-lux4rd0:
        container_name: weatherflow-collector-lux4rd0
        environment:
          TZ: America/Chicago
          WEATHERFLOW_COLLECTOR_API_TOKEN: TOKEN
          WEATHERFLOW_COLLECTOR_INFLUXDB_BUCKET: weatherflow
          WEATHERFLOW_COLLECTOR_INFLUXDB_ORG: Lux4rd0
          WEATHERFLOW_COLLECTOR_INFLUXDB_TOKEN: TOKEN
          WEATHERFLOW_COLLECTOR_INFLUXDB_URL: http://weatherflow-collector.lux4rd0.com:8086
        image: lux4rd0/weatherflow-collector:latest
        network_mode: host
        restart: always

Running `docker compose up -d` will spin up the WeatherFlow Collector container.

If you want to run this as a docker run command, that would look like:

    docker run -d \
      --name weatherflow-collector-lux4rd0 \
      --env TZ=America/Chicago \
      --env WEATHERFLOW_COLLECTOR_API_TOKEN=TOKEN \
      --env WEATHERFLOW_COLLECTOR_INFLUXDB_BUCKET=weatherflow \
      --env WEATHERFLOW_COLLECTOR_INFLUXDB_ORG=Lux4rd0 \
      --env WEATHERFLOW_COLLECTOR_INFLUXDB_TOKEN=TOKEN \
      --env WEATHERFLOW_COLLECTOR_INFLUXDB_URL=http://weatherflow-collector.lux4rd0.com:8086 \
      --network host \
      --restart always \
      lux4rd0/weatherflow-collector:latest

#### Optional Export Command (Still under rework with version 5.1):

If you want to export your data from the WeatherFlow cloud, run this Docker command substituting your own token:

    docker run --rm \
      --name=weatherflow-collector-remote-export \
      -e WEATHERFLOW_COLLECTOR_COLLECTOR_TYPE=remote-export \
      -e WEATHERFLOW_COLLECTOR_FUNCTION=export \
      -e WEATHERFLOW_COLLECTOR_API_TOKEN=your_api_token \
      -e WEATHERFLOW_COLLECTOR_EXPORT_DAYS=20 \
      -v $(pwd):/weatherflow-collector/export \
      lux4rd0/weatherflow-collector:latest

Files will be created in your current working directory that look something like this:

    weatherflow-collector_export-station_351-device_26040.csv
    weatherflow-collector_export-station_351-device_16029.csv

#### Optional Import Command (Still under rework with version 5.1):

If you want to import your data from the WeatherFlow cloud, run this Docker command substituting your own token:

    docker run --rm \
      --name=weatherflow-collector-remote-export \
      -e WEATHERFLOW_COLLECTOR_COLLECTOR_TYPE=remote-export \
      -e WEATHERFLOW_COLLECTOR_FUNCTION=export \
      -e WEATHERFLOW_COLLECTOR_API_TOKEN=your_api_token \
      -e WEATHERFLOW_COLLECTOR_IMPORT_DAYS=20 \
      lux4rd0/weatherflow-collector:latest

Files will be created in your current working directory that look something like this:

    weatherflow-collector_export-station_351-device_26040.csv
    weatherflow-collector_export-station_351-device_16029.csv

