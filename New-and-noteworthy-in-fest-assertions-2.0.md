Main features :

* Date assertions : 28 assertions !
* Using a custom comparator instead of equals() to compare objects in assertions
* Single entry point for all assertions features from Assertions class : assertThat, fail API, entry for Map assertions and anyOf condition
* Richer conditions : anyOf, has, are, areAtLeast, areAtMost, ...
* Iterable assertions
* InputStream assertions
* 3 new exception assertions : hasMessageStartingWith, hasMessageContaining, hasMessageEndingWith 
* When an assertion, the exception stack is filtered to avoid showing fest stack trace elements
* New List and array assertion : isSorted 
* isGreaterThan, isLessThan, isGreaterThanOrEqualTo and isLessThanOrEqualTo works now with primitive wrappers
* fail API : fail() method removed
* fail API learned failBecauseExceptionWasNotThrown(exception class) 
* New collection/array assertions : containsNull, doesNotContainNull
* New collection assertions : isSubsetOf 
