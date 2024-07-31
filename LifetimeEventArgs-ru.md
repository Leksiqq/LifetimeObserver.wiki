# Класс LifetimeEventArgs
Тип аргумента события, связанного с временем жизни объекта.

### Свойства
* `public LifetimeEventKind Kind { get; }` - вид события. Перечисление `public enum LifetimeEventKind` имеет элементы:
 - `Created` - соответствует событию создания объекта;
 - `Finalized` - приблизительно соответствует событию, что объект был собран сборщиком мусора.
* `public Type Type { get; }` - тип объекта, с которым событие произошло.
* `public string? Info { get; }` - результат вызова метода объекта `ToString()` после создания объекта. В случае, если требуется пометить объект какй-то иной информацией, необходимо вызвать метод `ChangeInfo(...)` объекта `LifetimeObserver`.
* `public int Hash { get; }` - значение вызова метода объекта `GetHashCode()` после создания объекта. Исходим из предположения, что в дальнейшем это значение не меняется.

**Раньше:** ([LifetimeObserverException](LifetimeObserverException-ru)) **Начало:**([Обзор](Обзор)) **Дальше:**([LifetimeGauge](LifetimeGauge-ru))