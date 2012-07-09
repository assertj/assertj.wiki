([to main page](https://github.com/alexruiz/fest-assert-2.x/wiki))

### 1 - Download Fest assertions

Get the [Fest Assertions 2.0M6 zip](http://search.maven.org/remotecontent?filepath=org/easytesting/fest-assert-core/2.0M6/fest-assert-core-2.0M6.zip) archive, then extract the jars to your classpath (it contains fest lib dependencies).

For Maven user, Fest artifacts are in Maven central repository

```xml
<dependency>
   <groupId>org.easytesting</groupId>
   <artifactId>fest-assert-core</artifactId>
   <version>2.0M6</version>
</dependency>
```
Other dependencies coordinates (Ivy, Grape, ...) are described [here](http://search.maven.org/#artifactdetails|org.easytesting|fest-assert-core|2.0M6|jar).

### 2 - Add Assertions.* static import

```java
import static org.fest.assertions.api.Assertions.*;
```
or the complete list
```java

import static org.fest.assertions.api.Assertions.assertThat; // main one
import static org.fest.assertions.api.Assertions.atIndex; // for List assertion
import static org.fest.assertions.api.Assertions.entry;  // for Map assertion
import static org.fest.assertions.api.Assertions.extractProperty; // for Iterable/Array assertion
import static org.fest.assertions.api.Assertions.fail; // use when making exception tests
import static org.fest.assertions.api.Assertions.failBecauseExceptionWasNotThrown; // idem
import static org.fest.assertions.api.Assertions.filter; // for Iterable/Array assertion
import static org.fest.assertions.api.Assertions.offset; // for floating number assertion
import static org.fest.assertions.api.Assertions.anyOf; // use with Condition
```

You can even configure your IDE, so that when you type _asse_ and trigger code completion, it will suggest _assertThat_, see [this tip](https://github.com/alexruiz/fest-assert-2.x/wiki/Tips-and-tricks#wiki-ide-automatic-static-import).

### 3 - Type **assertThat** followed by the actual value and a dot ... 

... and any Java IDE code completion will show you all the assertions available.

That's all !

Here are some examples:

```java
import static org.fest.assertions.api.Assertions.*;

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
  // if IndexOutOfBoundsException was not thrown, test would fail with message : 
  // "Expected IndexOutOfBoundsException to be thrown"
  failBecauseExceptionWasNotThrown(IndexOutOfBoundsException.class);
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

### 4 - Want to see more ?

See our [Tips and tricks page](https://github.com/alexruiz/fest-assert-2.x/wiki/Tips-and-tricks) for best practices !

Have a look at [fest-examples project sources](https://github.com/joel-costigliola/fest-examples/tree/master/src/main/java/org/fest/assertions/examples), it covers what is possible with Fest Assertions.  
Or even better fork it and run it as JUnit tests !  
Repo is here : [fest-examples](https://github.com/joel-costigliola/fest-examples/)
