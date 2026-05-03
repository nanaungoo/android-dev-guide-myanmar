# အခန်း (၁၇): RecyclerView - အဆင့်မြင့်

## Multiple ViewType

List ထဲတွင် **item အမျိုးအစား မတူ** သော layout များ ပြသခြင်း။

### Sealed Class ဖြင့်
```kotlin
sealed class ListItem {
    data class Header(val title: String) : ListItem()
    data class UserItem(val user: User) : ListItem()
    data class AdItem(val ad: Ad) : ListItem()
}
```

### Compose တွင်
```kotlin
LazyColumn {
    items(items) { item ->
        when (item) {
            is ListItem.Header -> HeaderView(item.title)
            is ListItem.UserItem -> UserCard(item.user)
            is ListItem.AdItem -> AdBanner(item.ad)
        }
    }
}
```

---

## DiffUtil (Performance)

### AsyncListDiffer
```kotlin
class UserAdapter : ListAdapter<User, UserViewHolder>(UserDiffCallback()) {
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): UserViewHolder {
        val view = LayoutInflater.from(parent.context)
            .inflate(R.layout.item_user, parent, false)
        return UserViewHolder(view)
    }

    override fun onBindViewHolder(holder: UserViewHolder, position: Int) {
        holder.bind(getItem(position))
    }
}

class UserDiffCallback : DiffUtil.ItemCallback<User>() {
    override fun areItemsTheSame(oldItem: User, newItem: User) = oldItem.id == newItem.id
    override fun areContentsTheSame(oldItem: User, newItem: User) = oldItem == newItem
}
```

### Compose တွင် DiffUtil အလိုအလျောက်
```kotlin
// Compose မှာ DiffUtil ကို automatically handle
LazyColumn {
    items(
        items = users,
        key = { it.id }  // Unique key ပေးပါ
    ) { user ->
        UserCard(user)
    }
}
```

---

## Item Click Handling

```kotlin
@Composable
fun UserList(
    users: List<User>,
    onItemClick: (User) -> Unit,
    onDeleteClick: (User) -> Unit
) {
    LazyColumn {
        items(users, key = { it.id }) { user ->
            UserCard(
                user = user,
                onClick = { onItemClick(user) },
                onDelete = { onDeleteClick(user) }
            )
        }
    }
}

@Composable
fun UserCard(
    user: User,
    onClick: () -> Unit,
    onDelete: () -> Unit
) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .clickable(onClick = onClick)
    ) {
        Row(
            modifier = Modifier.padding(16.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Column(modifier = Modifier.weight(1f)) {
                Text(user.name, fontWeight = FontWeight.Bold)
                Text(user.email, color = Color.Gray)
            }
            IconButton(onClick = onDelete) {
                Icon(Icons.Default.Delete, "Delete")
            }
        }
    }
}
```

---

## Swipe to Delete

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun SwipeToDeleteItem(
    item: User,
    onDelete: () -> Unit
) {
    val dismissState = rememberSwipeToDismissBoxState(
        confirmValueChange = {
            if (it == SwipeToDismissBoxValue.EndToStart) {
                onDelete()
                true
            } else false
        }
    )

    SwipeToDismissBox(
        state = dismissState,
        backgroundContent = {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .background(Color.Red)
                    .padding(horizontal = 20.dp),
                contentAlignment = Alignment.CenterEnd
            ) {
                Icon(Icons.Default.Delete, "Delete", tint = Color.White)
            }
        }
    ) {
        UserCard(item)
    }
}
```

---

## Drag to Reorder

```kotlin
@Composable
fun ReorderableList() {
    var items by remember { mutableStateOf(listOf("Item 1", "Item 2", "Item 3")) }

    LazyColumn {
        itemsIndexed(items) { index, item ->
            DraggableItem(
                item = item,
                index = index,
                onMove = { from, to ->
                    items = items.toMutableList().apply {
                        add(to, removeAt(from))
                    }
                }
            )
        }
    }
}
```

---

## Shimmer Loading Effect

```kotlin
@Composable
fun ShimmerItem() {
    val transition = rememberInfiniteTransition()
    val alpha by transition.animateFloat(
        initialValue = 0.2f,
        targetValue = 0.9f,
        animationSpec = infiniteRepeatable(
            animation = tween(1000),
            repeatMode = RepeatMode.Reverse
        )
    )

    Card(modifier = Modifier.fillMaxWidth()) {
        Row(modifier = Modifier.padding(16.dp)) {
            Box(
                modifier = Modifier
                    .size(48.dp)
                    .clip(CircleShape)
                    .background(Color.Gray.copy(alpha = alpha))
            )
            Spacer(modifier = Modifier.width(16.dp))
            Column {
                Box(
                    modifier = Modifier
                        .width(120.dp)
                        .height(16.dp)
                        .background(Color.Gray.copy(alpha = alpha))
                )
                Spacer(modifier = Modifier.height(8.dp))
                Box(
                    modifier = Modifier
                        .width(80.dp)
                        .height(12.dp)
                        .background(Color.Gray.copy(alpha = alpha))
                )
            }
        }
    }
}
```

---

## Pagination

```kotlin
@Composable
fun PaginatedList(
    items: List<User>,
    onLoadMore: () -> Unit,
    isLoading: Boolean
) {
    val listState = rememberLazyListState()

    LazyColumn(state = listState) {
        items(items, key = { it.id }) { user ->
            UserCard(user)
        }

        if (isLoading) {
            item {
                Box(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(16.dp),
                    contentAlignment = Alignment.Center
                ) {
                    CircularProgressIndicator()
                }
            }
        }
    }

    // Load more trigger
    val shouldLoadMore by remember {
        derivedStateOf {
            val lastVisibleItem = listState.layoutInfo.visibleItemsInfo.lastOrNull()
            lastVisibleItem != null && lastVisibleItem.index >= items.size - 3
        }
    }

    LaunchedEffect(shouldLoadMore) {
        if (shouldLoadMore && !isLoading) {
            onLoadMore()
        }
    }
}
```

---

## Practice

1. Social Feed App ဖန်တီးပါ:
   - Multiple view types (text post, image post, ad)
   - Swipe to delete
   - Pull to refresh
   - Pagination
   - Shimmer loading

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၁၈): SharedPreferences နှင့် DataStore](18-data-storage.md)
