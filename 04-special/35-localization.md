# အခန်း (၃၅): Multi-language Support (Localization)

## Localization ဆိုတာ

Localization သည် app ကို **ဘာသာစကား အမျိုးမျိုး** ဖြင့် ပြသခြင်းဖြစ်ပါသည်။

---

## String Resources

### strings.xml (Default - English)
```xml
<resources>
    <string name="app_name">My App</string>
    <string name="greeting">Hello!</string>
    <string name="login">Login</string>
    <string name="email_hint">Enter your email</string>
    <string name="welcome_message">Welcome, %s!</string>
</resources>
```

### strings.xml (Myanmar)
```xml
<!-- res/values-my/strings.xml -->
<resources>
    <string name="app_name">ကျွန်ုပ်၏ App</string>
    <string name="greeting">မင်္ဂလာပါ!</string>
    <string name="login">ဝင်ပါ</string>
    <string name="email_hint">Email ထည့်ပါ</string>
    <string name="welcome_message">ကြိုဆိုပါသည်, %s!</string>
</resources>
```

### strings.xml (Japanese)
```xml
<!-- res/values-ja/strings.xml -->
<resources>
    <string name="app_name">マイアプリ</string>
    <string name="greeting">こんにちは！</string>
    <string name="login">ログイン</string>
    <string name="email_hint">メールアドレスを入力</string>
    <string name="welcome_message">ようこそ、%sさん！</string>
</resources>
```

---

## Resource Directory Structure

```
res/
├── values/
│   └── strings.xml          ← Default (English)
├── values-my/
│   └── strings.xml          ← Myanmar
├── values-ja/
│   └── strings.xml          ← Japanese
├── values-zh/
│   └── strings.xml          ← Chinese
└── values-ko/
    └── strings.xml          ← Korean
```

---

## Compose တွင် သုံးခြင်း

```kotlin
@Composable
fun Greeting() {
    val context = LocalContext.current

    Text(stringResource(R.string.greeting))

    // With format
    Text(stringResource(R.string.welcome_message, "Mg Mg"))
}
```

---

## Plurals

```xml
<resources>
    <plurals name="items_count">
        <item quantity="one">%d item</item>
        <item quantity="other">%d items</item>
    </plurals>
</resources>
```

```kotlin
Text(
    pluralStringResource(R.plurals.items_count, count, count)
)
```

---

## Dynamic Language Change

```kotlin
class LocaleHelper {
    fun setLocale(context: Context, language: String): Context {
        val locale = Locale(language)
        Locale.setDefault(locale)

        val config = Configuration(context.resources.configuration)
        config.setLocale(locale)

        return context.createConfigurationContext(config)
    }
}

// Activity တွင်
class MainActivity : ComponentActivity() {
    override fun attachBaseContext(newBase: Context) {
        val lang = PreferenceManager.getDefaultSharedPreferences(newBase)
            .getString("language", "en") ?: "en"
        super.attachBaseContext(LocaleHelper().setLocale(newBase, lang))
    }
}
```

---

## Language Selector

```kotlin
@Composable
fun LanguageSelector(
    currentLanguage: String,
    onLanguageChange: (String) -> Unit
) {
    val languages = listOf(
        "en" to "English",
        "my" to "မြန်မာ",
        "ja" to "日本語",
        "zh" to "中文",
        "ko" to "한국어"
    )

    var expanded by remember { mutableStateOf(false) }

    Box {
        OutlinedButton(onClick = { expanded = true }) {
            Text(languages.find { it.first == currentLanguage }?.second ?: "English")
            Icon(Icons.Default.ArrowDropDown, null)
        }

        DropdownMenu(
            expanded = expanded,
            onDismissRequest = { expanded = false }
        ) {
            languages.forEach { (code, name) ->
                DropdownMenuItem(
                    text = { Text(name) },
                    onClick = {
                        onLanguageChange(code)
                        expanded = false
                    }
                )
            }
        }
    }
}
```

---

## Date & Number Formatting

```kotlin
// Date
val dateFormat = DateFormat.getDateInstance(DateFormat.LONG, Locale.getDefault())
val formatted = dateFormat.format(Date())

// Number
val numberFormat = NumberFormat.getNumberInstance(Locale.getDefault())
val formatted = numberFormat.format(1234567)  // 1,234,567

// Currency
val currencyFormat = NumberFormat.getCurrencyInstance(Locale("my", "MM"))
val formatted = currencyFormat.format(5000)  // K5,000
```

---

## Right-to-Left (RTL)

```xml
<!-- AndroidManifest.xml -->
<application
    android:supportsRtl="true">
```

```xml
<!-- res/values/styles.xml -->
<style name="AppTheme">
    <item name="android:layoutDirection">locale</item>
</style>
```

---

## Myanmar Language Specifics

### Unicode သုံးခြင်း
```xml
<!-- ✅ Unicode -->
<string name="hello">မင်္ဂလာပါ</string>

<!-- ❌ Zawgyi မသုံးပါနှင့် -->
```

### Font Support
```kotlin
// Custom Myanmar font
@Composable
fun MyanmarText(text: String) {
    val myanmarFont = FontFamily(
        Font(R.font.myanmar_font)
    )

    Text(
        text = text,
        fontFamily = myanmarFont
    )
}
```

---

## Localization Tips

- ✅ စာသားအားလုံးကို `strings.xml` ထဲတွင် ထားပါ
- ✅ Hardcoded string မသုံးပါနှင့်
- ✅ RTL support ထည့်ပါ
- ✅ Date/Number format ကို locale အလိုက် ပြောင်းပါ
- ✅ Screenshot များ ဘာသာစကားအလိုက် ရိုက်ပါ

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၃၆): CI/CD](36-cicd.md)
