# Fest Assertions 2.0 documentation

Fest Assertions 2.0 is a Java library that provides a fluent interface for writing assertions. Its main goal is to improve test code readability and make maintenance of tests easier.

Fest Assertions requires Java SE 5.0 or later and can be used with either [JUnit](http://junit.org/) or [TestNG](http://testng.org/doc/index.html).

## Latest news

**FEST 2.0M1 has been released !** (2012-04-14)

## Getting started

**Quick start** : just have a look at our [[One minute starting guide | One-minute-starting-guide]] !

**Fest install** : you can dezip the archive or use maven, see the [[install guide|installing-fest-assertions]].

If you were already using Fest 1.4, Fest 2.0 is almost compatible (all the basic assertions are), there are some breaking changes : 

* the package change, API is now in `org.fest.assertions.api`
* _satisfies()_ method has been replaced by is() or has() - pick the one you prefer
* the _onProperty_ feature, 
* writing your own assertions 
* _fail()_ method removed

See the details in our [[migration guide | Migrating-from-fest-assert-1.4]], it should be really easy.

## Working with Fest Assertions 2.0

1. [[New and noteworthy in Fest Assertions 2.0 | New-and-noteworthy-in-fest-assertions-2.0]]
1. [[Using Fest Assertions | Using-Fest-Assertions]]
1. Extending Fest Assertions
    1. [[Using custom conditions | Using-conditions]]
    1. [[Creating your own specific assertion | Creating-specific-assertions]]
1. [[Tips and tricks | Tips-and-tricks]]
1. [[Learn by examples | Assertions-examples]]

## Contributing to Fest Assertions 2.0

You are very welcome to contribute, we really want to offer the richer and easy to use assertions API, so ideas from our users are very appreciated.

Contributing is easy and we try to help people contributing, have a look at the  [[contributor guidelines | Contributor-guidelines]] !
