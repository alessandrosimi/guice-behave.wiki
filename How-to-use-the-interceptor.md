# How the interceptors can be use
This is a brief document that describes how an interceptor can be used as generic and specialize mode.
## Generic  
It is common to run some code before and after tests in order to set up the test data or clean the context.
JUnit provides two handy annotations `@Before` and `@After` to implement this but their effect is test specific so they must repeated in each test class. On the other side `TestInterceptor` has been created to generalize these annotation and avoid the duplication of **before-after** methods.
```java
class CleanContextInterceptor extends TestInterceptor {
  @Override
  public void afterTestRuns(Method method) {
    // Clean context
  }
}
```
This example shows hot to create an interceptor that cleans the context after the execution of each test.
## Specific
There are some cases it is desirable to execute some before/after action only for a sub-set of tests. The test interceptor runs for each but it is possible to add some marker or annotation to make this possible.

Let's say each test has to run with a logged user so it is possible to create this interceptor.
```java
class LoginInterceptor extends TestInterceptor {
  @Override
  public void beforeTestRuns(Method method) {
    // Login user
  }
}
```
There are some cases where you need to test the application without any user logged in. So it is possible to create an annotation.
```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.PARAMETER})
public @interface NoUserLogged{}
```
And modify the interceptor in this way.
```java
class LoginInterceptor extends TestInterceptor {
  @Override
  public void beforeTestRuns(Method method) {
    if (!method.isAnnotationPresent(NoUserLogged.class)) {
      // Login user
    }
  }
}
```
In this way the test can be marked with an annotation that expresses the intention of the interceptor.