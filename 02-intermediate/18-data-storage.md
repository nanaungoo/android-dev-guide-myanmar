# အခန်း (၁၈): SharedPreferences နှင့် DataStore

## SharedPreferences (Legacy)

**key-value pair** ဖြင့် simple data သိမ်းဆည်းခြင်း။

```kotlin
// ရယူခြင်း
val sharedPref = context.getSharedPreferences("my_prefs", Context.MODE_PRIVATE)

// သိမ်းခြင်း
with(sharedPref.edit()) {
    putString("username", "Mg Mg")
    putInt("age", 25)
    putBoolean("is_logged_in", true)
    apply()
}

// ဖတ်ခြင်း
val username = sharedPref.getString("username", "") ?: ""
val age = sharedPref.getInt("age", 0)
val isLoggedIn = sharedPref.getBoolean("is_logged_in", false)
```

---

## DataStore (Recommended)

SharedPreferences ထက် **ပိုကောင်းသော** alternative:

### အကျိုးကျေးဇူးများ
- ✅ **Coroutine support**
- ✅ **Type-safe**
- ✅ **Error handling**
- ✅ **Migration from SharedPreferences**

### Dependencies
```kotlin
implementation("androidx.datastore:datastore-preferences:1.0.0")
```

---

## DataStore Setup

```kotlin
// Extension property
val Context.dataStore by preferencesDataStore(name = "settings")

// Keys
object PreferencesKeys {
    val USERNAME = stringPreferencesKey("username")
    val AGE = intPreferencesKey("age")
    val IS_LOGGED_IN = booleanPreferencesKey("is_logged_in")
    val THEME = stringPreferencesKey("theme")
}
```

---

## သိမ်းဆည်းခြင်း

```kotlin
class SettingsRepository(private val context: Context) {

    // သိမ်းခြင်း
    suspend fun saveUsername(username: String) {
        context.dataStore.edit { prefs ->
            prefs[PreferencesKeys.USERNAME] = username
        }
    }

    suspend fun saveAge(age: Int) {
        context.dataStore.edit { prefs ->
            prefs[PreferencesKeys.AGE] = age
        }
    }

    suspend fun setLoggedIn(isLoggedIn: Boolean) {
        context.dataStore.edit { prefs ->
            prefs[PreferencesKeys.IS_LOGGED_IN] = isLoggedIn
        }
    }

    // ဖတ်ခြင်း
    val username: Flow<String> = context.dataStore.data
        .map { prefs -> prefs[PreferencesKeys.USERNAME] ?: "" }

    val age: Flow<Int> = context.dataStore.data
        .map { prefs -> prefs[PreferencesKeys.AGE] ?: 0 }

    val isLoggedIn: Flow<Boolean> = context.dataStore.data
        .map { prefs -> prefs[PreferencesKeys.IS_LOGGED_IN] ?: false }

    val theme: Flow<String> = context.dataStore.data
        .map { prefs -> prefs[PreferencesKeys.THEME] ?: "system" }
}
```

---

## ViewModel

```kotlin
@HiltViewModel
class SettingsViewModel @Inject constructor(
    private val repository: SettingsRepository
) : ViewModel() {

    val username = repository.username
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), "")

    val theme = repository.theme
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), "system")

    fun saveUsername(name: String) {
        viewModelScope.launch {
            repository.saveUsername(name)
        }
    }

    fun saveTheme(theme: String) {
        viewModelScope.launch {
            repository.saveTheme(theme)
        }
    }
}
```

---

## Compose UI

```kotlin
@Composable
fun SettingsScreen(viewModel: SettingsViewModel = hiltViewModel()) {
    val username by viewModel.username.collectAsStateWithLifecycle()
    val theme by viewModel.theme.collectAsStateWithLifecycle()
    var nameInput by remember { mutableStateOf("") }

    Column(modifier = Modifier.padding(16.dp)) {
        Text("Settings", style = MaterialTheme.typography.headlineMedium)

        Spacer(modifier = Modifier.height(16.dp))

        OutlinedTextField(
            value = nameInput,
            onValueChange = { nameInput = it },
            label = { Text("အမည်") },
            modifier = Modifier.fillMaxWidth()
        )

        Button(onClick = {
            viewModel.saveUsername(nameInput)
            nameInput = ""
        }) {
            Text("သိမ်းပါ")
        }

        Text("လက်ရှိအမည်: $username")

        Spacer(modifier = Modifier.height(16.dp))

        Text("Theme: $theme")
        Row {
            FilterChip(
                selected = theme == "light",
                onClick = { viewModel.saveTheme("light") },
                label = { Text("Light") }
            )
            Spacer(modifier = Modifier.width(8.dp))
            FilterChip(
                selected = theme == "dark",
                onClick = { viewModel.saveTheme("dark") },
                label = { Text("Dark") }
            )
        }
    }
}
```

---

## Proto DataStore (Advanced)

```kotlin
// Type-safe, compile-time safe
// Protobuf အသုံးပြု
implementation("androidx.datastore:datastore:1.0.0")
```

---

## SharedPreferences → DataStore Migration

```kotlin
val Context.dataStore by preferencesDataStore(
    name = "settings",
    produceMigrations = { context ->
        listOf(SharedPreferencesMigration(context, "my_prefs"))
    }
)
```

---

## Practice

1. Settings Screen ဖန်တီးပါ:
   - Username, email save/load
   - Theme toggle (light/dark/system)
   - Language preference
   - Notification toggle
   - DataStore ဖြင့် သိမ်းဆည်းခြင်း

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၁၉): Permission များ](19-permissions.md)
