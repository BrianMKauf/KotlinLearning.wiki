# Nullability

* Java often throws NullPointerException
* We typically need lots of defensive code
* Kotlin provides support for nullable types, this means only certain variables can be null


### Example: 
~~~
 boolean closeMeeting(Meeting meeting) {
    if(meeting.canClose) return meeting.close();
    return false;
  }
~~~

~~~
 fun closeMeeting(m: Meeting): Boolean {
    return if (m.canClose) m.close()
       else false
 }
~~~

In the java example, if we passed null into the function, we would get a NPE. In Kotlin, if we pass null into the function, we get a compilation error, `Null can not be a value of a non-null type meeting`.


## What if we want to pass null?
* Variable can be declared to accept null (Default is to not accept null)
    * To do this, put a ? after type name, i.e. `val m: Meeting?`
         * This says m can hold something of type Meeting or null

So, for example:

~~~
val m:Meeting? = null
m.close()
~~~

We will get the compile time error: `Only safe (?.) or non-null asserted (!!.) calls are allowed on a nullable receiver of type Meeting?`


## Assigning non-null to nullable object

~~~
val m:Meeting? = null
val newMeeting = Meeting()
newMeeting = m;
~~~

We will get a compile time error: `Type mistmatch: inferred type is Meeting? but Meeting was expected`

## Null Checking
### Safe Call
* `m?.method()`
    * Checks for null
    * Calls function only if non-null reference
### Elvis Operator
* `newMeeting = m?:Meeting()
    * This says, if m is non-null, assign m to newMeeting, otherwise create a Meeting()
* Also known as the null-coalescing operator
* Returns value or null

### Safe Cast
* `val saveable = o as? ISaveable`
    * This says, if o is of type Isaveable, then assign it to the variable saveable, if not then return null
    * Type of ISaveable must be xxx?, because it could be null
* Casts to type or returns null

### Not-Null assertions(!!)
* `m!!.close()`
   * Only used if we know something cannot be null
   * Asserts that something is not null
   * Throws NPE if it is
   * Throws at line operator is used(not later)
   * It's meant to stand out

## `let` function
* Used to avoid explicit null checks
* Useful when passing Nullable values to functions expecting non-null values


## Late initialized properties
* Sometimes values cannot be initialized when declared
* Do not want to mark them as Nullable
* Use `lateinit` instead
    * Im declaring this variable now, I don't want it to be null but I promise to initialize it before using it

# Summary
* Kotlin provides excellent support for handling nulls
* Better and safer than Java