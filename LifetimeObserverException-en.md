**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class LifetimeObserverException

Specialized exception type.

### Nested types
* `public enum Kind { NoServiceRegisteredForType, CalledOutsideOfConfiguring, CalledInsideOfConfiguring, }` - an enumeration used to describe the type of error.
  - `NoServiceRegisteredForType` - if the type that is now registered for monitoring is not registered in the dependency injection container;
  - `CalledOutsideOfConfiguring` - the method is called outside the `config` delegate parameter of the static method `Add(...)` (or `AddLifetimeObserver(...)`), although it should be called inside it;
  - `CalledInsideOfConfiguring` - the method is called inside the `config` delegate parameter of the static method `Add(...)` (or `AddLifetimeObserver(...)`), although it should be called outside of it;
  - `NotAClass` - the `Trace...` method is called with a type parameter that is not a class.

### Properties
* `public Type? Type { get; }` - the type whose registration for observation caused an exception.
* `public Kind KindOfError { get; }` - type of error.

**Previously:** ([LifetimeObserver](LifetimeObserver-en)) **Start:**([Overview](Overview)) **Next:**([LifetimeEventArgs](LifetimeEventArgs-en))