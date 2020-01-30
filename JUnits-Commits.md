Content covered by the commits below: Assertions, Test Fixtures, Matchers, Exception tests

### Add first tests
commit: 9bed692

* Same package path as the productive class in the test tree
* Same name of the class + the suffix "Test" (add the suffix to avoid importing naming conflicts)
* Importing the JUnit static library to improve readability
* `@test` annotation to define the method as a test --> it is required to be public void
* `Assert` class
* Show coverage

### Add new test and duplicate code
commit: e387379
* Add more another test

### Simplify tests and add fixture annotations
commit: 82d9395
* `@BeforeClass`: Executed once before tests, when initializing the class. Example: initialize database connection, ...
* `@Before`: Executed before each test. Example: create objects required in multiple tests, ...
* `@After`: Executed after each test. Example: Clear data from database, ...
* `@AfterClass`: Executed once after tests, when destructing the class. Example: Close database connecton 

### Add hamcrest matchers and junit assertions
commit c6562af

* `AssertTest` class with assertions
* `CoreMatchers` class

### Showing matchers by testing a singleton
commit f021908
* Implement singleton
* Create test with Matchers to show how it works

### Exception handling tests
commit 5d0c3c5

* Using `@Test(expected=Exception.class)` annotation.
* Using `try/catch` block and matchers.
* Using `@Rule` annotation. Check the `TestRule` interface for the full description on the rules.

### References
* [JUnit 4 javadoc](https://junit.org/junit4/javadoc/latest/index.html)
* [Test exception handling](http://baddotrobot.com/blog/2012/03/27/expecting-exception-with-junit-rule/index.html)


