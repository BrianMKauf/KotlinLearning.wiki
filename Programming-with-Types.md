## Interfaces

```
interface Time {
    fun setTime(hours: Int, mins: Int = 0, secs: Int = 0)
}
```
### Basic Definitions

Don't use the public keyword on the interface, it is public by default. Default behavior of classes is public.

When implementing, use `:` for implement. (Use `:` for implement and extend)

i.e. ` class YetiTime : Time`

All methods that are implemented from an interface must use the `override` when calling the function.

i.e.
```
class YetiTime : Time {
    override fun setTime(hours: Int, mins: Int, secs: Int) {}
}
```

### Default Methods

Default methods can be created, like java 8. 

i.e. within the interface:
```
fun setTime(time: KevinTime) = setTime(time.hours)
```


If two interfaces are implemented, and both have defaulted methods with the same name, you must override the method. You can then call the method with super, i.e. 

`super<class>.methodName()`

**Need to research this more for a better example**

## Classes

### Properties
*  methods are also final
* You can use the keyword `open` to show a class can be derived from
* You can use the keyword `open` on a method to show it can be overridden

```
open class Person {
   var firstName: String = ""
   var lastName: String = ""

   open fun getName() : String = "$firstName $lastName"
}

// The brackets tell it to call Person's default constructor
// If Person does not have the open keyword, it will fail
class Student : Person() {
   // If getName does not have the `open` keyword, it will fail
   override fun getName() : String"return ""}
}
```

### Abstract classes

```
abstract class Person { // Class is abstract
   abstract fun getName() // getName must be implemented
   open fun workHard(){} // workHard may be overridden
   fun goOnHoliday(){} // goOnHoliday cannot be overriden
}
```

### Modifiers

Kotlin makes everything public by default(kotlin does not use packages for visibility scoping)

But it does have `internal`. This makes it visible to everything within that module.

## Sealed Classes(Enums on steroids)

* Used to restrict class Hierarchies


For example, only classes within sealed class can derive from event

```
sealed class Event {
   class SendEvent(id: Int, to: String) : Event()
   class ReceiveEvent(id: Int, from: String) : Event()
}

fun handle(e: Event) = when(e) {
   is SendEvent -> print(e.to)
   is ReceiveEvent -> print(e.from)
}

```
 
OR 

```
sealed class PersonEvent {
   class Awake : PersonEvent()
   class Asleep : PersonEvent()
   class Eating(val food: String) : PersonEvent()
}

fun handlePersonEvent(event: PersonEvent) {
   when(event) {
      is PersonEvent.Awake -> println("Awake")
      is PersonEvent.Asleep -> println("Asleep")
      is PersonEvent.Eating -> println(event.food)
   }
}
```

## Constructors

* Can set `primary constructor` when you declare the class (within the parenthesis in the class definition)


` open class Person(val name: String)`
` val kevin = Person("Kevin")`

* You can also use the init method to set parameters within the class.

```
open class Person(name: String) {
   val name: String
   init {
      this.name = name
   }
}

open class Person(_name: String) {
   val name = _name
}

```

### Secondary Constructors
* Use the constructor keyword

In class : `constructor(name: String, age: Int) : this(name)`

You can have a body, omitted in this example.

However, we prefer to use default values in constructors in Kotlin.

`open class Person(name: String, age = 0) {}`

### Calling 

#### Superclass

```
class Student(name: String): Person(name)
```

```
class Student: Person {
   constructor(name: String) : super(name)
}
```

#### Private Constructors (Usually used to inhibit construction, i.e. to create a singleton)


**Revisit**

## Data Classes

* Provide a convenient way to override equals, hashCode, and toString
* Typically immutable classes
* Kotlin also generates 'copy' method

```
data class Meeting(val name: String, val location: String)
val aMeeting = Meeting("A Meeting", "London")
val anotherMeeting = aMeeting.copy(location = "New York")
```

Random Note: In Kotlin `==` calls down to `.equals()`


## Summary

* Interfaces can have default methods
* Classes similar in many ways to Java
* Constructors part of class definition
* Constructors can take default parameters
* Classes are final by default
* sealed classes restricts hierarchy
* Dara classes simplify some basics (provide toString, hashCode, equals methods)