# အခန်း (၃၂): Material Design 3

## Material Design ဆိုတာ

Material Design သည် Google ၏ **design system** ဖြစ်ပြီး **consistent UI** ဖန်တီးရန် ကူညီပါသည်။

---

## Material 3 (Material You)

### Dynamic Color
```kotlin
@Composable
fun MyAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context)
            else dynamicLightColorScheme(context)
        }
        darkTheme -> darkColorScheme()
        else -> lightColorScheme()
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        content = content
    )
}
```

---

## Color System

### Primary, Secondary, Tertiary
```kotlin
MaterialTheme.colorScheme.primary           // Main color
MaterialTheme.colorScheme.onPrimary         // Text on primary
MaterialTheme.colorScheme.primaryContainer  // Lighter primary
MaterialTheme.colorScheme.secondary         // Supporting color
MaterialTheme.colorScheme.tertiary          // Accent color
MaterialTheme.colorScheme.surface           // Background
MaterialTheme.colorScheme.error             // Error color
```

### Custom Colors
```kotlin
// Color.kt
val Purple80 = Color(0xFFD0BCFF)
val PurpleGrey80 = Color(0xFFCCC2DC)
val Pink80 = Color(0xFFEFB8C8)

val Purple40 = Color(0xFF6650A4)
val PurpleGrey40 = Color(0xFF625B71)
val Pink40 = Color(0xFF7D5260)
```

---

## Typography

```kotlin
// Type.kt
val Typography = Typography(
    displayLarge = TextStyle(
        fontSize = 57.sp,
        lineHeight = 64.sp,
        fontWeight = FontWeight.Normal
    ),
    headlineLarge = TextStyle(
        fontSize = 32.sp,
        lineHeight = 40.sp,
        fontWeight = FontWeight.Bold
    ),
    titleLarge = TextStyle(
        fontSize = 22.sp,
        lineHeight = 28.sp,
        fontWeight = FontWeight.Medium
    ),
    bodyLarge = TextStyle(
        fontSize = 16.sp,
        lineHeight = 24.sp,
        fontWeight = FontWeight.Normal
    ),
    labelSmall = TextStyle(
        fontSize = 11.sp,
        lineHeight = 16.sp,
        fontWeight = FontWeight.Medium
    )
)

// သုံးခြင်း
Text("Title", style = MaterialTheme.typography.headlineLarge)
Text("Body", style = MaterialTheme.typography.bodyLarge)
Text("Caption", style = MaterialTheme.typography.labelSmall)
```

---

## Components

### TopAppBar
```kotlin
TopAppBar(
    title = { Text("My App") },
    navigationIcon = {
        IconButton(onClick = { }) {
            Icon(Icons.Default.Menu, "Menu")
        }
    },
    actions = {
        IconButton(onClick = { }) {
            Icon(Icons.Default.Search, "Search")
        }
    },
    colors = TopAppBarDefaults.topAppBarColors(
        containerColor = MaterialTheme.colorScheme.primary,
        titleContentColor = MaterialTheme.colorScheme.onPrimary
    )
)
```

### BottomAppBar
```kotlin
NavigationBar {
    NavigationBarItem(
        icon = { Icon(Icons.Default.Home, null) },
        label = { Text("Home") },
        selected = currentRoute == "home",
        onClick = { navController.navigate("home") }
    )
    NavigationBarItem(
        icon = { Icon(Icons.Default.Search, null) },
        label = { Text("Search") },
        selected = currentRoute == "search",
        onClick = { navController.navigate("search") }
    )
}
```

### FloatingActionButton
```kotlin
FloatingActionButton(
    onClick = { /* ... */ },
    containerColor = MaterialTheme.colorScheme.primary
) {
    Icon(Icons.Default.Add, "Add")
}
```

### Cards
```kotlin
// Elevated Card
ElevatedCard(
    modifier = Modifier.fillMaxWidth(),
    elevation = CardDefaults.cardElevation(4.dp)
) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text("Title", style = MaterialTheme.typography.titleLarge)
        Text("Content")
    }
}

// Outlined Card
OutlinedCard(modifier = Modifier.fillMaxWidth()) {
    // Content
}
```

### Chips
```kotlin
// Filter Chip
FilterChip(
    selected = selected,
    onClick = { selected = !selected },
    label = { Text("Filter") },
    leadingIcon = if (selected) {
        { Icon(Icons.Default.Done, null) }
    } else null
)

// Assist Chip
AssistChip(
    onClick = { },
    label = { Text("Assist") },
    leadingIcon = { Icon(Icons.Default.Info, null) }
)
```

---

## Dark Theme

```kotlin
@Composable
fun isDarkTheme(): Boolean {
    return isSystemInDarkTheme() || LocalTheme.current == "dark"
}

// Manual toggle
var isDark by remember { mutableStateOf(false) }
Switch(checked = isDark, onCheckedChange = { isDark = it })
```

---

## Design Tokens

```kotlin
// Spacing
object Spacing {
    val xs = 4.dp
    val sm = 8.dp
    val md = 16.dp
    val lg = 24.dp
    val xl = 32.dp
}

// Elevation
object Elevation {
    val none = 0.dp
    val low = 2.dp
    val medium = 4.dp
    val high = 8.dp
}

// သုံးခြင်း
Modifier.padding(Spacing.md)
Card(elevation = CardDefaults.cardElevation(Elevation.medium))
```

---

## Responsive Design

```kotlin
@Composable
fun AdaptiveLayout() {
    val windowSize = rememberWindowSize()

    when (windowSize.widthSizeClass) {
        WindowWidthSizeClass.Compact -> {
            // Phone layout
            SinglePaneLayout()
        }
        WindowWidthSizeClass.Medium -> {
            // Tablet layout
            TwoPaneLayout()
        }
        WindowWidthSizeClass.Expanded -> {
            // Desktop layout
            ThreePaneLayout()
        }
    }
}
```

---

## Practice

1. Profile Screen ဖန်တီးပါ:
   - Material 3 components
   - Dynamic color
   - Dark theme support
   - Responsive layout
   - Custom typography

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၃၃): App Security](33-security.md)
