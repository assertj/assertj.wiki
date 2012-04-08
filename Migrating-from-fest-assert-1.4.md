Fest is mostly compatible with Fest Assert 1.4 at the exception of :

* _**onProperty**_ feature 
* the class you must inherit from when writing your own assertion class.

Let's see that in details.

### Migrating your own assertions

It is simple, instead of inheriting from **GenericAssert** you must inherit from **AbstractAssert**.

### Migrating _**onProperty**_ usage to _**extractProperty**_ followed by _**from**_

In Fest 1.x, you write :

```java
assertThat(fellowshipOfTheRing).onProperty("name").contains("Boromir", "Gandalf", "Frodo", "Legolas");
```
But in Fest 2.0 it becomes :

```java
// static import of assertThat and extractProperty
import static org.fest.assertions.api.Assertions.*;

assertThat(extractProperty("name").from(fellowshipOfTheRing)).contains("Boromir", "Gandalf", "Frodo", "Legolas")
```
We think it was more fluent and easier to read.
                                                               


