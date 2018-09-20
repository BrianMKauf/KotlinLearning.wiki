### Functions in Kotlin:

* Don't need to be part of a class
* Are introduced with the `fun` keyword
* Can have default parameters (We are not forced to pass in default parameters)
* Can have named parameters
* Can extend existing types with extend functions


### Function Declaration:

`fun connect(addr: URI) : Boolean {
}`

### Function Expressions: 

`fun max(a: Int, b: Int): Int = if(a>b) a else b`

### Calling Kotlin method from Java File/Class

<KotlinFileName><KT>.<methodName>

For example, if you have a `Program.kt` file with a method display, you would call `ProgramKt.display()` to call the method from the Java File.

You can also use `@file:JvmName("<file-name>")` and reference the Class through the <file-name>

### Default Parameters:

`fun connect(addr: URI, useProxy: Boolean = true) : Boolean {<implement-method>}`

Will default useProxy to true if not given.

### Named Parameters:

Giving the parameter a name when we call the function.

` fun connect(addr: URI, useProxy: Boolean = true) {}

connect (URI(...), useProxy = false)`

Note: Cannot mix named and unnamed arguments.

Naming allows you to reorder the input parameters to a method, it also allows you to see which parameters are which in the method call.

### Extension Functions

Can add functions to classes not owned by you(classes we did not write)

Kotlin generates static functions from the generated extension function

Using extension functions cuts down on use of utility classes and makes code much easier to read.

` fun String.replaceMultipleWhiteSpace() : String {
     //do stuff on string(use "this" to reference the string being used on)
}
`

Now in code you can use <string>.replaceMultipleWhiteSpace() on any String!




