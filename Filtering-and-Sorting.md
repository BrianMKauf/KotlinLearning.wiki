## Overview
* Many benefits of using functional style with collections
* Can use library functions
* Simplifies code

### Essential Functions
#### Filter
* Transform entire collections
* To filter out unwanted items in a collection
* Similar to a where clause in SQL

#### Map
* Transform a single item in a collection
* Similar to select clause in SQL
* A projection onto an outgoing item

The idea of a map is to take one incoming type and transform it into something else or can take the incoming type and transform the data within that type.


### Predicates
* Lambda that returns a boolean true or false

Examples:
* all
* any
* count
* find

## Summary
* Lists can be very large, and the code that iterates through the list eagerly create lists to hold the result of the output. This can lead to high memory usage. We can use sequences to avoid this!