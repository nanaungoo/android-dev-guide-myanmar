# အခန်း (၉): Intent ဆိုတာဘာလဲ

## Intent ဆိုတာ

Intent သည် **component များကြား ဆက်သွယ်ခြင်း** ဖြစ်ပါသည်။ Activity, Service, BroadcastReceiver များကို trigger လုပ်ရန် သုံးပါသည်။

### Intent အမျိုးအစားများ

| Type | ဖော်ပြချက် |
|---|---|
| **Explicit Intent** | Component တိကျစွာ သတ်မှတ်ခြင်း |
| **Implicit Intent** | Action ဖြင့် ရှာခြင်း (system မှ ရွေးပေး) |

---

## Explicit Intent

Activity တစ်ခုမှ တစ်ခုသို့ တိကျစွာ navigate ခြင်း။

```kotlin
// MainActivity မှ SecondActivity သို့
val intent = Intent(context, SecondActivity::class.java)
context.startActivity(intent)
```

### Data ပို့ခြင်း
```kotlin
// ပို့ခြင်း
val intent = Intent(context, SecondActivity::class.java).apply {
    putExtra("USER_NAME", "Mg Mg")
    putExtra("USER_AGE", 25)
}
context.startActivity(intent)

// လက်ခံခြင်း (SecondActivity)
val name = intent.getStringExtra("USER_NAME") ?: ""
val age = intent.getIntExtra("USER_AGE", 0)
```

### Result ပြန်ခြင်း
```kotlin
// First Activity
val launcher = rememberLauncherForActivityResult(
    contract = ActivityResultContracts.StartActivityForResult()
) { result ->
    if (result.resultCode == RESULT_OK) {
        val data = result.data?.getStringExtra("result")
    }
}

Button(onClick = {
    launcher.launch(Intent(context, SecondActivity::class.java))
}) {
    Text("Open Second")
}

// Second Activity
setResult(RESULT_OK, Intent().apply {
    putExtra("result", "Done!")
})
finish()
```

---

## Implicit Intent

System မှ သင့်တော်သော app ကို ရွေးပေးခြင်း။

### Browser ဖွင့်ခြင်း
```kotlin
val intent = Intent(Intent.ACTION_VIEW, Uri.parse("https://www.google.com"))
context.startActivity(intent)
```

### Email ပို့ခြင်း
```kotlin
val intent = Intent(Intent.ACTION_SENDTO).apply {
    data = Uri.parse("mailto:")
    putExtra(Intent.EXTRA_EMAIL, arrayOf("test@example.com"))
    putExtra(Intent.EXTRA_SUBJECT, "Subject")
    putExtra(Intent.EXTRA_TEXT, "Message body")
}
context.startActivity(intent)
```

### Phone Call
```kotlin
val intent = Intent(Intent.ACTION_DIAL, Uri.parse("tel:+959123456789"))
context.startActivity(intent)
```

### SMS ပို့ခြင်း
```kotlin
val intent = Intent(Intent.ACTION_SENDTO, Uri.parse("smsto:+959123456789")).apply {
    putExtra("sms_body", "Hello!")
}
context.startActivity(intent)
```

### Map ဖွင့်ခြင်း
```kotlin
val intent = Intent(Intent.ACTION_VIEW, Uri.parse("geo:16.8661,96.1951?q=Yangon"))
context.startActivity(intent)
```

### Share
```kotlin
val intent = Intent(Intent.ACTION_SEND).apply {
    type = "text/plain"
    putExtra(Intent.EXTRA_TEXT, "Check out this app!")
}
context.startActivity(intent)
```

### Camera
```kotlin
val intent = Intent(MediaStore.ACTION_IMAGE_CAPTURE)
context.startActivity(intent)
```

---

## Intent Filters

Implicit intents ကို handle လုပ်ရန် AndroidManifest.xml တွင် intent-filter ထည့်ပါ။

```xml
<activity android:name=".ShareActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.SEND" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:mimeType="text/plain" />
    </intent-filter>
</activity>
```

---

## Pending Intent

Background မှ intent ကို execute လုပ်ရန်:
```kotlin
val intent = Intent(context, MainActivity::class.java)
val pendingIntent = PendingIntent.getActivity(
    context, 0, intent,
    PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
)

// Notification တွင် သုံးခြင်း
```

---

## Practice

1. Contact List App ဖန်တီးပါ:
   - Contact စာရင်းပြသော screen
   - Contact နှိပ်ပါက Detail screen သို့ explicit intent
   - Call button → phone dialer implicit intent
   - Email button → email implicit intent
   - Share button → share implicit intent

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၁၀): Toast နှင့် Snackbar](10-toast-snackbar.md)
