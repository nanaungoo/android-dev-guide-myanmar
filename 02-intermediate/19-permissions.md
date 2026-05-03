# အခန်း (၁၉): Permission များ

## Permission ဆိုတာ

Android တွင် sensitive data နှင့် features များအတွက် **user permission** လိုအပ်ပါသည်။

### Permission အမျိုးအစားများ

| Type | ဖော်ပြချက် | ဥပမာ |
|---|---|---|
| **Normal** | Auto-granted | INTERNET, BLUETOOTH |
| **Dangerous** | User consent needed | CAMERA, LOCATION |
| **Signature** | Same signing key | INSTALL_PACKAGES |

---

## Runtime Permission (Compose)

### Dependencies
```kotlin
implementation("com.google.accompanist:accompanist-permissions:0.34.0")
```

### Single Permission
```kotlin
@OptIn(ExperimentalPermissionsApi::class)
@Composable
fun CameraPermission() {
    val permissionState = rememberPermissionState(
        permission = Manifest.permission.CAMERA
    )

    when {
        permissionState.status.isGranted -> {
            Text("✅ Camera permission ရရှိပြီး")
        }
        permissionState.status.shouldShowRationale -> {
            Column {
                Text("Camera အသုံးပြုရန် permission လိုအပ်ပါသည်")
                Button(onClick = { permissionState.launchPermissionRequest() }) {
                    Text("Permission တောင်းပါ")
                }
            }
        }
        else -> {
            Button(onClick = { permissionState.launchPermissionRequest() }) {
                Text("Camera Permission တောင်းပါ")
            }
        }
    }
}
```

### Multiple Permissions
```kotlin
@OptIn(ExperimentalPermissionsApi::class)
@Composable
fun MultiplePermissions() {
    val permissionsState = rememberMultiplePermissionsState(
        permissions = listOf(
            Manifest.permission.CAMERA,
            Manifest.permission.ACCESS_FINE_LOCATION,
            Manifest.permission.READ_EXTERNAL_STORAGE
        )
    )

    when {
        permissionsState.allPermissionsGranted -> {
            Text("✅ Permission အားလုံး ရရှိပြီး")
        }
        permissionsState.shouldShowRationale -> {
            Column {
                Text("App အသုံးပြုရန် permission များ လိုအပ်ပါသည်")
                Button(onClick = { permissionsState.launchMultiplePermissionRequest() }) {
                    Text("Permission တောင်းပါ")
                }
            }
        }
        else -> {
            Button(onClick = { permissionsState.launchMultiplePermissionRequest() }) {
                Text("Permission တောင်းပါ")
            }
        }
    }
}
```

---

## အသုံးများသော Permissions

| Permission | ဖော်ပြချက် |
|---|---|
| `CAMERA` | Camera အသုံးပြုခြင်း |
| `ACCESS_FINE_LOCATION` | GPS location |
| `ACCESS_COARSE_LOCATION` | Approximate location |
| `READ_EXTERNAL_STORAGE` | Storage ဖတ်ခြင်း |
| `WRITE_EXTERNAL_STORAGE` | Storage ရေးခြင်း |
| `READ_MEDIA_IMAGES` | Photos (Android 13+) |
| `RECORD_AUDIO` | Microphone |
| `READ_CONTACTS` | Contacts |
| `READ_CALENDAR` | Calendar |
| `POST_NOTIFICATIONS` | Notifications (Android 13+) |

---

## AndroidManifest.xml

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

---

## Location Permission

```kotlin
@OptIn(ExperimentalPermissionsApi::class)
@Composable
fun LocationScreen() {
    val locationPermission = rememberPermissionState(
        Manifest.permission.ACCESS_FINE_LOCATION
    )

    if (locationPermission.status.isGranted) {
        // Location ရရှိပြီး
        LocationContent()
    } else {
        Column(
            modifier = Modifier.fillMaxSize(),
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center
        ) {
            Icon(Icons.Default.LocationOn, null, modifier = Modifier.size(64.dp))
            Text("Location permission လိုအပ်ပါသည်")
            Button(onClick = { locationPermission.launchPermissionRequest() }) {
                Text("Permission တောင်းပါ")
            }
        }
    }
}
```

---

## Notification Permission (Android 13+)

```kotlin
@OptIn(ExperimentalPermissionsApi::class)
@Composable
fun NotificationPermission() {
    val notificationPermission = rememberPermissionState(
        Manifest.permission.POST_NOTIFICATIONS
    )

    LaunchedEffect(Unit) {
        if (!notificationPermission.status.isGranted) {
            notificationPermission.launchPermissionRequest()
        }
    }
}
```

---

## Permission Helper

```kotlin
@Composable
fun PermissionHandler(
    permission: String,
    rationale: String,
    content: @Composable () -> Unit
) {
    val permissionState = rememberPermissionState(permission)

    when {
        permissionState.status.isGranted -> content()
        permissionState.status.shouldShowRationale -> {
            Column {
                Text(rationale)
                Button(onClick = { permissionState.launchPermissionRequest() }) {
                    Text("Permission တောင်းပါ")
                }
            }
        }
        else -> {
            Button(onClick = { permissionState.launchPermissionRequest() }) {
                Text("Permission တောင်းပါ")
            }
        }
    }
}

// သုံးခြင်း
PermissionHandler(
    permission = Manifest.permission.CAMERA,
    rationale = "Camera အသုံးပြုရန် permission လိုအပ်ပါသည်"
) {
    CameraPreview()
}
```

---

## Practice

1. Camera App ဖန်တီးပါ:
   - Camera permission request
   - Photo capture
   - Gallery access permission
   - Location permission (optional)

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၂၀): Notifications](20-notifications.md)
