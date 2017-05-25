The Google Places API for Android provides your app with rich information about places, including the place's name and address, the geographical location specified as latitude/longitude coordinates, the type of place (such as night club, pet store, museum), and more.
A browser key is needed to call this api, so you have to supply it. Browser key can be obtained from Google Developer Console. And put all the places type in `explore()` method.

```java
new PlacesExplorer()
    .setKey(BROWSER_KEY)
    .setLocation(new LatLng(26.4498954, 74.6399163))
    .setResponseListener(new PlacesExplorer.PlaceExplorerListener() {
        @Override
        public void onRequestCompleted(String json, ArrayList<Place> places) {
            // All available places as an array list of place objects
            for (Place place : places) Log.e("PLACE", place.toString());
        }

        @Override
        public void onRequestFailure(Exception e) {
            // handle exception here
        }
    }).explore("bank", "atm");
```

For more detail, please visit https://developers.google.com/places/.