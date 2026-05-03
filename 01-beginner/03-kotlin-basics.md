# အခန်း (၃): Kotlin အခြေခံ

## Kotlin ဆိုတာ

Kotlin သည် **JetBrains** မှ ဖန်တီးထားသော **modern programming language** ဖြစ်ပြီး 2019 တွင် Google မှ Android development ၏ **official language** အဖြစ် သတ်မှတ်ခဲ့ပါသည်။

### Kotlin ကို ဘာကြောင့် သုံးသလဲ
- ✅ Java ထက် **concise** (စာကြောင်း နည်းနည်းဖြင့် ပိုလုပ်နိုင်)
- ✅ **Null safety** built-in
- ✅ **Coroutines** - async programming လွယ်ကူ
- ✅ Java နှင့် **100% interoperable**
- ✅ Google ၏ **official recommendation**

---

## Variables

### val (Immutable - ပြောင်းလဲမရ)
```kotlin
val name: String = "Android"
val age: Int = 10
val pi: Double = 3.14
```

### var (Mutable - ပြောင်းလဲနိုင်)
```kotlin
var score: Int = 0
score = 100  // ✅ OK
```

### Type Inference
```kotlin
val name = "Android"    // String type ကို compiler မှ သိရှိ
val age = 10            // Int
val pi = 3.14           // Double
```

---

## Data Types

| Type | ဖော်ပြချက် | ဥပမာ |
|---|---|---|
| `Int` | Integer | `42` |
| `Long` | Long integer | `123456789L` |
| `Float` | Float | `3.14f` |
| `Double` | Double | `3.14159` |
| `Boolean` | True/False | `true` |
| `Char` | Single character | `'A'` |
| `String` | Text | `"Hello"` |

---

## Operators

### Arithmetic Operators
```kotlin
val a = 10
val b = 3

a + b   // 13 (ပေါင်းခြင်း)
a - b   // 7 (နုတ်ခြင်း)
a * b   // 30 (မြှောက်ခြင်း)
a / b   // 3 (စားခြင်း - integer)
a % b   // 1 (အကြွင်း)
```

### Comparison Operators
```kotlin
a == b   // false (ညီမညီ)
a != b   // true (မညီ)
a > b    // true (ကြီးမကြီး)
a < b    // false (ငယ်မငယ်)
a >= b   // true (ကြီး/ညီ)
a <= b   // false (ငယ်/ညီ)
```

---

## Control Flow

### if-else
```kotlin
val age = 18

if (age >= 18) {
    println("လူကြီးဖြစ်ပါပြီ")
} else {
    println("ကလေးဖြစ်ပါသေးသည်")
}
```

### when (Switch ကဲ့သို့)
```kotlin
val day = "Monday"

when (day) {
    "Monday" -> println("တနင်္လာနေ့")
    "Tuesday" -> println("အင်္ဂါနေ့")
    "Wednesday" -> println("ဗုဒ္ဓဟူးနေ့")
    else -> println("တခြားနေ့")
}
```

---

## Loops

### for Loop
```kotlin
// 1 မှ 5 အထိ
for (i in 1..5) {
    println(i)
}

// List ဖြင့်
val fruits = listOf("Apple", "Banana", "Orange")
for (fruit in fruits) {
    println(fruit)
}
```

### while Loop
```kotlin
var i = 1
while (i <= 5) {
    println(i)
    i++
}
```

---

## Functions

### Basic Function
```kotlin
fun greet(name: String): String {
    return "Hello, $name!"
}

// သုံးခြင်း
println(greet("Android"))
```

### Single Expression Function
```kotlin
fun add(a: Int, b: Int): Int = a + b
```

### Default Parameters
```kotlin
fun greet(name: String, greeting: String = "Hello"): String {
    return "$greeting, $name!"
}

println(greet("Android"))           // Hello, Android!
println(greet("Android", "Hi"))     // Hi, Android!
```

---

## Null Safety

Kotlin တွင် **null safety** built-in ပါဝင်ပါသည်။

### Nullable Types (?)
```kotlin
var name: String = "Android"   // null ထည့်မရ
var nickname: String? = null   // null ထည့်ရ
```

### Safe Call (?.)
```kotlin
val length = nickname?.length  // null ဖြစ်ပါက null return
```

### Elvis Operator (?:)
```kotlin
val length = nickname?.length ?: 0  // null ဖြစ်ပါက 0
```

### Non-null Assert (!!)
```kotlin
val length = nickname!!.length  // null ဖြစ်ပါက exception
```

---

## Collections

### List
```kotlin
val fruits = listOf("Apple", "Banana", "Orange")
println(fruits[0])  // Apple
println(fruits.size) // 3
```

### MutableList
```kotlin
val fruits = mutableListOf("Apple", "Banana")
fruits.add("Orange")
fruits.remove("Apple")
```

### Map
```kotlin
val capitals = mapOf(
    "Myanmar" to "Naypyidaw",
    "Japan" to "Tokyo",
    "Thailand" to "Bangkok"
)
println(capitals["Myanmar"])  // Naypyidaw
```

---

## String Templates

```kotlin
val name = "Android"
val version = 14

// String template
println("Hello, $name!")
println("Android version: $version")
println("Name length: ${name.length}")
```

---

## Classes နှင့် Objects

### Basic Class
```kotlin
class Person(val name: String, var age: Int) {
    fun introduce() {
        println("ကျွန်တော့်နာမည် $name, အသက် $age နှစ်ပါ")
    }
}

// သုံးခြင်း
val person = Person("Mg Mg", 25)
person.introduce()
```

### Data Class
```kotlin
data class User(val name: String, val email: String)

val user1 = User("Mg Mg", "mg@example.com")
val user2 = User("Mg Mg", "mg@example.com")

println(user1 == user2)  // true (data class မှာ content နှိုင်းယှဥ်)
println(user1)            // User(name=Mg Mg, email=mg@example.com)
```

---

## Practice Exercise

```kotlin
// ဤ program ကို ရေးပါ:
// 1. ကျောင်းသား ၃ ယောက်၏ အမည်နှင့် အမှတ် ထည့်ပါ
// 2. ပျမ်းမျှအမှတ် တွက်ပါ
// 3. အမှတ်အမြင့်ဆုံး ကျောင်းသား ရှာပါ

data class Student(val name: String, val score: Int)

fun main() {
    val students = listOf(
        Student("Mg Mg", 85),
        Student("Hla Hla", 92),
        Student("Aung Aung", 78)
    )

    // ပျမ်းမျှ
    val average = students.map { it.score }.average()
    println("ပျမ်းမျှအမှတ်: $average")

    // အမြင့်ဆုံး
    val top = students.maxByOrNull { it.score }
    println("အမှတ်အမြင့်ဆုံး: ${top?.name} (${top?.score})")
}
```

---

## နောက်တစ်ခန်း

➡️ [အခန်း (၄): ပထမဆုံး App ဖန်တီးခြင်း](04-first-app.md)
