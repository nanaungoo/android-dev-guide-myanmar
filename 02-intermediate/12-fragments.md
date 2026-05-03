# အခန်း (၁၂): Fragment

## Fragment ဆိုတာ

Fragment သည် **Activity ၏ တစ်စိတ်တစ်ပိုင်း** ဖြစ်ပါသည်။ UI တစ်စိတ်တစ်ပိုင်းကို ကိုယ်စားပြုပါသည်။

### Fragment vs Activity

| Feature | Activity | Fragment |
|---|---|---|
| Standalone | ✅ | ❌ (Activity ထဲမှာ) |
| Reusable | ❌ | ✅ |
| Multi-pane | ❌ | ✅ |
| Back stack | ✅ | ✅ |

---

## Compose တွင် Fragment

> **Jetpack Compose သုံးပါက Fragment မလိုအပ်ပါ။** Navigation Component ဖြင့် screen များ စီမံနိုင်ပါသည်။

XML-based development အတွက် Fragment ကို ရှင်းပြပါမည်။

---

## Fragment ဖန်တီးခြင်း

```kotlin
class HomeFragment : Fragment() {

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        return inflater.inflate(R.layout.fragment_home, container, false)
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        // UI setup
        val textView = view.findViewById<TextView>(R.id.textView)
        textView.text = "Home Fragment"
    }
}
```

---

## Fragment Lifecycle

```
onAttach() → onCreate() → onCreateView() → onViewCreated()
    → onStart() → onResume() → [Running]
    → onPause() → onStop() → onDestroyView() → onDestroy() → onDetach()
```

---

## Fragment Manager

### Fragment ထည့်ခြင်း
```kotlin
supportFragmentManager.beginTransaction()
    .add(R.id.fragment_container, HomeFragment())
    .commit()
```

### Fragment ပြောင်းခြင်း
```kotlin
supportFragmentManager.beginTransaction()
    .replace(R.id.fragment_container, ProfileFragment())
    .addToBackStack(null)  // Back stack ထဲ ထည့်
    .commit()
```

### Fragment ဖျက်ခြင်း
```kotlin
supportFragmentManager.beginTransaction()
    .remove(fragment)
    .commit()
```

---

## Fragment Communication

### Interface ဖြင့်
```kotlin
// Interface သတ်မှတ်
interface OnItemClickListener {
    fun onItemClick(item: String)
}

// Fragment တွင်
class ListFragment : Fragment() {
    private var listener: OnItemClickListener? = null

    override fun onAttach(context: Context) {
        super.onAttach(context)
        listener = context as? OnItemClickListener
    }

    private fun onItemClick(item: String) {
        listener?.onItemClick(item)
    }
}

// Activity တွင်
class MainActivity : AppCompatActivity(), OnItemClickListener {
    override fun onItemClick(item: String) {
        // Handle click
    }
}
```

### ViewModel ဖြင့် (ပိုကောင်း)
```kotlin
class SharedViewModel : ViewModel() {
    val selected = MutableLiveData<String>()
}

// Fragment တွင်
val viewModel: SharedViewModel by activityViewModels()
viewModel.selected.value = "Item"
```

---

## Bottom Navigation with Fragments

```xml
<!-- activity_main.xml -->
<LinearLayout>
    <FrameLayout
        android:id="@+id/fragment_container"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1" />

    <com.google.android.material.bottomnavigation.BottomNavigationView
        android:id="@+id/bottom_nav"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:menu="@menu/bottom_nav_menu" />
</LinearLayout>
```

```kotlin
bottomNav.setOnItemSelectedListener { item ->
    when (item.itemId) {
        R.id.nav_home -> {
            replaceFragment(HomeFragment())
            true
        }
        R.id.nav_search -> {
            replaceFragment(SearchFragment())
            true
        }
        R.id.nav_profile -> {
            replaceFragment(ProfileFragment())
            true
        }
        else -> false
    }
}
```

---

## Practice

1. Bottom Navigation App ဖန်တီးပါ:
   - Home, Search, Profile fragments
   - Bottom navigation ဖြင့် ပြောင်းခြင်း
   - Fragment state save ခြင်း

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၁၃): Navigation Component](13-navigation.md)
