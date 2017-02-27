Using Google's Fused location API, get the best known location of the device in simple steps with default configuration.

```java
new LocationHandler(this)
    .setLocationListener(new LocationListener() {
    @Override
    public void onLocationChanged(Location location) {
        // Get the best known location
    }
}).start();
```

### How to customise?
* [`setInterval()`](https://developers.google.com/android/reference/com/google/android/gms/location/LocationRequest.html#setInterval(long)) Set the desired interval for active location updates, in milliseconds.
* [`setFastestInterval()`](https://developers.google.com/android/reference/com/google/android/gms/location/LocationRequest.html#setFastestInterval(long)) Explicitly set the fastest interval for location updates, in milliseconds.
* [`setPriority()`](https://developers.google.com/android/reference/com/google/android/gms/location/LocationRequest.html#setPriority(int)) Set the priority of the request.

Using builder pattern write this whole in a single statement as following...
```java
locationHandler = new LocationHandler(this)
    .setInterval(1000 * 10)                                    // 10 Seconds
    .setFastestInterval(1000 * 10)                             // 10 Seconds
    .setPriority(LocationRequest.PRIORITY_HIGH_ACCURACY)
    .setLocationListener(new LocationListener() {
        @Override
        public void onLocationChanged(Location location) {
            // Get the best known location
        }
    }).start();
```

### Location Filters
For the cluster free location updates, location filters have been introduced. You'll find a bunch/group of different locations on the map even you are on the same place for some time. In case of vehicle tracking, this should be considered as an stoppage. So it's a try to stable continuous location updates on the same location.

To detect and avoid this kind of location, these filters are available...

* **ZERO -** Whether location's latitude and longitude are zero or not.
* **ACCURACY -** Location has been gathered by google's fused location api, and this api ensure fix accuracy according to priority. So this filter will check accuracy of location update (new location) and compare it with accuracy proposed by google.
<br>[To know more about priority and accuracy please visit this link...](https://developers.google.com/android/reference/com/google/android/gms/location/LocationRequest#inherited-method-summary)
* **RADIUS -** Whether distance to last known location is more than current location's accuracy radius or not.
* **DISTANCE -** Whether distance from last location is more than `distanceLimit` or not.
* **SPEED -** Location object always carry a speed value of the device. So it can be considered that vehicle will run below `speedLimit`. This filter will discard over speed location.