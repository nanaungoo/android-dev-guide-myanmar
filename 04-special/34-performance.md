# အခန်း (၃၄): Performance Optimization

## Performance ဆိုတာ

App performance သည် **user experience** အတွက် အရေးကြီးပါသည်။ Slow app = bad reviews.

---

## Compose Performance

### Recomposition လျှော့ခြင်း
```kotlin
// ❌ မလုပ်ပါနှင့်
@Composable
fun BadExample() {
    val list = (1..1000).toList()  // Recomposition တိုင်း ဖန်တီး
    LazyColumn {
        items(list) { Text("$it") }
    }
}

// ✅ လုပ်ပါ
@Composable
fun GoodExample() {
    val list = remember { (1..1000).toList() }  // တစ်ကြိမ်ပဲ ဖန်တီး
    LazyColumn {
        items(list) { Text("$it") }
    }
}
```

### Stable Types
```kotlin
// ✅ Stable class
data class User(
    val name: String,  // Stable
    val age: Int       // Stable
)

// ❌ Unstable
data class User(
    val name: String,
    val tags: List<String>  // MutableList ဖြစ်နိုင်
)

// ✅ Fix
data class User(
    val name: String,
    val tags: List<String>  // Immutable list
)
```

### derivedStateOf
```kotlin
// ❌
val filtered = items.filter { it.contains(query) }  // Recomposition တိုင်း

// ✅
val filtered by remember {
    derivedStateOf { items.filter { it.contains(query) } }
}
```

---

## Memory Optimization

### Image Loading
```kotlin
// ✅ Coil သုံးပါ
AsyncImage(
    model = ImageRequest.Builder(context)
        .data(url)
        .crossfade(true)
        .size(Size.ORIGINAL)
        .build(),
    contentDescription = null
)

// ✅ Bitmap recycling
val bitmap = remember(uri) {
    BitmapFactory.decodeStream(context.contentResolver.openInputStream(uri))
}
```

### Leak Prevention
```kotlin
// ❌ Context leak
class MyManager(private val context: Context)

// ✅ Application context
class MyManager(private val context: Context) {
    private val appContext = context.applicationContext
}

// ✅ DisposableEffect
@Composable
fun MediaPlayer() {
    val player = remember { MediaPlayer() }

    DisposableEffect(Unit) {
        onDispose { player.release() }
    }
}
```

---

## Startup Optimization

### App Startup Library
```kotlin
implementation("androidx.startup:startup-runtime:1.1.1")

class MyInitializer : Initializer<MySDK> {
    override fun create(context: Context): MySDK {
        return MySDK.init(context)
    }

    override fun dependencies(): List<Class<out Initializer<*>>> {
        return emptyList()
    }
}
```

### Lazy Initialization
```kotlin
// ✅ Lazy
val heavyObject by lazy { createHeavyObject() }

// ✅ Background init
viewModelScope.launch(Dispatchers.IO) {
    heavyObject = createHeavyObject()
}
```

---

## Network Optimization

### Caching
```kotlin
val cache = Cache(context.cacheDir, 10 * 1024 * 1024) // 10MB

val client = OkHttpClient.Builder()
    .cache(cache)
    .addInterceptor { chain ->
        var request = chain.request()
        if (!isNetworkAvailable()) {
            request = request.newBuilder()
                .cacheControl(CacheControl.FORCE_CACHE)
                .build()
        }
        chain.proceed(request)
    }
    .build()
```

### Pagination
```kotlin
// Paging 3 library
implementation("androidx.paging:paging-runtime-ktx:3.2.1")

val pager = Pager(PagingConfig(pageSize = 20)) {
    MyPagingSource(apiService)
}.flow.cachedIn(viewModelScope)
```

---

## Database Optimization

### Indexing
```kotlin
@Entity(
    tableName = "users",
    indices = [
        Index(value = ["email"], unique = True),
        Index(value = ["name"])
    ]
)
```

### Batch Operations
```kotlin
@Insert(onConflict = OnConflictStrategy.REPLACE)
suspend fun insertAll(users: List<User>)
```

### Query Optimization
```kotlin
// ✅ Specific columns
@Query("SELECT id, name FROM users")
fun getUserNames(): List<UserName>

// ✅ Paging
@Query("SELECT * FROM users LIMIT :limit OFFSET :offset")
fun getUsers(limit: Int, offset: Int): List<User>
```

---

## Animation Performance

```kotlin
// ✅ Hardware layer
Modifier.graphicsLayer {
    // GPU-accelerated
}

// ✅ Animatable (better performance)
val alpha = Animatable(0f)
LaunchedEffect(Unit) {
    alpha.animateTo(1f, tween(300))
}

// ❌ Don't animate expensive properties
// Modifier.background() in animation
```

---

## Profiling Tools

### Android Studio Profiler
```
View → Tool Windows → Profiler
```

### Compose Compiler Report
```kotlin
// build.gradle.kts
composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_reports")
    metricsDestination = layout.buildDirectory.dir("compose_metrics")
}
```

### Baseline Profiles
```kotlin
implementation("androidx.profileinstaller:profileinstaller:1.3.1")
```

---

## Performance Checklist

- [ ] Stable types for Compose
- [ ] `remember` for expensive computations
- [ ] Lazy lists with keys
- [ ] Image caching
- [ ] Memory leak prevention
- [ ] Network caching
- [ ] Database indexing
- [ ] Lazy initialization
- [ ] Profiling on real devices
- [ ] Baseline profiles

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၃၅): Multi-language Support](35-localization.md)
