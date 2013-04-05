([to main page](https://github.com/joel-costigliola/assertj-core/wiki))

Assertions classes provided by AssertJ can be extended by using custom conditions. (instances of org.assertj.assertions.core.Condition).  
You only have to implement `org.assertj.assertions.core.Condition` which has a unique method  : `matches`.

Then you can use it with methods : `is(myCondition)` or `has(myCondition)`, both methods verify that the condition is met - just choose the one that makes your code the most readable.

The examples below comes from [assertj-examples](https://github.com/joel-costigliola/assertj-examples/) and more specifically [UsingConditionExamples.java](https://github.com/joel-costigliola/assertj-examples/blob/master/src/test/java/org/assertj/examples/condition/UsingConditionExamples.java).

Let's define _**jedi**_ and _**jediPower**_ conditions (actually the same but with different name to show is/has condition usage) :

```java
// newLinkedHashSet comes from : import static org.assertj.core.util.Sets.newLinkedHashSet;

private final Condition<String> jedi = new Condition<String>("jedi") {
  private final Set<String> jedis = newLinkedHashSet("Luke", "Yoda", "Obiwan");
  @Override
  public boolean matches(String value) {
    return jedis.contains(value);
  }
};

private final Condition<String> jediPower = new Condition<String>("jedi power") {
  // same implementation as jedi condition ... 
};
```

#### is(Condition) usage

```java
assertThat("Yoda").is(jedi);
assertThat("Vader").isNot(jedi);
try {
  // condition not verified to show the clean error message 
  assertThat("Vader").is(jedi);
} catch (AssertionError e) {
  assertThat(e).hasMessage("expecting:<'Vader'> to be:<jedi>");
}
```

#### has(Condition) usage

```java
assertThat("Yoda").has(jediPower);
assertThat("Solo").doesNotHave(jediPower);
try {
  // condition not verified to show the clean error message 
  assertThat("Vader").has(jediPower);
} catch (AssertionError e) {
  assertThat(e).hasMessage("expecting:<'Vader'> to have:<jedi power>");
}
```

####Verifying condition on collection elements

```java
// import static org.assertj.util.Collections.set;
assertThat(newLinkedHashSet("Luke", "Yoda")).are(jedi);
assertThat(newLinkedHashSet("Leia", "Solo")).areNot(jedi);

assertThat(newLinkedHashSet("Luke", "Yoda")).have(jediPower);
assertThat(newLinkedHashSet("Leia", "Solo")).doNotHave(jediPower);

assertThat(newLinkedHashSet("Luke", "Yoda", "Leia")).areAtLeast(2, jedi);
assertThat(newLinkedHashSet("Luke", "Yoda", "Leia")).haveAtLeast(2, jediPower);

assertThat(newLinkedHashSet("Luke", "Yoda", "Leia")).areAtMost(2, jedi);
assertThat(newLinkedHashSet("Luke", "Yoda", "Leia")).haveAtMost(2, jediPower);

assertThat(newLinkedHashSet("Luke", "Yoda", "Leia")).areExactly(2, jedi);
assertThat(newLinkedHashSet("Luke", "Yoda", "Leia")).haveExactly(2, jediPower);
```

####Combining conditions

```java
assertThat("Vader").is(anyOf(jedi, sith));
assertThat("Solo").is(allOf(not(jedi), not(sith)));
```

where _sith_ condition is defined as :

```java
private final Condition<String> sith = new Condition<String>("sith") {
  private final Set<String> siths = newLinkedHashSet("Sidious", "Vader", "Plagueis");
  @Override
  public boolean matches(String value) {
    return siths.contains(value);
  }
};
```



