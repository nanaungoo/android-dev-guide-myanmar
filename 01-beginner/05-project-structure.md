# အခန်း (၅): Project Structure

## Android Project ဖွဲ့စည်းပုံ

Android Studio တွင် project အသစ်တစ်ခု ဖန်တီးသောအခါ file များစွာ ပါဝင်ပါသည်။ အောက်ပါတို့သည် အရေးကြီးဆုံး file များဖြစ်ပါသည်။

---

## Root Directory

```
MyApp/
├── app/                    ← App module (အဓိက code)
├── gradle/                 ← Gradle wrapper
├── build.gradle.kts        ← Project-level build config
├── settings.gradle.kts     ← Project settings
├── gradle.properties       ← Gradle properties
├── gradlew                 ← Gradle wrapper (Linux/Mac)
├── gradlew.bat             ← Gradle wrapper (Windows)
└── .gitignore              ← Git ignore rules
```

---

## app/ Module

```
app/
├── src/
│   ├── main/
│   │   ├── java/           ← Kotlin/Java source code
│   │   ├── res/            ← Resources
│   │   └── AndroidManifest.xml
│   ├── test/               ← Unit tests
│   └── androidTest/        ← Instrumented tests
├── build.gradle.kts        ← App-level build config
└── proguard-rules.pro      ← ProGuard rules
```

---

## AndroidManifest.xml

App ၏ **configuration file** ဖြစ်ပါသည်။

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.myapp">

    <!-- Permissions -->
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.MyApp">

        <!-- Main Activity -->
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

    </application>
</manifest>
```

### အရေးကြီးသော Elements

| Element | ဖော်ပြချက် |
|---|---|
| `<uses-permission>` | App လိုအပ်သော permissions |
| `<application>` | App configuration |
| `<activity>` | Activity declaration |
| `<intent-filter>` | Activity ကို ဘယ်လို launch လုပ်ရ |

---

## res/ Directory

Resources များ သိမ်းဆည်းရာ directory ဖြစ်ပါသည်။

```
res/
├── layout/                 ← UI layouts (XML)
├── values/
│   ├── strings.xml         ← Text strings
│   ├── colors.xml          ← Color definitions
│   ├── themes.xml          ← App themes
│   └── dimens.xml          ← Dimensions
├── drawable/               ← Images, shapes, vectors
├── mipmap/                 ← App icons
├── anim/                   ← Animations
├── font/                   ← Custom fonts
├── raw/                    ← Raw files
└── xml/                    ← XML configs
```

### strings.xml
```xml
<resources>
    <string name="app_name">My App</string>
    <string name="greeting">မင်္ဂလာပါ</string>
    <string name="btn_submit">တင်သွင်းပါ</string>
</resources>
```

### colors.xml
```xml
<resources>
    <color name="purple_500">#FF6200EE</color>
    <color name="purple_700">#FF3700B3</color>
    <color name="teal_200">#FF03DAC5</color>
    <color name="white">#FFFFFFFF</color>
    <color name="black">#FF000000</color>
</resources>
```

---

## build.gradle.kts

### Project-level (Root)
```kotlin
plugins {
    id("com.android.application") version "8.2.0" apply false
    id("org.jetbrains.kotlin.android") version "1.9.0" apply false
}
```

### App-level
```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.myapp"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.example.myapp"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}

dependencies {
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.7.0")
    implementation("androidx.activity:activity-compose:1.8.2")
    implementation(platform("androidx.compose:compose-bom:2024.01.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")
}
```

---

## Gradle

Gradle သည် **build system** ဖြစ်ပါသည်။

### Gradle Tasks
| Task | ဖော်ပြချက် |
|---|---|
| `./gradlew build` | Project build |
| `./gradlew assembleDebug` | Debug APK create |
| `./gradlew assembleRelease` | Release APK create |
| `./gradlew clean` | Build cache ရှင်းလင်း |
| `./gradlew test` | Unit tests run |
| `./gradlew connectedAndroidTest` | Instrumented tests |

### Dependencies ထည့်ခြင်း
```kotlin
dependencies {
    // AndroidX
    implementation("androidx.core:core-ktx:1.12.0")

    // Compose
    implementation(platform("androidx.compose:compose-bom:2024.01.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")

    // Testing
    testImplementation("junit:junit:4.13.2")
    androidTestImplementation("androidx.test.ext:junit:1.1.5")
}
```

---

## Package Structure

ကောင်းမွန်သော project structure:

```
com.example.myapp/
├── ui/
│   ├── screens/
│   │   ├── home/
│   │   │   ├── HomeScreen.kt
│   │   │   └── HomeViewModel.kt
│   │   └── detail/
│   │       ├── DetailScreen.kt
│   │       └── DetailViewModel.kt
│   ├── components/
│   │   ├── Button.kt
│   │   └── Card.kt
│   └── theme/
│       ├── Color.kt
│       ├── Theme.kt
│       └── Type.kt
├── data/
│   ├── model/
│   │   └── User.kt
│   ├── repository/
│   │   └── UserRepository.kt
│   └── remote/
│       └── ApiService.kt
├── di/
│   └── AppModule.kt
└── util/
    └── Constants.kt
```

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၆): Activity နှင့် Lifecycle](06-activity-lifecycle.md)
