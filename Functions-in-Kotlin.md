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

`<KotlinFileName><KT>.<methodName>`

For example, if you have a `Program.kt` file with a method display, you would call `ProgramKt.display()` to call the method from the Java File.

You can also use `@file:JvmName("<file-name>")` and reference the Class through the `<file-name>`

### Default Parameters:

`fun connect(addr: URI, useProxy: Boolean = true) : Boolean {<implement-method>}`

Will default useProxy to true if not given.

### Named Parameters:

Giving the parameter a name when we call the function.

``` 
fun connect(addr: URI, useProxy: Boolean = true) {}
connect (URI(...), useProxy = false)
```

Note: Cannot mix named and unnamed arguments.

Naming allows you to reorder the input parameters to a method, it also allows you to see which parameters are which in the method call.

### Extension Functions

Can add functions to classes not owned by you(classes we did not write)

Kotlin generates static functions from the generated extension function

Using extension functions cuts down on use of utility classes and makes code much easier to read.

```
fun String.replaceMultipleWhiteSpace() : String {
     //do stuff on string(use "this" to reference the string being used on)
}
```

Now in code you can use <string>.replaceMultipleWhiteSpace() on any String!

### Infix Functions

```
infix fun Header.plus(Header other) : Header {...}
// .....
h1, h2, h3 : Header
h3 = h1 plus h2
```

### Operator Overloading

Only predefined set of operators can be overloaded

put `operator` before infix fun


### Tail Recursive Funnction

* Use tailrec keyword
* Have correct "form"

Regular recursive function:

```
 fun fib(n: Int, a: BigInteger, b: BigInteger): BigInteger {
    return if (n==0) b else fib(n - 1, a + b, a)
} 
```

If `n` is too large, it will blow up, but you can use `tailrec` to stop it from blowing up. (Basically the compiler changes to call the method as a loop instead of itself over and over)





