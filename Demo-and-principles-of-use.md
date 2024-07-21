### Demo and test source files
* Demo: [LifetimeObserverDemo](../tree/v1.0.0/Demo/LifetimeObserverDemo)
* Tests:[TestProject1](../tree/v1.0.0/Tests/TestProject1)
* Common library for Demo and tests: [LifetimeObserverDemoCommon](/tree/v1.0.0/Demo/LifetimeObserverDemoCommon)

In the case of both Demo and tests, the same configuration is used. Basically, it is implemented in the `LifetimeObserverDemoCommon` library.

We take three classes, each with three interfaces. We register them in the dependency injection container in all possible ways:
````
HostApplicationBuilder builder = Host.CreateApplicationBuilder();
builder.Services.AddSingleton<ISingletonByType, SingletonModel>();
builder.Services.AddSingleton<ISingletonByInstance>(new SingletonModel());
builder.Services.AddSingleton<ISingletonByFactory>(s => new SingletonModel());
builder.Services.AddScoped<IScopedByType, ScopedModel>();
builder.Services.AddScoped<IScopedByFactory>(s => new ScopedModel());
builder.Services.AddTransient<ITransientByType, TransientModel>();
builder.Services.AddTransient<ITransientByFactory>(s => new TransientModel());
builder.Services.AddKeyedSingleton<ISingletonByType, SingletonModel>(1);
builder.Services.AddKeyedSingleton<ISingletonByType, SingletonModel>(2);
builder.Services.AddKeyedSingleton<ISingletonByInstance>(3, new SingletonModel());
builder.Services.AddKeyedSingleton<ISingletonByInstance>(4, new SingletonModel());
builder.Services.AddKeyedSingleton<ISingletonByFactory>(5, (s, k) => new SingletonModel());
builder.Services.AddKeyedSingleton<ISingletonByFactory>(6, (s, k) => new SingletonModel());
builder.Services.AddKeyedScoped<IScopedByType, ScopedModel>(1);
builder.Services.AddKeyedScoped<IScopedByType, ScopedModel>(2);
builder.Services.AddKeyedScoped<IScopedByFactory>(3, (s, k) => new ScopedModel());
builder.Services.AddKeyedScoped<IScopedByFactory>(4, (s, k) => new ScopedModel());
builder.Services.AddKeyedScoped<ITransientByType, TransientModel>(1);
builder.Services.AddKeyedScoped<ITransientByType, TransientModel>(2);
builder.Services.AddKeyedScoped<ITransientByFactory>(3, (s, k) => new TransientModel());
builder.Services.AddKeyedScoped<ITransientByFactory>(4, (s, k) => new TransientModel());
````
Then we register the observation:
````
builder.Services.AddLifetimeObserver(lto =>
{
 lto.Trace<SingletonModel>();
 lto.Trace<ScopedModel>();
 lto.Trace<TransientModel>();
});
````
Then we randomly get objects from the dependency injection container, store references to them for a while, then release them. We collect information using the `LifetimeEventOccured` handler, and perform cleaning in the `NextTracedCount` handler. We also randomly change the information attached to objects using the `ChangeInfo(...)` method.

The observer object is accessible from the dependency injection container as a service of type `Net.Leksi.Util.LifetimeObserver`.

### Console Demo Application
![2024-06-27_18-10-24](https://github.com/Leksiqq/LifetimeObserver/assets/103742789/2127baf7-0a24-4d97-9813-279725f179b0)
- `--referenced-count` - the number of objects to which we simultaneously store references, by default `0`, which means that we do not store.
- `--requests-count` - the number of requests for objects from the dependency injection container, default `0`, which means that the application will run until stopped.
- `--seed` - seed for random, used for tests, default `-1`, which means that it is generated in the application.
- `--with-log-style` - enables log output mode, used for tests. By default, the numbers of living objects by class are displayed.
- `--next-traced-count` - counter size for the `NextTracedCount` event.

![2024-06-27_18-29-40](https://github.com/Leksiqq/LifetimeObserver/assets/103742789/77add6bb-5242-43d7-ab04-bf7d58956f35)

For the test, the output will be something like this:

![2024-06-27_18-32-44](https://github.com/Leksiqq/LifetimeObserver/assets/103742789/4a980538-2f46-442f-8291-80c5804d295c)

Since the garbage collector in NUnit does not work as expected, it was decided to launch a separate process that generates the log and process it in the test.

### Tests

![2024-06-27_18-36-32](https://github.com/Leksiqq/LifetimeObserver/assets/103742789/c065ac92-6dfe-425f-ba0c-5ab7e17067e7)

`TestSequence` checks that using observation we get objects from the dependency injection container in the same order as without using it. To do this, in both cases we play the same randomly generated script and compare the results, which should match.

![Screenshot 2024-06-27 211538](https://github.com/Leksiqq/LifetimeObserver/assets/103742789/89c45ec2-afa6-4b6c-98cc-2ba3ea2058da)

`TestObserver` contains a reference to the `LifetimeObserverDemo.csproj` project, so it compiles it, then uses a call to `dotnet list ...` to find and run the `dotnet run...` process with the appropriate configuration for it. In the example, this is the `Debug` configuration that is displayed in the output, also the number in the last line shows the quantitiesabout observable objects that were not removed by the time the application was completed. The study showed that this number does not exceed the number of options for obtaining observables from the dependency injection container, that is, it corresponds to the consumption of additional memory of the order of O(1). The corresponding check is also included in the test.
### If instances of the classes we are interested in are not supplied via dependency injection

If the class is under our control, we can place an event somewhere in a static class and raise it from the constructor. In the handler of such an event, call the `TraceObject(...)` method. Accordingly, tracing of such a class should be started with the `manual = true` argument. This way we will avoid dependence with the `LifetimeObserver` class.
````
public static class NotifyInstanceCreated
{
    public static EventHandler? InstanceCreated;
    internal static EventArgs s_instanceCreatedArgs = new();
}
...
public class BindingProxy
{
    ...
    public BindingProxy()
    {
        NotifyInstanceCreated.InstanceCreated?.Invoke(this, NotifyInstanceCreated.s_instanceCreatedArgs);
    }
    ...
}
...
NotifyInstanceCreated.InstanceCreated += (s, e) => _myLifetimeObserverInstance.TraceObject(s);
````

**Previously:** ([LifetimeEventArgs](LifetimeEventArgs-en)) **Start:**([Overview](Overview))