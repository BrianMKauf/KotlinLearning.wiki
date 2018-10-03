## Problems with lists
* Functions such as filter and map create lists, this is fine if the lists are small, but not good if lists are massive
* If massive, we can use sequences
   * `.asSequence()`

* Sequences have terminal and non-terminal operations
* Sequences are lazily evaluated
* Evaluation does not start until terminal operation is evaluated on the sequence

## Summary 
* Prefer sequences to lists
* Lazily Evaluated
* Prefer to lists
* Like Java 8 Streams, except streams aren't available on for example.. Android