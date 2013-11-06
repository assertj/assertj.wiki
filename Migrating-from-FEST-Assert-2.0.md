([to main page](https://github.com/joel-costigliola/assertj-core/wiki))

As AssertJ starts where Fest 2.0M10 left off, migrating from FEST to AssertJ Assertions is easy:  
just change your static import, from:

```java
import static org.fest.assertions.api.Assertions
```

to:

```java
import static org.assertj.core.api.Assertions
```

And that should be all you need to do. If something's missing or doesn't work, please create an issue so that I can update this section.

For linux users, a quick way to do that is to use something like:

```bash
find . -name "*.java" -exec sed -i "s/org.fest.assertions.api.Assertions/org.assertj.core.api.Assertions/g" '{}' \;
```
