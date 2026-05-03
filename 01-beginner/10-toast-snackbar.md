# အခန်း (၁၀): Toast နှင့် Snackbar

## Toast

Toast သည် **တိုတောင်းသော message** ပြသခြင်းဖြစ်ပြီး အလိုအလျောက် ပျောက်သွားပါသည်။

### Compose တွင် Toast
```kotlin
val context = LocalContext.current

Button(onClick = {
    Toast.makeText(context, "သိမ်းဆည်းပြီးပါပြီ!", Toast.LENGTH_SHORT).show()
}) {
    Text("သိမ်းပါ")
}
```

### Toast Duration
| Duration | ဖော်ပြချက် |
|---|---|
| `Toast.LENGTH_SHORT` | တိုတောင်း (2 စက္ကန့်) |
| `Toast.LENGTH_LONG` | ရှည် (3.5 စက္ကန့်) |

---

## Snackbar

Snackbar သည် **action ပါသော message** ပြသခြင်းဖြစ်ပါသည်။ Material Design ဖြစ်ပါသည်။

### Basic Snackbar
```kotlin
val snackbarHostState = remember { SnackbarHostState() }
val scope = rememberCoroutineScope()

Scaffold(
    snackbarHost = { SnackbarHost(snackbarHostState) }
) { padding ->
    Column(modifier = Modifier.padding(padding)) {
        Button(onClick = {
            scope.launch {
                snackbarHostState.showSnackbar("သိမ်းဆည်းပြီးပါပြီ!")
            }
        }) {
            Text("သိမ်းပါ")
        }
    }
}
```

### Snackbar with Action
```kotlin
scope.launch {
    val result = snackbarHostState.showSnackbar(
        message = "ဖျက်ပြီးပါပြီ",
        actionLabel = "ပြန်ယူရန်",
        duration = SnackbarDuration.Short
    )
    if (result == SnackbarResult.ActionPerformed) {
        // Undo action
    }
}
```

### Snackbar အမျိုးအစားများ
```kotlin
// Success
snackbarHostState.showSnackbar(
    message = "✅ အောင်မြင်ပါသည်!",
    actionLabel = "OK"
)

// Error
snackbarHostState.showSnackbar(
    message = "❌ အမှားဖြစ်နေပါသည်",
    actionLabel = "ထပ်ကြိုးစားပါ"
)
```

---

## Toast vs Snackbar

| Feature | Toast | Snackbar |
|---|---|---|
| **Action** | ❌ မပါ | ✅ ပါဝင် |
| **Dismiss** | Auto only | Auto + Swipe |
| **Position** | Bottom (system) | Bottom (app-controlled) |
| **Material** | ❌ | ✅ Material Design |
| **Compose** | Context needed | Scaffold needed |

> **Best Practice**: Snackbar ကို ပိုသုံးပါ။ Action (Undo, Retry) ပေးနိုင်ပါသည်။

---

## Custom Toast (XML)
```xml
<!-- custom_toast.xml -->
<LinearLayout
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="@drawable/toast_bg"
    android:padding="16dp"
    android:orientation="horizontal">

    <ImageView
        android:layout_width="24dp"
        android:layout_height="24dp"
        android:src="@drawable/ic_check" />

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Success!"
        android:layout_marginStart="8dp" />

</LinearLayout>
```

---

## AlertDialog

```kotlin
var showDialog by remember { mutableStateOf(false) }

if (showDialog) {
    AlertDialog(
        onDismissRequest = { showDialog = false },
        icon = { Icon(Icons.Default.Warning, null) },
        title = { Text("သတိပေးချက်") },
        text = { Text("ဤအရာကို ဖျက်ချင်ပါသလား? ပြန်မရနိုင်ပါ။") },
        confirmButton = {
            TextButton(
                onClick = { showDialog = false },
                colors = ButtonDefaults.textButtonColors(
                    contentColor = MaterialTheme.colorScheme.error
                )
            ) {
                Text("ဖျက်ပါ")
            }
        },
        dismissButton = {
            TextButton(onClick = { showDialog = false }) {
                Text("မလုပ်တော့ပါ")
            }
        }
    )
}
```

---

## Practice

1. Todo App ဖန်တီးပါ:
   - Todo ထည့်ခြင်း (TextField + Button)
   - Todo စာရင်းပြသခြင်း (LazyColumn)
   - Todo ဖျက်ခြင်း (Snackbar with Undo)
   - အတည်ပြုချက် dialog

---

## 🎉 အပိုင်း (၁) ပြီးဆုံးပါပြီ!

အခြေခံအပိုင်း ပြီးဆုံးပါပြီ! အောက်ပါအရာများကို သင်ယူပြီးဖြစ်ပါသည်:

- ✅ Android ဆိုတာဘာလဲ
- ✅ Environment setup
- ✅ Kotlin basics
- ✅ First app ဖန်တီးခြင်း
- ✅ Project structure
- ✅ Activity lifecycle
- ✅ Layouts
- ✅ Views & Widgets
- ✅ Intents
- ✅ Toast & Snackbar

➡️ [အပိုင်း (၂): အလယ်အလတ် Level သို့](../02-intermediate/11-recyclerview.md)
