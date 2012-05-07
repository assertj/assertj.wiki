([to main page](https://github.com/alexruiz/fest-assert-2.x/wiki))

Here's some tips we are using to make writing tests easier and more elegant.  
**Please share your tips with us, this page can be edited by everybody !**

## Tips 

* [Assertions on extracted properties of an iterable/array](#extracted-properties-assertion)
* [Using a custom comparison strategy in assertions](#custom-comparison-strategy)
* [filtering a group of objects before making assertions](#filters)

### <a name="wiki-extracted-properties-assertion"/>Assertions on extracted properties of an iterable/array

When you are persisting objects, your persistent objects usually have persistent ids.
You are writing a DAO/repository tests querying the datastore and you only want to check that the returned objects have the expected ids.

Without you would write something like 

```java
List<TolkienCharacter> fellowshipOfTheRing = tolkienDao.findHeroes();

// extract the ids ...
List<Long> ids = new ArrayList<Long>();
for (TolkienCharacter tolkienCharacter : fellowshipOfTheRing) {
  ids.add(tolkienCharacter.hashCode());
}
// ... and finally assert something
assertThat(ids).contains(1L, 2L, 3L);
```

It is killing to have to extract ids, so we have made this scenario much easier to write, we take for you to extract the properties, look below :

```java
List<TolkienCharacter> fellowshipOfTheRing = tolkienDao.findHeroes();
// no more manual ids extraction 
assertThat(extractProperty("id").from(fellowshipOfTheRing)).contains(1L, 2L, 3L);
```
You can even extract nested properties using the dot notation, for example :

```java
assertThat(extractProperty("race.name").from(fellowshipOfTheRing)).contains("Hobbit", "Elf")
```
See more examples in test [collection_assertions_on_extracted_property_values_example](https://github.com/joel-costigliola/fest-examples/blob/master/src/main/java/org/fest/assertions/examples) from [fest-examples](https://github.com/joel-costigliola/fest-examples/) project.

### <a name="wiki-custom-comparison-strategy"/>Using a custom comparison strategy in assertions

```java
// TO BE COMPLETED ...
```

### <a name="filters"/>Filtering a group of objects before making assertions

Filtering can be done on arrays or iterables, filters criteria are expressed by :
* a Condition 
* some operation on property of array/iterable elements

Let's see both options on some examples taken from [FilterExamples](https://github.com/joel-costigliola/fest-examples/blob/master/src/main/java/org/fest/assertions/examples/FilterExamples.java) from [fest-examples](https://github.com/joel-costigliola/fest-examples/) project.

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
    return player.getPointsPerGame() > 20 && (player.getAssistsPerGame() >= 8 || player.getReboundsPerGame() >= 8);
  }
};
assertThat(filter(players).having(mvpStats).get()).containsOnly(rose, james);

// being(condition) example : same condition can be applied but is renamed to be more readable
Condition<Player> potentialMvp= mvpStats;
assertThat(filter(players).being(potentialMvp).get()).containsOnly(rose, james);
```
