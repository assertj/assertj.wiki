# Fest Assertions 2.0 documentation

> Fest Assertions 2.0 is a Java library that provides a fluent interface for writing assertions. Its main goal is to improve test code readability and make maintenance of tests easier.
>
> Fest Assertions requires Java SE 5.0 or later and can be used with either [JUnit](http://junit.org/) or [TestNG](http://testng.org/doc/index.html).

## About

1. Fest Assertions 2.0 is a rich assertions library aiming at being developer-friendly

## Getting started 

1. [[Installing Fest Assertions 2.0 | Installing]]

## Working with Fest Assertions 2.0

1. [[Using Fest Assertions | UsingFestAssertions]]
1. [[Extending Fest Assertions | ExtendingFestAssertions]]
    1. [[Using condition | UsingCondition]]
    1. [[Creating its own assertion | CreatingSpecificAssertion]]

## Tips and tricks

1. [[Tips and tricks | Tips]]
1. [[Migrating from Fest assert 1.4.x | FestAssertion1.4Migration]]

## Contributing to Fest Assertions 2.0

1. [[Building Fest Assertions 2.0 from source | BuildingFromSource]]
1. [[Repositories | Repositories]]
1. [[Issue tracker | Issues]]
1. [[Pull requests | PullRequests]]
1. [[Contributor guidelines | Guidelines]]

Currently, this module provides assertions for the following data types:

* Object
* String
* Date (new in Fest 2.0)
* Primitives (boolean, int, char, etc.)
* BigDecimal
* Collection
* Arrays of Object
* Arrays of primitives
* Map
* Throwable
* File
* BufferedImage

FEST's assertions are incredibly easy to write: just type **assertThat** followed the actual value and a dot, and any Java IDE will show you all the assertions available for the type of the given object to verify. No more confusion about the order of the "expected" and "actual" values. Our assertions are very readable as well: they read very close to plain English, making it easier for non-technical people to read test code.

Here are some examples:
```java
import static org.fest.assertions.Assertions.assertThat;
import static org.fest.assertions.MapAssert.entry;

// common assertions
assertThat(yoda).isInstanceOf(Jedi.class);
assertThat(frodo.getName()).isEqualTo("Frodo");
assertThat(frodo).isNotEqualTo(sauron);
assertThat(frodo).isIn(fellowshipOfTheRing);
assertThat(sauron).isNotIn(fellowshipOfTheRing);

// String specific assertions
assertThat(frodo.getName()).startsWith("Fro").endsWith("do")
                           .isEqualToIgnoringCase("frodo");

// collection specific assertions
assertThat(fellowshipOfTheRing).hasSize(9)
                               .contains(frodo, sam)
                               .excludes(sauron);
// throwable specific assertions
try {
  fellowshipOfTheRing.get(9); // argggl !
} catch (Exception e) {
  assertThat(e).isInstanceOf(IndexOutOfBoundsException.class)
               .hasMessage("Index: 9, Size: 9")
               .hasNoCause();
}

// map specific assertions (One ring and elves ring bearers initialized before)
assertThat(ringBearers).hasSize(4)
                       .includes(entry(Ring.oneRing, frodo), entry(Ring.nenya, galadriel))
                       .excludes(entry(Ring.oneRing, aragorn));

```

Fest Assertions can be downloaded [here](http://code.google.com/p/fest/downloads/list).   
For Maven 2 users, just add the following xml snippet to your pom :
```
<dependency>
    <groupId>org.easytesting</groupId>
    <artifactId>fest-assert</artifactId>
    <version>1.4</version>
</dependency>
```

We have written a migration guide to easily replace JUnit assertions with Fest assertions. Note that FEST & JUnit assertions can coexist together, you don't have to migrate all in one time.

For developpers, you can grab Eclipse formatting preferences here : 
http://svn.codehaus.org/fest/trunk/eclipse/formatter.xml