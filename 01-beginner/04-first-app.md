# အခန်း (၄): ပထမဆုံး App ဖန်တီးခြင်း

## Project အသစ် ဖန်တီးခြင်း

### Step 1: New Project
```
File → New → New Project
```

### Step 2: Template ရွေးခြင်း
| Template | ဖော်ပြချက် |
|---|---|
| **Empty Activity** | အခြေခံ template (Compose) |
| **Empty Views Activity** | XML-based template |
| **Bottom Navigation** | Navigation bar ပါသော app |
| **Google Maps** | Maps app template |

> **ဒီ guide အတွက် Empty Activity ရွေးပါ။**

### Step 3: Project Configuration
| Field | ဖြည့်ရန် |
|---|---|
| **Name** | MyFirstApp |
| **Package name** | com.example.myfirstapp |
| **Save location** | default |
| **Language** | Kotlin |
| **Minimum SDK** | API 24 (Android 7.0) |

### Step 4: Finish
**Finish** နှိပ်ပါ။ Gradle sync ပြီးပါက project ready ဖြစ်ပါပြီ။

---

## Project Structure

```
MyFirstApp/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/myfirstapp/
│   │   │   │   └── MainActivity.kt      ← Kotlin code
│   │   │   ├── res/
│   │   │   │   ├── layout/              ← UI files
│   │   │   │   ├── values/              ← strings, colors, themes
│   │   │   │   ├── drawable/            ← images, icons
│   │   │   │   └── mipmap/              ← app icons
│   │   │   └── AndroidManifest.xml      ← App configuration
│   │   └── test/                        ← Unit tests
│   └── build.gradle.kts                 ← App dependencies
├── build.gradle.kts                     ← Project config
└── settings.gradle.kts                  ← Project settings
```

---

## ပထမဆုံး Code

### MainActivity.kt
```kotlin
package com.example.myfirstapp

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    Greeting()
                }
            }
        }
    }
}

@Composable
fun Greeting() {
    var name by remember { mutableStateOf("") }
    var showMessage by remember { mutableStateOf(false) }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text(
            text = "ကြိုဆိုပါသည်!",
            style = MaterialTheme.typography.headlineLarge
        )

        Spacer(modifier = Modifier.height(16.dp))

        OutlinedTextField(
            value = name,
            onValueChange = { name = it },
            label = { Text("သင့်နာမည် ထည့်ပါ") }
        )

        Spacer(modifier = Modifier.height(16.dp))

        Button(onClick = { showMessage = true }) {
            Text("နှိပ်ပါ")
        }

        if (showMessage && name.isNotEmpty()) {
            Spacer(modifier = Modifier.height(16.dp))
            Text(
                text = "မင်္ဂလာပါ, $name!",
                style = MaterialTheme.typography.headlineMedium
            )
        }
    }
}
```

---

## Run ခြင်း

### Emulator ဖြင့်
1. ▶️ **Run** ခလုတ် နှိပ်ပါ
2. Emulator တွင် app ပေါ်လာပါမည်

### Physical Device ဖြင့်
1. USB cable ဖြင့် device ကို connect ပါ
2. Device dropdown တွင် device ကို ရွေးပါ
3. ▶️ **Run** နှိပ်ပါ

---

## Logcat အသုံးပြုခြင်း

Logcat သည် debug message များ ကြည့်ရှုရန် tool ဖြစ်ပါသည်။

```kotlin
import android.util.Log

Log.d("MyTag", "Debug message")
Log.i("MyTag", "Info message")
Log.w("MyTag", "Warning message")
Log.e("MyTag", "Error message")
```

### Logcat Filter
```
Logcat → Filter → "MyTag"
```

---

## App Icon ပြောင်းခြင်း

```
res/mipmap/ တွင် icon files များ ရှိပါသည်
```

### Adaptive Icon (API 26+)
```
res/mipmap-anydpi-v26/
├── ic_launcher.xml
└── ic_launcher_round.xml
```

---

## Practice

ဒီ app ကို ပြင်ဆင်ကြည့်ပါ:
1. Text ပြောင်းပါ
2. Button အရောင် ပြောင်းပါ
3. နောက်ထပ် TextField တစ်ခု ထည့်ပါ (Age)
4. "မင်္ဂလာပါ, $name! သင့်အသက် $age နှစ်ပါ" ဟု ပြပါ

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၅): Project Structure](05-project-structure.md)
