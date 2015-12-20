([to main page](https://github.com/joel-costigliola/assertj-core/wiki))

Here's some tips we are using to make writing tests easier and more elegant.  
**Please share your tips with us, this page can be edited by everybody !**

## Tips 

* [IDE configuration to directly get `assertThat` in code completion](#ide-automatic-static-import)
* [Exception assertions best practices](#exception-assertion)
* [Assertions on extracted properties/fields of an iterable/array](#extracted-properties-assertion)
* [Using a custom comparison strategy in assertions](#custom-comparison-strategy)
* [filtering a group of objects before making assertions](#filters)
* [Using String assertions on the content of a file](#file-content-string-assertions)

***

### <a name="ide-automatic-static-import"/>How to configure your IDE to directly get `assertThat` with code completion ?

The idea is to start typing _asser_ and let code completion suggest you _assertThat_ from AssertJ (and not the one from Hamcrest !).

**Eclipse**

1. In Eclipse, go to : preferences > Java > Editor > Content assist > Favorites > New Type  
1. Enter : org.assertj.core.api.Assertions  
1. You should see : org.assertj.core.api.Assertions.* in a the list.

**IntelliJ**

1. In IntelliJ, go to : File > Settings > Editor > Auto Import
1. In Java, enable 'Add unambiguous imports on the fly'
1. In excludes, add 'org.junit.Assert.assertThat'

***

### <a name="exception-assertion"/>Exception assertions best practices

The goal here is to assert that an exception has been thrown and that exception is the one expected.

1. Put the code to should throw in a try-catch.
1. Call a `fail` method immediately after the code that should throw an exception, so that if exception is not thrown, the test will fail.
1. Make assertions on the caught exception

Note that `fail` method can statically imported from Assertions class

Example taken from [FailUsageExamples](https://github.com/joel-costigliola/assertj-examples/blob/master/assertions-examples/src/test/java/org/assertj/examples/FailUsageExamples.java) in [assertj-example](https://github.com/joel-costigliola/assertj-examples) project :

```java
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.fail;
import static org.assertj.core.api.Assertions.failBecauseExceptionWasNotThrown;

...

assertThat(fellowshipOfTheRing).hasSize(9);

// here's the typical pattern to use Fail :
try {
  fellowshipOfTheRing.get(9); // argggl !
  // we should not arrive here => use fail to expresses that
  // if IndexOutOfBoundsException was not thrown, test would fail the specified message 
  fail("IndexOutOfBoundsException expected because fellowshipOfTheRing has only 9 elements");
} catch (IndexOutOfBoundsException e) {
  assertThat(e).hasMessage("Index: 9, Size: 9");
}

// Warning : don't catch Throwable in catch clause as it would also catch AssertionError thrown by fail method

// another way to do the same thing 
try {
  fellowshipOfTheRing.get(9); // argggl !
  // if IndexOutOfBoundsException was not thrown, test would fail with message : 
  // "Expected IndexOutOfBoundsException to be thrown"
  failBecauseExceptionWasNotThrown(IndexOutOfBoundsException.class);
} catch (IndexOutOfBoundsException e) {
  assertThat(e).hasMessage("Index: 9, Size: 9");
}
```

***

### <a name="wiki-extracted-properties-assertion"/>Assertions on extracted properties/fields of an iterable/array

Let's say you have queried some service/dao and got a list (or an array) of TolkienCharacter, to check the results, you have to build the expected TolkienCharacters, which can be a lot of work !  

```java
List<TolkienCharacter> fellowshipOfTheRing = tolkienDao.findHeroes();  // frodo, sam, aragorn ... 

// need to build expected frodo and aragorn expected TolkienCharacter.
assertThat(fellowshipOfTheRing).contains(frodo, aragorn)
```

Instead, it would be nice if you could only check one or several fields/properties of TolkienCharacter list elements.

Well you can do it but you need to extract the fields/properties before performing your assertions, something like :

```java
// extract the names ...
List<String> names = new ArrayList<String>();
for (TolkienCharacter tolkienCharacter : fellowshipOfTheRing) {
  names.add(tolkienCharacter.getName());
}
// ... and finally assert something
assertThat(names).contains("Boromir", "Gandalf", "Frodo", "Legolas");
```

It is too much work to have to extract fields or properties, so we are taking care of that for you, see below :

Simple example showing how to check the names of TolkienCharacter elements in fellowshipOfTheRing list : 

```java
// "name" need to be either a property or a public field of TolkienCharacter class.
assertThat(fellowshipOfTheRing).extracting("name")
                               .contains("Boromir", "Gandalf", "Frodo", "Legolas")
                               .doesNotContain("Sauron", "Elrond");
```

But there is more ! You can extract several values, see below how to check the name, age and race's name of each TolkienCharacter elements : 
(the extracted name, age and race's name values corresponding to the same element are grouped in a tuple, thus you need to use tuples for expected values)

```java
// tuple comes from : import static org.assertj.core.api.Assertions.tuple;
// race.name is a nested property
assertThat(fellowshipOfTheRing).extracting("name", "age", "race.name")
                               .contains(tuple("Boromir", 37, "Man"),
                                         tuple("Sam", 38, "Hobbit"),
                                         tuple("Legolas", 1000, "Elf"));
```

See more examples in test method `iterable_assertions_on_extracted_property_values_example` in [IterableAssertionsExamples.java](https://github.com/joel-costigliola/assertj-examples/blob/master/src/test/java/org/assertj/examples/IterableAssertionsExamples.java) from [assertj-examples](https://github.com/joel-costigliola/assertj-examples/) project.

Note that `extracting` feature is similar to than `extractProperty`, the only advantage of `extractProperty` is strong typing

```java
assertThat(extractProperty("id").from(fellowshipOfTheRing)).contains(1L, 2L, 3L);
// to be more type safe, you can define the property type with extractProperty second parameter
assertThat(extractProperty("id", Long.class).from(fellowshipOfTheRing)).contains(1L, 2L, 3L);
```

***

### <a name="wiki-custom-comparison-strategy"/>Using a custom comparison strategy in assertions

Sometime you want to compare objects with another strategy than `equals` method, this is possible in AssertJ thanks to two methods :
* `usingComparator(Comparator)` : concerns object under assertion
* `usingElementComparator(Comparator)` : concerns elements of iterable/array under assertion

**usingComparator(Comparator)** example :

```java
// frodo and sam are instances of Character with Hobbit race (obviously :), they are not equal ... 
assertThat(frodo).isNotEqualTo(sam); 
// ... but if we compare race only, they are (raceComparator implements Comparator<Character>) 
assertThat(frodo).usingComparator(raceComparator).isEqualTo(sam); 
```
**usingElementComparator(Comparator)** example :

```java
// standard comparison : the fellowshipOfTheRing includes Gandalf but not Sauron (believe me) ...
assertThat(fellowshipOfTheRing).contains(gandalf).doesNotContain(sauron);

// ... but if we compare race only, Sauron is in fellowshipOfTheRing (he's a Maia like Gandalf)
assertThat(fellowshipOfTheRing).usingElementComparator(raceComparator).contains(sauron);
```

***

### <a name="filters"/>Filtering a group of objects before making assertions

Filtering can be done on arrays or iterables, filters criteria are expressed by :
* a Condition 
* some operation on property of array/iterable elements

Let's see both options on some examples taken from [FilterExamples](https://github.com/joel-costigliola/assertj-examples/blob/master/src/test/java/org/assertj/examples/FilterExamples.java) from [assertj-examples](https://github.com/joel-costigliola/assertj-examples/) project.

**Filtering on extracted properties values**

```java
// with(property).equalsTo(someValue) works by instrospection on specified property
assertThat(filter(fellowshipOfTheRing).with("race").equalsTo(HOBBIT).get())
          .containsOnly(sam, frodo, pippin, merry);
// same thing - shorter way
assertThat(filter(fellowshipOfTheRing).with("race", HOBBIT).get())
          .containsOnly(sam, frodo, pippin, merry);

// nested property are supported
assertThat(filter(fellowshipOfTheRing).with("race.name").equalsTo("Man").get())
          .containsOnly(aragorn, boromir);

// you can apply different comparison
assertThat(filter(fellowshipOfTheRing).with("race").notIn(HOBBIT, MAN).get())
          .containsOnly(gandalf, gimli, legolas);
assertThat(filter(fellowshipOfTheRing).with("race").in(MAIA, MAN).get())
          .containsOnly(gandalf, boromir, aragorn);
assertThat(filter(fellowshipOfTheRing).with("race").notEqualsTo(HOBBIT).get())
          .contains(gandalf, boromir, gimli,aragorn, legolas);

// you can chain multiple filter criteria 
assertThat(filter(fellowshipOfTheRing).with("race").equalsTo(MAN)
                                      .and("name").notEqualsTo("Boromir").get())
                                      .contains(aragorn);
}
```

**Filtering with Condition**

Two methods are available : ```being(Condition)``` and ```having(Condition)```, they do the same job - pick the one that makes your code the more readable !

```java
// having(condition) example
Condition<Player> mvpStats= new Condition<Player>() {
  @Override
  public boolean matches(Player player) {
    return player.pointsPerGame() > 20 && (player.assistsPerGame() >= 8 || player.reboundsPerGame() >= 8);
  }
};
assertThat(filter(players).having(mvpStats).get()).containsOnly(rose, james);

// being(condition) example : same condition can be applied but is renamed to be more readable
Condition<Player> potentialMvp= mvpStats;
assertThat(filter(players).being(potentialMvp).get()).containsOnly(rose, james);
```

### <a name="file-content-string-assertions"/>Using String assertions on the content of a file

File assertions are rather poor when it comes to check the file content, so we had the idea to reuse AssertJ String assertions on the content of a file.

See the example below : 

```java
File xFile = writeFile("xFile", "The Truth Is Out There");
// classic File assertions
assertThat(xFile).exists().isFile().isRelative(); 
// String assertions on the file content : contentOf() comes from Assertions.contentOf static import
assertThat(contentOf(xFile)).startsWith("The Truth").contains("Is Out").endsWith("There");
```

Note that it is meant to be used with **small files** since the whole content is loaded in memory.
