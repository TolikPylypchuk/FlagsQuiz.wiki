If you need to use services in your activities or fragments, don't create instances. Instead, use dependency injection provided by Dagger.

This article provides a tutorial for activities, but it's the same for fragments.

First of all, your activity needs to extend `dagger.android.DaggerActivity`. This way you don't have to write the code to initiate the injection yourself. If you are already extending a specialized activity class, then add this line to the `onCreate()` method (before calling `super.onCreate`):

```java
AndroidInjection.inject(this);
```

Secondly, have the services as fields in your activity class. Dagger cannot inject private fields, and because non-private fields are evil, you also have to implement a setter for the field.

Here's an example. Suppose, you have a service interface, a service implementation, and an activity. Imports are skipped for brevity.

```java
// SomeService.java

public interface SomeService {
    // Some important methods
}
```

```java
// SomeServiceImpl.java

public interface SomeServiceImpl {
    // Implementations of those important methods
}
```

```java
// SomeActivity.java

public class SomeActivity extends DaggerActivity {

    private SomeService someService;

    @Inject
    void setSomeService(SomeService someService) {
        this.someService = someService;
    }

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
    }

    // Other stuff
}
```

As you can see, the service setter is package-private. There's no need to make it `public`, because it is only used by Dagger.

Also, `SomeActivity` doesn't use `SomeServiceImpl`, but instead uses the interface, `SomeService`. Moreover, it doesn't even know about its existence. You should always inject a service interface, because otherwise it would partially defeat the purpose of dependency injection.

Thirdly, to know what to inject and how to inject it, Dagger uses modules and components. Modules provide the actual instances of services. Components serve as mediators between modules and Dagger.

In order for Dagger to inject dependencies into `SomeActivity`, you have to add this:

```java
// SomeAppModule.java

@Module
public abstract class SomeAppModule {

    @ContributesAndroidInjector
    public abstract SomeActivity contributeSomeActivityInjector();

    // Contributors for other activities

    // Provided instances
}
```

Dagger will generate a class which extends this module. It will also generate a class which implements the component interface.

In the FlagsQuizApp there's only one module: `ua.edu.lnu.ami.flagsquiz.di.FlagsQuizAppModule`. You should add activity contributor methods to this module.