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
    }).start();;
```

### Location Filters