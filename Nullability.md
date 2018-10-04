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



