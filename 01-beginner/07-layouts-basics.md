# အခန်း (၇): Layouts အခြေခံ

## Layout ဆိုတာ

Layout သည် UI elements များကို **screen ပေါ်တွင် စီစဥ်ခြင်း** ဖြစ်ပါသည်။

> **မှတ်ချက်**: ဒီ guide မှာ **Jetpack Compose** ကို အဓိက သုံးပါမည်။ XML layouts ကိုလည်း ရှင်းပြပါမည်။

---

## Jetpack Compose Layouts

### Column (ဒေါင်လိုက် စီခြင်း)
```kotlin
Column(
    modifier = Modifier.fillMaxSize(),
    verticalArrangement = Arrangement.Center,
    horizontalAlignment = Alignment.CenterHorizontally
) {
    Text("First")
    Text("Second")
    Text("Third")
}
```

### Row (အလျားလိုက် စီခြင်း)
```kotlin
Row(
    modifier = Modifier.fillMaxWidth(),
    horizontalArrangement = Arrangement.SpaceEvenly,
    verticalAlignment = Alignment.CenterVertically
) {
    Text("Left")
    Text("Center")
    Text("Right")
}
```

### Box (ထပ်စီခြင်း)
```kotlin
Box(
    modifier = Modifier.fillMaxSize(),
    contentAlignment = Alignment.Center
) {
    Text("Center")
}
```

---

## Modifier

Modifier သည် **appearance နှင့် behavior** ကို ပြောင်းလဲရန် သုံးပါသည်။

### အသုံးများသော Modifiers

```kotlin
// Size
Modifier.fillMaxSize()          // အပြည့်
Modifier.fillMaxWidth()         // အကျယ်အပြည့်
Modifier.fillMaxHeight()        // အမြင့်အပြည့်
Modifier.width(200.dp)          // အကျယ် 200dp
Modifier.height(100.dp)         // အမြင့် 100dp
Modifier.size(100.dp)           // 100x100

// Padding
Modifier.padding(16.dp)         // အစွန်း 4 ဘက်
Modifier.padding(horizontal = 16.dp, vertical = 8.dp)

// Background
Modifier.background(Color.Red)
Modifier.background(Color.Gray, RoundedCornerShape(8.dp))

// Clickable
Modifier.clickable { /* onClick */ }

// Border
Modifier.border(1.dp, Color.Black, RoundedCornerShape(8.dp))

// Chain (ပေါင်းသုံးခြင်း)
Modifier
    .fillMaxWidth()
    .padding(16.dp)
    .background(Color.White)
    .clickable { /* ... */ }
```

---

## Spacer

Elements ကြား **space** ထားရန်:
```kotlin
Column {
    Text("First")
    Spacer(modifier = Modifier.height(16.dp))
    Text("Second")
}
```

---

## Scrollable Content

### Vertical Scroll
```kotlin
Column(
    modifier = Modifier.verticalScroll(rememberScrollState())
) {
    repeat(50) {
        Text("Item $it")
    }
}
```

### LazyColumn (Performance ပိုကောင်း)
```kotlin
LazyColumn {
    items(100) { index ->
        Text("Item $index")
    }
}
```

### LazyRow
```kotlin
LazyRow {
    items(50) { index ->
        Card(modifier = Modifier.padding(8.dp)) {
            Text("Card $index")
        }
    }
}
```

---

## Card

```kotlin
Card(
    modifier = Modifier
        .fillMaxWidth()
        .padding(16.dp),
    shape = RoundedCornerShape(12.dp),
    elevation = CardDefaults.cardElevation(4.dp)
) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text("Card Title", style = MaterialTheme.typography.titleLarge)
        Spacer(modifier = Modifier.height(8.dp))
        Text("Card content goes here.")
    }
}
```

---

## Scaffold

Scaffold သည် **basic layout structure** ပေးပါသည်။

```kotlin
Scaffold(
    topBar = {
        TopAppBar(
            title = { Text("My App") },
            colors = TopAppBarDefaults.topAppBarColors(
                containerColor = MaterialTheme.colorScheme.primary
            )
        )
    },
    floatingActionButton = {
        FloatingActionButton(onClick = { /* ... */ }) {
            Icon(Icons.Default.Add, "Add")
        }
    },
    bottomBar = {
        BottomAppBar {
            // Bottom navigation
        }
    }
) { paddingValues ->
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(paddingValues)
    ) {
        Text("Content here")
    }
}
```

---

## XML Layouts (ရိုးရာ)

### LinearLayout
```xml
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello" />

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Click Me" />

</LinearLayout>
```

### ConstraintLayout
```xml
<androidx.constraintlayout.widget.ConstraintLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

---

## Practice

1. Profile Card UI ဖန်တီးပါ:
   - Profile image (Circle)
   - Name, Email, Phone
   - Edit button
2. Card ကို center တွင် ထားပါ
3. Material Design 3 အရောင်များ သုံးပါ

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၈): Views နှင့် Widgets](08-views-widgets.md)
