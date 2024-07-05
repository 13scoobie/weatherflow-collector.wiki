## Grafana Dashboards

Collecting data is only half the fun. Now it's time to provision some Grafana Dashboards to visualize your great WeatherFlow data. You'll find a [folder of dashboards](https://github.com/lux4rd0/weatherflow-collector/tree/main/dashboards) with collectors and backends split out. You can also use the links/numbers next to each dashboard title to load the dashboards [directly from Grafana](https://grafana.com/grafana/dashboards?search=weatherflow%20collector)

### Current Conditions - [14376](https://grafana.com/grafana/dashboards/14376)
![weatherflow_collector-current_conditions](https://github.com/lux4rd0/weatherflow-collector/raw/main/docs/images/weatherflow_collector-current_conditions.jpg)

This dashboard provides a comprehensive overview of your station location, combining all "at-a-glance" metrics from your WeatherFlow device. The current conditions dashboard is divided up into:

- **Temperature & Wind**: observed, feels like, forecast high and low, the chance of precipitation, humidity, sea level pressure, UV, wind speed, and direction.

- **Sunrise & Sunset and Sky Conditions**

- **Temperature & Brightness**: Heat index, wind chill, dry bulb, wet bulb, dew point, station pressure, brightness, solar radiation, and air density.

- **Rain & Lightning**: Rain accumulation (today and yesterday), rain duration (today and yesterday), lightning last detected, last distance, and the number of lightning detections during the previous 3 hours.

### Device Details - [14378](https://grafana.com/grafana/dashboards/14378)
![Device Details](https://github.com/lux4rd0/weatherflow-collector/raw/main/docs/images/weatherflow_collector-device_details.jpg)

This dashboard provides the current status for the Tempest and your WeatherFlow hub, such as Uptime, Radio Status, RSSI, Reboot Count, I2C Bus Count Error, Radio Version, Network ID, Firmware Version, and Voltage.

RSSI and Battery Voltage over time defaulted to the last seven days are shown at the top of the dashboard, while current device details are shown below.

Sensor Status measurements are shown with a number related to each per-minute collection from the device. Either "Sensors OK" is down or any failures, which sensor had the error. Note that if you have the Lightning Disturber enabled, you may see many failures as electromagnetic interference is being suppressed.

### Forecast - [14380](https://grafana.com/grafana/dashboards/14380)
![Forecast](https://github.com/lux4rd0/weatherflow-collector/raw/main/docs/images/weatherflow_collector-forecast.jpg)

A daily and hourly forecast in table format with charts below them. The default time range includes the current day and nine upcoming days. The interval drop-down at the top defaults to 12 hours to provide for highs and lows forecasts. Clicking on any of the dates in the "Forecast - Daily" table will refresh the Forecast hourly table to that day's hourly forecasts. This can also be done from the top "Forecast Day" drop-down menu.

### Forecast Vs. Observed - [14379](https://grafana.com/grafana/dashboards/14379)
![Forecast Vs. Observed](https://github.com/lux4rd0/weatherflow-collector/raw/main/docs/images/weatherflow_collector-forecast_vs_observed.jpg)

As forecast data is collected, this dashboard may be used to compare what was forecasted (by how many days out) versus the observed metric from your WeatherFlow device. Temperature, Humidity, Wind, and UV measurements are covered here. By default, "All" available forecast days are overlayed over the observed metric. You can choose "Days Out" from the top drop-down menu to compare individual forecasts.

### Historical (remote) - [14382](https://grafana.com/grafana/dashboards/14382)
![Historical (remote)](https://github.com/lux4rd0/weatherflow-collector/raw/main/docs/images/weatherflow_collector-historical_remote.jpg)

This provides a place to view weather details over longer periods of time. It defaults to 30 days with a 12-hour interval to show highs and lows for each Air Temperature, Humidity, Station Pressure, Solar, and Wind metrics. It includes [derived metrics](https://weatherflow.github.io/Tempest/api/derived-metric-formulas.html) as well as Feels Like, Heat Index, Wind Chill, Dry Bulb, Wet Bulb, and Dew Point. Precipitation Accumulation is displayed for any day that precipitation is detected.

### Overview - [14383](https://grafana.com/grafana/dashboards/14383)
![Overview](https://github.com/lux4rd0/weatherflow-collector/raw/main/docs/images/weatherflow_collector-overview.jpg)

Overview is the default landing page for the WeatherFlow Collector AIO. It provides an overview of current weather metrics and live updates on wind and direction. You can choose other dashboards from the top right-hand dashboard panel or the top left-hand side drop-downs under "WeatherFlow Collector Dashboards."

### Rain and Lightning - [14384](https://grafana.com/grafana/dashboards/14384)
![Rain and Lightning](https://github.com/lux4rd0/weatherflow-collector/raw/main/docs/images/weatherflow_collector-rain_and_lightning.jpg)

A historical view (defaulted to seven days) shows the precipitation rate and daily accumulation. As you zoom into the specific precipitation events, change the Interval drop-down to smaller increments (up to 1-minute collections) for finer rates.

For lightning, strikes and distance are shown in a heat map visualization. Time is across the x-axis, while the number of detected lightning strikes is bucketed by color (dark blue to yellow). The Y-axis shows the bucketed distances (up to 40 miles away). Hover over each square for a histogram of each strike/distance count.

![](https://github.com/lux4rd0/weatherflow-collector/raw/main/docs/images/weatherflow_collector-rain_and_lightning_histogram.jpg)

### System Stats - [14385](https://grafana.com/grafana/dashboards/14385) (Not Currently Update)
![System Stats](https://github.com/lux4rd0/weatherflow-collector/raw/main/docs/images/weatherflow_collector-system_stats.jpg)

This provides two different system metrics to understand the health of your weatherflow-collector. At the top shows which container is running and when it last started. A default Docker health check is enabled for each container that requires some data to be received and persisted every 60 seconds, or the container is marked unhealthy. This check happens every 5 seconds and will restart the container after three failed checks.

The second section shows how long it takes to receive and persist forecasts and observations.

 - **Forecast Build Duration** - Daily - between 1 and 2 seconds
 - **Forecast Build Duration** - Hourly - between 30 and 45 seconds (note - if this takes longer than 60 seconds, the Docker Health Check will currently recycle the container. A future update will change this to take a longer build duration into account. For now - set the "WEATHERFLOW_COLLECTOR_DOCKER_HEALTHCHECK_ENABLED" environmental variable to "false."
 - **Rest Observations** - between 1 and 2 seconds

### Today So Far - [14387](https://grafana.com/grafana/dashboards/14387)
![Today So Far](https://github.com/lux4rd0/weatherflow-collector/raw/main/docs/images/weatherflow_collector-today_so_far_remote.jpg)

This dashboard provides for the Temperature (Air, Feels Like, Heat Index, Wind Chill, Dry Bulb, Wet Bulb, Dew Point), Relative Humidity, Air Density, Station Pressure (with Trending), Accumulated Rain, Solar Radiation, Illuminance, UV, Lightning Strike, and Wind Speed from midnight to the current time. These reflect the WeatherFlow measurements from data sent to WeatherFlow and include [derived metrics](https://weatherflow.github.io/Tempest/api/derived-metric-formulas.html) in the response.