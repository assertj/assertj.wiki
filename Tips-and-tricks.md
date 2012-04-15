([to main page](https://github.com/alexruiz/fest-assert-2.x/wiki))

Here's some tips we are using to make writing tests easier and more elegant.  
**Please share your tips with us, this page can be edited by everybody !**

## Tips 

* [Assertions on extracted properties of a collection/array](#extracted-properties-assertion)
* [Using a custom comparison strategy in assertions](#custom-comparison-strategy)

### <a name="wiki-extracted-properties-assertion"/>Assertions on extracted properties of a collection/array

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
````

It is killing to have to extract ids, so we have made this scenario much easier to write, we take for you to extract the properties, look below :

```java
List<TolkienCharacter> fellowshipOfTheRing = tolkienDao.findHeroes();
// no more manual ids extraction 
assertThat(extractProperty("id").from(fellowshipOfTheRing)).contains(1L, 2L, 3L);
````
You can even extract nested properties using the dot notation, for example :

```java
assertThat(extractProperty("race.name").from(fellowshipOfTheRing)).contains("Hobbit", "Elf")
````
See more examples in test [collection_assertions_on_extracted_property_values_example](https://github.com/joel-costigliola/fest-examples/blob/master/src/main/java/org/fest/assertions/examples) from [fest-examples](https://github.com/joel-costigliola/fest-examples/) project.

### <a name="wiki-custom-comparison-strategy"/>Using a custom comparison strategy in assertions

TO BE COMPLETED ...
