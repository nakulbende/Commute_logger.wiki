Google Maps API is a powerful tool that uses HTTP based requests to get json/ xml formatted data on directions between two locations. 

## Setting up the project, API
1. Follow instructions on [setting up a project on google cloud console] (https://developers.google.com/maps/documentation/directions/cloud-setup) 

![Step 1](https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/1.png)

2. Create a new project with desired name

![Step 2](https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/2.png)

3. You will land on the homepage for this project. Head to API & Services, and click on dashboard

![Step 3](https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/3.png)

4. Click on enable APIs and services

![Step 4](https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/4.png)

5. Search for and enable directions API. This webpage contains a lot of useful links and info on billing and API documentation. No need to be scared of billing, as of Sept 2021, Google provides free quota that should cover most users. Read the [API pricing page](https://github.com/nakulbende/Commute_logger/wiki/Google-Maps-Directions-API-Billing-Info) for more details.

![Step 5](https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/5.png)

## Obtaining credentials

1. Upon enabling the directions API, you will be taken to the API homepage. Click on credentials > choose API key

![Step 1](https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/credentials.png)

2. Final step - a unique alphanumeric key will be created for you as credential of this API, for this project. Copy the key, and use it in the code

![Step 2](https://github.com/nakulbende/Commute_logger/blob/main/Google%20API%20Setup/api_key.png)

## Using the credentials

In [commute_logger.py](https://github.com/nakulbende/Commute_logger/blob/main/commute_logger.py#L41) use the copied API key to initialize the googlemaps API. 
`gmaps = googlemaps.Client(key='YOUR API KEY GOES HERE')`

For example: 
`gmaps = googlemaps.Client(key="DefkJXjcTeoqQ2e2NNwcj9XiZZSXK")`