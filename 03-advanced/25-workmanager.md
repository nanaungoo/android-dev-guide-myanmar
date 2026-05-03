# အခန်း (၂၅): WorkManager

## WorkManager ဆိုတာ

WorkManager သည် **background tasks** များကို **reliable** စွာ run ပေးပါသည်။ App ပိတ်ထားလည်း run ပါသည်။

### အသုံးဝင်သော နေရာများ
- ✅ Data sync
- ✅ Image upload
- ✅ Log sending
- ✅ Periodic cleanup
- ✅ Notification scheduling

---

## Setup

```kotlin
dependencies {
    implementation("androidx.work:work-runtime-ktx:2.9.0")
}
```

---

## Worker ဖန်တီးခြင်း

```kotlin
class SyncWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        return try {
            // အလုပ်လုပ်ခြင်း
            val data = apiService.fetchData()
            database.saveData(data)

            Result.success()
        } catch (e: Exception) {
            if (runAttemptCount < 3) {
                Result.retry()
            } else {
                Result.failure()
            }
        }
    }
}
```

---

## One-Time Work

```kotlin
val request = OneTimeWorkRequestBuilder<SyncWorker>()
    .setInitialDelay(10, TimeUnit.SECONDS)
    .setConstraints(
        Constraints.Builder()
            .setRequiredNetworkType(NetworkType.CONNECTED)
            .setRequiresBatteryNotLow(true)
            .build()
    )
    .build()

WorkManager.getInstance(context)
    .enqueue(request)
```

---

## Periodic Work

```kotlin
val request = PeriodicWorkRequestBuilder<SyncWorker>(
    repeatInterval = 1,
    repeatIntervalTimeUnit = TimeUnit.HOURS
).build()

WorkManager.getInstance(context)
    .enqueueUniquePeriodicWork(
        "sync_work",
        ExistingPeriodicWorkPolicy.KEEP,
        request
    )
```

---

## Constraints

```kotlin
val constraints = Constraints.Builder()
    .setRequiredNetworkType(NetworkType.CONNECTED)  // Internet
    .setRequiresBatteryNotLow(true)                  // Battery
    .setRequiresCharging(false)                       // Charging
    .setRequiresStorageNotLow(true)                   // Storage
    .setRequiresDeviceIdle(false)                     // Idle
    .build()
```

---

## Input/Output Data

```kotlin
// Input
val inputData = workDataOf(
    "userId" to 123,
    "action" to "sync"
)

val request = OneTimeWorkRequestBuilder<SyncWorker>()
    .setInputData(inputData)
    .build()

// Worker ထဲမှာ
override suspend fun doWork(): Result {
    val userId = inputData.getInt("userId", 0)
    val action = inputData.getString("action")

    // ...

    val outputData = workDataOf("result" to "success")
    return Result.success(outputData)
}
```

---

## Observe Work

```kotlin
WorkManager.getInstance(context)
    .getWorkInfoByIdLiveData(request.id)
    .observe(lifecycleOwner) { workInfo ->
        when (workInfo?.state) {
            WorkInfo.State.ENQUEUED -> Log.d("Work", "Enqueued")
            WorkInfo.State.RUNNING -> Log.d("Work", "Running")
            WorkInfo.State.SUCCEEDED -> Log.d("Work", "Success")
            WorkInfo.State.FAILED -> Log.d("Work", "Failed")
            WorkInfo.State.CANCELLED -> Log.d("Work", "Cancelled")
            else -> {}
        }
    }
```

### Compose တွင်
```kotlin
@Composable
fun WorkStatus(workId: UUID) {
    val workInfo by WorkManager.getInstance(context)
        .getWorkInfoByIdLiveData(workId)
        .observeAsState()

    when (workInfo?.state) {
        WorkInfo.State.RUNNING -> CircularProgressIndicator()
        WorkInfo.State.SUCCEEDED -> Text("✅ ပြီးပါပြီ")
        WorkInfo.State.FAILED -> Text("❌ မအောင်မြင်ပါ")
        else -> {}
    }
}
```

---

## Chaining Work

```kotlin
val download = OneTimeWorkRequestBuilder<DownloadWorker>().build()
val process = OneTimeWorkRequestBuilder<ProcessWorker>().build()
val upload = OneTimeWorkRequestBuilder<UploadWorker>().build()

WorkManager.getInstance(context)
    .beginWith(download)
    .then(process)
    .then(upload)
    .enqueue()
```

---

## Cancel Work

```kotlin
// By ID
WorkManager.getInstance(context).cancelWorkById(request.id)

// By Name
WorkManager.getInstance(context).cancelUniqueWork("sync_work")

// All
WorkManager.getInstance(context).cancelAllWork()
```

---

## Practice

1. Image Upload App ဖန်တီးပါ:
   - Photo select
   - Background upload with WorkManager
   - Progress notification
   - Retry on failure
   - Chain: compress → upload → notify

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၂၆): CameraX နှင့် Media3](26-camerax-media.md)
