# အခန်း (၂): Development Environment ပြင်ဆင်ခြင်း

## System Requirements

### Minimum Requirements
| Component | Requirement |
|---|---|
| **OS** | Windows 10/11 (64-bit), macOS 10.14+, Linux (GNOME/KDE) |
| **RAM** | 8 GB minimum (16 GB recommended) |
| **Disk** | 16 GB free space (SSD recommended) |
| **CPU** | 64-bit processor |

---

## Step 1: JDK Install ခြင်း

Android Studio သည် JDK 17 လိုအပ်ပါသည်။

### Windows
```bash
# JDK 17 download
# https://adoptium.net/ မှ download ပြီး install ပါ

# PowerShell ဖြင့် စစ်ဆေးခြင်း
java -version
```

### macOS
```bash
# Homebrew ဖြင့်
brew install openjdk@17

# စစ်ဆေးခြင်း
java -version
```

### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install openjdk-17-jdk

# စစ်ဆေးခြင်း
java -version
```

---

## Step 2: Android Studio Install ခြင်း

### Download
1. [developer.android.com/studio](https://developer.android.com/studio) သို့ သွားပါ
2. သင့် OS အတွက် download ပါ

### Install

#### Windows
1. `.exe` file ကို run ပါ
2. Setup wizard အတိုင်း follow ပါ
3. **Android Virtual Device (AVD)** install ပါ

#### macOS
1. `.dmg` file ကို open ပါ
2. Android Studio ကို Applications folder ထဲ ဆွဲထည့်ပါ

#### Linux
```bash
# tar.gz extract
tar -xzf android-studio-*.tar.gz

# Run installer
cd android-studio/bin
./studio.sh
```

---

## Step 3: Android Studio Setup Wizard

ပထမဆုံး run သောအခါ Setup Wizard ပေါ်လာပါမည်။

1. **Standard** installation type ရွေးပါ
2. **SDK Components** install ပါ
   - Android SDK
   - Android SDK Platform
   - Android Virtual Device
3. **SDK Location** default ထားပါ (`~/Android/Sdk`)
4. **Finish** နှိပ်ပါ

### SDK Manager စစ်ဆေးခြင်း
```
Tools → SDK Manager
```

လိုအပ်သော SDK versions များ install ပါ:
- Android 14 (API 34) - Latest
- Android 13 (API 33) - Stable

---

## Step 4: Emulator Setup ခြင်း

### AVD Manager ဖွင့်ခြင်း
```
Tools → Device Manager → Create Device
```

### Virtual Device ဖန်တီးခြင်း
1. **Phone** ရွေးပါ (ဥပမာ: Pixel 7)
2. **System Image** ရွေးပါ (API 34 recommended)
3. **AVD Name** ပေးပါ
4. **Finish** နှိပ်ပါ

### Emulator Run ခြင်း
- Device Manager မှ ▶️ Play ခလုတ် နှိပ်ပါ
- သို့မဟုတ် `Shift + F10` ဖြင့် run ပါ

---

## Step 5: Physical Device Setup ခြင်း

USB cable ဖြင့် real device သုံးချင်ပါက:

### 1. Developer Options Enable ခြင်း
```
Settings → About Phone → Build Number (7 times tap)
```

### 2. USB Debugging Enable ခြင်း
```
Settings → Developer Options → USB Debugging → ON
```

### 3. Device Connect ခြင်း
- USB cable ဖြင့် connect ပါ
- Android Studio တွင် device ပေါ်လာပါမည်

---

## Step 6: Hello World စမ်းကြည့်ခြင်း

```
File → New → New Project → Empty Activity
```

```kotlin
// MainActivity.kt
package com.example.helloworld

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.Text

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Text("Hello, World!")
        }
    }
}
```

▶️ Run နှိပ်ပါ → Emulator တွင် "Hello, World!" ပေါ်လာပါမည်။

---

## ပြဿနာ ဖြေရှင်းခြင်း

| ပြဿနာ | ဖြေရှင်းချက် |
|---|---|
| Emulator slow | HAXM/KVM install ပါ |
| SDK not found | SDK Manager မှ install ပါ |
| Gradle sync failed | Internet connection စစ်ပါ |
| Device not detected | USB drivers install ပါ |

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၃): Kotlin အခြေခံ](03-kotlin-basics.md)
