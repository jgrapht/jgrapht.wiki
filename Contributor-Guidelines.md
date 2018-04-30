## Checkin Rules ##

The command "mvn install" must run through with no errors and no warnings. We don't care whether the build seems to work from your IDE; mvn is the final criterion for a good checkin. This target will build all library code and tests, run through all tests, run javadoc, and build an archive. Unfortunately, there is no way to get the build to stop on warnings for javac and javadoc, so please scan the output carefully. (If you know of a way to fix this, please contribute a buildfile change.)

The build is set up to turn on all lint warnings for most packages; for legacy code such as some of the experimental classes and the JGraph adapter, the build is set up to disable warnings from javac. Likewise, this code has explicit `@SuppressWarnings` annotations to disable the warnings per-method in IDE's. If you are using Eclipse, verify that your changes do not cause any unsupressed warnings for a full build. New code really shouldn't be adding any new warnings unless you are working on an existing class which was already failing lint, so try not to add any new SuppressWarnings annotations.

## Unit Tests ##

All code submitted needs to be accompanied by working JUnit tests which cover its functionality. The naming scheme for test classes is: `<ClassName>Test`. For instance, the `HierholzerEulerianCycle` class has a corresponding test class `HierholzerEulerianCycleTest`. Test classes also need a copyright header.
Tests should not require any network resources; if you've already gotten everything working with full network connectivity, you should then be able to unplug your network cable, walk into a Faraday cage on Mars, type `mvn test`, and see BUILD SUCCESS at the end.

Please use JUnit 4 annotations for all test cases (we've removed all references to the old JUnit 3 TestCase inheritance). Also, whenever applicable, use [assertions](https://docs.oracle.com/javase/8/docs/technotes/guides/language/assert.html) in your code.

## Slow Running Tests ##
Some tests in the library require a considerable amount of time since they are verifying algorithmic correctness
over a large number of graph instances. Such tests are separated from the rest using annotations such as `@Category(SlowTests.class)` and are not executed by default when issuing `mvn test`. These slow tests are only executed during the `integration-test` phase of the Maven lifecycle. Thus, you can execute the full test suite including these slow tests by issuing `mvn verify`. Make sure that you do that before submitting a pull-request.

## Javadoc and comments ##
All classes and methods should be properly documented. See [["How to write documentation"|How-to-write-documentation]] for details.

## Coding and Style Conventions ##
All classes must follow our standardized [[Coding and Style Conventions|Coding-and-Style-Conventions]]

## Deprecation policy ##
JGraphT maintains a one-version-backwards compatibility. For details, see our [[Deprecation Policy|Deprecation-policy]]