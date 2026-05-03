# အခန်း (၂၄): Jetpack Compose

## Compose ဆိုတာ

Jetpack Compose သည် **modern declarative UI toolkit** ဖြစ်ပြီး XML အစား **Kotlin code** ဖြင့် UI ရေးပါသည်။

### အကျိုးကျေးဇူးများ
- ✅ **Less code** - XML ထက် နည်း
- ✅ **Interactive preview**
- ✅ **Kotlin power** - Full language features
- ✅ **Compose ecosystem** - Material 3, Navigation, Paging

---

## Composable Function

```kotlin
@Composable
fun Greeting(name: String) {
    Text(
        text = "မင်္ဂလာပါ, $name!",
        style = MaterialTheme.typography.headlineMedium
    )
}
```

### Rules
- `@Composable` annotation ထည့်ရ
- **PascalCase** သုံး (Greeting, UserCard)
- Side effect မလုပ်ရ (function ကို ထပ်ခေါ်နိုင်)

---

## State

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableIntStateOf(0) }

    Column {
        Text("Count: $count")
        Button(onClick = { count++ }) {
            Text("Increment")
        }
    }
}
```

### remember vs rememberSaveable
```kotlin
// remember - Configuration change မှာ ပျောက်
var text by remember { mutableStateOf("") }

// rememberSaveable - State ထိန်းထား
var text by rememberSaveable { mutableStateOf("") }
```

---

## Recomposition

State ပြောင်းသောအခါ Compose မှ **recompose** လုပ်ပါသည်။

```kotlin
@Composable
fun NameInput() {
    var name by remember { mutableStateOf("") }

    Column {
        // name ပြောင်းတိုင်း recompose
        Text("Hello, $name")

        OutlinedTextField(
            value = name,
            onValueChange = { name = it },
            label = { Text("Name") }
        )
    }
}
```

---

## Side Effects

### LaunchedEffect
```kotlin
@Composable
fun LoadData(userId: Int) {
    var user by remember { mutableStateOf<User?>(null) }

    LaunchedEffect(userId) {
        user = repository.getUserById(userId)
    }

    user?.let { Text(it.name) }
}
```

### DisposableEffect
```kotlin
@Composable
fun LifecycleObserver() {
    val lifecycleOwner = LocalLifecycleOwner.current

    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            // Handle lifecycle
        }
        lifecycleOwner.lifecycle.addObserver(observer)

        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)
        }
    }
}
```

### derivedStateOf
```kotlin
@Composable
fun FilteredList(items: List<String>, query: String) {
    val filteredItems by remember {
        derivedStateOf {
            if (query.isEmpty()) items
            else items.filter { it.contains(query, ignoreCase = true) }
        }
    }

    LazyColumn {
        items(filteredItems) { Text(it) }
    }
}
```

---

## CompositionLocal

```kotlin
// သတ်မှတ်ခြင်း
val LocalTheme = compositionLocalOf { "light" }

// Provider
CompositionLocalProvider(LocalTheme provides "dark") {
    Child()
}

// သုံးခြင်း
@Composable
fun Child() {
    val theme = LocalTheme.current
    Text("Theme: $theme")
}
```

---

## Custom Layout

```kotlin
@Composable
fun CustomColumn(
    modifier: Modifier = Modifier,
    content: @Composable () -> Unit
) {
    Layout(
        modifier = modifier,
        content = content
    ) { measurables, constraints ->
        val placeables = measurables.map { it.measure(constraints) }

        layout(constraints.maxWidth, placeables.sumOf { it.height }) {
            var y = 0
            placeables.forEach { placeable ->
                placeable.placeRelative(0, y)
                y += placeable.height
            }
        }
    }
}
```

---

## Animation

### animateXAsState
```kotlin
var expanded by remember { mutableStateOf(false) }
val size by animateDpAsState(
    targetValue = if (expanded) 200.dp else 100.dp,
    animationSpec = tween(durationMillis = 300)
)

Box(
    modifier = Modifier
        .size(size)
        .background(Color.Blue)
        .clickable { expanded = !expanded }
)
```

### AnimatedVisibility
```kotlin
var visible by remember { mutableStateOf(true) }

AnimatedVisibility(
    visible = visible,
    enter = fadeIn() + slideInVertically(),
    exit = fadeOut() + slideOutVertically()
) {
    Text("Animated content")
}
```

### AnimatedContent
```kotlin
AnimatedContent(
    targetState = count,
    transitionSpec = {
        (slideInVertically { height -> height } + fadeIn())
            .togetherWith(slideOutVertically { height -> -height } + fadeOut())
    }
) { targetCount ->
    Text("$targetCount")
}
```

---

## Theming

```kotlin
// Color.kt
val Purple = Color(0xFF6200EE)
val Teal = Color(0xFF03DAC5)

// Theme.kt
@Composable
fun MyAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colorScheme = if (darkTheme) darkColorScheme(
        primary = Purple,
        secondary = Teal
    ) else lightColorScheme(
        primary = Purple,
        secondary = Teal
    )

    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        content = content
    )
}
```

---

## Practice

1. Profile Screen ဖန်တီးပါ:
   - Animated expand/collapse
   - Custom theme
   - Side effects
   - State management

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၂၅): WorkManager](25-workmanager.md)
