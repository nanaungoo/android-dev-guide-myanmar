# အခန်း (၁၅): ViewModel နှင့် LiveData

## ViewModel ဆိုတာ

ViewModel သည် **UI-related data** ကို **lifecycle-aware** စွာ သိမ်းဆည်းပါသည်။ Configuration change (rotation) တွင် data မပျောက်ပါ။

---

## ViewModel ဖန်တီးခြင်း

```kotlin
class CounterViewModel : ViewModel() {
    var count by mutableIntStateOf(0)
        private set

    fun increment() {
        count++
    }

    fun decrement() {
        count--
    }

    fun reset() {
        count = 0
    }
}
```

### Compose တွင် သုံးခြင်း
```kotlin
@Composable
fun CounterScreen() {
    val viewModel: CounterViewModel = viewModel()

    Column(
        modifier = Modifier.fillMaxSize(),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text(
            text = "${viewModel.count}",
            style = MaterialTheme.typography.displayLarge
        )

        Row {
            Button(onClick = { viewModel.decrement() }) {
                Text("-")
            }
            Spacer(modifier = Modifier.width(16.dp))
            Button(onClick = { viewModel.increment() }) {
                Text("+")
            }
        }
    }
}
```

---

## StateFlow (LiveData အစား)

```kotlin
class UserViewModel(private val repository: UserRepository) : ViewModel() {

    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    init {
        loadUsers()
    }

    private fun loadUsers() {
        viewModelScope.launch {
            repository.allUsers.collect { users ->
                _uiState.value = UiState.Success(users)
            }
        }
    }

    fun deleteUser(user: User) {
        viewModelScope.launch {
            repository.delete(user)
        }
    }
}

sealed class UiState {
    object Loading : UiState()
    data class Success(val users: List<User>) : UiState()
    data class Error(val message: String) : UiState()
}
```

### Compose တွင် StateFlow သုံးခြင်း
```kotlin
@Composable
fun UserScreen(viewModel: UserViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    when (val state = uiState) {
        is UiState.Loading -> CircularProgressIndicator()
        is UiState.Success -> UserList(state.users)
        is UiState.Error -> Text("Error: ${state.message}")
    }
}
```

---

## LiveData (Legacy)

```kotlin
class UserViewModel : ViewModel() {
    private val _users = MutableLiveData<List<User>>()
    val users: LiveData<List<User>> = _users

    private val _error = MutableLiveData<String>()
    val error: LiveData<String> = _error

    fun loadUsers() {
        viewModelScope.launch {
            try {
                val result = repository.getUsers()
                _users.value = result
            } catch (e: Exception) {
                _error.value = e.message
            }
        }
    }
}
```

### Compose တွင် LiveData သုံးခြင်း
```kotlin
@Composable
fun UserScreen(viewModel: UserViewModel) {
    val users by viewModel.users.observeAsState(emptyList())
    val error by viewModel.error.observeAsState("")

    if (error.isNotEmpty()) {
        Text("Error: $error")
    } else {
        LazyColumn {
            items(users) { user ->
                UserItem(user)
            }
        }
    }
}
```

---

## ViewModel with SavedState

```kotlin
class DetailViewModel(private val savedStateHandle: SavedStateHandle) : ViewModel() {
    val userId: Int = savedStateHandle.get<Int>("userId") ?: 0

    private val _user = MutableStateFlow<User?>(null)
    val user: StateFlow<User?> = _user.asStateFlow()

    init {
        loadUser()
    }

    private fun loadUser() {
        viewModelScope.launch {
            _user.value = repository.getUserById(userId)
        }
    }
}
```

---

## Shared ViewModel

Activity-level scope ဖြင့် data share ခြင်း:
```kotlin
// Shared ViewModel
class SharedViewModel : ViewModel() {
    val selectedUser = MutableStateFlow<User?>(null)
}

// Screen A
@Composable
fun ScreenA(sharedViewModel: SharedViewModel = viewModel()) {
    Button(onClick = {
        sharedViewModel.selectedUser.value = user
    }) {
        Text("Select User")
    }
}

// Screen B
@Composable
fun ScreenB(sharedViewModel: SharedViewModel = viewModel()) {
    val user by sharedViewModel.selectedUser.collectAsStateWithLifecycle()
    user?.let { Text("Selected: ${it.name}") }
}
```

---

## ViewModel Factory

```kotlin
class UserViewModelFactory(private val repository: UserRepository) : ViewModelProvider.Factory {
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        if (modelClass.isAssignableFrom(UserViewModel::class.java)) {
            @Suppress("UNCHECKED_CAST")
            return UserViewModel(repository) as T
        }
        throw IllegalArgumentException("Unknown ViewModel class")
    }
}

// Hilt သုံးပါက Factory မလို
@HiltViewModel
class UserViewModel @Inject constructor(
    private val repository: UserRepository
) : ViewModel()
```

---

## Practice

1. Weather App ဖန်တီးပါ:
   - City search
   - ViewModel ဖြင့် data management
   - Loading/Error/Success states
   - StateFlow သုံးခြင်း

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၁၆): Retrofit - API ခေါ်ခြင်း](16-retrofit-api.md)
