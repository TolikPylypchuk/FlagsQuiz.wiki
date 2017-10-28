If you need to use services in your activities, don't create instances. Instead, use dependency injection, provided by Dagger.

First of all, your activity needs to extend `dagger.android.DaggerActivity`. This way you don't have to write the code to initiate the injection yourself.

Secondly, have the services as fields in your activity class. Dagger cannot inject private fields, but because non-private fields are evil, you also have to implement a setter for the field.

Here's an example. Suppose, you have a service interface, a service implementation, and an activity.

```java
// SomeService.java

public interface SomeService {
    // Some importand methods
}
```

```java
// SomeServiceImpl.java

public interface SomeServiceImpl {
    // Implementations of those importand methods
}
```

```java
// SomeActivity.java
// imports are skipped

public class SomeActivity extends DaggerActivity {

    private SomeService someService;

    @Inject
    void setSomeService(SomeService someService) {
        this.someService = someService;
    }

    // Other stuff
}
```

As you can see, the service setter is package-private. There's no need to make it `public`, because it is only used by Dagger.

To know what to inject and how to inject it, Dagger uses modules and components. Modules provide the actual instances of services. Components serve as mediators between modules and Dagger.

In order for Dagger to inject dependencies into `SomeActivity`, you have to add this:

```java
@Module
public abstract class SomeModule {

    @ContributesAndroidInjector
    public abstract SomeActivity contributeSomeActivityInjector();

    // Contributors for other activities

    // Provided instances
}
```

```java
public public interface SomeAppComponent extends AndroidInjector<SomeApp> {
}
```