Welcome to the **Fest Assertions** wiki!

FEST-Assert is a Java library that provides a fluent interface for writing assertions. Its main goal is to improve test code readability and make maintenance of tests easier.

FEST-Assert requires Java SE 5.0 or later and can be used with either [JUnit](http://junit.org/) or [TestNG](http://testng.org/doc/index.html).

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