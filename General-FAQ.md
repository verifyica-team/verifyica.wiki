### How do I pronounce Verifyica?

[verifyica.mp3](https://github.com/antublue/verifyica/raw/refs/heads/main/assets/verifyica.mp3)

### Why is the version still `0.0.x`?

The project is going through rapid development.

Using true semantic versioning during rapid development would result in numerous major versions due to API and feature changes.

---

### When will version `1.0.0` be released?

Currently, there is no timeline.

The project is looking for real project usage/feedback around the interceptor (extension) API/implementation to help validate the approach.

---

### Why are older (non-latest) releases deprecated/deprecated so quickly?

In an effort to fix bugs, add features, make API changes, etc. it's easier to focus on the latest code base to make progress.

---

### Can it replace JUnit 5?

It's an alternative to JUnit 5, but is not a project goal to try to "replace" JUnit 5. Both JUnit 5 tests and Verifyica tests can be use in a project. 

The interceptor (extension) model is not compatible with JUnit 5's interceptor/extension model.

---

### Can it solve JUnit 5 [Issue 878 : Introduce support for parameterized containers (classes, records, etc)](https://github.com/junit-team/junit5/issues/878)?

Yes. Solving the issue was the initial focus of Verifyica.

Simple (contrived) examples using Verifyica:

- [KafkaTest.java](https://github.com/antublue/verifyica/blob/main/tests/src/test/java/org/antublue/verifyica/test/testcontainers/KafkaTest.java)
- [MongoDB.java](https://github.com/antublue/verifyica/blob/main/tests/src/test/java/org/antublue/verifyica/test/testcontainers/MongoDBTest.java)

---

### When JUnit 5 solves [Issue 878 : Introduce support for parameterized containers (classes, records, etc)](https://github.com/junit-team/junit5/issues/878) will the project be abandoned?

The plan is to continue project development, regardless of a JUnit 5 solution.

The JUnit team is working on the functionality. Implementation in a very mature and widely used project such as JUnit 5 is non-trivial.

---

### Can it solve JUnit 5 [Issue 48 : Introduce first-class support for scenario tests](https://github.com/junit-team/junit5/issues/48)?

Yes.

- Scenario test class support was released in version `0.0.16`.
  - defined at the test class level using `@Verifyica.ScenarioTest`

- Scenario execution of test **arguments** has not been addressed.
  - the test scenario is tested per test argument
  - a test scenario failure for one test argument doesn't skip testing the test scenario for remaining test arguments

- Test methods will need to be ordered via `@Verifyica.Test(order = X)` or `@Verifyica.Order(order = X)` to ensure proper test method ordering

---

### I would rather use a next step (top down) or dependency (bottom up) paradigm instead of a declared order paradigm for scenario tests

You can implement test method ordering however you want using an `EngineInterceptor`.

`@Verify.ScenarioTest` just defines how to handle execution of remaining test methods after a failed test method execution.

Example usage of an `EngineIntercepter` that orders test methods based on a `Step` annotation:

- [ScenarioTest2.java](https://github.com/antublue/verifyica/blob/main/tests/src/test/java/org/antublue/verifyica/test/scenario/step/ScenarioTest2.java)

Example usage of an `EngineInterceptor` that reverses test method order:

- [EngineInterceptorTest2.java](https://github.com/antublue/verifyica/blob/main/tests/src/test/java/org/antublue/verifyica/test/interceptor/engine/EngineInterceptorTest2.java)

---

### Is there a `CsvSource`? `JsonSource`? `TextFileSource`?

No. While it would be possible to create a `CsvSource`, `JsonSource`, `TextFileSource`, etc... the specifics are very test dependent.

- which CSV parser?
  - default options?
- which JSON parser?
  - default options?

`Argument` is a generic class and can be used to create any type of test argument source using the `of` method

```java
static <T> Argument<T> of(String name, T payload)
```


---

### Why don't you add this code to JUnit 5?

JUnit 5 consists of various component (JUnit Platform + JUnit Jupiter + JUnit Vintage.)

Verifyica uses some JUnit Platform code/interfaces to integrate into IntelliJ and work with the JUnit 5 Console Launcher, but it's a completely different test engine implementation.

- [JUnit 5 manual : Test Engines](https://junit.org/junit5/docs/current/user-guide/#test-engines)

Some of the Verifyica test engine paradigms _could possibly_ be implemented in JUnit 5, but other Verifyica test engine paradigms are completely orthogonal.

Adapting the existing code would most likely be more work than re-implementing the Verifyica test engine paradigms using the JUnit 5 codebase.

---

### Is Eclipse / VSCode supported?

Currently, no.

#### VSCode

An issue has been created for VSCode [Issue 1730](https://github.com/microsoft/vscode-java-test/issues/1730)

- tests are detected
- tests will run
- the VSCode test window doesn't show correct test results
- VSCode has various issues running the standard JUnit 5 (Jupiter) which possible could be related

#### Eclipse

- Initial testing showed issues with how it runs JUnit 5 Platform based test engines

---

### I see a class/classes (`org.antublue.verifyica.engine.*`) in the `Engine` module that may be useful... can I use them in tests?

Only use classes in the `API` module.

Classes in the `Engine` module are considered internal and can/will change.

---

### How can I help?

The GitHub Insights traffic / Maven Central statistics show increasing project interest, but real usage and feedback is invaluable.

---

Copyright (C) 2024 The Verifyica project authors
