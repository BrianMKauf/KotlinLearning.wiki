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

*** Need to research this more for a better example ***

### Properties

## Classes

### **final** by default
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

* supports abstract classes
* various modifiers we can apply
* Sealed Classes(Enums on steroids)
* Constructors
* Data Classes
