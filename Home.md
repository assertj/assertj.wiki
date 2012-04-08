# Fest Assertions 2.0 documentation

> Fest Assertions 2.0 is a Java library that provides a fluent interface for writing assertions. Its main goal is to improve test code readability and make maintenance of tests easier.
>
> Fest Assertions requires Java SE 5.0 or later and can be used with either [JUnit](http://junit.org/) or [TestNG](http://testng.org/doc/index.html).

**WORK IN PROGRESS : FEST 2.0M1 is planned for April**

## Getting started

**Quick start** : just have a look at our [[One minute starting guide | One-minute-starting-guide]] !

**Fest install** : you can dezip the archive or use maven, see the [[install guide|installing-fest-assertions]].

If you were already using Fest 1.4, Fest 2.0 is almost compatible (all the basic assertions are), there is only two breaking changes : the _onProperty_ feature and writing your own assertions.
See the details in our [[migration guide | Migrating-from-fest-assert-1.4]], it should be a no brainer !

## Working with Fest Assertions 2.0

1. [[Using Fest Assertions | Using-Fest-Assertions]]
1. [[Migrating from Fest assert 1.4.x | Migrating-from-fest-assert-1.4]]
1. [[Extending Fest Assertions | ExtendingFestAssertions]]
    1. [[Using condition | UsingCondition]]
    1. [[Creating its own assertion | CreatingSpecificAssertion]]

## Tips and tricks

1. [[Tips and tricks | Tips]]

## Contributing to Fest Assertions 2.0

1. [[Building Fest Assertions 2.0 from source | BuildingFromSource]]
1. [[Repositories | Repositories]]
1. [[Issue tracker | Issues]]
1. [[Pull requests | PullRequests]]
1. [[Contributor guidelines | Guidelines]]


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