# Setting up the script

## Common inputs

## Coordinates for home and work

## Carpool/ taking a non-default path on google maps

### Stop vs. landmark

# Scheduling

### Linux - cron

[Check](https://crontab.guru/)

```
*/5 7-10 * * *  /usr/bin/python3 /home/pi/commute_logger/commute_logger.py
*/5 15-18 * * * /usr/bin/python3 /home/pi/commute_logger/commute_logger.py
```
### Windows [ToDo]
### macOS [ToDo, but cron should work?]

# Data analysis

## Logs, slicing dataframes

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

