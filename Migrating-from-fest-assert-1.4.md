([to main page](https://github.com/alexruiz/fest-assert-2.x/wiki))

Fest is not compatible with Fest Assert 1.4, most breaking changes are minor ones thus the migration should not be difficult (maybe a little bit long).

## Breaking changes

### Major changes

* the package change, API is now in `org.fest.assertions.api`
* _onProperty_ feature is now _extractProperty_ followed by _from_

### Minor changes

* _description()_ in 1.4 becomes _descriptionText()_
* _satisfies()_ method has been replaced by _is()_ or _has()_ - pick the one you prefer
* the class you must inherit from when writing your own assertion class is now _AbstractAssert_ and the constructor parameters are inverted
* _delta()_ in 1.4 becomes _offset()_ in 2.0 (`Offset` class)
* _fail()_ method has been removed (hint you can _failBecauseExceptionWasNotThrown(exception class)_ instead (`Assertions` or `Fail` class).

## Migration detailed steps

### Migrating your own assertions

It is simple, instead of inheriting from **GenericAssert** you must inherit from **AbstractAssert**.

The parameters order in constructor is inverted :

in 1.4 :

```java
public DateTimeAssert(DateTime actual) {
    super(DateTimeAssert.class, actual);
}
```
in 2.0 :

```java
public DateTimeAssert(DateTime actual) {
    super(actual, DateTimeAssert.class);
}
```

### _fail()_ method removed

We think that when using fail in a test, one should always set a meaningful failure message, thus the removing of no arg `fail()` method.  

Since `fail()` was mainly used when expecting an exception, you can replace it by `failBecauseExceptionWasNotThrown(Exception class)`.

Executing :

```java
failBecauseExceptionWasNotThrown(FileNotFoundException.class)
```
will throw an `AssertionError` with message "Expected FileNotFoundException to be thrown"

### Migrating _**onProperty**_ usage to _**extractProperty**_ followed by _**from**_

In Fest 1.x, you write :

```java
assertThat(fellowshipOfTheRing).onProperty("name").contains("Boromir", "Gandalf", "Frodo", "Legolas");
```
In Fest 2.0 it becomes :

```java
// static import of assertThat and extractProperty
import static org.fest.assertions.api.Assertions.*;

assertThat(extractProperty("name").from(fellowshipOfTheRing)).contains("Boromir", "Gandalf", "Frodo", "Legolas")
```
We think it was more fluent and easier to read.

You can use search/replace with the regexp mentioned in [that gist](https://gist.github.com/2393444/30e0e854c943357a7a858121696e35cfe2823016).  
(It was impossible to write this regexp in Markdown, no way to escape the characters properly)


