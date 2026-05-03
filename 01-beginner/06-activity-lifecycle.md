# အခန်း (၆): Activity နှင့် Lifecycle

## Activity ဆိုတာ

Activity သည် Android app ၏ **screen** တစ်ခုဖြစ်ပါသည်။ User မြင်ရသော UI တစ်ခုချင်းစီသည် Activity တစ်ခုစီဖြစ်ပါသည်။

### ဥပမာ
- Login Screen → LoginActivity
- Home Screen → HomeActivity
- Profile Screen → ProfileActivity

---

## Activity ဖန်တီးခြင်း

```kotlin
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.Text

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Text("Hello, Activity!")
        }
    }
}
```

---

## Activity Lifecycle

Activity သည် **lifecycle** တစ်ခု ရှိပါသည်။ အဆင့်များစွာ ဖြတ်သန်းပါသည်။

```
onCreate() → onStart() → onResume() → [Running]
                                          ↓
                                      onPause()
                                          ↓
                                      onStop()
                                          ↓
                                      onDestroy()
```

### Lifecycle States

| State | ဖော်ပြချက် |
|---|---|
| **Created** | Activity ဖန်တီးပြီး |
| **Started** | User မြင်နိုင်သော်လည်း interaction မလုပ်သေး |
| **Resumed** | User interaction လုပ်နိုင် (foreground) |
| **Paused** | တစ်စိတ်တစ်ပိုင်း ဖုံးကွယ် |
| **Stopped** | မမြင်ရ (background) |
| **Destroyed** | Memory မှ ဖျက်ပြီး |

---

## Lifecycle Callbacks

```kotlin
class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // Activity ဖန်တီးသောအခါ
        // UI initialize, data load
        setContent { /* ... */ }
    }

    override fun onStart() {
        super.onStart()
        // Activity မြင်ရတော့မည့်အခါ
    }

    override fun onResume() {
        super.onResume()
        // Activity foreground ရောက်သောအခါ
        // Animation start, sensor register
    }

    override fun onPause() {
        super.onPause()
        // Activity တစ်စိတ်တစ်ပိုင်း ဖုံးကွယ်သောအခါ
        // Save data, stop animation
    }

    override fun onStop() {
        super.onStop()
        // Activity မမြင်ရတော့သောအခါ
        // Release resources
    }

    override fun onDestroy() {
        super.onDestroy()
        // Activity ဖျက်သောအခါ
        // Cleanup
    }
}
```

---

## Lifecycle Diagram

```
┌─────────────────────────────────────────┐
│              onCreate()                 │
│         (Activity ဖန်တီး)               │
└─────────────┬───────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│              onStart()                  │
│          (မြင်ရတော့မည်)                  │
└─────────────┬───────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│              onResume()                 │
│        (Foreground - Active)            │
│         ← User Interaction →            │
└─────────────┬───────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│              onPause()                  │
│        (တစ်စိတ်တစ်ပိုင်း ဖုံးကွယ်)         │
└─────────────┬───────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│              onStop()                   │
│          (Background)                   │
└─────────────┬───────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│             onDestroy()                 │
│         (Activity ဖျက်)                  │
└─────────────────────────────────────────┘
```

---

## Configuration Changes

Screen rotation ကဲ့သို့ configuration change ဖြစ်သောအခါ Activity **destroy & recreate** ဖြစ်ပါသည်။

### savedInstanceState ဖြင့် Data သိမ်းခြင်း
```kotlin
class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val savedCount = savedInstanceState?.getInt("count") ?: 0

        setContent {
            var count by remember { mutableIntStateOf(savedCount) }
            // ...
        }
    }

    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        outState.putInt("count", count)
    }
}
```

### ViewModel ဖြင့် ဖြေရှင်းခြင်း (ပိုကောင်း)
```kotlin
class MyViewModel : ViewModel() {
    var count by mutableIntStateOf(0)
        private set
}

// Activity တွင်
val viewModel: MyViewModel = viewModel()
```

---

## Multiple Activities

### Second Activity ဖန်တီးခြင်း
```kotlin
class SecondActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Text("ဒုတိယ Screen")
        }
    }
}
```

### Manifest တွင် Register ခြင်း
```xml
<activity android:name=".SecondActivity" />
```

### Navigate ခြင်း
```kotlin
val context = LocalContext.current
Button(onClick = {
    context.startActivity(Intent(context, SecondActivity::class.java))
}) {
    Text("သွားပါ")
}
```

---

## Back Stack

Activities သည် **back stack** ထဲတွင် စီထားပါသည်။

```
[MainActivity] → [SecondActivity] → [ThirdActivity]
     ↑ Back         ↑ Back              ↑ Current
```

User **Back** ခလုတ် နှိပ်သောအခါ stack ၏ ထိပ်မှ activity ကို ဖျက်ပါသည်။

---

## Practice

1. 2 screens ပါသော app တစ်ခု ဖန်တီးပါ
2. First screen: "နာမည် ထည့်ပါ" TextField + Button
3. Second screen: "မင်္ဂလာပါ, [name]!" ပြပါ
4. Lifecycle callbacks တွင် Log ထုတ်ပါ

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၇): Layouts အခြေခံ](07-layouts-basics.md)
