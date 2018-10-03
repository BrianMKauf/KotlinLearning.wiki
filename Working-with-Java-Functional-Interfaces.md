## Passing Lambdas to Java Methods
* Many Java method expect a functional interface (Runnable, Callable, etc..)
* Prior to Java 8, we would pass an anonymous object
* Since Java 8, we can pass Lambdas
* Kotlin Lambdas are interoperable

## SAM Constructors (Single Abstract Method)
* When compiler cannot explicitly convert lambda to functional interface
* Compiler generated function
* Useful when returning Lambda from method call


## Summary
* Very easy to pass lambdas to Java methods
* If it is difficult to pass lambda to method, you can use SAM constructor


