([to main page](https://github.com/joel-costigliola/assertj-core/wiki))


* [AssertJ core 1.1.0 release](#assertj-core-1.1.0)
* [AssertJ core 1.0.0 release](#assertj-core-1.0.0)


## <a name="assertj-core-1.1.0"/>AssertJ core 1.1.0 release

Release date : 2013-04-15

### New and noteworthy in 1.1.0 :

#### Extracting feature

With `extracting` you can extract values from an array/iterable elements and perform assertions on those extracted values.  
It is similar to `extractProperty` feature but is easier to use (I think), it is also able to extract properties as well as public fields while `extractProperty` can only extract properties (as its name suggests).  
Last but not least, you can **extract several public fields and properties at once**, the extracted values corresponding to the same element being grouped in a tuple.

Simple example showing how to check the names of TolkienCharacter elements in fellowshipOfTheRing list : 

```java
// "name" need to be either a property or a public field of TolkienCharacter class.
assertThat(fellowshipOfTheRing).extracting("name")
                               .contains("Boromir", "Gandalf", "Frodo", "Legolas")
                               .doesNotContain("Sauron", "Elrond");
```

Example showing how to check the name, age and race's name of each TolkienCharacter elements :  
the extracted name, age and race's name values corresponding to the same element are grouped in a tuple, thus you need to use tuples for expected values.

```java
// tuple comes from : import static org.assertj.core.api.Assertions.tuple;
assertThat(fellowshipOfTheRing).extracting("name", "age", "race.name")
                               .contains(tuple("Boromir", 37, "Man"),
                                         tuple("Sam", 38, "Hobbit"),
                                         tuple("Legolas", 1000, "Elf"));
```

This feature is a much more powerful version of `onProperty` that was introduced in Fest 1.4.

#### Error messages improvement

Error messages are now multiline to ease comparing the actual value to the expected one.

Here an example with a failing Date assertion :

```java
// failing assertion ! 
assertThat(parse("2013-01-01")).isBefore(parse("2000-01-01"));
```

In assertj-core **1.0.0**, it produces this error message :
```
expected:<2013-01-01T00:00:00> to be strictly before:<2000-01-01T00:00:00>
```

In assertj-core **1.1.0** the error message is now :
```
Expecting:
 <2013-01-01T00:00:00>
to be strictly before:
 <2000-01-01T00:00:00>
 ```

Note that involved objects are aligned to the same column to ease comparing them.

#### Complete release notes 
 
**New features**
* reintroduce onProperty feature but named it extracting 
* extracting() method should be able to extract fields
* allow extracting several fields or properties in iterable or array assertions 

**Improvements**
* Assertions error messages should be multiline for better readability

**Bugs**
* Problem with AbstractAssert.overridingErrorMessage(String newErrorMessage, Object[] args)
* All contains assertions should not throw an exception if 'actual' and 'values' are empty
 
## <a name="assertj-core-1.0.0"/>AssertJ core 1.0.0 release

Release date : 2013-03-26

**1.0.0** version is the first AssertJ release after the fork from FEST 2.0M10, here are the changes compared to FEST 2.0M10 :
 
**New features**
* github #5 Add StringAssert.containsSequence 

**Improvements**
* github #2 Make custom assertions easier to write
* github #6 Varargs for StringAssert::contains() to avoid repeating contains several times
* github #10 Add osgi metadata to MANIFEST 
* github #16 assertThat() should accept an Iterator

