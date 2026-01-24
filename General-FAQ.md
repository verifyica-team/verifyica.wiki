### How do I pronounce Verifyica?

[verifyica.mp3](https://github.com/verifyica-team/verifyica/raw/refs/heads/main/assets/verifyica.mp3)

### Why is the version still `0.x.x`?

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

It's an alternative to JUnit 5 in some scenarios, but is not a project goal to try to "replace" JUnit 5. Both JUnit 5 tests and Verifyica tests can be used in a project.

The interceptor (extension) model is not compatible with JUnit 5's interceptor/extension model.

---

### Can it solve JUnit 5 [Issue 878 : Introduce support for parameterized containers (classes, records, etc)](https://github.com/junit-team/junit5/issues/878)?

Yes. Solving this specific issue for another opensource project was the reason the Verifyica project was created.

Simple (contrived) examples using Verifyica:

- [KafkaTest.java](https://github.com/verifyica-team/verifyica/blob/development/examples/src/test/java/org/verifyica/examples/testcontainers/KafkaTest.java)
- [MongoDB.java](https://github.com/verifyica-team/verifyica/blob/development/examples/src/test/java/org/verifyica/examples/testcontainers/MongoDBTest.java)

---

### Didn't JUnit 5 resolve [Issue 878 : Introduce support for parameterized containers (classes, records, etc)](https://github.com/junit-team/junit5/issues/878)?

The JUnit team has implement functionality to resolve [Issue 878 : Introduce support for parameterized containers (classes, records, etc)](https://github.com/junit-team/junit5/issues/878).

Verifyica has some other features not yet implemented in JUnit5"

- Scenario testing
- Per test class defined parallelism configuration
- Virtual thread support (Java 21+)
- `DependsOn` (experimental in Verifyica)

The plan is to continue project development.

---

### The Project isn't getting many changes... is it dead?

Not at all. The core goals have been met and work.

---

### Can it solve JUnit 5 [Issue 48 : Introduce first-class support for scenario tests](https://github.com/junit-team/junit5/issues/48)?

Yes. Starting with the `0.0.17` release, _scenario_ tests are supported at the test argument level by default.

- for a test class
  - order the test methods
  - execute the test methods sequentially
  - if a test method fails, remaining test methods are skipped

- Scenario test execution of test **arguments** has not been addressed.
  - the test scenario is tested per test argument
  - a test scenario failure for one test argument doesn't skip testing the test scenario for remaining test arguments

- Test methods should be ordered using the `@Verifyica.Order` annotation to ensure proper test method ordering.

---

### Defining test method ordering using the `@Verifyica.Order` annotation is cumbersome. Is there an alternative way?

Yes. Starting with version `0.6.0` two new annotations have been added to define ordering.

- `@Verifyica.Experimental.DependsOn`
- `@Verifyica.Experimental.DependsOns`

Test method ordering algorithm...

1. order test methods by `@Verifyica.DisplayName` annotation (the default display name is the full method name).
2. order test methods by `@Verifyica.Order` annotation
3. order test methods by `@Verifyica.Experimental.DependsOn` / `@Verifyica.Experimental.DependsOn` annotations

---

### How to skip execution of a test method?

`Execution` has static methods to throw an `Execution.ExecutionSkippedException` to skip execution, reporting it as skipped.

Example:

```java
    @Verifyica.Test
    public void test(Integer argument) throws Throwable {
        // Skips execution if the argument is even
        Execution.skipIfCondition(argument % 2 == 0);

        assertThat(argumentContext.testArgument().payload(Integer.class) % 2).isOdd();
    }
```

---

### My `ThreadLocal` is null. Why?

Verifyica has two thread pools:

- test class thread pool
- test argument thread pool

A thread from the test class thread pool is allocated and used to create the test class, run `@Verifyica.Prepare`, `@Verifyica.Conclude`, and `close()` (if the class implements `AutoClosable`) methods.

If argument supplier parallelism is `1`...

- `@Verifyica.BeforeAll`
- `@Verifyica.BeforeEach`
- `@Verifyica.Test`
- `@Verifyica.AfterEach`
- `@Verifyica.AfterAll`

... are all executed on the previously allocated test class thread pool. (i.e. same thread)

If argument supplier parallelism is greater than `1`...

- `@Verifyica.BeforeAll`
- `@Verifyica.BeforeEach`
- `@Verifyica.Test`
- `@Verifyica.AfterEach`
- `@Verifyica.AfterAll`

... are ran on a thread allocated from the test argument thread pool.

---

### Why did you remove test class filtering / test method ordering? `ClassDefinition` and `MethodDefinition`?

For a general purpose test engine, these made sense. But if you combine the concept of scenario tests, it allowed any `ClassInterceptor` to change the test scenario intent.

i.e. a poorly or incorrectly `ClassInterceptor` could change or apply incorrect logic breaking the intent of the test author.

- Why is my test method order incorrect?
- Why is my test method being ignored/skipped?

---

### Is there a `CsvSource`? `JsonSource`? `YamlSource`? `TextFileSource`, etc. ?

No. While it would be possible to create a `CsvSource`, `JsonSource`, `YamlSource`, `TextFileSource`, etc... the specifics are very test dependent.

- Which library to use?
  - everyone uses something different
- Which options do you allow?
  - CSV with or with quotes
- etc.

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

### Is Eclipse / VSCode / NetBeans supported?

Currently, there are issues with the tools that would have to be addressed by those projects.

Verifyica is implemented use JUnit 5 Platform test engine semantics for custom test engines.

#### VSCode

An issue has been created for VSCode [Issue 1730](https://github.com/microsoft/vscode-java-test/issues/1730)

- tests are detected
- tests will run
- the VSCode test window doesn't show correct test results
- VSCode has various issues running the JUnit 5 (Jupiter) parameterized tests which possible could be related

#### Eclipse

- Initial testing showed issues with how it runs JUnit 5 Platform based test engines

### NetBeans

- NetBeans has not been tested

---

### I see a class/classes (`org.verifyica.engine.*`) in the `Engine` module that may be useful... can I use them in tests?

Only use classes in the `API` module.

Classes in the `Engine` module are considered internal and can/will change.

---

### How can I help?

The GitHub Insights traffic / Maven Central statistics show increasing project interest, but real usage and feedback is invaluable.

---

Copyright (C) 2024-present Verifyica project authors and contributors
