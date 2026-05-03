# အခန်း (၂၂): Dependency Injection - Hilt

## DI ဆိုတာ

Dependency Injection သည် **object များကြား ဆက်သွယ်ခြင်း** ကို စီမံခြင်းဖြစ်ပါသည်။

### DI မရှိပါက
```kotlin
class UserRepository {
    private val apiService = RetrofitClient.apiService  // Tight coupling
    private val database = AppDatabase.getDatabase(context)
}
```

### DI ဖြင့်
```kotlin
class UserRepository @Inject constructor(
    private val apiService: ApiService,      // Injected
    private val database: AppDatabase        // Injected
)
```

---

## Hilt Setup

### Dependencies
```kotlin
// build.gradle.kts (Project)
plugins {
    id("com.google.dagger.hilt.android") version "2.50" apply false
    id("com.google.devtools.ksp") version "1.9.0-1.0.13" apply false
}

// build.gradle.kts (App)
plugins {
    id("com.google.dagger.hilt.android")
    id("com.google.devtools.ksp")
}

dependencies {
    implementation("com.google.dagger:hilt-android:2.50")
    ksp("com.google.dagger:hilt-android-compiler:2.50")
    implementation("androidx.hilt:hilt-navigation-compose:1.1.0")
}
```

### Application Class
```kotlin
@HiltAndroidApp
class MyApplication : Application()
```

### Manifest
```xml
<application android:name=".MyApplication" ... />
```

---

## Annotations

| Annotation | ဖော်ပြချက် |
|---|---|
| `@HiltAndroidApp` | Application class |
| `@AndroidEntryPoint` | Activity/Fragment/Service |
| `@HiltViewModel` | ViewModel |
| `@Inject` | Constructor injection |
| `@Module` | Module class |
| `@InstallIn` | Component scope |
| `@Provides` | Provider function |
| `@Singleton` | Single instance |

---

## Module

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object AppModule {

    @Provides
    @Singleton
    fun provideOkHttpClient(): OkHttpClient {
        return OkHttpClient.Builder()
            .addInterceptor(HttpLoggingInterceptor())
            .build()
    }

    @Provides
    @Singleton
    fun provideRetrofit(okHttpClient: OkHttpClient): Retrofit {
        return Retrofit.Builder()
            .baseUrl("https://api.example.com/")
            .client(okHttpClient)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
    }

    @Provides
    @Singleton
    fun provideApiService(retrofit: Retrofit): ApiService {
        return retrofit.create(ApiService::class.java)
    }

    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase {
        return Room.databaseBuilder(
            context,
            AppDatabase::class.java,
            "app_db"
        ).build()
    }

    @Provides
    fun provideUserDao(database: AppDatabase): UserDao {
        return database.userDao()
    }

    @Provides
    @Singleton
    fun provideUserRepository(
        apiService: ApiService,
        userDao: UserDao
    ): UserRepository {
        return UserRepositoryImpl(apiService, userDao)
    }
}
```

---

## ViewModel Injection

```kotlin
@HiltViewModel
class UserViewModel @Inject constructor(
    private val repository: UserRepository,
    private val getUsersUseCase: GetUsersUseCase
) : ViewModel() {
    // ...
}
```

### Compose တွင်
```kotlin
@Composable
fun UserScreen(
    viewModel: UserViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    // ...
}
```

---

## Activity Injection

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            AppNavigation()
        }
    }
}
```

---

## Scopes

| Scope | Lifetime |
|---|---|
| `@Singleton` | App lifetime |
| `@ActivityScoped` | Activity lifetime |
| `@ViewModelScoped` | ViewModel lifetime |
| `@FragmentScoped` | Fragment lifetime |

---

## Binds (Interface → Implementation)

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {

    @Binds
    @Singleton
    abstract fun bindUserRepository(
        impl: UserRepositoryImpl
    ): UserRepository
}

// Interface
interface UserRepository {
    suspend fun getUsers(): List<User>
}

// Implementation
class UserRepositoryImpl @Inject constructor(
    private val apiService: ApiService
) : UserRepository {
    override suspend fun getUsers() = apiService.getUsers()
}
```

---

## Multi-binding (Set/Map)

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object InterceptorModule {

    @Provides
    @IntoSet
    fun provideLoggingInterceptor(): Interceptor {
        return HttpLoggingInterceptor()
    }

    @Provides
    @IntoSet
    fun provideAuthInterceptor(): Interceptor {
        return AuthInterceptor()
    }
}
```

---

## Testing with Hilt

```kotlin
@HiltAndroidTest
@RunWith(AndroidJUnit4::class)
class UserViewModelTest {

    @get:Rule
    val hiltRule = HiltAndroidRule(this)

    @Inject
    lateinit var repository: UserRepository

    @Before
    fun setup() {
        hiltRule.inject()
    }

    @Test
    fun `loadUsers should update state`() = runTest {
        val viewModel = UserViewModel(repository)
        // Test...
    }
}
```

---

## Practice

1. Todo App ဖန်တီးပါ:
   - Hilt DI setup
   - Database module
   - Repository module
   - UseCase module
   - ViewModel injection

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၂၃): Coroutines နှင့် Flow](23-coroutines-flow.md)
