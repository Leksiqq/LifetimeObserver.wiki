**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Class LifetimeEventArgs
The type of the event argument associated with the object's lifetime.

### Properties
* `public LifetimeEventKind Kind { get; }` - type of event. The `public enum LifetimeEventKind` enumeration has members:
 - `Created` - corresponds to the object creation event;
 - `Finalized` - approximately corresponds to the event that the object has been collected by the garbage collector.
* `public Type Type { get; }` - the type of the object with which the event occurred.
* `public string? Info { get; }` - the result of calling the object's `ToString()` method after creating the object. If you need to mark the object with some other information, you must call the `ChangeInfo(...)` method of the `LifetimeObserver` object.
* `public int Hash { get; }` - the value of calling the object's `GetHashCode()` method after creating the object. We proceed from the assumption that this value does not change in the future.

**Previously:** ([LifetimeObserverException](LifetimeObserverException-en)) **Start:**([Overview](Overview)) **Next:**([LifetimeGauge](LifetimeGauge-en)[LifetimeGauge](LifetimeGauge-en))