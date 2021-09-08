# Dependencies

* Python 3
* run `pip install googlemaps datetime pytz pandas numpy altair` to obtain all the dependencies
* ToDo use setup.py to auto satisfy all the dependencies

# Setting up the script
[commute_logger.py](https://github.com/nakulbende/Commute_logger/blob/main/commute_logger.py) pings googlemaps with right coordinates, and logs the commute time into a csv. It should be scheduled to run at regular interval (see below) to log commute time during desired time period. 

## Inputs for the script

### [Timezone](https://github.com/nakulbende/Commute_logger/blob/main/commute_logger.py#L14)
`time_zone = pytz.timezone("US/Eastern")` Timezone names can be found in [this list](https://gist.github.com/heyalexej/8bf688fd67d7199be4a1682b3eec7568)

### [Commute times](https://github.com/nakulbende/Commute_logger/blob/main/commute_logger.py#L17-L20)
Start/ stop time for logging in morning and evening. Remember, logging more leads to more usage. You can calculate number of calls as described [here](https://github.com/nakulbende/Commute_logger/wiki/Google-Maps-Directions-API-Billing-Info#calculating-usage-from-logger-script)

```## Input: Logging times in morning and evening [HH,MM], do not include preceeding zeros please (7 not 07, but 13 is OK)
morning_start_time = [7, 0]
morning_stop_time = [10, 0]
evening_start_time = [15, 0]
evening_stop_time = [18, 0]
```

### [Address/ Coordinates for home and work](https://github.com/nakulbende/Commute_logger/blob/main/commute_logger.py#L25-L26)
Coordinates are the most straightforward, but stress address and place Ids can also be used. Read [API documentation](https://developers.google.com/maps/documentation/directions/get-directions#required-parameters) for further details. To obtain coordinates, it is easiest to search place in googlemaps, and clicking on the rightclick menu that shows coordinates. 

<img src="https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/coordinates.pngo" width="200">

![Coordinates_example](https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/coordinates.png)

Copy these to `home = "37.5451490349166, -122.29201327605286"` as an example. 

### [Carpool/ taking a non-default path on google maps](https://github.com/nakulbende/Commute_logger/blob/main/commute_logger.py#L29-L38)
If you carpool/ take different directions than what google thinks best/ shortest path is, you will have to make a custom path by using [waypoints](https://developers.google.com/maps/documentation/directions/get-directions#optional-parameters). You can just route plan on google maps by adding stops, and copy all the coordinates. 

![Coordinates_waypoints](https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/coordinates_waypoint.png)

Input these waypoints using the following format. You can put as many waypoints as you want (pricing goes higher if you use more than 25)

```
carpool_evening = [
                   "37.42076074758881, -122.16331910576885", ## Waypoint 1
                   "37.44611430194244, -122.25155305123091", ## Waypoint 2 
                   "37.581460229385755, -122.39025544020627" ## Waypoint 3 
                   ]
```

The script automatically appends each coordinate with `'via:` which allows us to influence path without making these points as actual stops Note that this is necessary since live traffic data is not available if using stop waypoints. 

### [Google Maps API Key](https://github.com/nakulbende/Commute_logger/blob/main/commute_logger.py#L41)
This is a unique key that identifies you account credential. 

`gmaps = googlemaps.Client(key='YOUR API KEY GOES HERE')` 

Full instructions are described [here](https://github.com/nakulbende/Commute_logger/wiki/Setting-up-Google-Maps-API)

### [Filepath](https://github.com/nakulbende/Commute_logger/blob/main/commute_logger.py#L44)
Make sure you put the right filepath for `CommuteTimes.csv`, which logs the data. The script should have write access to this path. 

## Scheduling
### Linux - cron
Use `crontab -e` to edit cron. You can check your schedule [here](https://crontab.guru/). Adding the following lines to cron runs this script from 7-10 AM and 3-6 PM every day with a frequency of 5 minutes

```
*/5 7-10, 15-18 * * *  /usr/bin/python3 /home/pi/commute_logger/commute_logger.py
```
### Windows [ToDo]
### macOS [ToDo, but cron should work?]

# Data analysis

## Logs, slicing dataframes

The following columns on each row of data are used to slice commute data in different ways, for filtering, plotting and analysis:

* Direction column is set as 1 when script runs during specified morning time, -1 during evening and 0 during any other time (manual execution)
* Weekend column is 1 for Sat, Sun, 0 for weekdays
* Interveled column is 1 if data falls on the minute mark (5 minute here). This is used here to make sure the heatmap is going to have a nicely gridded data

## Plotting

### Heatmap

[analyze_commute_heatmap.py](https://github.com/nakulbende/Commute_logger/blob/main/analysis/analyze_commute_heatmap.py) outputs a heatmap with colorbar representing commute time. Change the script to show carpool times in addition to these. 
![heatmap](https://github.com/nakulbende/Commute_logger/blob/main/analysis/simple_heatmap.png)

### Scatter
[analyze_commute_scatter.py](https://github.com/nakulbende/Commute_logger/blob/main/analysis/analyze_commute_scatter.py) outputs simple scatter plots with colors depicting commute day, and size depicting commute time. 
![scatter](https://github.com/nakulbende/Commute_logger/blob/main/analysis/simple_scatter.png)

### Normal distribution/ ridgeline plots
Ridgeline plots show a normal distribution along a staggered axes. Really nice to find multimodal distributions if any exist. Running [analyze_commute_ridgeline.py](https://github.com/nakulbende/Commute_logger/blob/main/analysis/analyze_commute_ridgeline.py) gives this:

![ridgeline](https://github.com/nakulbende/Commute_logger/blob/main/analysis/analysis_ridgeline.png)

### Scatter + moving average
ToDo

