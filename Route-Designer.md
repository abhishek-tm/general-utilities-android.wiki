To design route with polyilne on Google Map between two points, use this simple code snippet with default configuration.
```java
new RouteDesigner(this, map)
    .setOrigin(new LatLng(26.926106, 75.792809))
    .setDestination(new LatLng(26.449743, 74.704028))
    .design();
```

But if you want to customise route, use following parameters...
* **Mode :** 
When you calculate directions, you may specify the [transportation mode](https://developers.google.com/maps/documentation/directions/intro#TravelModes) to use. By default, directions are calculated as driving directions.

* **Sensor :**
The Google Maps API previously required that you include the sensor parameter to indicate whether your application used a sensor to determine the user's location. This parameter is no longer required.

* **Alternatives :**
If set to true, specifies that the Directions service may provide more than one route alternative in the response. Note that providing route alternatives may increase the response time from the server.

* **Base Layer :**
There are two polylines on the map to make emboss effect, It is one of them. This Polyline will be in bottom.

* **Upper Layer :**
As you know there are two polylines on the map to make emboss effect, It's second. This Polyline will be on top of bottom layer.

* **Auto Zoom :**
If this bit will be true then Map camera will be zoom over there automatically.

* **Route Designer Listener :**
This will publish results to your app module. Just pass an implemented version of this listener(interface) in this class and results will be in your hand.

```java
new RouteDesigner(context, map)
    .setSensor(false)
    .setAutoZoom(true)
    .setAlternatives(false)
    .setMode(TravelMode.MODE_TRANSIT)
    .setOrigin(new LatLng(26.899283, 75.747079))
    .setDestination(new LatLng(26.892164, 75.744332))
    .setBaseLayer(new PolylineOptions().width(10).color(Color.parseColor("#FF4081")).geodesic(true))
    .setUpperLayer(new PolylineOptions().width(5).color(Color.parseColor("#3F51B5")).geodesic(true))
    .setResponseListener(new RouteDesigner.DesignerListener() {
        @Override
        public void onRequestCompleted(String json, Polyline[] polylines) {
            // Get raw json and added poly lines here
        }

        @Override
        public void onRequestFailure(Exception e) {
            // In case of any failure handle exception here
        }
    })
    .design();
```

For more detail about directions api, visit https://developers.google.com/maps/documentation/directions/start