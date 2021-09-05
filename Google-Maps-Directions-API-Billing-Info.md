## API pricing and free quota (as of Sept 2021)
PLEASE READ CAREFULLY. I am not responsible for any erroneous billing on your account. 

As of September 2021, Google provides $200/ month in Google Maps Platform credit for queries made to this API. Details on pricing can be found on [billing page](https://developers.google.com/maps/documentation/directions/usage-and-billing). As of September 2021, traffic information between two points (0-10 waypoints) are $ 0.01 each. That is free 20,000 calls each month. Please make sure you keep below this limit to avoid being charged. 

![API Pricing as of Sept 2021](https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/pricing.png)

## Calculating usage from logger script 
The script is logging data every 5 minutes, for 3 hours in morning and 3 hours in afternoon. It makes 2 calls each time it runs (one for direct, and one for alternate path commute). Since both of these calls are asking for traffic info, and are less than 10 waypoints, they cost $0.02 for each instance. (60/5)*2*6 = 144 calls/ day to SKU: Directions Advanced. This constitutes about 50% of your free quota. If you change the frequency/ number of calls/ number of waypoints (>10), please be careful. 

## Monitoring your usage
Please keep an eye on your usage by vising the [directions quota page](https://console.cloud.google.com/google/maps-apis/quotas) or [billing page](https://console.cloud.google.com/billing/) for your account 

![Quota](https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/quota.png)
![Billing](https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/billing.png)