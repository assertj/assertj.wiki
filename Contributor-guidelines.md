([to main page](https://github.com/joel-costigliola/assertj-core/wiki))

Thanks for your interest, contributing is easy :

* Choose or better create a ticket in github (please don't use AssertJ Jira, we are moving from it !).
* fork & hack in a branch named according to the issue, example : `github-22`  
We expect **good unit tests** and **rich javadoc** (most importantly for AssertJ API that is directly used).  
Please, use the [eclipse formatting preferences](https://github.com/alexruiz/assertj-eclipse-preferences/blob/master/formatter.xml), it will be easier for us to review your work (Idea users can import eclipse formatting preferences). 
* Send a github pull request, we will try to review it in a short delay.
* feel free to add an example in [assertj-examples](https://github.com/joel-costigliola/assertj-examples) to illustrate your work ! thanks in advance

commits message should follow this template (don't omit the space before #): 
```
github #<issue number> - issue short description
long description (optional)
```

example :

```
github #48 - new assertion : DateAssert.hasTime(long)  
javadoc improvements
refactoring : remove actualTimestamp parameter from shouldHaveTime since it can be deduced from actual parameter
```

Thanks !
