([to main page](https://github.com/alexruiz/fest-assert-2.x/wiki))

Assertions classes provided by FEST-Assert can be extended by using custom conditions (instances of org.fest.assertions.core.Condition).  
Condition has only one method to implement : matches

Then you can use it with methods : `is(myCondition)` or `has(myCondition)`, both methods verify that the condition is met - just choose the one that makes your code the most readable.

For example, the following condition verifies that the characters in a String are in uppercase:

```java
private final Condition<String> upperCase = new Condition<String>("upperCase") {
  @Override
  public boolean matches(String value) {
    if (value == null) return false;
    return value.equals(value.toUpperCase());
  }
};
```

And use it this way :

```java
// condition verified
assertThat("HELLO").is(upperCase);
try {
  // condition not verified to show the clean error message 
  assertThat("hello").is(upperCase);
} catch (AssertionError e) {
  assertThat(e).hasMessage("expecting:<'hello'> to be:<Uppercase>");
}
```  

