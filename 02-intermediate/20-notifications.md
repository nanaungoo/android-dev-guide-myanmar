# အခန်း (၂၀): Notifications

## Notification ဆိုတာ

Notification သည် **background message** ပြသခြင်းဖြစ်ပါသည်။ User ကို သတင်းပို့ရန် သုံးပါသည်။

---

## Setup

### Dependencies
```kotlin
implementation("androidx.core:core-ktx:1.12.0")
```

### Permission (Android 13+)
```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

---

## Notification Channel (Android 8+)

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        createNotificationChannels()
    }

    private fun createNotificationChannels() {
        val channel = NotificationChannel(
            "default_channel",
            "Default",
            NotificationManager.IMPORTANCE_DEFAULT
        ).apply {
            description = "Default notification channel"
        }

        val manager = getSystemService(NotificationManager::class.java)
        manager.createNotificationChannel(channel)
    }
}
```

---

## Basic Notification

```kotlin
fun showNotification(context: Context, title: String, message: String) {
    val intent = Intent(context, MainActivity::class.java)
    val pendingIntent = PendingIntent.getActivity(
        context, 0, intent,
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
    )

    val notification = NotificationCompat.Builder(context, "default_channel")
        .setSmallIcon(R.drawable.ic_notification)
        .setContentTitle(title)
        .setContentText(message)
        .setPriority(NotificationCompat.PRIORITY_DEFAULT)
        .setContentIntent(pendingIntent)
        .setAutoCancel(true)
        .build()

    val manager = context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
    manager.notify(System.currentTimeMillis().toInt(), notification)
}
```

---

## Notification Types

### Big Text
```kotlin
val bigTextStyle = NotificationCompat.BigTextStyle()
    .bigText("Long text content here...")

NotificationCompat.Builder(context, "default_channel")
    .setSmallIcon(R.drawable.ic_notification)
    .setContentTitle("Title")
    .setStyle(bigTextStyle)
    .build()
```

### Big Picture
```kotlin
val bitmap = BitmapFactory.decodeResource(context.resources, R.drawable.image)

val bigPictureStyle = NotificationCompat.BigPictureStyle()
    .bigPicture(bitmap)

NotificationCompat.Builder(context, "default_channel")
    .setStyle(bigPictureStyle)
    .build()
```

### Inbox Style
```kotlin
val inboxStyle = NotificationCompat.InboxStyle()
    .addLine("Line 1")
    .addLine("Line 2")
    .setSummaryText("+2 more")
```

---

## Action Buttons

```kotlin
val actionIntent = Intent(context, MyReceiver::class.java)
val actionPendingIntent = PendingIntent.getBroadcast(
    context, 0, actionIntent,
    PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
)

val action = NotificationCompat.Action.Builder(
    R.drawable.ic_action,
    "Action",
    actionPendingIntent
).build()

NotificationCompat.Builder(context, "default_channel")
    .addAction(action)
    .build()
```

---

## Compose တွင် Notification

```kotlin
@Composable
fun NotificationScreen() {
    val context = LocalContext.current

    Column(modifier = Modifier.padding(16.dp)) {
        Button(onClick = {
            showNotification(context, "မင်္ဂလာပါ!", "ဒါက notification ပါ")
        }) {
            Text("Notification ပို့ပါ")
        }

        Button(onClick = {
            showNotification(context, "သတင်း", "နောက်ဆုံးရသတင်းများ")
        }) {
            Text("သတင်း notification")
        }
    }
}
```

---

## Progress Notification

```kotlin
fun showProgressNotification(context: Context) {
    val builder = NotificationCompat.Builder(context, "default_channel")
        .setSmallIcon(R.drawable.ic_notification)
        .setContentTitle("Download လုပ်နေပါသည်")
        .setProgress(100, 0, false)
        .setOngoing(true)

    val manager = context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
    manager.notify(1, builder.build())

    // Progress update
    Thread {
        for (i in 0..100 step 10) {
            builder.setProgress(100, i, false)
            manager.notify(1, builder.build())
            Thread.sleep(500)
        }
        builder.setContentText("ပြီးပါပြီ!")
            .setProgress(0, 0, false)
            .setOngoing(false)
        manager.notify(1, builder.build())
    }.start()
}
```

---

## Scheduled Notification (WorkManager)

```kotlin
class NotificationWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        showNotification(
            applicationContext,
            "Reminder",
            "သင့် reminder ပါ!"
        )
        return Result.success()
    }
}

// Schedule
val request = OneTimeWorkRequestBuilder<NotificationWorker>()
    .setInitialDelay(1, TimeUnit.HOURS)
    .build()

WorkManager.getInstance(context).enqueue(request)
```

---

## Practice

1. Reminder App ဖန်တီးပါ:
   - Reminder ထည့်ခြင်း
   - Time picker
   - Scheduled notification
   - Action buttons (Dismiss, Snooze)

---

## 🎉 အပိုင်း (၂) ပြီးဆုံးပါပြီ!

➡️ [အပိုင်း (၃): အဆင့်မြင့် Level သို့](../03-advanced/21-mvvm-architecture.md)
