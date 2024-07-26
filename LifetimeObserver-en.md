**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# LifetimeObserver class
Library façade class. Registers in the dependency injection container as a Singleton service.

### Events
* `public event LifetimeEventHandler? LifetimeEventOccured` - occurs when an object begins to be observed after it is created and after it is cleaned up by the garbage collector. The second event may require a forced build. The delegate has a metric: `public delegate void LifetimeEventHandler(object? sender, LifetimeEventArgs args)`.
* `public event EventHandler? NextTracedCount` - occurs after the next specified number of objects of observable types is created, regardless of type. Recommended for forcing garbage collection.

### Properties
* `public int CountTracedForRaisingEvent { get; set; } = 100;` - sets the number of objects of all observable types, after the creation of which the `NextTracedCount` event will be raised.

### Methods
* `public static void Add(IServiceCollection services, Action<LifetimeObserver> config, bool isEnabled)` - connects the observation mechanism; the types that will be observed must be specified in the `config` method. If `isEnabled` is `false`, no tracing occurs. You can also use the `public static IServiceCollection AddLifetimeObserver(this IServiceCollection services, Action<LifetimeObserver> config, bool isEnabled = true)` extension as an alternative. 
**Important**: by the time this method is called, all types of observable objects must already be registered in the dependency injection container, in addition, the objects themselves must also be obtained from the container, otherwise they will not be observed!
#### Example
````
HostApplicationBuilder builder = Host.CreateApplicationBuilder();
...
builder.Services.AddLIfetimeObserver(lto =>
{
 lto.Trace<SingletonModel>();
 lto.Trace<ScopedModel>();
 lto.Trace<TransientModel>();
});
...
IHost host = builder.Build();
````
* `public void Trace(Type type, bool manual = false)` - registers the **class** `type` to be observed. This method can only be called **within** the `config` delegate parameter of the `Add(...)` (or `AddLifetimeObserver(...)`) static method, otherwise an exception will be thrown. The `manual` argument with the value `true` means that this type is not introduced through dependency injection, and each instance of it will be traced through a call to the `TraceObject(...)` method.
* `public void Trace<T>(bool manual = false)` - registers the **class** `T` to be observed. This method can only be called **within** the `config` delegate parameter of the `Add(...)` (or `AddLifetimeObserver(...)`) static method, otherwise an exception will be thrown. The `manual` argument with the value `true` means that this type is not introduced through dependency injection, and each instance of it will be traced through a call to the `TraceObject(...)` method.
* `public void TraceObject(object obj, object? info = null)` - runs a lifetime trace of a specific object not injected through dependency injection.
* `public IEnumerable<Type> GetTracedTypes()` - returns a list of types registered for monitoring. This method can only be called **outside** of the `config` delegate parameter of the static `Add(...)` (or `AddLifetimeObserver(...)`) method, otherwise an exception will be thrown.
* `public bool ChangeInfo(object obj, object? info)` - replaces information associated with the observed object. The passed `info` object must be simple and have no references to other objects, for example, a string or structure with fields of primitive types or strings. Otherwise, the observer's work will be disrupted. Returns `true` if the specified object is observed, otherwise `false`.

**Start:**([Overview](Overview)) **Next:**([LifetimeObserverException](LifetimeObserverException-en))