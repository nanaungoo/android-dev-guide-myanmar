# အခန်း (၂၁): MVVM Architecture

## Architecture Pattern ဆိုတာ

ကောင်းမွန်သော **code organization** အတွက် architecture pattern သုံးပါသည်။

---

## MVVM (Model-View-ViewModel)

```
┌─────────────────────────────────────────┐
│                View                     │
│         (Compose UI / XML)              │
│    User interaction ကို ပြသ/လက်ခံ       │
└─────────────┬───────────────────────────┘
              │ observes
              ↓
┌─────────────────────────────────────────┐
│             ViewModel                   │
│      UI logic + state management        │
│     Configuration change survive        │
└─────────────┬───────────────────────────┘
              │ uses
              ↓
┌─────────────────────────────────────────┐
│              Model                      │
│   Repository → DataSource (API/DB)      │
│        Business Logic                   │
└─────────────────────────────────────────┘
```

### အကျိုးကျေးဇူးများ
- ✅ **Separation of Concerns** - Code ခွဲထားခြင်း
- ✅ **Testable** - စမ်းသပ်ရလွယ်
- ✅ **Maintainable** - ပြင်ဆင်ရလွယ်
- ✅ **Scalable** - ချဲ့ထွင်ရလွယ်

---

## Clean Architecture

```
┌──────────────────────────────────────────────┐
│           Presentation Layer                 │
│    UI (Compose) + ViewModel                  │
├──────────────────────────────────────────────┤
│           Domain Layer                       │
│    Use Cases + Repository Interface          │
├──────────────────────────────────────────────┤
│           Data Layer                         │
│    Repository Impl + API + Database          │
└──────────────────────────────────────────────┘
```

---

## Project Structure

```
com.example.app/
├── di/                         ← Dependency Injection
│   └── AppModule.kt
├── data/
│   ├── remote/
│   │   ├── ApiService.kt
│   │   └── dto/
│   │       └── UserDto.kt
│   ├── local/
│   │   ├── UserDao.kt
│   │   └── entity/
│   │       └── UserEntity.kt
│   └── repository/
│       └── UserRepositoryImpl.kt
├── domain/
│   ├── model/
│   │   └── User.kt
│   ├── repository/
│   │   └── UserRepository.kt
│   └── usecase/
│       ├── GetUsersUseCase.kt
│       └── GetUserDetailUseCase.kt
└── presentation/
    ├── screens/
    │   ├── userlist/
    │   │   ├── UserListScreen.kt
    │   │   └── UserListViewModel.kt
    │   └── userdetail/
    │       ├── UserDetailScreen.kt
    │       └── UserDetailViewModel.kt
    └── theme/
        └── Theme.kt
```

---

## Domain Layer

### Model
```kotlin
data class User(
    val id: Int,
    val name: String,
    val email: String
)
```

### Repository Interface
```kotlin
interface UserRepository {
    suspend fun getUsers(): Result<List<User>>
    suspend fun getUserById(id: Int): Result<User>
}
```

### Use Case
```kotlin
class GetUsersUseCase(private val repository: UserRepository) {
    suspend operator fun invoke(): Result<List<User>> {
        return repository.getUsers()
    }
}
```

---

## Data Layer

### DTO
```kotlin
data class UserDto(
    val id: Int,
    val name: String,
    val email: String
) {
    fun toDomain() = User(id, name, email)
}
```

### Repository Implementation
```kotlin
class UserRepositoryImpl(
    private val apiService: ApiService,
    private val userDao: UserDao
) : UserRepository {

    override suspend fun getUsers(): Result<List<User>> {
        return try {
            val users = apiService.getUsers().map { it.toDomain() }
            Result.success(users)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    override suspend fun getUserById(id: Int): Result<User> {
        return try {
            val user = apiService.getUserById(id).toDomain()
            Result.success(user)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

---

## Presentation Layer

### ViewModel
```kotlin
@HiltViewModel
class UserListViewModel @Inject constructor(
    private val getUsersUseCase: GetUsersUseCase
) : ViewModel() {

    private val _uiState = MutableStateFlow<UserListUiState>(UserListUiState.Loading)
    val uiState: StateFlow<UserListUiState> = _uiState.asStateFlow()

    init {
        loadUsers()
    }

    fun loadUsers() {
        viewModelScope.launch {
            _uiState.value = UserListUiState.Loading
            getUsersUseCase()
                .onSuccess { users ->
                    _uiState.value = UserListUiState.Success(users)
                }
                .onFailure { error ->
                    _uiState.value = UserListUiState.Error(error.message ?: "Error")
                }
        }
    }
}

sealed class UserListUiState {
    object Loading : UserListUiState()
    data class Success(val users: List<User>) : UserListUiState()
    data class Error(val message: String) : UserListUiState()
}
```

### Screen
```kotlin
@Composable
fun UserListScreen(
    viewModel: UserListViewModel = hiltViewModel(),
    onUserClick: (Int) -> Unit
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    when (val state = uiState) {
        is UserListUiState.Loading -> LoadingScreen()
        is UserListUiState.Success -> UserList(
            users = state.users,
            onUserClick = onUserClick
        )
        is UserListUiState.Error -> ErrorScreen(
            message = state.message,
            onRetry = { viewModel.loadUsers() }
        )
    }
}
```

---

## Dependency Injection (Hilt)

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object AppModule {

    @Provides
    @Singleton
    fun provideApiService(): ApiService {
        return Retrofit.Builder()
            .baseUrl("https://api.example.com/")
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(ApiService::class.java)
    }

    @Provides
    @Singleton
    fun provideUserRepository(
        apiService: ApiService,
        userDao: UserDao
    ): UserRepository {
        return UserRepositoryImpl(apiService, userDao)
    }

    @Provides
    fun provideGetUsersUseCase(repository: UserRepository): GetUsersUseCase {
        return GetUsersUseCase(repository)
    }
}
```

---

## Practice

1. News App ဖန်တီးပါ:
   - Clean Architecture structure
   - Domain: GetNewsUseCase, GetArticleDetailUseCase
   - Data: NewsApi, NewsRepository
   - Presentation: NewsListScreen, NewsDetailScreen

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၂၂): Dependency Injection - Hilt](22-hilt-di.md)
