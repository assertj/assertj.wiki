([to main page](https://github.com/alexruiz/fest-assert-2.x/wiki))
## Main features

### Features available in Fest Assertions 2.0M1

* _Date_ assertions : 28 assertions !
* Using a custom comparator instead of _equals()_ to compare objects in assertions
* _Assertions_ class now exposes all assertions related API : _assertThat_, _fail_ API, _entry_ for Map assertions and _anyOf_ condition
* Richer conditions : _has_, _are_, _areAtLeast_, _areAtMost_, ...
* OR assertions with _anyOf_ conditions
* _isEqualTo_ assertion improvement : when expected and actual differ and but not their description, Fest now uses a differentiating description in the error message
* _Iterable_ assertions
* _InputStream_ assertions
* 3 new exception assertions : _hasMessageStartingWith_, _hasMessageContaining_, _hasMessageEndingWith_ 
* When an assertion fails, the exception stack is filtered to avoid showing fest stack trace elements
* New List and array assertion : _isSorted_ 
* _isGreaterThan_, _isLessThan_, _isGreaterThanOrEqualTo_ and _isLessThanOrEqualTo_ work now with primitive wrappers
* Fail API : _fail()_ method removed
* Fail API learned _failBecauseExceptionWasNotThrown(exception class)_
* New collection/array assertions : _containsNull_, _doesNotContainNull_
* New collection assertions : _isSubsetOf_ 

### Features planned in Fest Assertions 2.0 (or later)

* Filter API on collection/array 
* Assertion generator for custom classes
* Xml assertions
* Lenient equals assertion
* Array and Collection new assertion : hasSameSizeAs
