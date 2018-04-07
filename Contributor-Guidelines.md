## Checkin Rules ##

The command "mvn install" must run through with no errors and no warnings. We don't care whether the build seems to work from your IDE; mvn is the final criterion for a good checkin. This target will build all library code and tests, run through all tests, run javadoc, and build an archive. Unfortunately, there is no way to get the build to stop on warnings for javac and javadoc, so please scan the output carefully. (If you know of a way to fix this, please contribute a buildfile change.)

The build is set up to turn on all lint warnings for most packages; for legacy code such as some of the experimental classes and the JGraph adapter, the build is set up to disable warnings from javac. Likewise, this code has explicit `@SuppressWarnings` annotations to disable the warnings per-method in IDE's. If you are using Eclipse, verify that your changes do not cause any unsupressed warnings for a full build. New code really shouldn't be adding any new warnings unless you are working on an existing class which was already failing lint, so try not to add any new SuppressWarnings annotations.

## Unit Tests ##

All code submitted needs to be accompanied by working JUnit tests which cover its functionality. The naming scheme for test classes is: `<ClassName>Test`. For instance, the `HierholzerEulerianCycle` class has a corresponding test class `HierholzerEulerianCycleTest`. Test classes also need a copyright header.
Tests should not require any network resources; if you've already gotten everything working with full network connectivity, you should then be able to unplug your network cable, walk into a Faraday cage on Mars, type `mvn test`, and see BUILD SUCCESS at the end.

Please use JUnit 4 annotations for all test cases (we've removed all references to the old JUnit 3 TestCase inheritance).

## Javadoc and comments ##
All classes and methods should be properly documented. See [["How to write documentation"|How-to-write-documentation]] for details.

## Coding Conventions ##

The coding conventions for JGraphT are specified in `etc/eclipse-formatter-settings.xml`; follow the patterns you see in existing source files, but don't worry too much about the details, because we use Eclipse to automatically reformat all of the code as part of each release. Also, be sure to preserve existing authorship attribution, and give due credit to all contributors and external sources. And set your editor to use spaces only, never tabs.

## Style

We use [checkstyle](https://github.com/checkstyle/checkstyle) to enforce a few basic rules such as the existence of proper documentation, no tab characters, etc. The checks are specified in `etc/jgrapht_checks.xml` and are executed automatically during the Travis build. To check locally that your contribution adheres to these rules, both commands

```
mvn checkstyle:check -P checkstyle
```

and

```
mvn javadoc:aggregate
```

should complete with no errors.

## Deprecation policy
JGraphT maintains a one-version-backwards compatibility. This means that from one version to the next, method signatures or return types cannot be modified, and classes/methods cannot be deleted. Instead, the method/class should become deprecated.
To deprecate a class/method:
1. At a `@Deprecated` tag
2. In the enclosed javadoc, add a deprecation tag explaining why the method/class got deprecated, e.g. `@deprecated Moved class to new package org.jgrapht.connectivity`

Here's a complete example. Imagine that we want to change the return type of an existing method `Map<V,Integer> getColoring()` to some new type `Coloring`, but we want to retain the name of the original method.  We can do that in two release cycles:
1. Release cycle 1: make `Map<V,Integer> getColoring()` deprecated and add a javadoc deprecation tag `@deprecated Method will be replaced by getGraphColoring(.)`.. Introduce a new temporary method `Coloring getGraphColoring()`. Make this new method `@Deprecated` and add a javadoc deprecation tag `@deprecated Method will be renamed to getColoring(.) in the next release`. The introduction of this temporary method with a slightly different name is necessary because Java does not allow 2 methods with the same name and signature but with different return types in the same class (e.g. `Map<V,Integer> getColoring()` and `Coloring getColoring()` cannot coincide in the same class).
2. Release cycle 2: deleted the two deprecated methods from the previous release, and introduce the desired method `Coloring getColoring()` 