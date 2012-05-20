([to main page](https://github.com/alexruiz/fest-assert-2.x/wiki))

The most up to date source for release notes is [release-notes.txt](https://github.com/alexruiz/fest-assert-2.x/blob/master/release-notes.txt), it contains a summary by version and the issues fixed for the next one.

### New in Fest Assertions 2.0M3

* Improve type safety
* Refactor custom comparators : introducing custom Comparator specific to group elements
* github#20 : new group assertions : containsAll(Iterable)
* github#16 : new BigDecimalAssert assertions : isEqualTo(String) and isEqualByComparingTo(String)

### New in Fest Assertions 2.0M3

* [Filter API on iterable/array](https://github.com/alexruiz/fest-assert-2.x/wiki/Tips-and-tricks#wiki-filters)
* Lenient Equals (allows specifying on which properties equality should be performed)
* Array and Iterable new assertion : _hasSameSizeAs_
* Increase API flexibility : ComparableAssert and AbstractAssert
* isIn() and isNotIn() assertions should take Iterable<?> instead of Collection<?>
* Improvements of error messages related to group of objects assertions

### New in Fest Assertions 2.0M2

* github#9 : Allow custom assertions to have access to their description using descriptionText()

### New in Fest Assertions 2.0M1

* `Date` assertions : 28 assertions !
* Using a custom comparator instead of `equals()` to compare objects in assertions
* `Assertions` class now exposes all assertions related API : `assertThat`, `fail` API, `entry` for Map assertions and `anyOf` condition
* Richer conditions : `has`, `are`, `areAtLeast`, `areAtMost`, ...
* OR assertions with `anyOf` conditions
* `isEqualTo` assertion improvement : when expected and actual differ and but not their description, Fest now uses a differentiating description in the error message
* `Iterable` assertions
* `InputStream` assertions
* 3 new exception assertions : `hasMessageStartingWith`, `hasMessageContaining`, `hasMessageEndingWith` 
* When an assertion fails, the exception stack is filtered to avoid showing fest stack trace elements
* New List and array assertion : `isSorted` 
* `isGreaterThan`, `isLessThan`, `isGreaterThanOrEqualTo` and `isLessThanOrEqualTo` work now with primitive wrappers
* Fail API : `fail()` method removed
* Fail API learned `failBecauseExceptionWasNotThrown(exception class)`
* New collection/array assertions : `containsNull`, `doesNotContainNull`
* New collection assertions : `isSubsetOf` 

### Features planned in Fest Assertions 2.0 (or later)

* Assertion generator for custom classes
* Xml assertions
