# အခန်း (၃၃): App Security

## Security ဆိုတာ

App security သည် **user data** နှင့် **app integrity** ကို ကာကွယ်ခြင်းဖြစ်ပါသည်။

---

## Data Storage Security

### EncryptedSharedPreferences
```kotlin
implementation("androidx.security:security-crypto:1.1.0-alpha06")

val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build()

val encryptedPrefs = EncryptedSharedPreferences.create(
    context,
    "secure_prefs",
    masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
)

// သုံးခြင်း
encryptedPrefs.edit().putString("token", "secret_value").apply()
val token = encryptedPrefs.getString("token", null)
```

### Encrypted File
```kotlin
val encryptedFile = EncryptedFile.Builder(
    context,
    File(context.filesDir, "secret.txt"),
    masterKey,
    EncryptedFile.FileEncryptionScheme.AES256_GCM_HKDF_4KB
).build()

// Write
encryptedFile.openFileOutput().use { output ->
    output.write("sensitive data".toByteArray())
}

// Read
encryptedFile.openFileInput().use { input ->
    val data = input.readBytes()
}
```

---

## Network Security

### HTTPS Only
```xml
<!-- AndroidManifest.xml -->
<application
    android:networkSecurityConfig="@xml/network_security_config">
```

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>
    </base-config>
</network-security-config>
```

### Certificate Pinning
```kotlin
val certificatePinner = CertificatePinner.Builder()
    .add("api.example.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")
    .build()

val client = OkHttpClient.Builder()
    .certificatePinner(certificatePinner)
    .build()
```

---

## Authentication Security

### Biometric Authentication
```kotlin
implementation("androidx.biometric:biometric:1.1.0")

fun showBiometricPrompt(
    context: FragmentActivity,
    onSuccess: () -> Unit,
    onError: (String) -> Unit
) {
    val promptInfo = BiometricPrompt.PromptInfo.Builder()
        .setTitle("Biometric Authentication")
        .setSubtitle("Fingerprint သို့မဟုတ် Face ဖြင့် login ပါ")
        .setNegativeButtonText("Cancel")
        .build()

    val biometricPrompt = BiometricPrompt(
        context,
        ContextCompat.getMainExecutor(context),
        object : BiometricPrompt.AuthenticationCallback() {
            override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
                onSuccess()
            }

            override fun onAuthenticationError(errorCode: Int, errString: CharSequence) {
                onError(errString.toString())
            }
        }
    )

    biometricPrompt.authenticate(promptInfo)
}
```

---

## Code Obfuscation

### ProGuard / R8 Rules
```proguard
# Keep model classes
-keep class com.example.app.data.model.** { *; }

# Keep API interface
-keep interface com.example.app.data.remote.ApiService { *; }

# Remove logging
-assumenosideeffects class android.util.Log {
    public static int d(...);
    public static int v(...);
}
```

---

## Root Detection

```kotlin
fun isDeviceRooted(): Boolean {
    val paths = arrayOf(
        "/system/app/Superuser.apk",
        "/sbin/su",
        "/system/bin/su",
        "/system/xbin/su",
        "/data/local/xbin/su",
        "/data/local/bin/su"
    )
    return paths.any { File(it).exists() }
}
```

---

## API Key Security

### ❌ မလုပ်ရ
```kotlin
// Code ထဲတွင် API key မထားပါနှင့်
val apiKey = "sk-1234567890abcdef"  // ❌ BAD
```

### ✅ လုပ်သင့်
```kotlin
// local.properties ထဲတွင် ထားပါ
// build.gradle.kts မှ ဖတ်ပါ
val apiKey = BuildConfig.API_KEY

// သို့မဟုတ် Backend proxy သုံးပါ
```

---

## Input Validation

```kotlin
fun validateEmail(email: String): Boolean {
    return Patterns.EMAIL_ADDRESS.matcher(email).matches()
}

fun validatePassword(password: String): Boolean {
    return password.length >= 8 &&
            password.any { it.isDigit() } &&
            password.any { it.isUpperCase() }
}

fun sanitizeInput(input: String): String {
    return input.replace(Regex("[<>\"']"), "")
}
```

---

## SQL Injection Prevention

```kotlin
// ✅ Parameterized query
@Query("SELECT * FROM users WHERE name LIKE '%' || :query || '%'")
fun searchUsers(query: String): List<User>

// ❌ String concatenation
// "SELECT * FROM users WHERE name = '$query'"
```

---

## Security Checklist

- [ ] HTTPS only
- [ ] Encrypted storage for sensitive data
- [ ] Certificate pinning
- [ ] Biometric auth for sensitive actions
- [ ] Code obfuscation enabled
- [ ] No hardcoded secrets
- [ ] Input validation
- [ ] SQL injection prevention
- [ ] Root detection (optional)
- [ ] Secure WebView settings

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၃၄): Performance Optimization](34-performance.md)
