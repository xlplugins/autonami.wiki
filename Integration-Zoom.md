## Connector Settings

The initial requirement is to connect the connector by collecting the required details from the zoom app. It will save the access token and status of the webinar addon depending on the availability.

![image1](http://imgwxl.com/a/2021-10-22-13:21:14.png)

## Zoom App

Step 1 - Login

Step 2 - Go To marketplace under solutions
![image2](http://imgwxl.com/a/2021-10-22-13:21:44.png)

Step 3 - Hover or click on develop and then build. If zoom app is already created then click on manage
![image3](http://imgwxl.com/a/2021-10-22-13:23:14.png)

Step 4 - Copy the client id and Client Secret and paste them into the connector settings and also paste URL copied from connector settings into the zoom app
![image4](http://imgwxl.com/a/2021-10-22-13:26:11.png)

Step 5 - Fill in the information required for the zoom app and provide the scopes for the meeting and webinar
![image5](http://imgwxl.com/a/2021-10-22-13:26:48.png)
![image6](http://imgwxl.com/a/2021-10-22-13:27:29.png)

## Actions

* Add User to Meeting
* Remove User From Meeting
* Add User to Webinar (dependent on webinar addon, will not be visible if webinar addon is not available)
* Remove user from webinar (dependent on webinar addon, will not be visible if webinar addon is not available)

![image7](http://imgwxl.com/a/2021-10-22-13:27:58.png)