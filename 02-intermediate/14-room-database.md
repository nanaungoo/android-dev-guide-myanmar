# အခန်း (၁၄): Room Database

## Room ဆိုတာ

Room သည် **SQLite abstraction layer** ဖြစ်ပြီး **local database** ကို လွယ်ကူစွာ အသုံးပြုနိုင်ပါသည်။

### Components
| Component | ဖော်ပြချက် |
|---|---|
| **Entity** | Table structure |
| **DAO** | Data Access Object |
| **Database** | Database holder |

---

## Setup

```kotlin
dependencies {
    implementation("androidx.room:room-runtime:2.6.1")
    ksp("androidx.room:room-compiler:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
}
```

---

## Entity

```kotlin
@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    val name: String,
    val email: String,
    val age: Int
)
```

### Column Options
```kotlin
@Entity(
    tableName = "users",
    indices = [Index(value = ["email"], unique = true)]
)
data class User(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,

    @ColumnInfo(name = "full_name")
    val name: String,

    val email: String,

    @ColumnInfo(defaultValue = "0")
    val age: Int
)
```

---

## DAO

```kotlin
@Dao
interface UserDao {
    @Query("SELECT * FROM users")
    fun getAllUsers(): Flow<List<User>>

    @Query("SELECT * FROM users WHERE id = :id")
    fun getUserById(id: Int): Flow<User?>

    @Query("SELECT * FROM users WHERE name LIKE '%' || :query || '%'")
    fun searchUsers(query: String): Flow<List<User>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertUser(user: User)

    @Update
    suspend fun updateUser(user: User)

    @Delete
    suspend fun deleteUser(user: User)

    @Query("DELETE FROM users")
    suspend fun deleteAllUsers()

    @Query("SELECT COUNT(*) FROM users")
    fun getUserCount(): Flow<Int>
}
```

---

## Database

```kotlin
@Database(
    entities = [User::class],
    version = 1,
    exportSchema = false
)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao

    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null

        fun getDatabase(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "app_database"
                ).build()
                INSTANCE = instance
                instance
            }
        }
    }
}
```

---

## Repository

```kotlin
class UserRepository(private val userDao: UserDao) {
    val allUsers: Flow<List<User>> = userDao.getAllUsers()

    suspend fun insert(user: User) = userDao.insertUser(user)
    suspend fun update(user: User) = userDao.updateUser(user)
    suspend fun delete(user: User) = userDao.deleteUser(user)
    fun search(query: String) = userDao.searchUsers(query)
}
```

---

## ViewModel

```kotlin
class UserViewModel(private val repository: UserRepository) : ViewModel() {
    val allUsers = repository.allUsers.asLiveData()

    fun insert(user: User) = viewModelScope.launch {
        repository.insert(user)
    }

    fun delete(user: User) = viewModelScope.launch {
        repository.delete(user)
    }
}
```

---

## Compose UI

```kotlin
@Composable
fun UserScreen(viewModel: UserViewModel) {
    val users by viewModel.allUsers.observeAsState(emptyList())
    var name by remember { mutableStateOf("") }
    var email by remember { mutableStateOf("") }

    Column(modifier = Modifier.padding(16.dp)) {
        OutlinedTextField(
            value = name,
            onValueChange = { name = it },
            label = { Text("အမည်") },
            modifier = Modifier.fillMaxWidth()
        )

        OutlinedTextField(
            value = email,
            onValueChange = { email = it },
            label = { Text("Email") },
            modifier = Modifier.fillMaxWidth()
        )

        Button(onClick = {
            viewModel.insert(User(name = name, email = email, age = 0))
            name = ""
            email = ""
        }) {
            Text("ထည့်ပါ")
        }

        LazyColumn {
            items(users) { user ->
                UserItem(user = user, onDelete = { viewModel.delete(user) })
            }
        }
    }
}
```

---

## Migration

```kotlin
// Version 1 → 2
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE users ADD COLUMN phone TEXT DEFAULT ''")
    }
}

// Database builder တွင်
Room.databaseBuilder(context, AppDatabase::class.java, "app_database")
    .addMigrations(MIGRATION_1_2)
    .build()
```

---

## Practice

1. Notes App ဖန်တီးပါ:
   - Note ထည့်ခြင်း/ဖျက်ခြင်း/ပြင်ခြင်း
   - Search
   - Category filter
   - Room database ဖြင့် သိမ်းဆည်းခြင်း

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၁၅): ViewModel နှင့် LiveData](15-viewmodel-livedata.md)
