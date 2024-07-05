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

#### `docker run`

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


## Environmental flags
### Required minimum settings:
| Command | Description | Value/Where to find |
| --- | -------- | --- |
| WEATHERFLOW_COLLECTOR_API_TOKEN | Your WeatherFlow API token | Obtained by signing in to the Tempest Web App and then going to [Settings -> Data Authorizations -> Create Token](https://tempestwx.com/settings/tokens) |
| WEATHERFLOW_COLLECTOR_INFLUXDB_URL | URL for InfluxDB. | http://127.0.0.1:8086 or for local Docker use http://host.docker.internal:8086 |
| WEATHERFLOW_COLLECTOR_INFLUXDB_TOKEN | Token for InfluxDB. | Obtained from [Load Data -> API Token](https://docs.influxdata.com/influxdb/cloud/admin/tokens/create-token/)|
| WEATHERFLOW_COLLECTOR_INFLUXDB_ORG | Organization for InfluxDB. | Lux4rd0 |
| WEATHERFLOW_COLLECTOR_INFLUXDB_BUCKET | Bucket for InfluxDB. | weatherflow |

### Defaults:
| Command | Description | Default Value |
| --- | --- | --- |
| WEATHERFLOW_COLLECTOR_API_RATE_LIMIT | The rate limit for API requests | 15 |
| WEATHERFLOW_COLLECTOR_API_DATA_SAVE_DIR | The base directory where you can save your API data | "api_data_saver" |
| WEATHERFLOW_COLLECTOR_CONFIG_FILE | The configuration file path for WeatherFlow stations | "conf/weatherflow_station.conf" |
| WEATHERFLOW_COLLECTOR_PRIMARY_SOURCE | Primary source for data collection | "collector_websocket" |
| WEATHERFLOW_COLLECTOR_UDP_BUFFER_SIZE | UDP buffer size | 4096 |
| WEATHERFLOW_COLLECTOR_UDP_COLLECTOR_MAX_RETRIES | Maximum retries for UDP collector | 5 |
| WEATHERFLOW_COLLECTOR_UDP_COLLECTOR_PORT | Port for UDP collector | 50222 |
| WEATHERFLOW_COLLECTOR_UDP_COLLECTOR_RETRY_DELAY | Retry delay for UDP collector | 5 |
| WEATHERFLOW_COLLECTOR_UDP_LISTEN_ADDRESS | Listen address for UDP | "0.0.0.0" |
| WEATHERFLOW_COLLECTOR_PROVIDER_WEBSOCKET_SERVER_CLEANUP_CONNECTIONS_INTERVAL | Cleanup interval for WebSocket server connections | 60 |
| WEATHERFLOW_COLLECTOR_PROVIDER_WEBSOCKET_SERVER_MAX_CONNECTIONS | Maximum connections for WebSocket server | 100 |
| WEATHERFLOW_COLLECTOR_PROVIDER_WEBSOCKET_SERVER_PING_INTERVAL | Ping interval for WebSocket server | 30 |
| WEATHERFLOW_COLLECTOR_PROVIDER_WEBSOCKET_SERVER_PING_TIMEOUT | Ping timeout for WebSocket server | 10 |
| WEATHERFLOW_COLLECTOR_PROVIDER_WEBSOCKET_SERVER_HOST | Host for WebSocket server | "0.0.0.0" |
| WEATHERFLOW_COLLECTOR_PROVIDER_WEBSOCKET_SERVER_PORT | Port for WebSocket server | 6789 |
| WEATHERFLOW_COLLECTOR_PROVIDER_WEBSOCKET_RETRY_DELAY | Retry delay for WebSocket provider | 1 |
| WEATHERFLOW_COLLECTOR_PROVIDER_WEBSOCKET_MAX_DELAY | Maximum delay for WebSocket provider | 60 |
| WEATHERFLOW_COLLECTOR_PROVIDER_WEBSOCKET_MAX_RETRIES | Maximum retries for WebSocket provider | 20 |
| WEATHERFLOW_COLLECTOR_COLLECTOR_WEBSOCKET_RETRY_DELAY | Retry delay for WebSocket collector | 1 |
| WEATHERFLOW_COLLECTOR_COLLECTOR_WEBSOCKET_MAX_DELAY | Maximum delay for WebSocket collector | 60 |
| WEATHERFLOW_COLLECTOR_COLLECTOR_WEBSOCKET_MAX_RETRIES | Maximum retries for WebSocket collector | 20 |
| WEATHERFLOW_COLLECTOR_MYSQL_USER | MySQL user. | |
| WEATHERFLOW_COLLECTOR_MYSQL_PASSWORD | MySQL password. | |
| WEATHERFLOW_COLLECTOR_MYSQL_HOST | MySQL host. | |
| WEATHERFLOW_COLLECTOR_MYSQL_DATABASE | MySQL database. | |
| WEATHERFLOW_COLLECTOR_STORAGE_INFLUXDB_BATCH_SIZE | Batch size for InfluxDB storage | 2000 |
| WEATHERFLOW_COLLECTOR_STORAGE_INFLUXDB_FLUSH_INTERVAL | Flush interval for InfluxDB storage | 1000 |
| WEATHERFLOW_COLLECTOR_STORAGE_INFLUXDB_JITTER_INTERVAL | Jitter interval for InfluxDB storage | 0 |
| WEATHERFLOW_COLLECTOR_STORAGE_INFLUXDB_MAX_CLOSE_WAIT | Maximum close wait for InfluxDB storage | 300000 |
| WEATHERFLOW_COLLECTOR_STORAGE_INFLUXDB_MAX_RETRIES | Maximum retries for InfluxDB storage | 5 |
| WEATHERFLOW_COLLECTOR_STORAGE_INFLUXDB_MAX_RETRY_DELAY | Maximum retry delay for InfluxDB storage | 125000 |
| WEATHERFLOW_COLLECTOR_STORAGE_INFLUXDB_MAX_RETRY_TIME | Maximum retry time for InfluxDB storage | 180000 |
| WEATHERFLOW_COLLECTOR_STORAGE_INFLUXDB_RETRY_INTERVAL | Retry interval for InfluxDB storage | 5000 |
| WEATHERFLOW_COLLECTOR_STORAGE_INFLUXDB_TIMEOUT | Timeout for InfluxDB storage | 30000 |
| WEATHERFLOW_COLLECTOR_EVENT_MANAGER_MAX_RETRIES | Maximum retries for event manager | 5 |
| WEATHERFLOW_COLLECTOR_EVENT_MANAGER_RETRY_DELAY | Retry delay for event manager | 1 |
| WEATHERFLOW_COLLECTOR_LOG_DIRECTORY | Directory for logs | "logs" |
| WEATHERFLOW_COLLECTOR_COLLECTOR_EXPORT_ENABLED | Enable collector export | False |
| WEATHERFLOW_COLLECTOR_STORAGE_FILE_ENABLED | Enable file storage | False |
| WEATHERFLOW_COLLECTOR_STORAGE_INFLUXDB_ENABLED | Enable InfluxDB storage | True |
| WEATHERFLOW_COLLECTOR_COLLECTOR_REST_EXPORT_ENABLED | Enable REST export | False |
| WEATHERFLOW_COLLECTOR_COLLECTOR_REST_FORECASTS_ENABLED | Enable REST forecasts | True |
| WEATHERFLOW_COLLECTOR_COLLECTOR_REST_IMPORT_ENABLED | Enable REST import | False |
| WEATHERFLOW_COLLECTOR_COLLECTOR_REST_OBSERVATIONS_DEVICE_ENABLED | Enable REST observations for devices | True |
| WEATHERFLOW_COLLECTOR_COLLECTOR_REST_OBSERVATIONS_STATION_ENABLED | Enable REST observations for stations | False |
| WEATHERFLOW_COLLECTOR_COLLECTOR_REST_STATS_ENABLED | Enable REST stats | True |
| WEATHERFLOW_COLLECTOR_SYSTEM_METRICS_ENABLED | Enable system metrics | True |
| WEATHERFLOW_COLLECTOR_COLLECTOR_UDP_ENABLED | Enable UDP collector | True |
| WEATHERFLOW_COLLECTOR_COLLECTOR_WEBSOCKET_ENABLED | Enable WebSocket collector | True |
| WEATHERFLOW_COLLECTOR_PROVIDER_WEBSOCKET_SERVER_ENABLED | Enable WebSocket server provider | True |
| WEATHERFLOW_COLLECTOR_HANDLER_ENABLED | Enable handler | True |
| WEATHERFLOW_COLLECTOR_HANDLER_REST_STATS_SUPPRESS_WARNINGS_ENABLED | Suppress REST stats warnings | True |
| WEATHERFLOW_COLLECTOR_STORAGE_FILE_COLLECTOR_REST_FORECASTS_ENABLED | Enable file storage for REST forecasts | False |
| WEATHERFLOW_COLLECTOR_STORAGE_FILE_COLLECTOR_REST_IMPORT_ENABLED | Enable file storage for REST import | False |
| WEATHERFLOW_COLLECTOR_STORAGE_FILE_COLLECTOR_REST_EXPORT_ENABLED | Enable file storage for REST export | False |
| WEATHERFLOW_COLLECTOR_STORAGE_FILE_COLLECTOR_REST_OBSERVATIONS_DEVICE_ENABLED | Enable file storage for REST observations (device) | False |
| WEATHERFLOW_COLLECTOR_STORAGE_FILE_COLLECTOR_REST_OBSERVATIONS_STATION_ENABLED | Enable file storage for REST observations (station) | False |
| WEATHERFLOW_COLLECTOR_STORAGE_FILE_STATIONCONFIG_ENABLED | Enable file storage for station configuration | False |
| WEATHERFLOW_COLLECTOR_STORAGE_FILE_COLLECTOR_UDP_ENABLED | Enable file storage for UDP collector | False |
| WEATHERFLOW_COLLECTOR_STORAGE_FILE_COLLECTOR_WEBSOCKET_ENABLED | Enable file storage for WebSocket collector | False |
| WEATHERFLOW_COLLECTOR_STORAGE_FILE_COLLECTOR_REST_STATS_ENABLED | Enable file storage for REST stats | False |
| WEATHERFLOW_COLLECTOR_ENABLE_INFLUXDB_DATA_STRUCTURE_TRACKING | Enable InfluxDB data structure tracking | False |
| WEATHERFLOW_COLLECTOR_ENABLE_INFLUXDB_DATA_STRUCTURE_TRACKING_EXPORT_INTERVAL | The export interval for InfluxDB data structure tracking | 60 |
| WEATHERFLOW_COLLECTOR_ENABLE_INFLUXDB_DATA_STRUCTURE_TRACKING_SAVE_DIR | The save directory for InfluxDB data structure tracking | "logs" |
| WEATHERFLOW_COLLECTOR_EXPORT_COLLECTOR_STALE_SEGMENT_DAYS | Stale segment days for export collector | 30 |
| WEATHERFLOW_COLLECTOR_REST_EXPORT_FETCH_OBSERVATIONS_WORKERS | Workers for REST export fetch observations | 4 |
| WEATHERFLOW_COLLECTOR_COLLECTOR_REST_OBSERVATIONS_INTERVAL | Interval for REST observations | 60 |
| WEATHERFLOW_COLLECTOR_COLLECTOR_REST_IMPORT_FETCH_WORKERS | Fetch workers for REST import | 16 |
| WEATHERFLOW_COLLECTOR_COLLECTOR_REST_FORECASTS_FETCH_INTERVAL | Fetch interval for REST forecasts | 60 |
| WEATHERFLOW_COLLECTOR_COLLECTOR_REST_IMPORT_FETCH_OBSERVATIONS_DELAY_MS | Fetch observations delay for REST import | 200 |
| WEATHERFLOW_COLLECTOR_STORAGE_INFLUXDB_WORKERS | Workers for InfluxDB storage | 8 |
| WEATHERFLOW_COLLECTOR_COLLECTOR_REST_IMPORT_BATCH_SIZE | Batch size for REST import | 2000 |
| WEATHERFLOW_COLLECTOR_UTILS_HTTP_FETCH_RETRIES | HTTP fetch retries | 3 |
| WEATHERFLOW_COLLECTOR_UTILS_HTTP_FETCH_RETRY_WAIT | Retry wait for HTTP fetch | 2 |
| WEATHERFLOW_COLLECTOR_UTILS_HTTP_FETCH_TIMEOUT | Timeout for HTTP fetch | 30 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_WEBSOCKETCOLLECTOR_TIMEOUT_SOCKET | The parameter defines the maximum duration the WeatherFlow Collector WebSocket Client will wait without receiving any data before considering the connection inactive. If no data is received within this specified timeout period, the WebSocket connection is closed and re-established to ensure continuous data flow and system reliability | 60 |
| WEATHERFLOW_COLLECTOR_ENABLE_HEALTHCHECK_FORECAST | Enable health check for forecast | True |
| WEATHERFLOW_COLLECTOR_ENABLE_HEALTHCHECK_REST | Enable health check for REST | True |
| WEATHERFLOW_COLLECTOR_ENABLE_HEALTHCHECK_SOCKET | Enable health check for socket | True |
| WEATHERFLOW_COLLECTOR_ENABLE_HEALTHCHECK_UDP | Enable health check for UDP | True |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_INTERVAL_FORECAST | Health check interval for forecast | 15 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_INTERVAL_REST | Health check interval for REST | 60 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_INTERVAL_SOCKET | Health check interval for socket | 5 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_INTERVAL_UDP | Health check interval for UDP | 10 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_RECONNECT_SOCKET | Reconnect interval for socket | 60 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_RELISTEN_SOCKET | Relisten interval for socket | 10 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_RETRY_DELAY_SOCKET | Retry delay for socket | 120 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_STARTUP_DELAY_FORECAST | Startup delay for forecast health check | 60 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_STARTUP_DELAY_REST | Startup delay for REST health check | 120 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_STARTUP_DELAY_SOCKET | Startup delay for socket health check | 60 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_STARTUP_DELAY_UDP | Startup delay for UDP health check | 60 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_THRESHOLD_FORECAST | Threshold for forecast health check | 3000 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_THRESHOLD_REST | Threshold for REST health check | 60 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_THRESHOLD_SOCKET | Threshold for socket health check | 900 |
| WEATHERFLOW_COLLECTOR_HEALTHCHECK_THRESHOLD_UDP | Threshold for UDP health check | 10 |
| WEATHERFLOW_COLLECTOR_ENABLE_O11Y_FORECAST | Threshold for O11y UDP | 10 |
| WEATHERFLOW_COLLECTOR_ENABLE_IMPORT_EXPORT_CACHE | Enable import/export cache | True |
| WEATHERFLOW_COLLECTOR_ENABLE_IMPORT_EXPORT_CACHE_EXCLUDE_RECENT_HOURS | Exclude recent hours from import/export cache | True |
| WEATHERFLOW_COLLECTOR_PROCESSOR_EXPORT_BUCKET | Export bucket for processor | "month" |
| WEATHERFLOW_COLLECTOR_PROCESSOR_EXPORT_FOLDER | Export folder for processor | "export" |
| WEATHERFLOW_COLLECTOR_PROCESSOR_EXPORT_WORKERS | Workers for processor export | 8 |
| WEATHERFLOW_COLLECTOR_PROCESSOR_EXPORT_TYPE | Export type for processor | "csv" |
| WEATHERFLOW_COLLECTOR_PROCESSOR_EXPORT_CACHE_EXCLUDE_RECENT_HOURS | Exclude recent hours from processor export cache | 48 |
| WEATHERFLOW_COLLECTOR_PROCESSOR_EXPORT_CACHE_FOLDER | Cache folder for processor export | "cache" |
| WEATHERFLOW_COLLECTOR_PROCESSOR_EXPORT_CACHE_TTL | Cache TTL for processor export | 7200 |
| WEATHERFLOW_COLLECTOR_LOGGER_CONSOLE_USE_COLOR_ENABLED | Enable color for console logger | True |
| WEATHERFLOW_COLLECTOR_LOGGER_CONSOLE_ENABLED | Enable console logger | True |
| WEATHERFLOW_COLLECTOR_LOGGER_FILE_USE_COLOR_ENABLED | Enable color for file logger | False |
| WEATHERFLOW_COLLECTOR_LOGGER_FILE_ENABLED | Enable file logger | False |


> [!IMPORTANT]
> If a change is made to the location details of your WeatherFlow device (such as station name, public name, longitude, latitude, etc.) - please restart the docker container to pick up the changes.