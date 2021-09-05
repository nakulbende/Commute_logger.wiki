# Setting up the script

## Common inputs

## Coordinates for home and work

## Carpool/ taking a non-default path on google maps

### Stop vs. landmark

# Scheduling

### Linux - cron

Use `crontab -e` to edit cron. You can check your schedule [here](https://crontab.guru/); we want this script to run every 5 minutes from 7-10: `*/5 7-10 * * *` will do the job

Syntax: 
`*/5 7-10 * * * [path to python binary] [path to commute_logger script]`

For example, adding these lines to cron runs this script from 7-10 AM and 3-6 PM every day with a frequency of 5 minutes

```
*/5 7-10, 15-18 * * *  /usr/bin/python3 /home/pi/commute_logger/commute_logger.py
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

