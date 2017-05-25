To design route with polyilne on Google Map between two points, use this simple code snippet with default configuration.
```java
new RouteDesigner(this, map)
    .setOrigin(new LatLng(26.926106, 75.792809))
    .setDestination(new LatLng(26.449743, 74.704028))
    .design();
```