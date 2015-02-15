# Google Maps API (Directions)

> The [Android Library](https://github.com/googlemaps/google-maps-services-java/) that we need to use is a wrapper of the Javascript API. It's called **Java Client for Google Maps Services.**

This allows us to do things like Directions, among other things


A good way to find out how to use these is to look at the [test cases](https://github.com/googlemaps/google-maps-services-java/tree/master/src/test/java/com/google/maps)

## Be careful!
A few things that tripped us up while reading about this:
* Need to use Mapsters' Web (server) key  and **not** the android key.
* Create a context
* Feed the context into the `DirectionsApi` static method to create a `DirectionsApiRequest` object
  * Somewhere here we're going to need to pass in an Enum to specify TRANSIT for STM directions*
* set a callback on the object. This callback takes a `PendingResult` object which has an `onResult` method
* the `onResult` method is passed a `DirectionsRoute[]` array.
Each `DirectionRoute` has a `DirectionLeg[]`
Each `DirectionLeg[]` has a `DirectionStep[]` BINGO! Leaf node

*  Each `DirectionStep` has all the good stuff like:

***

``` java
    public String htmlInstructions;
    public Distance distance;
    public Duration duration;
    public LatLng startLocation;
    public LatLng endLocation;
    public EncodedPolyline polyline;
    public TravelMode travelMode;
    public DirectionsStep[] subSteps;
```
### But Djoge, y u sei dis?

I lied though, when i said Leaf node. Each `directionStep` can have SUBSTEPS!! This is only the case if we specify transit, which is what STM is n'est pas?

***

### Here's a quick example:
``` java
GeoApiContext context = new GeoApiContext().setApiKey(WEB_API_KEY_NOT_BLOODY_ANDROID_KEY);

            DirectionsApiRequest dar = DirectionsApi.getDirections(context, "3404 Lasalle Blvd", "7141 Sherbrooke Street West, Montreal, QC H4B 1R6");
            dar.setCallback(new PendingResult.Callback<DirectionsRoute[]>() {
                @Override
                public void onResult(DirectionsRoute[] result) {
                    Log.i("LENGTH", ""+result.length);
                    for (DirectionsRoute route : result) {
                        EncodedPolyline lineDirection = route.overviewPolyline;
                        List<com.google.maps.model.LatLng> decodedPath =  lineDirection.decodePath();
                        for (com.google.maps.model.LatLng latLng : decodedPath) {
                            Log.i("Directions", latLng.toString());
                        }
                        Log.i("Directions", lineDirection.getEncodedPath());
                    }

                }

                @Override
                public void onFailure(Throwable e) {
                    Log.e("QQ", e.toString());
                }
            });
```