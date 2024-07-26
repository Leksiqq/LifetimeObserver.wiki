# Класс LifetimeObserver
Фасадный класс библиотеки. Регистрируется в контейнере внедрения зависимостей как Singleton-сервис. 

### События
* `public event LifetimeEventHandler? LifetimeEventOccured` - возникает при начале наблюдения за объектом после его создания и после его уборки сборщиком мусора. Второе событие может потребовать принудительной сборки. Делегат имеет метрику: `public delegate void LifetimeEventHandler(object? sender, LifetimeEventArgs args)`.
* `public event EventHandler? NextTracedCount` - возникает после создания очередного заданного количества объектов наблюдаемых типов, независимо от типа. Рекомендуется использовать для принудительной сборки мусора.

### Свойства
* `public int CountTracedForRaisingEvent { get; set; } = 100;` - задаёт количество объектов всех наблюдаемых типов, после создания которых будет возбуждено событие `NextTracedCount`.

### Методы
* `public static void Add(IServiceCollection services, Action<LifetimeObserver> config, bool isEnabled)` - подключает механизм наблюдения, в методе `config` должны быть заданы типы, которые будут наблюдаться. Если параметр `isEnabled` имеет значение `false`, трассировка не происходит. Также можно использовать расширение `public static IServiceCollection AddLifetimeObserver(this IServiceCollection services, Action<LifetimeObserver> config, bool isEnabled = true)` в качестве альтернативы. **Важно**: к моменту вызова данного метода все типы наблюдаемых объектов уже должны быть зарегистрированы в контейнере внедрения зависимостей, кроме того, сами объекты требуется также получать из контейнера, в противном случае они не будут наблюдаться!
#### Пример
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
* `public void Trace(Type type, bool manual = false)` - регистрирует **класс** `type`, подлежащий наблюдению. Вызывать данный метод можно только **внутри** параметра-делегата `config` статического метода `Add(...)` (или `AddLifetimeObserver(...)`), в противном случае возникнет исключение. Аргумент `manual` со значением `true` означает, что данный тип не вводится через внедрение зависимостей, а каждый его экземпляр будет трассироваться через вызов метода `TraceObject(...)`.
* `public void Trace<T>(bool manual = false)` - регистрирует **класс** `T`, подлежащий наблюдению. Вызывать данный метод можно только **внутри** параметра-делегата `config` статического метода `Add(...)` (или `AddLifetimeObserver(...)`), в противном случае возникнет исключение. Аргумент `manual` со значением `true` означает, что данный тип не вводится через внедрение зависимостей, а каждый его экземпляр будет трассироваться через вызов метода `TraceObject(...)`.
* `public void TraceObject(object obj, object? info = null)` - запускает трассировку времени жизни конкретного объекта, не вводимого через внедрение зависимостей.
* `public IEnumerable<Type> GetTracedTypes()` - возвращает список зарегистрированных для наблюдения типов. Данный метод можно вызвать только **вне** параметра-делегата `config` статического метода `Add(...)` (или `AddLifetimeObserver(...)`), в противном случае возникнет исключение.
* `public bool ChangeInfo(object obj, object? info)` - заменяет связанную с наблюдаемым объектом информацию. Передаваемый объект `info` должен быть простым, не иметь ссылок на другие объекты, например, строкой или структурой с полями примитивных типов или строк. В противном случае работа наблюдателя будет нарушена. Возвращает `true` если указанный объект наблюдается, иначе - `false`.

**Начало:**([Обзор](Обзор)) **Дальше:**([LifetimeObserverException](LifetimeObserverException-ru))