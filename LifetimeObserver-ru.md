# Класс LifetimeObserver
Фасадный класс библиотеки. Регистрируется в контейнере внедрения зависимостей как Singleton-сервис. 

### События
* `public event LifetimeEventHandler? LifetimeEventOccured` - возникает при начале наблюдения за объектом после его создания и после его уборки сборщиком мусора. Второе событие может потребовать принудительной сборки. Делегат имеет метрику: `public delegate void LifetimeEventHandler(object? sender, LifetimeEventArgs args)`.
* `public event EventHandler? NextTracedCount` - возникает после создания очередного заданного количества объектов наблюдаемых типов, независимо от типа. Рекомендуется использовать для принудительной сборки мусора.

### Свойства
* `public int CountTracedForRaisingEvent { get; set; } = 100;` - задаёт количество объектов всех наблюдаемых типов, после создания которых будет возбуждено событие `NextTracedCount`.

### Методы
* `public static void Add(IServiceCollection services, Action<LifetimeObserver> config)` - подключает механизм наблюдения, в методе `config` должны быть заданы типы, которые будут наблюдаться. Также можно использовать расширение `public static IServiceCollection AddLIfetimeObserver(this IServiceCollection services, Action<LifetimeObserver> config)` в качестве альтернативы.
#### Пример
````
HostApplicationBuilder builder = Host.CreateApplicationBuilder();
...
builder.Services.AddLIfetimeObserver(lto =>
{
    lto.Trace(typeof(SingletonModel));
    lto.Trace(typeof(ScopedModel));
    lto.Trace(typeof(TransientModel));
});
...
IHost host = builder.Build();
````