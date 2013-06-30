([to main page](https://github.com/joel-costigliola/assertj-core/wiki))

* [AssertJ core 1.3.0 release](#assertj-core-1.3.0)
* [AssertJ core 1.2.0 release](#assertj-core-1.2.0)
* [AssertJ core 1.1.0 release](#assertj-core-1.1.0)
* [AssertJ core 1.0.0 release](#assertj-core-1.0.0)

## <a name="assertj-core-1.3.0"/>AssertJ core 1.3.0 release

Release date : 2013-06-30  
Special thanks to **William Delanoue**, **Jean Christophe Gay**, **Ted M. Young** and **Mikhail Mazursky** for their contributions.

### New and noteworthy in 1.3.0 :

#### Breaking changes

The following assertions that were deprecated since the first version (and coming from Fest Assert) have been removed, we thought that they were very unclear : 
* `areNotAtLeast`, `areNotAtMost`, `areNotExactly`
* `haveNotAtLeast`, `haveNotAtMost`, `haveNotExactly`


#### Class assertions

Class assertions have been added, let's see that with some examples :

```java
assertThat(Magical.class).isAnnotation();
assertThat(Ring.class).isNotAnnotation();
assertThat(Ring.class).hasAnnotation(Magical.class);

assertThat(TolkienCharacter.class).isNotInterface();
assertThat(Person.class).isAssignableFrom(Employee.class);

// You can check Class fields with :
// - hasFields for public fields
assertThat(TolkienCharacter.class).hasFields("age");
// - hasDeclaredFields for all declared fields (whatever field's visibility)
assertThat(TolkienCharacter.class).hasDeclaredFields("name", "race");
```

#### Complete release notes 

**Breaking changes**
* Removing assertions : `areNotAtLeast`, `areNotAtMost`, `areNotExactly`, `haveNotAtLeast`, `haveNotAtMost`, `haveNotExactly`
 
**New features**
* Introduce Class assertions *(William Delanoue)*
* New Throwables assertions : `hasCauseInstanceOf`, `hasCauseExactlyInstanceOf`, `hasRootCauseInstanceOf` and `hasRootCauseExactlyInstanceOf` *(Jean Christophe Gay)*
* Add `containsExactly` assertion for arrays (already existed for iterables) *(Jean Christophe Gay)*
* Add `containsOnlyOnce` assertion for arrays and iterables *(William Delanoue)*

**Improvements**
* Javadoc API improvements
* Provide a way to extend AssertJ existing assertions that does not break assertion chaining, see [issue 9](https://github.com/joel-costigliola/assertj-core/issues/9) for a detailed explanation *(Mikhail Mazursky)*
* Make `isNotEqualTo`, `isIn` and `isNotIn` assertions more flexible by not using generics in "expected" parameter *(Mikhail Mazursky)*
* Allow defining the extracted type of extracted values from array in `extracting` feature *(William Delanoue)*
* `assertDoesNotMatch()` String assertion should not allow object to check to be null *(Mikhail Mazursky)*

**Bugs**
* Fix `IterableAssert.startsWith` infinite loop for inifinite iterables

## <a name="assertj-core-1.2.0"/>AssertJ core 1.2.0 release

Release date : 2013-05-12  
Special thanks to **William Delanoue** and **Mikhail Mazursky** for their contributions to assertj-core 1.2.0.

### New and noteworthy in 1.2.0 :

#### Improved Map assertions

The First improvement is related to map entries, often testing map entries looks like :

```java
Map<String, String> address = ....
assertThat(address).includes(
                        MapAssert.entry("zip", "43865"),
                        MapAssert.entry("lastName", "Frazier"),
                        MapAssert.entry("state", "IA"),
                        MapAssert.entry("city", "Culloden")
                );
```

We can simplify this by getting rid of the repeated MapAssert.entry calls:

```java
 assertThat(address).containsEntry("zip", "43865")
                    .containsEntry("lastName", "Frazier")
                    .containsEntry("state", "IA")
                    .containsEntry("city", "Culloden");
```

Same thing has been done with `doesNotContainEntry`.


The second improvement is to allow checking that a Map contains multiple keys at once, so instead of :

```java
assertThat(elvesRingBearers).containsKey(nenya).containsKey(narya).containsKey(vilya);
```

you can now write :

```java
assertThat(elvesRingBearers).containsKeys(nenya, narya, vilya);
```

#### More flexible assertions

Make `isEqualTo`, `isSameAs` and `isNotSameAs` assertions more flexible by not using generics in "expected" parameter.  
It solves the following problem where an Employee class inherits from Person :
```java
Employee bill = new Employee("Bill", 50, "micro$oft");
assertThat(bill).isEqualTo(bill); // OK
// now let's view billou as a Person and not an Employee anymore
Person billou = bill;
// Before 1.2.0 version, the next line used led to a compile error as
// parameter expected type is Employee (although bill and billou are identical).
assertThat(bill).isEqualTo(billou); 
```
The only drawback is less strongly type checking but we think flexibility was more important that type checks.
Note that this is the beginning of making AssertJ more flexible, there is still work to be done in this area.

#### Complete release notes 
 
**New features**
* Introduce CharSequenceAssert to support StringBuffer, StringBuilder and all subtypes of CharSequence assertions *(Mikhail Mazursky)*
* New Iterable assertion : `doesNotContainAnyElementsOf(Iterable)` *(William Delanoue)*
* New Number assertions : `isBetween` and `isStrictlyBetween` *(William Delanoue)*

**Improvements**
* Code coverage improvements
* Make `isEqualTo`, `isSameAs` and `isNotSameAs` assertions more flexible by not using generics in "expected" parameter *(William Delanoue, Mikhail Mazursky)*
* IterableAssert `doesNotHaveDuplicates` performance enhancement (~500x faster)
* Improve Map assertions related to entries *(William Delanoue)*
* Improve Map assertions when checking several keys presence *(William Delanoue)*
* Deprecate methods that are useless to avoid misleading users *(Mikhail Mazursky)*
* Javadoc API improvements (still a lot to do ...)

**Bugs**
* Fix `containsSequence` assertion that stopped after first partial match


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

