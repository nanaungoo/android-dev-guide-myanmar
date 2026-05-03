# အခန်း (၂၈): Firebase Integration

## Firebase ဆိုတာ

Firebase သည် Google ၏ **Backend-as-a-Service (BaaS)** platform ဖြစ်ပါသည်။

### Services များ
| Service | ဖော်ပြချက် |
|---|---|
| **Authentication** | User login/signup |
| **Firestore** | Cloud database |
| **Realtime Database** | Real-time sync |
| **Storage** | File storage |
| **Cloud Messaging** | Push notifications |
| **Analytics** | App analytics |
| **Crashlytics** | Crash reporting |

---

## Setup

### Firebase Console
1. [console.firebase.google.com](https://console.firebase.google.com) သို့ သွားပါ
2. Project ဖန်တီးပါ
3. Android app add ပါ
4. `google-services.json` download ပြီး `app/` ထဲ ထည့်ပါ

### Dependencies
```kotlin
// build.gradle.kts (Project)
plugins {
    id("com.google.gms.google-services") version "4.4.0" apply false
}

// build.gradle.kts (App)
plugins {
    id("com.google.gms.google-services")
}

dependencies {
    implementation(platform("com.google.firebase:firebase-bom:32.7.0"))
    implementation("com.google.firebase:firebase-auth-ktx")
    implementation("com.google.firebase:firebase-firestore-ktx")
    implementation("com.google.firebase:firebase-storage-ktx")
    implementation("com.google.firebase:firebase-messaging-ktx")
}
```

---

## Authentication

### Email/Password
```kotlin
class AuthRepository(private val auth: FirebaseAuth) {

    suspend fun signUp(email: String, password: String): Result<FirebaseUser> {
        return try {
            val result = auth.createUserWithEmailAndPassword(email, password).await()
            Result.success(result.user!!)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    suspend fun signIn(email: String, password: String): Result<FirebaseUser> {
        return try {
            val result = auth.signInWithEmailAndPassword(email, password).await()
            Result.success(result.user!!)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    fun signOut() = auth.signOut()

    fun getCurrentUser() = auth.currentUser
}
```

### Google Sign-In
```kotlin
suspend fun signInWithGoogle(idToken: String): Result<FirebaseUser> {
    return try {
        val credential = GoogleAuthProvider.getCredential(idToken, null)
        val result = auth.signInWithCredential(credential).await()
        Result.success(result.user!!)
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

---

## Firestore

### Data သိမ်းခြင်း
```kotlin
class FirestoreRepository(private val db: FirebaseFirestore) {

    // Create
    suspend fun addUser(user: User): Result<Unit> {
        return try {
            db.collection("users").document(user.id).set(user).await()
            Result.success(Unit)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    // Read
    suspend fun getUser(userId: String): Result<User?> {
        return try {
            val doc = db.collection("users").document(userId).get().await()
            Result.success(doc.toObject(User::class.java))
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    // Read All
    fun getUsers(): Flow<List<User>> = callbackFlow {
        val listener = db.collection("users")
            .addSnapshotListener { snapshot, error ->
                if (error != null) {
                    close(error)
                    return@addSnapshotListener
                }
                val users = snapshot?.toObjects(User::class.java) ?: emptyList()
                trySend(users)
            }
        awaitClose { listener.remove() }
    }

    // Update
    suspend fun updateUser(userId: String, data: Map<String, Any>): Result<Unit> {
        return try {
            db.collection("users").document(userId).update(data).await()
            Result.success(Unit)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    // Delete
    suspend fun deleteUser(userId: String): Result<Unit> {
        return try {
            db.collection("users").document(userId).delete().await()
            Result.success(Unit)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

### Query
```kotlin
// Filter
db.collection("users")
    .whereEqualTo("role", "admin")
    .whereGreaterThan("age", 18)
    .orderBy("name")
    .limit(10)
    .get()

// Real-time
db.collection("messages")
    .orderBy("timestamp", Query.Direction.DESCENDING)
    .addSnapshotListener { snapshot, _ ->
        val messages = snapshot?.toObjects(Message::class.java)
    }
```

---

## Storage

```kotlin
class StorageRepository(private val storage: FirebaseStorage) {

    suspend fun uploadImage(uri: Uri, path: String): Result<String> {
        return try {
            val ref = storage.reference.child(path)
            ref.putFile(uri).await()
            val downloadUrl = ref.downloadUrl.await()
            Result.success(downloadUrl.toString())
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    suspend fun deleteImage(path: String): Result<Unit> {
        return try {
            storage.reference.child(path).delete().await()
            Result.success(Unit)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

---

## Cloud Messaging (FCM)

```kotlin
class MyFirebaseMessagingService : FirebaseMessagingService() {

    override fun onNewToken(token: String) {
        super.onNewToken(token)
        // Server သို့ token ပို့ပါ
    }

    override fun onMessageReceived(message: RemoteMessage) {
        super.onMessageReceived(message)

        message.notification?.let {
            showNotification(it.title ?: "", it.body ?: "")
        }
    }
}
```

---

## Compose UI - Login

```kotlin
@Composable
fun LoginScreen(
    authRepository: AuthRepository,
    onLoginSuccess: () -> Unit
) {
    var email by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }
    var isLoading by remember { mutableStateOf(false) }
    var error by remember { mutableStateOf<String?>(null) }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.Center
    ) {
        OutlinedTextField(
            value = email,
            onValueChange = { email = it },
            label = { Text("Email") },
            modifier = Modifier.fillMaxWidth()
        )

        OutlinedTextField(
            value = password,
            onValueChange = { password = it },
            label = { Text("Password") },
            visualTransformation = PasswordVisualTransformation(),
            modifier = Modifier.fillMaxWidth()
        )

        error?.let {
            Text(it, color = MaterialTheme.colorScheme.error)
        }

        Button(
            onClick = {
                isLoading = true
                // Login logic
            },
            enabled = !isLoading,
            modifier = Modifier.fillMaxWidth()
        ) {
            if (isLoading) CircularProgressIndicator()
            else Text("Login")
        }
    }
}
```

---

## Practice

1. Chat App ဖန်တီးပါ:
   - Firebase Auth (Email/Google)
   - Firestore chat messages
   - Real-time updates
   - Image upload (Storage)
   - Push notifications

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၂၉): Testing](29-testing.md)
