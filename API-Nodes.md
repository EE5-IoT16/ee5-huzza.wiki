General remark for heartRate, accel, gyro, and temperature nodes that deviceId can not be null and before using a correct deviceId that device should be registered.

If you open the links for post requests in the browser it will be sent with a GET type header so it won't work. To make it work we should use for instance Postman just like the above image).

At the moment links containing data is in plain text. In the future data sent through HTTP requests will be encrypted to not expose sensitive data.

## heartRate

Currently only supported HTTP request types are GET and POST.

* GET: This results in returning back all of the data on the database. Required string for the request is: https://ee5-huzza.herokuapp.com/heartRate
* POST: This query returns back the ID of the newly added data. The required string should contain bpm and deviceId.

![Heart Rate Post Request Example](https://github.com/EE5-IoT16/ee5-huzza/blob/main/views/imagesForWiki/heartRate-post.png)

* The required string looks like [this](http://ee5-huzza.herokuapp.com/heartRate?bpm=100&deviceId=50) with the required parameters.

## /accel

Currently only supported HTTP request types are GET and POST.

* GET: This results in returning back all of the data on the database. Required string for the request is: https://ee5-huzza.herokuapp.com/accel
* POST: This query returns back the ID of the newly added data. The required string should contain acceleration and deviceId.

![Accelerometer Post Request Example](https://github.com/EE5-IoT16/ee5-huzza/blob/main/views/imagesForWiki/accel-post.png)

* The required string looks like [this](https://ee5-huzza.herokuapp.com/accel?acceleration=5&deviceId=50) with the required parameters.

## /gyro

Currently only supported HTTP request types are GET and POST.

* GET: This results in returning back all of the data on the database. Required string for the request is: https://ee5-huzza.herokuapp.com/gyro
* POST: This query returns back the ID of the newly added data. The required string should contain angle, angularVelocity, and deviceId.

![Gyroscope Post Request Example](https://github.com/EE5-IoT16/ee5-huzza/blob/main/views/imagesForWiki/gyro-post.png)

* The required string looks like [this](https://ee5-huzza.herokuapp.com/gyro?deviceId=50&angle=30&angularVelocity=5) with the required parameters.

## /temperature

Currently only supported HTTP request types are GET and POST.

* GET: This results in returning back all of the data on the database. Required string for the request is: https://ee5-huzza.herokuapp.com/temperature
* POST: This query returns back the ID of the newly added data. The required string should contain temperature and deviceId.

![Temperature Post Request Example](https://github.com/EE5-IoT16/ee5-huzza/blob/main/views/imagesForWiki/temperature-post.png)

* The required string looks like [this](https://ee5-huzza.herokuapp.com/temperature?temperature=25&deviceId=50) with the required parameters.