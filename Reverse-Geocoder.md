It's just opposite of Geocoding. Reverse geocoding is the process of converting geographic coordinates into a human-readable address.

Again if you're on good network then use it **synchronously** as following...

```java
LatLng latLng = new LatLng(26.896134, 75.744568);
Address address = new ReverseGeocoder().execute(latLng).get();
```

Or use it **asynchronously**, by just passing a ReverseGeocodingListener to it, it will publish result in `onRequestCompleted()`.

```java
ReverseGeocoder reverseGeocoder = new ReverseGeocoder();
reverseGeocoder.setResponseListener(new ReverseGeocoder.ReverseGeocodingListener() {
    @Override
    public void onRequestCompleted(String json, Address address) {
        // Returned JSON response and Address object
    }

    @Override
    public void onRequestFailure(Exception e) {
        // handle exception here
    }
});
reverseGeocoder.execute(new LatLng(26.896079, 75.744542));
```

For more detail about Geocoding, visit https://developers.google.com/maps/documentation/geocoding/intro#ReverseGeocoding