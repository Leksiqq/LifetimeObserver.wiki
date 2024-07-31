# LifetimeGauge class
A ready-made sensor that receives events from `LifetimeObserver` and displays the number of created, finalized objects, as well as the maximum number of simultaneously “live” objects at the time of the request.
### Constructor
- `public LifetimeGauge(LifetimeObserver lifetimeObserver)`.
### Methods
- `public IEnumerable<Type> GetTracedTypes()` - returns a list of types registered for monitoring.
- `public (int created, int released, int waterMark) GetCounts(Type type)` - returns the corresponding quantities for type `type`.
- `public void Stop()` - stops receiving events from `LifetimeObserver`.

**Previously:** ([LifetimeEventArgs](LifetimeEventArgs-en)) **Start:**([Overview](Overview)) **Next:**([Demo and principles of use](Demo-and-principles-of-use))