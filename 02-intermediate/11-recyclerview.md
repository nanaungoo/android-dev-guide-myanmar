# အခန်း (၁၁): RecyclerView

## RecyclerView ဆိုတာ

RecyclerView သည် **large dataset** များကို **efficient** စွာ ပြသရန် component ဖြစ်ပါသည်။

### ListView ထက် ပိုကောင်းသော အချက်များ
- ✅ ViewHolder pattern (memory efficient)
- ✅ Layout flexibility (List, Grid, Staggered)
- ✅ Item animations
- ✅ Click handling built-in

---

## Jetpack Compose - LazyColumn

### Basic LazyColumn
```kotlin
val items = listOf("Apple", "Banana", "Cherry", "Date", "Elderberry")

LazyColumn(
    modifier = Modifier.fillMaxSize(),
    contentPadding = PaddingValues(16.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp)
) {
    items(items) { item ->
        Card(
            modifier = Modifier.fillMaxWidth()
        ) {
            Text(
                text = item,
                modifier = Modifier.padding(16.dp)
            )
        }
    }
}
```

### LazyColumn with Index
```kotlin
LazyColumn {
    itemsIndexed(items) { index, item ->
        Text("$index: $item")
    }
}
```

---

## Custom Item Layout

```kotlin
@Composable
fun UserItem(user: User, onClick: () -> Unit) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .clickable(onClick = onClick),
        elevation = CardDefaults.cardElevation(2.dp)
    ) {
        Row(
            modifier = Modifier.padding(16.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            // Avatar
            Image(
                painter = painterResource(id = user.avatar),
                contentDescription = null,
                modifier = Modifier
                    .size(48.dp)
                    .clip(CircleShape),
                contentScale = ContentScale.Crop
            )

            Spacer(modifier = Modifier.width(16.dp))

            // Info
            Column(modifier = Modifier.weight(1f)) {
                Text(
                    text = user.name,
                    style = MaterialTheme.typography.titleMedium,
                    fontWeight = FontWeight.Bold
                )
                Text(
                    text = user.email,
                    style = MaterialTheme.typography.bodyMedium,
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )
            }

            // Arrow
            Icon(
                Icons.Default.ChevronRight,
                contentDescription = null,
                tint = MaterialTheme.colorScheme.onSurfaceVariant
            )
        }
    }
}
```

---

## Data Model

```kotlin
data class User(
    val id: Int,
    val name: String,
    val email: String,
    val avatar: Int = R.drawable.default_avatar
)
```

---

## LazyVerticalGrid

```kotlin
LazyVerticalGrid(
    columns = GridCells.Fixed(2),
    contentPadding = PaddingValues(16.dp),
    horizontalArrangement = Arrangement.spacedBy(16.dp),
    verticalArrangement = Arrangement.spacedBy(16.dp)
) {
    items(products) { product ->
        ProductCard(product)
    }
}
```

### Adaptive Grid
```kotlin
LazyVerticalGrid(
    columns = GridCells.Adaptive(minSize = 150.dp)
) {
    items(products) { product ->
        ProductCard(product)
    }
}
```

---

## Horizontal List

```kotlin
LazyRow(
    contentPadding = PaddingValues(horizontal = 16.dp),
    horizontalArrangement = Arrangement.spacedBy(12.dp)
) {
    items(categories) { category ->
        CategoryChip(category)
    }
}
```

---

## Pull to Refresh

```kotlin
var isRefreshing by remember { mutableStateOf(false) }

PullToRefreshBox(
    isRefreshing = isRefreshing,
    onRefresh = {
        isRefreshing = true
        // Refresh data
        isRefreshing = false
    }
) {
    LazyColumn {
        items(items) { item ->
            ItemRow(item)
        }
    }
}
```

---

## Sticky Headers

```kotlin
LazyColumn {
    groupedItems.forEach { (header, items) ->
        stickyHeader {
            Text(
                text = header,
                modifier = Modifier
                    .fillMaxWidth()
                    .background(MaterialTheme.colorScheme.surfaceVariant)
                    .padding(16.dp),
                fontWeight = FontWeight.Bold
            )
        }
        items(items) { item ->
            ItemRow(item)
        }
    }
}
```

---

## Practice

1. Contact List App ဖန်တီးပါ:
   - LazyColumn ဖြင့် contacts ပြသခြင်း
   - Avatar, Name, Phone number
   - Click → Detail screen
   - Search filter
2. Photo Grid App ဖန်တီးပါ:
   - LazyVerticalGrid ဖြင့် photos ပြသခြင်း
   - Pull to refresh

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၁၂): Fragment](12-fragments.md)
