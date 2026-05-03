# အခန်း (၃၀): Play Store သို့ တင်ခြင်း

## App Publishing အဆင့်များ

```
1. App prepare → 2. Signing → 3. Build → 4. Play Console → 5. Publish
```

---

## Step 1: App ပြင်ဆင်ခြင်း

### Manifest စစ်ဆေးခြင်း
```xml
<application
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:roundIcon="@mipmap/ic_launcher_round"
    android:supportsRtl="true"
    android:theme="@style/Theme.MyApp">
```

### Version Info
```kotlin
android {
    defaultConfig {
        versionCode = 1      // Integer (increment)
        versionName = "1.0.0" // User-facing
    }
}
```

### ProGuard / R8
```kotlin
buildTypes {
    release {
        isMinifyEnabled = true
        isShrinkResources = true
        proguardFiles(
            getDefaultProguardFile("proguard-android-optimize.txt"),
            "proguard-rules.pro"
        )
    }
}
```

---

## Step 2: Signing Key ဖန်တီးခြင်း

### Keystore ဖန်တီးခြင်း
```bash
keytool -genkey -v -keystore my-release-key.jks \
    -keyalg RSA -keysize 2048 -validity 10000 \
    -alias my-alias
```

### build.gradle.kts တွင်
```kotlin
android {
    signingConfigs {
        create("release") {
            storeFile = file("my-release-key.jks")
            storePassword = "your_store_password"
            keyAlias = "my-alias"
            keyPassword = "your_key_password"
        }
    }

    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
        }
    }
}
```

> ⚠️ **Keystore ကို လုံခြုံစွာ သိမ်းဆည်းပါ!** ပျောက်ပါက app update မလုပ်နိုင်ပါ။

---

## Step 3: Release Build ဖန်တီးခြင်း

### AAB (Android App Bundle) - Recommended
```bash
./gradlew bundleRelease
```
Output: `app/build/outputs/bundle/release/app-release.aab`

### APK
```bash
./gradlew assembleRelease
```
Output: `app/build/outputs/apk/release/app-release.apk`

---

## Step 4: Play Console Setup

### Developer Account
1. [play.google.com/console](https://play.google.com/console) သို့ သွားပါ
2. $25 one-time fee ပေးပါ
3. Developer profile ဖြည့်ပါ

### App ဖန်တီးခြင်း
1. **Create app** နှိပ်ပါ
2. App name, language, type ရွေးပါ
3. Free/Paid ရွေးပါ
4. Declarations ဖြည့်ပါ

---

## Step 5: Store Listing

### လိုအပ်သောအရာများ

| Item | ဖော်ပြချက် |
|---|---|
| **App name** | 30 characters max |
| **Short description** | 80 characters max |
| **Full description** | 4000 characters max |
| **Screenshots** | 2-8 images (phone/tablet) |
| **Feature graphic** | 1024x500 px |
| **App icon** | 512x512 px |
| **Privacy policy** | URL required |

### Screenshots
- Phone: 16:9 or 9:16 ratio
- Tablet: 7-inch and 10-inch
- Minimum: 2 screenshots

---

## Step 6: Content Rating

1. Content rating questionnaire ဖြည့်ပါ
2. Age group သတ်မှတ်ပါ
3. Violence, sexual content, etc. ဖြည့်ပါ

---

## Step 7: Release

### Internal Testing
- 100 testers အထိ
- Feedback ရယူခြင်း

### Closed Testing
- ဘယ်သူမဆို invite လုပ်နိုင်

### Open Testing
- Public beta

### Production
- တစ်ကမ္ဘာလုံးသို့ ထုတ်ဝေခြင်း

---

## App Bundle အကြောင်း

AAB သည် Google Play မှ **automatic optimization** လုပ်ပေးပါသည်။

### အကျိုးကျေးဇူးများ
- ✅ Smaller download size
- ✅ Device-specific APK
- ✅ Language resources optimization
- ✅ Density-specific resources

---

## Play Store Listing Optimization (ASO)

### Tips
- ✅ Keyword-rich title
- ✅ Detailed description
- ✅ High-quality screenshots
- ✅ Feature graphic
- ✅ Regular updates
- ✅ Respond to reviews
- ✅ Good ratings

---

## Release Checklist

- [ ] Version code/name updated
- [ ] ProGuard/R8 enabled
- [ ] Signing configured
- [ ] Screenshots ready
- [ ] Store listing complete
- [ ] Content rating done
- [ ] Privacy policy URL
- [ ] AAB/APK built
- [ ] Internal testing done
- [ ] Crash-free rate > 99%

---

## Play Console Features

### App Bundle Explorer
- Download size ကြည့်ခြင်း

### Android Vitals
- Crash rate, ANR rate
- Startup time
- Battery usage

### Pre-launch Report
- Auto-testing on devices

---

## နောက်တစ်ခန်း

➡️ [အပိုင်း (၄): အထူးခေါင်းစဥ်များ](../04-special/31-git.md)
