# Класс LifetimeObserverException

Специализированный тип исключения.

### Вложенные типы
* `public enum Kind { NoServiceRegisteredForType, CalledOutsideOfConfiguring, CalledInsideOfConfiguring, }` - перечисление, служащее для описания вида ошибки. 
  - `NoServiceRegisteredForType` - если в контейнере внедрения зависимостей не зарегистрирован тип, который теперь регистрируется для наблюдения;
  - `CalledOutsideOfConfiguring` - метод вызван вне параметра-делегата `config` статического метода `Add(...)` (или `AddLifetimeObserver(...)`), хотя должен вызываться внутри него;
  - `CalledInsideOfConfiguring` - метод вызван внутри параметра-делегата `config` статического метода `Add(...)` (или `AddLifetimeObserver(...)`), хотя должен вызываться вне его;

### Свойства
