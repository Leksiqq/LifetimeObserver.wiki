# класс LifetimeGauge
Готовый датчик, получающий события от `LifetimeObserver` и выдающий количество созданных, финализированных объектов, а также максимальное к моменту запроса количество одновременно "живых" объектов.
### Конструктор
- `public LifetimeGauge(LifetimeObserver lifetimeObserver)`.
### Методы
- `public IEnumerable<Type> GetTracedTypes()` - возвращает список зарегистрированных для наблюдения типов. 
- `public (int created, int released, int waterMark) GetCounts(Type type)` - возвращает соответствующие количества для типа `type`.
- `public void Stop()` - прекращает получать события от `LifetimeObserver`.

**Раньше:** ([LifetimeEventArgs](LifetimeEventArgs-ru)) **Начало:**([Обзор](Обзор)) **Дальше:**([Демо и принципы использования](Демо-и-принципы-использования))