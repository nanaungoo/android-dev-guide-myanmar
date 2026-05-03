# အခန်း (၈): Views နှင့် Widgets

## Compose UI Components

### Text
```kotlin
// Basic Text
Text("Hello, World!")

// Styled Text
Text(
    text = "Title",
    style = MaterialTheme.typography.headlineLarge,
    color = MaterialTheme.colorScheme.primary,
    fontWeight = FontWeight.Bold,
    textAlign = TextAlign.Center,
    modifier = Modifier.fillMaxWidth()
)

// Selectable Text
Text(
    text = "ကူးယူနိုင်သော text",
    modifier = Modifier.selectableText()
)
```

### TextField
```kotlin
var text by remember { mutableStateOf("") }

// Outlined TextField
OutlinedTextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("အမည်") },
    placeholder = { Text("သင့်နာမည် ထည့်ပါ") },
    leadingIcon = { Icon(Icons.Default.Person, null) },
    modifier = Modifier.fillMaxWidth()
)

// Filled TextField
TextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("အမည်") }
)
```

### Button
```kotlin
// Basic Button
Button(onClick = { /* ... */ }) {
    Text("နှိပ်ပါ")
}

// Outlined Button
OutlinedButton(onClick = { /* ... */ }) {
    Text("Cancel")
}

// Text Button
TextButton(onClick = { /* ... */ }) {
    Text("Learn More")
}

// Icon Button
IconButton(onClick = { /* ... */ }) {
    Icon(Icons.Default.Favorite, "Favorite")
}

// FilledTonal Button
FilledTonalButton(onClick = { /* ... */ }) {
    Text("Tonal")
}
```

### Image
```kotlin
// Drawable resource
Image(
    painter = painterResource(id = R.drawable.my_image),
    contentDescription = "Description",
    modifier = Modifier.size(200.dp),
    contentScale = ContentScale.Crop
)

// Circle Image
Image(
    painter = painterResource(id = R.drawable.avatar),
    contentDescription = "Avatar",
    modifier = Modifier
        .size(100.dp)
        .clip(CircleShape),
    contentScale = ContentScale.Crop
)

// Async Image (URL)
AsyncImage(
    model = "https://example.com/image.jpg",
    contentDescription = null,
    modifier = Modifier.fillMaxWidth()
)
```

---

## Icons

```kotlin
// Material Icons
Icon(Icons.Default.Home, contentDescription = "Home")
Icon(Icons.Default.Search, contentDescription = "Search")
Icon(Icons.Default.Settings, contentDescription = "Settings")
Icon(Icons.Default.Person, contentDescription = "Profile")
Icon(Icons.Default.ArrowBack, contentDescription = "Back")

// Filled Icons
Icon(Icons.Filled.Favorite, contentDescription = "Favorite")

// Outlined Icons
Icon(Icons.Outlined.Home, contentDescription = "Home")
```

---

## Checkbox နှင့် Radio Button

### Checkbox
```kotlin
var checked by remember { mutableStateOf(false) }

Row(verticalAlignment = Alignment.CenterVertically) {
    Checkbox(
        checked = checked,
        onCheckedChange = { checked = it }
    )
    Text("သဘောတူပါသည်")
}
```

### Radio Button
```kotlin
var selected by remember { mutableStateOf(0) }

Column {
    Row(verticalAlignment = Alignment.CenterVertically) {
        RadioButton(
            selected = selected == 0,
            onClick = { selected = 0 }
        )
        Text("Option 1")
    }
    Row(verticalAlignment = Alignment.CenterVertically) {
        RadioButton(
            selected = selected == 1,
            onClick = { selected = 1 }
        )
        Text("Option 2")
    }
}
```

### Switch
```kotlin
var enabled by remember { mutableStateOf(false) }

Row(verticalAlignment = Alignment.CenterVertically) {
    Text("Dark Mode")
    Spacer(modifier = Modifier.weight(1f))
    Switch(
        checked = enabled,
        onCheckedChange = { enabled = it }
    )
}
```

---

## Slider နှင့် Progress

### Slider
```kotlin
var value by remember { mutableFloatStateOf(0.5f) }

Column {
    Text("Volume: ${(value * 100).toInt()}%")
    Slider(
        value = value,
        onValueChange = { value = it }
    )
}
```

### Progress Indicator
```kotlin
// Linear
LinearProgressIndicator(progress = { 0.7f })

// Circular
CircularProgressIndicator()

// Indeterminate
LinearProgressIndicator()
```

---

## Dialog

```kotlin
var showDialog by remember { mutableStateOf(false) }

if (showDialog) {
    AlertDialog(
        onDismissRequest = { showDialog = false },
        title = { Text("အတည်ပြုချက်") },
        text = { Text("ဤအရာကို ဖျက်ချင်ပါသလား?") },
        confirmButton = {
            TextButton(onClick = { showDialog = false }) {
                Text("ဟုတ်ကဲ့")
            }
        },
        dismissButton = {
            TextButton(onClick = { showDialog = false }) {
                Text("မလုပ်တော့ပါ")
            }
        }
    )
}

Button(onClick = { showDialog = true }) {
    Text("ဖျက်ပါ")
}
```

---

## Dropdown Menu

```kotlin
var expanded by remember { mutableStateOf(false) }
var selected by remember { mutableStateOf("ရွေးပါ") }
val options = listOf("Option 1", "Option 2", "Option 3")

Box {
    OutlinedButton(onClick = { expanded = true }) {
        Text(selected)
    }
    DropdownMenu(
        expanded = expanded,
        onDismissRequest = { expanded = false }
    ) {
        options.forEach { option ->
            DropdownMenuItem(
                text = { Text(option) },
                onClick = {
                    selected = option
                    expanded = false
                }
            )
        }
    }
}
```

---

## Tooltip နှင့် Badge

### Badge
```kotlin
BadgedBox(
    badge = {
        Badge { Text("3") }
    }
) {
    Icon(Icons.Default.Notifications, "Notifications")
}
```

---

## Practice

1. Login Form UI ဖန်တီးပါ:
   - Email TextField (leading icon)
   - Password TextField (visibility toggle)
   - Remember me checkbox
   - Login button
   - Forgot password text button
2. Form validation ထည့်ပါ

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၉): Intent ဆိုတာဘာလဲ](09-intents.md)
