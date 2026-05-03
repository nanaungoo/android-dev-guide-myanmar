# အခန်း (၁၃): Navigation Component

## Navigation Component ဆိုတာ

Navigation Component သည် **in-app navigation** ကို စီမံသော Jetpack library ဖြစ်ပါသည်။

### အကျိုးကျေးဇူးများ
- ✅ Type-safe arguments
- ✅ Deep link support
- ✅ Animation support
- ✅ Back stack management
- ✅ Testing friendly

---

## Compose Navigation

### Dependencies
```kotlin
implementation("androidx.navigation:navigation-compose:2.7.6")
```

### NavHost Setup
```kotlin
@Composable
fun AppNavigation() {
    val navController = rememberNavController()

    NavHost(
        navController = navController,
        startDestination = "home"
    ) {
        composable("home") {
            HomeScreen(
                onNavigateToDetail = { id ->
                    navController.navigate("detail/$id")
                }
            )
        }

        composable(
            route = "detail/{id}",
            arguments = listOf(navArgument("id") { type = NavType.IntType })
        ) { backStackEntry ->
            val id = backStackEntry.arguments?.getInt("id") ?: 0
            DetailScreen(
                id = id,
                onBack = { navController.popBackStack() }
            )
        }
    }
}
```

### Screen များ
```kotlin
@Composable
fun HomeScreen(onNavigateToDetail: (Int) -> Unit) {
    LazyColumn {
        items(10) { id ->
            Button(onClick = { onNavigateToDetail(id) }) {
                Text("Item $id")
            }
        }
    }
}

@Composable
fun DetailScreen(id: Int, onBack: () -> Unit) {
    Column {
        IconButton(onClick = onBack) {
            Icon(Icons.Default.ArrowBack, "Back")
        }
        Text("Detail for item $id")
    }
}
```

---

## Navigation Types

### Simple Navigation
```kotlin
navController.navigate("profile")
```

### With Arguments
```kotlin
navController.navigate("detail/42")
```

### With Optional Arguments
```kotlin
navController.navigate("search?query=kotlin")
```

### Pop Up To (Clear back stack)
```kotlin
navController.navigate("home") {
    popUpTo("home") { inclusive = true }
}
```

### Single Top
```kotlin
navController.navigate("home") {
    launchSingleTop = true
}
```

---

## Bottom Navigation

```kotlin
@Composable
fun MainScreen() {
    val navController = rememberNavController()

    val items = listOf(
        BottomNavItem("home", "Home", Icons.Default.Home),
        BottomNavItem("search", "Search", Icons.Default.Search),
        BottomNavItem("profile", "Profile", Icons.Default.Person),
    )

    Scaffold(
        bottomBar = {
            NavigationBar {
                val currentRoute = currentRoute(navController)
                items.forEach { item ->
                    NavigationBarItem(
                        icon = { Icon(item.icon, null) },
                        label = { Text(item.label) },
                        selected = currentRoute == item.route,
                        onClick = {
                            navController.navigate(item.route) {
                                popUpTo(navController.graph.startDestinationId) {
                                    saveState = true
                                }
                                launchSingleTop = true
                                restoreState = true
                            }
                        }
                    )
                }
            }
        }
    ) { padding ->
        NavHost(
            navController = navController,
            startDestination = "home",
            modifier = Modifier.padding(padding)
        ) {
            composable("home") { HomeScreen() }
            composable("search") { SearchScreen() }
            composable("profile") { ProfileScreen() }
        }
    }
}

data class BottomNavItem(
    val route: String,
    val label: String,
    val icon: ImageVector
)
```

---

## Deep Link

```kotlin
composable(
    route = "detail/{id}",
    deepLinks = listOf(
        navDeepLink { uriPattern = "myapp://detail/{id}" }
    )
) { backStackEntry ->
    val id = backStackEntry.arguments?.getInt("id") ?: 0
    DetailScreen(id = id)
}
```

### Manifest
```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="myapp" android:host="detail" />
</intent-filter>
```

---

## Animation

```kotlin
composable(
    route = "detail/{id}",
    enterTransition = {
        slideIntoContainer(AnimatedContentTransitionScope.SlideDirection.Left)
    },
    exitTransition = {
        slideOutOfContainer(AnimatedContentTransitionScope.SlideDirection.Left)
    },
    popEnterTransition = {
        slideIntoContainer(AnimatedContentTransitionScope.SlideDirection.Right)
    },
    popExitTransition = {
        slideOutOfContainer(AnimatedContentTransitionScope.SlideDirection.Right)
    }
) {
    // Screen content
}
```

---

## Practice

1. Multi-screen App ဖန်တီးပါ:
   - Splash → Login → Home → Detail
   - Bottom navigation (Home, Search, Favorites, Profile)
   - Deep link support
   - Screen transitions

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၁၄): Room Database](14-room-database.md)
