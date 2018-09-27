# Kotlin Learning (from the [Kotlin Documentation](https://kotlinlang.org/docs/reference/basic-syntax.html))

## Basic Syntax

### Package Definitions
* At the top of the source file
* In the form `package xx.xxx.xxx.xxx`
* They are not required to match the directory structure

### Defining Functions
* Function having two Int parameters with Int return type:
~~~
fun main.sum(a: Int, b: Int): Int {
    return a + b
}
~~~

* Function with an expression body and inferred return type:
~~~
fun main.sum(a: Int, b: Int) = a + b
~~~

* Unit (void) return type can be omitted:
~~~
fun printSum(a: Int, b: Int) {
    println("main.sum of $a and $b is ${a + b}")
}
~~~

### Defining Variables

* Assign-once or read-only local variables:
~~~
val a: Int = 1 // Immediate assignment
val b = 2      // `Int` type is inferred
val c: Int     // Type required when no initializer is provided
c = 3          // Deferred assignment
~~~

* Mutable variable:
~~~
var x = 5 // Int type is inferred
x += 1
~~~

* Top-level variables:
~~~
val PI = 3.14
var x = 0

fun incrementX() {
    x += 1
}
~~~

### Comments

* Supports end-of-line (`//`) and block (`/* xxx */`) comments
* Block comments can be nested

### String Templates

~~~
var a = 1
// Name in template
val s1 = "a is $a"

a = 2
// arbitrary expression in template
val s2 = "${s1.replace("is", "was")}, but now is $a"
~~~
### Conditional Expressions

* IF
~~~
fun main.maxOf(a: Int, b: Int): Int {
    if(a > b) {
        return a
    } else {
        return b
    }
}
~~~

~~~
fun main.maxOf(a: Int, b: Int) = if (a > b) a else b
~~~

### Nullable Values

* Return null if str does not hold an Integer:
~~~
fun parseInt(str: String): Int? {
    //...
}
~~~

* Using a function returning a nullable value:
~~~
fun printProduct(arg1: String, arg2: String) {
    val x = parseInt(arg1)
    val y = parseInt(arg2)

    // Using `x * y` yields error because they may hold nulls.
    if (x != null && y != null) {
        // x and y are automatically cast to non-nullable after null check
        println(x * y)
    }
    else {
        println("either '$arg1' or '$arg2' is not a number")
    }    
}
~~~

~~~
// ...
if (x == null) {
    println("Wrong number format in arg1: '$arg1'")
    return
}
if (y == null) {
    println("Wrong number format in arg2: '$arg2'")
    return
}

// x and y are automatically cast to non-nullable after null check
println(x * y)
~~~

~~~
var q:Question()? = Question()
q?.displayQuestion()
// This will check to see if q is null, if it is not null, it will not perform the operation(it does the null test for you)
~~~

### Type Checks and Automatic Casts

* The `is` operator checks if an expression is an instance of a type. If an immutable local variable or property is checked for a specific tyoe there's no need to cast it explicitly:

~~~
fun getStringLength(obj: Any): Int? {
    if (obj is String) {
        // `obj` is automatically cast to `String` in this branch
        return obj.length
    }

    // `obj` is still of type `Any` outside of the type-checked branch
    return null
}
~~~

~~~
fun getStringLength(obj: Any): Int? {
    if (obj !is String) return null

    // `obj` is automatically cast to `String` in this branch
    return obj.length
}
~~~

~~~
fun getStringLength(obj: Any): Int? {
    // `obj` is automatically cast to `String` on the right-hand side of `&&`
    if (obj is String && obj.length > 0) {
        return obj.length
    }

    return null
}
~~~

### For Loop

~~~
val items = listOf("apple", "banana", "kiwifruit")
for (item in items) {
    println(item)
}
~~~

~~~
val items = listOf("apple", "banana", "kiwifruit")
for (index in items.indices) {
    println("item at $index is ${items[index]}")
}
~~~

### While Loop

~~~
val items = listOf("apple", "banana", "kiwifruit")
var index = 0
while (index < items.size) {
    println("item at $index is ${items[index]}")
    index++
}
~~~

### When (Case Statement) Expression

~~~
fun describe(obj: Any): String =
    when (obj) {
        1          -> "One"
        "Hello"    -> "Greeting"
        is Long    -> "Long"
        !is String -> "Not a string"
        else       -> "Unknown"
    }
~~~

### Ranges

* Check if a number is within a range using `in`
~~~
val x = 10
val y = 9
if (x in 1..y+1) {
    println("fits in range")
}
~~~

* Check if a number is out of range
~~~
val list = listOf("a", "b", "c")

if (-1 !in 0..list.lastIndex) {
    println("-1 is out of range")
}
if (list.size !in list.indices) {
    println("list size is out of valid list indices range too")
}
~~~

* Iterating over a range
~~~
for (x in 1..5) {
    print(x)
}
~~~

* Over a Progression

~~~
for (x in 1..10 step 2) {
    print(x)
}
println()
for (x in 9 downTo 0 step 3) {
    print(x)
}
~~~

### Using Collections
* Iterating over a collection
~~~
for (item in items) {
    println(item)
}
~~~

* Checking if a collection contains an object using in operator:
~~~
when {
    "orange" in items -> println("juicy")
    "apple" in items -> println("apple is fine too")
}
~~~

* Using lambds expressions to filter and map collections: 

~~~
  val fruits = listOf("banana", "avocado", "apple", "kiwifruit")
  fruits
      .filter { it.startsWith("a") }
      .sortedBy { it }
      .map { it.toUpperCase() }
      .forEach { println(it) }
~~~

### Creating classes and their instances

~~~
val rectangle = Rectangle(5.0, 2.0) //no 'new' keyword required
val triangle = Triangle(3.0, 4.0, 5.0)
~~~
