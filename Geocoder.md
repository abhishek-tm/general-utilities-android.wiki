Geocoding is the process of converting addresses (like "1600 Amphitheatre Parkway, Mountain View, CA") into geographic coordinates (like latitude 37.423021 and longitude -122.083739), which you can use to place markers on a map, or position the map.

If you're on good network then use it **synchronously** as following...

```java
LatLng latlng = new Geocoder().execute("New Delhi, India").get();
```

Or use it asynchronously, by just passing a GeocodingListener to it, it will publish result in onRequestCompleted().

```java
Geocoder geocoder = new Geocoder();
geocoder.setResponseListener(new Geocoder.GeocodingListener() {
    @Override
    public void onRequestCompleted(String json, LatLng latLng) {
        // Returned JSON response and LatLng object
    }

    @Override
    public void onRequestFailure(Exception e) {
        // handle exception here
    }
});
geocoder.execute("New Delhi, India");
```

For more detail about Geo Coder, visit https://developers.google.com/maps/documentation/geocoding/intro