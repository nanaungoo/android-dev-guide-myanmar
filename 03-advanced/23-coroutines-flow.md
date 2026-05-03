# အခန်း (၂၃): Coroutines နှင့် Flow

## Coroutines ဆိုတာ

Coroutines သည် **asynchronous programming** အတွက် Kotlin ၏ solution ဖြစ်ပါသည်။ Thread ထက် **ပေါ့ပါး** ပါသည်။

### Thread vs Coroutine
| Feature | Thread | Coroutine |
|---|---|---|
| Memory | Heavy (~1MB) | Light (~几KB) |
| Switching | Expensive | Cheap |
| Cancellation | Manual | Built-in |
| Lifecycle | OS manages | Structured concurrency |

---

## suspend Function

```kotlin
suspend fun fetchUser(): User {
    delay(1000)  // Non-blocking wait
    return User(1, "Mg Mg", "mg@example.com")
}
```

### Rules
- `suspend` function ကို **suspend function သို့မဟုတ် coroutine scope** ထဲမှာပဲ ခေါ်ရ
- `delay()` သည် thread block မလုပ်ပါ

---

## Coroutine Builders

### launch (Fire and forget)
```kotlin
viewModelScope.launch {
    val user = fetchUser()
    _user.value = user
}
```

### async (Result ပြန်)
```kotlin
viewModelScope.launch {
    val userDeferred = async { fetchUser() }
    val postsDeferred = async { fetchPosts() }

    val user = userDeferred.await()
    val posts = postsDeferred.await()
}
```

### runBlocking (Thread block)
```kotlin
// Testing အတွက်ပဲ သုံး
runBlocking {
    val user = fetchUser()
}
```

---

## Dispatchers

| Dispatcher | ဖော်ပြချက် |
|---|---|
| `Main` | UI thread |
| `IO` | Network, Disk I/O |
| `Default` | CPU-intensive |
| `Unconfined` | No dispatcher |

```kotlin
viewModelScope.launch(Dispatchers.IO) {
    val data = apiService.getData()

    withContext(Dispatchers.Main) {
        _data.value = data
    }
}
```

---

## Exception Handling

### try-catch
```kotlin
viewModelScope.launch {
    try {
        val users = apiService.getUsers()
        _uiState.value = UiState.Success(users)
    } catch (e: Exception) {
        _uiState.value = UiState.Error(e.message ?: "Error")
    }
}
```

### CoroutineExceptionHandler
```kotlin
val handler = CoroutineExceptionHandler { _, exception ->
    _error.value = exception.message
}

viewModelScope.launch(handler) {
    val users = apiService.getUsers()
}
```

---

## Flow

Flow သည် **cold stream** ဖြစ်ပြီး **multiple values** emit လုပ်နိုင်ပါသည်။

### Flow ဖန်တီးခြင်း
```kotlin
fun getUsers(): Flow<List<User>> = flow {
    emit(emptyList())  // Loading
    val users = apiService.getUsers()
    emit(users)  // Success
}
```

### Flow သုံးခြင်း
```kotlin
viewModelScope.launch {
    getUsers()
        .catch { e -> _error.value = e.message }
        .collect { users ->
            _users.value = users
        }
}
```

---

## StateFlow နှင့် SharedFlow

### StateFlow
```kotlin
private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
val uiState: StateFlow<UiState> = _uiState.asStateFlow()

// Update
_uiState.value = UiState.Success(users)

// Collect
val uiState by viewModel.uiState.collectAsStateWithLifecycle()
```

### SharedFlow
```kotlin
private val _events = MutableSharedFlow<UiEvent>()
val events: SharedFlow<UiEvent> = _events.asSharedFlow()

// Emit
viewModelScope.launch {
    _events.emit(UiEvent.ShowSnackbar("Success!"))
}

// Collect
LaunchedEffect(Unit) {
    viewModel.events.collect { event ->
        when (event) {
            is UiEvent.ShowSnackbar -> snackbarHostState.showSnackbar(event.message)
        }
    }
}
```

---

## Flow Operators

```kotlin
// map
usersFlow.map { users -> users.filter { it.isActive } }

// filter
usersFlow.filter { it.isNotEmpty() }

// combine
combine(usersFlow, postsFlow) { users, posts ->
    // Combine results
}

// debounce (Search)
queryFlow
    .debounce(300)
    .distinctUntilChanged()
    .flatMapLatest { query -> searchUsers(query) }

// retry
flow { /* API call */ }
    .retry(3) { cause -> cause is IOException }
    .catch { emit(defaultValue) }
```

---

## Compose တွင် Flow သုံးခြင်း

```kotlin
@Composable
fun UserScreen(viewModel: UserViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    val users by viewModel.users.collectAsStateWithLifecycle()

    // LaunchedEffect ဖြင့် event collect
    LaunchedEffect(Unit) {
        viewModel.events.collect { event ->
            when (event) {
                is UiEvent.NavigateTo -> navController.navigate(event.route)
                is UiEvent.ShowSnackbar -> snackbarHostState.showSnackbar(event.message)
            }
        }
    }
}
```

---

## Practice

1. Search App ဖန်တီးပါ:
   - Debounce search (300ms)
   - StateFlow for UI state
   - Error handling with retry
   - Loading states

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၂၄): Jetpack Compose](24-jetpack-compose.md)
