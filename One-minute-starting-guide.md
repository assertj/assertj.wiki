([to main page](https://github.com/joel-costigliola/assertj-core/wiki))

### 1 - Get AssertJ assertions

For Maven user, AssertJ artifacts are in Maven Central Repository

```xml
<dependency>
   <groupId>org.assertj</groupId>
   <artifactId>assertj-core</artifactId>
   <version>1.5.0</version>
   <scope>test</scope>
</dependency>
```

For Gradle users (using Maven Central Repository)

```groovy
testCompile 'org.assertj:assertj-core:1.5.0'
```

### 2 - Add Assertions.* static import

```java
import static org.assertj.core.api.Assertions.*;
```
or the complete list
```java

import static org.assertj.core.api.Assertions.assertThat;  // main one
import static org.assertj.core.api.Assertions.atIndex; // for List assertions
import static org.assertj.core.api.Assertions.entry;  // for Map assertions
import static org.assertj.core.api.Assertions.extractProperty; // for Iterable/Array assertions
import static org.assertj.core.api.Assertions.fail; // use when making exception tests
import static org.assertj.core.api.Assertions.failBecauseExceptionWasNotThrown; // idem
import static org.assertj.core.api.Assertions.filter; // for Iterable/Array assertions
import static org.assertj.core.api.Assertions.offset; // for floating number assertions
import static org.assertj.core.api.Assertions.anyOf; // use with Condition
import static org.assertj.core.api.Assertions.contentOf; // use with File assertions
```

You can even configure your IDE, so that when you type _asse_ and trigger code completion, it will suggest _assertThat_, see [this tip](https://github.com/joel-costigliola/assertj-core/wiki/Tips-and-tricks#wiki-ide-automatic-static-import).

### 3 - Type **assertThat** followed by the actual value and a dot ... 

... and any Java IDE code completion will show you all the assertions available.

That's all !

If you want to bookmark AssertJ core javadoc, it is published [here](http://joel-costigliola.github.io/assertj/core/api/index.html).

### Some assertions examples

```java
import static org.assertj.core.api.Assertions.*;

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
                               .doesNotContain(sauron);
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
                       .contains(entry(Ring.oneRing, frodo), entry(Ring.nenya, galadriel))
                       .doesNotContain(entry(Ring.oneRing, aragorn));
```

### 4 - Want to see more ?

See our [Tips and tricks page](https://github.com/joel-costigliola/assertj-core/wiki/Tips-and-tricks) for best practices !

Have a look at [assertj-examples project sources](https://github.com/joel-costigliola/assertj-examples/tree/master/src/test/java/org/assertj/examples), it covers what is possible with AssertJ Assertions.  
Or even better fork it and run it as JUnit tests !  
Repo is here : [assertj-examples](https://github.com/joel-costigliola/assertj-examples/)
