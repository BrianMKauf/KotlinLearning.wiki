Kotlin does not have static methods, however, it does have singletons. We can use the `object` keyword to create these singleton, or singleton functions. We use companion object to add the equivalent of static methods.

So....

We use the `object` keyword to create a singleton. The `object` keyword defines a class and creates an instance in one go.

This object can have properties, methods, and initializers. An object defined this way cannot have a constructor.

```
object Meetings {
   var allMeetings = arrayListOf<Meeting>() 
}
```
used by....

 ` Meetings.allMeetings.add(Meeting(...))`

## Using the object keyword

```
object Courses {
   var allCourses = arrayListOf<Course>()

   fun initialize() {
      allCourses.add(Course(), "Kotlin Fundamentals"))
   }
}

```

Called by `Courses.allCourses` or `Courses.initialize()`

Beware, this can be an anti-pattern as these singletons can become hard to test and hard to reuse.

## Objects
* Can derive from other classes/interfaces
* Can be used where any instance is used

```
object CaseInsensitiveComparator : Comparator<File> {
   override fun compare(...) : Int{} 
}
```

* Can be declared inside another class

```
class Person {
   object CaseInsensitiveComparator : Comparator<File> {
      override fun compare(...) : Int{} 
   }
}
```

## Companion Objects

* Used to add static members to a class
* Used to add factory objects within a class (standard pattern from the gang of 4)

```
class Person {
   companion object {
      fun main(args: Array<String>) {...}
   }
}
```

```
class Student {
   companion object {
      fun createUndergrad(name: String): Undergraduate {...}
      fun createPostGrad(name: String): Postgraduate {...}
   }
}
```

@JVMStatic, look into this more.


## Summary
* `object` defines a standard class
    * Can implement interfaces
    * Can derive from classes
* `object` Lets us create singletons
*  `companion object` 
    * Static methods
    * Factory methods



