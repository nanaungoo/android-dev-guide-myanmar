# အခန်း (၂၉): Testing

## Testing ဆိုတာ

Testing သည် code **quality** နှင့် **reliability** အတွက် အရေးကြီးပါသည်။

### Test အမျိုးအစားများ
| Type | ဖော်ပြချက် |
|---|---|
| **Unit Test** | Logic စမ်းခြင်း (fast) |
| **Integration Test** | Component ပေါင်းစမ်းခြင်း |
| **UI Test** | User interface စမ်းခြင်း |

---

## Unit Test

### Dependencies
```kotlin
testImplementation("junit:junit:4.13.2")
testImplementation("org.mockito:mockito-core:5.8.0")
testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.7.3")
testImplementation("app.cash.turbine:turbine:1.0.0")
```

### Basic Unit Test
```kotlin
class CalculatorTest {

    @Test
    fun `add should return correct sum`() {
        val calculator = Calculator()
        val result = calculator.add(2, 3)
        assertEquals(5, result)
    }

    @Test
    fun `divide by zero should throw exception`() {
        val calculator = Calculator()
        assertThrows<ArithmeticException> {
            calculator.divide(10, 0)
        }
    }
}
```

### ViewModel Test
```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class UserViewModelTest {

    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()

    private lateinit var viewModel: UserViewModel
    private lateinit var repository: FakeUserRepository

    @Before
    fun setup() {
        repository = FakeUserRepository()
        viewModel = UserViewModel(repository)
    }

    @Test
    fun `loadUsers should update state to success`() = runTest {
        repository.emitUsers(listOf(User(1, "Mg Mg", "mg@test.com")))

        viewModel.uiState.test {
            val state = awaitItem()
            assertTrue(state is UiState.Success)
            assertEquals(1, (state as UiState.Success).users.size)
        }
    }

    @Test
    fun `loadUsers should update state to error on failure`() = runTest {
        repository.emitError(Exception("Network error"))

        viewModel.uiState.test {
            val state = awaitItem()
            assertTrue(state is UiState.Error)
        }
    }
}

// Fake Repository
class FakeUserRepository : UserRepository {
    private val usersFlow = MutableSharedFlow<List<User>>()

    fun emitUsers(users: List<User>) {
        usersFlow.tryEmit(users)
    }

    fun emitError(error: Exception) {
        usersFlow.tryEmit(emptyList())
    }

    override fun getUsers(): Flow<List<User>> = usersFlow
}
```

### MainDispatcherRule
```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class MainDispatcherRule : TestWatcher() {
    val dispatcher = UnconfinedTestDispatcher()

    override fun starting(description: Description) {
        Dispatchers.setMain(dispatcher)
    }

    override fun finished(description: Description) {
        Dispatchers.resetMain()
    }
}
```

---

## UI Test (Compose)

### Dependencies
```kotlin
androidTestImplementation("androidx.compose.ui:ui-test-junit4")
debugImplementation("androidx.compose.ui:ui-test-manifest")
```

### Compose UI Test
```kotlin
@RunWith(AndroidJUnit4::class)
class LoginScreenTest {

    @get:Rule
    val composeTestRule = createComposeRule()

    @Test
    fun loginScreen_showsLoginButton() {
        composeTestRule.setContent {
            LoginScreen(onLogin = {})
        }

        composeTestRule
            .onNodeWithText("Login")
            .assertIsDisplayed()
    }

    @Test
    fun loginScreen_clickLogin_callsCallback() {
        var loginClicked = false

        composeTestRule.setContent {
            LoginScreen(onLogin = { loginClicked = true })
        }

        composeTestRule
            .onNodeWithText("Login")
            .performClick()

        assertTrue(loginClicked)
    }

    @Test
    fun loginScreen_emptyEmail_showsError() {
        composeTestRule.setContent {
            LoginScreen(onLogin = {})
        }

        composeTestRule
            .onNodeWithText("Login")
            .performClick()

        composeTestRule
            .onNodeWithText("Email is required")
            .assertIsDisplayed()
    }
}
```

### Test Tags
```kotlin
@Composable
fun LoginScreen(onLogin: () -> Unit) {
    Column {
        OutlinedTextField(
            value = "",
            onValueChange = {},
            modifier = Modifier.testTag("email_field")
        )
        Button(
            onClick = onLogin,
            modifier = Modifier.testTag("login_button")
        ) {
            Text("Login")
        }
    }
}

// Test
composeTestRule.onNodeWithTag("email_field").performTextInput("test@email.com")
composeTestRule.onNodeWithTag("login_button").performClick()
```

---

## Integration Test

```kotlin
@RunWith(AndroidJUnit4::class)
class UserDaoTest {

    private lateinit var database: AppDatabase
    private lateinit var userDao: UserDao

    @Before
    fun setup() {
        database = Room.inMemoryDatabaseBuilder(
            ApplicationProvider.getApplicationContext(),
            AppDatabase::class.java
        ).build()
        userDao = database.userDao()
    }

    @After
    fun teardown() {
        database.close()
    }

    @Test
    fun insertAndReadUser() = runTest {
        val user = User(1, "Mg Mg", "mg@test.com")
        userDao.insertUser(user)

        val result = userDao.getUserById(1).first()
        assertEquals("Mg Mg", result?.name)
    }
}
```

---

## Test Coverage

```kotlin
// build.gradle.kts
plugins {
    id("jacoco")
}

tasks.jacocoTestReport {
    reports {
        xml.required.set(true)
        html.required.set(true)
    }
}
```

---

## Practice

1. Todo App Tests ဖန်တီးပါ:
   - ViewModel unit tests
   - Repository tests with fake
   - DAO integration tests
   - UI tests for add/delete/filter

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၃၀): Play Store သို့ တင်ခြင်း](30-play-store.md)
