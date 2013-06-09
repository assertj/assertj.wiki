([to main page](https://github.com/joel-costigliola/assertj-core/wiki))

As AssertJ is a fork of FEST Assert 2.0M10, migrating Fest Assert 1.4 should not be difficult (maybe a little bit long).

## Breaking changes

### Major changes

* the package change, API is now in `org.assertj.core.api`
* _onProperty_ feature has been renamed to _extracting_

### Minor changes

* `IteratorAssert` has been replaced by `IterableAssert`
* `satisfies()` method has been replaced by `is()` or `has()` - pick the more readable
* `Delta.delta()` in 1.4 becomes `offset()` in AssertJ (`Offset` class)
* `fail()` method has been removed - prefer `failBecauseExceptionWasNotThrown(exception class)`.
* make your own assertion inheriting from `AbstractAssert` (more details below)
* `description()` in 1.4 becomes `descriptionText()` in AssertJ
* `excludes()` in 1.4 becomes `doesNotContain()` in AssertJ

## Migration detailed steps

* [Migrating your own assertions](#migrating-custom-assertions)
* [`failure(String message)` replaced by `fail(String message)`](#failure-to-fail)
* [`fail()` method removed](#fail-no-params-removed)
* [Migrating `onProperty` usage to `extracting`](#onProperty-to-extracting)

----

### <a name="migrating-custom-assertions"/>Migrating your own assertions

It is simple, instead of inheriting from `GenericAssert` you must inherit from `AbstractAssert`.

The parameters order in constructor is inverted, for example :

in Fest 1.x :

```java
public DateTimeAssert(DateTime actual) {
    super(DateTimeAssert.class, actual);
}
```
in AssertJ :

```java
public DateTimeAssert(DateTime actual) {
    super(actual, DateTimeAssert.class);
}
```

----

### <a name="failure-to-fail"/> `failure(String message)` method has been replaced by `fail(String message)`  :

```java
throw failure(concat("expecting ", objectName, " value not to be null"));
```
become 
```java
Fail.fail(String.format("expecting %s value not to be null", objectName));
```

`description()` in 1.4 becomes `descriptionText()` in 2.0

----

### <a name="fail-no-params-removed"/> `fail()` method removed

We think that when using fail in a test, one should always set a meaningful failure message, thus the removing of no arg `fail()` method.  

Since `fail()` was mainly used when expecting an exception, you can replace it by `failBecauseExceptionWasNotThrown(Exception class)`.

Executing :

```java
failBecauseExceptionWasNotThrown(FileNotFoundException.class)
```
will throw an `AssertionError` with message "Expected FileNotFoundException to be thrown"

All `fail` methods are available from `Assertions` or `Fail` class.

----

### <a name="onProperty-to-extracting"/> Migrating `onProperty` usage to`extracting`

In FEST 1.x, you would write :

```java
assertThat(fellowshipOfTheRing).onProperty("name").contains("Gandalf", "Frodo", "Legolas");
```
In AssertJ, it becomes :

```java
assertThat(fellowshipOfTheRing).extracting("name").contains("Gandalf", "Frodo", "Legolas");
```

In AssertJ, `extracting` is able to read both property and field with the given name (in Fest only property is supported).






