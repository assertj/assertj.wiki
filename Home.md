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
1. [[Extending Fest Assertions | ExtendingFestAssertions]]
    1. [[Using condition | UsingCondition]]
    1. [[Creating your own specific assertion | CreatingSpecificAssertion]]
1. [[Tips and tricks | Tips]]

## Contributing to Fest Assertions 2.0

You are very welcome to contribute, we really want to offer the richer and easy to use assertions API, so ideas from our users are very appreciated.

Create a ticket in our [Jira](http://jira.codehaus.org/browse/FEST) with Assert component selected.

If you feel it, you can address the ticket, just fork & hack in a branch named according to the Jira ticket (ex : FEST-473).
Please, use the [Eclipse formatting preferences](http://svn.codehaus.org/fest/trunk/eclipse/formatter.xml), it will be easier for us to review your work (Idea formatting preferences will be available soon).

Send a pull request, we will try to comment it in a short delay.

Thanks !
