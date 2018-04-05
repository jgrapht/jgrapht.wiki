## Checkin Rules ##

The command "mvn install" must run through with no errors and no warnings. We don't care whether the build seems to work from your IDE; mvn is the final criterion for a good checkin. This target will build all library code and tests, run through all tests, run javadoc, and build an archive. Unfortunately, there is no way to get the build to stop on warnings for javac and javadoc, so please scan the output carefully. (If you know of a way to fix this, please contribute a buildfile change.)

The build is set up to turn on all lint warnings for most packages; for legacy code such as some of the experimental classes and the JGraph adapter, the build is set up to disable warnings from javac. Likewise, this code has explicit `@SuppressWarnings` annotations to disable the warnings per-method in IDE's. If you are using Eclipse, verify that your changes do not cause any unsupressed warnings for a full build. New code really shouldn't be adding any new warnings unless you are working on an existing class which was already failing lint, so try not to add any new SuppressWarnings annotations.

## Unit Tests ##

All code submitted needs to be accompanied by working JUnit tests which cover its functionality.  Tests should not require any network resources; if you've already gotten everything working with full network connectivity, you should then be able to unplug your network cable, walk into a Faraday cage on Mars, type `mvn test`, and see BUILD SUCCESS at the end.

Please use JUnit 4 annotations for all test cases (we've removed all references to the old JUnit 3 TestCase inheritance).

## Coding Conventions ##

The coding conventions for JGraphT are specified in `etc/eclipse-formatter-settings.xml`; follow the patterns you see in existing source files, but don't worry too much about the details, because we use Eclipse to automatically reformat all of the code as part of each release. Also, be sure to preserve existing authorship attribution, and give due credit to all contributors and external sources. And set your editor to use spaces only, never tabs.

## Style and Documentation

We use [checkstyle](https://github.com/checkstyle/checkstyle) to enforce a few basic rules such as the existence of proper documentation, no tab characters, etc. The checks are specified in `etc/jgrapht_checks.xml` and are executed automatically during the Travis build. To check locally that your contribution adheres to these rules, both commands

```
mvn checkstyle:check -P checkstyle
```

and

```
mvn javadoc:aggregate
```

should complete with no errors.

## Javadoc and comments
All classes and methods should be properly documented. The javadoc at the beginning of a class should specifically mention:

- First line is a short summary of the class, e.g. "Floyd-Warshall all-pairs shortest path algorithm".
- Next lines/paragraphs describe the class, e.g. a description of what the algorithm does.

In case the class implements an algorithm, the Javadoc must mention:
- the runtime complexity of the algorithm.
- the source (academic paper/book) which first described the algorithm.
- the books/papers/websites you used to create this specific implementation.

Example:
> This implementation of Edmond's algorithm has a runtime complexity of O(m alpha(m,n)). Edmonds' original algorithm first appeared in Edmonds, J. Paths, trees, and flowers. Canadian Journal of Mathematics 17, 1965, pp. 449-467. This implementation however follows more closely the description provided in Tarjan, R.E. Data Structures and Network Algorithms. Society for Industrial and Applied Mathematics, 1983, chapter 9. In addition, the following sources were used for the implementation:

Finally it is important that you document your code and private functions. This enables other developers to understand your implementation, to extend your code with additional functionality, or to simply find and fix bugs.

## Math in Javadoc ##
Math (functions/equations/...) can be incorporated in jgrapht's javadoc using latex. Mathjax is used to automatically render the equations. 

Math is included in javadoc in the same was as you would write math in latex documents. To write inline math, wrap equations in `$` signs. E.g. this `$4+3$` is an inline equation. To write larger blocks of math, wrap the equations in brackets: `\[ 4+3 \]`.

For more details on math functionality in latex, see [Latex math](https://en.wikibooks.org/wiki/LaTeX/Mathematics) and [Latex advanced math](https://en.wikibooks.org/wiki/LaTeX/Advanced_Mathematics).

Notes:

- if you get an error `--allow-script-in-comments` while trying to build Javadoc, upgrade your JDK to Java 8 u121 or later.
- When building javadoc, it may happen that you get the error: `not valid html`. This happens for instance when you try to compile the following (valid) javadoc:
`/** My javadoc \[\begin{align} 4+5 & 6+7 \end{align}\] */`
Although correct, the javadoc parser doesn't recognize the math block. In this case, the error is thrown because of the `&` sign. Replacing `&` by the html encoding `&amp;` solves the issue.
