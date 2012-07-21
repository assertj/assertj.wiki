([to main page](https://github.com/alexruiz/fest-assert-2.x/wiki))

Thanks for your interest, contributing is easy :

* Choose or better create a ticket in github (please don't use Fest Jira, we are moving from it !).
* If you feel it, you can address the issue, just fork & hack in a branch named according to the issue (ex : github#22).  
We expect **good unit tests** and **rich javadoc** (most importantly for Fest API that is directly used).  
Please, use the [eclipse formatting preferences](https://github.com/alexruiz/fest-assert-2.x/blob/master/src/formatters/fest-eclipse-formatter.xml) or [idea formatting preferences](https://github.com/alexruiz/fest-assert-2.x/blob/master/src/formatters/fest-idea-formatter.xml), it will be easier for us to review your work. 
* Send a github pull request, we will try to review it in a short delay.
* feel free to add an example in [fest-examples](https://github.com/joel-costigliola/fest-examples) to illustrate your work ! thanks in advance

commits message should follow this template : 
```
github #<issue number> - issue short description
long description (optional)
```

example :

```
github #48 - new assertion : DateAssert.hasTime(long)  
javadoc improvements
refactoring : remove actualTimestamp parameter from shouldHaveTime since it can deduced from actual parameter
```

Thanks !
