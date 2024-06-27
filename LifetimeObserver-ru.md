# Класс LifetimeObserver
Фасадный класс библиотеки. Регистрируется в контейнере внедрения зависимостей как Singleton-сервис. 

### События
* `public event LifetimeEventHandler? LifetimeEventOccured` - возникает при начале наблюдения за объектом после его создания и после его уборки сборщиком мусора. Второе событие может потребовать принудительной сборки. Делегат имеет метрику: `public delegate void LifetimeEventHandler(object? sender, [LifetimeEventArgs](LifetimeEventArgs-ru) args)`