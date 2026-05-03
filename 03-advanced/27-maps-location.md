# အခန်း (၂၇): Google Maps နှင့် Location

## Google Maps Setup

### API Key ရယူခြင်း
1. [Google Cloud Console](https://console.cloud.google.com) သို့ သွားပါ
2. Maps SDK for Android enable ပါ
3. API Key ဖန်တီးပါ

### Dependencies
```kotlin
implementation("com.google.android.gms:play-services-maps:18.2.0")
implementation("com.google.android.gms:play-services-location:21.0.1")
```

### Manifest
```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="YOUR_API_KEY" />
```

---

## Basic Map

```kotlin
@Composable
fun MapScreen() {
    val singapore = LatLng(1.35, 103.87)
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(singapore, 10f)
    }

    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraPositionState
    ) {
        Marker(
            state = MarkerState(position = singapore),
            title = "Singapore",
            snippet = "Marker in Singapore"
        )
    }
}
```

---

## Markers

```kotlin
@Composable
fun MapWithMarkers(locations: List<LocationData>) {
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(
            LatLng(16.8661, 96.1951),  // Yangon
            12f
        )
    }

    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraPositionState
    ) {
        locations.forEach { location ->
            Marker(
                state = MarkerState(
                    position = LatLng(location.lat, location.lng)
                ),
                title = location.name,
                snippet = location.description,
                onClick = {
                    // Handle click
                    false
                }
            )
        }
    }
}
```

---

## Current Location

```kotlin
@Composable
fun CurrentLocationMap() {
    val context = LocalContext.current
    val fusedLocationClient = remember {
        LocationServices.getFusedLocationProviderClient(context)
    }
    var currentLocation by remember { mutableStateOf<LatLng?>(null) }

    val locationPermission = rememberPermissionState(
        Manifest.permission.ACCESS_FINE_LOCATION
    )

    LaunchedEffect(locationPermission.status.isGranted) {
        if (locationPermission.status.isGranted) {
            fusedLocationClient.lastLocation.addSuccessListener { location ->
                location?.let {
                    currentLocation = LatLng(it.latitude, it.longitude)
                }
            }
        }
    }

    if (locationPermission.status.isGranted) {
        currentLocation?.let { location ->
            val cameraPositionState = rememberCameraPositionState {
                position = CameraPosition.fromLatLngZoom(location, 15f)
            }

            GoogleMap(
                modifier = Modifier.fillMaxSize(),
                cameraPositionState = cameraPositionState,
                properties = MapProperties(isMyLocationEnabled = true),
                uiSettings = MapUiSettings(myLocationButtonEnabled = true)
            ) {
                Marker(
                    state = MarkerState(position = location),
                    title = "သင့်တည်နေရာ"
                )
            }
        }
    } else {
        Button(onClick = { locationPermission.launchPermissionRequest() }) {
            Text("Location permission တောင်းပါ")
        }
    }
}
```

---

## Polyline (Route)

```kotlin
GoogleMap(modifier = Modifier.fillMaxSize()) {
    Polyline(
        points = listOf(
            LatLng(16.8661, 96.1951),  // Yangon
            LatLng(19.7633, 96.0785),  // Naypyidaw
            LatLng(21.9588, 96.0891),  // Mandalay
        ),
        color = Color.Blue,
        width = 5f
    )
}
```

---

## Geocoding

```kotlin
fun geocode(context: Context, address: String): LatLng? {
    val geocoder = Geocoder(context)
    val results = geocoder.getFromLocationName(address, 1)
    return results?.firstOrNull()?.let {
        LatLng(it.latitude, it.longitude)
    }
}

fun reverseGeocode(context: Context, lat: Double, lng: Double): String? {
    val geocoder = Geocoder(context)
    val results = geocoder.getFromLocation(lat, lng, 1)
    return results?.firstOrNull()?.getAddressLine(0)
}
```

---

## Location Tracking

```kotlin
class LocationTracker(
    private val context: Context
) {
    private val fusedClient = LocationServices.getFusedLocationProviderClient(context)

    @SuppressLint("MissingPermission")
    fun getLocationUpdates(interval: Long = 5000): Flow<LatLng> = callbackFlow {
        val request = LocationRequest.Builder(
            Priority.PRIORITY_HIGH_ACCURACY,
            interval
        ).build()

        val callback = object : LocationCallback() {
            override fun onLocationResult(result: LocationResult) {
                result.lastLocation?.let {
                    trySend(LatLng(it.latitude, it.longitude))
                }
            }
        }

        fusedClient.requestLocationUpdates(request, callback, Looper.getMainLooper())

        awaitClose { fusedClient.removeLocationUpdates(callback) }
    }
}
```

---

## Place Picker

```kotlin
@Composable
fun PlacePicker(
    onPlaceSelected: (LatLng) -> Unit
) {
    var selectedLocation by remember { mutableStateOf<LatLng?>(null) }
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(
            LatLng(16.8661, 96.1951), 12f
        )
    }

    Box(modifier = Modifier.fillMaxSize()) {
        GoogleMap(
            modifier = Modifier.fillMaxSize(),
            cameraPositionState = cameraPositionState,
            onMapClick = { latLng ->
                selectedLocation = latLng
            }
        ) {
            selectedLocation?.let {
                Marker(state = MarkerState(position = it))
            }
        }

        selectedLocation?.let {
            Button(
                onClick = { onPlaceSelected(it) },
                modifier = Modifier
                    .align(Alignment.BottomCenter)
                    .padding(16.dp)
            ) {
                Text("ဤနေရာကို ရွေးပါ")
            }
        }
    }
}
```

---

## Practice

1. Nearby Places App ဖန်တီးပါ:
   - Current location ပြသခြင်း
   - Markers ထည့်ခြင်း
   - Place search
   - Route drawing
   - Geocoding

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၂၈): Firebase Integration](28-firebase.md)
