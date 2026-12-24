# ООП в Dart: вопросы на собеседовании

Классы, наследование, интерфейсы, примеси и абстрактные классы. Junior · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/oop-dart/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Какие четыре принципа ООП существуют и как каждый из них выглядит в Dart?

Инкапсуляция прячет состояние за публичным API, наследование переиспользует код родителя, полиморфизм позволяет одному вызову выполнять разные реализации, а абстракция показывает, что объект делает, но не как. В Dart им соответствуют приватность через `_`, `extends`, переопределение методов и абстрактные классы.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-60213)

### 2. Как работают конструкторы в Dart (обычные, именованные и списки инициализации) и почему `final`-поля нужно задать до тела конструктора?

Обычный (generative) конструктор создаёт новый экземпляр; именованный, например `Point.origin()`, даёт дополнительный способ создать тот же класс с понятным названием. `final`-поля нужно задать до тела (через `this.x`, инициализатор поля или список инициализации), потому что в теле они уже доступны только для чтения.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/how-do-constructors-work-in-dart-generative-named-and-initializer-lists/)

### 3. Что такое `factory`-конструктор, чем он отличается от обычного и может ли он вернуть `null` или закешированный экземпляр?

`factory`-конструктор не обязан создавать новый объект: его тело само решает, что вернуть (закешированный экземпляр, синглтон или подтип). Закешированный экземпляр вернуть можно, а `null` нельзя: с null safety фабрика класса `User` обязана вернуть non-null `User`.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/what-is-a-factory-constructor-how-does-it-differ-from-a-generative-one/)

### 4. Что делает `super.key` в конструкторе виджета и когда super-параметры использовать нельзя?

`super.key` является super-параметром: конструктор принимает `key` и передаёт его в конструктор суперкласса. `const Home({super.key})` означает ровно `const Home({Key? key}) : super(key: key)`, только короче, а тип берётся у родителя.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-60206)

### 5. Поддерживает ли Dart перегрузку методов и как добиться того же эффекта?

Нет: в классе не может быть двух методов или конструкторов с одним именем и разными параметрами. Тот же эффект дают необязательные и именованные параметры, именованные конструкторы или просто разные имена методов.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-60214)

### 6. В Dart нет ключевого слова `private`. Как работает приватность через `_` и что означает конструктор `._()`?

Имя, начинающееся с `_`, приватно для своей библиотеки (обычно это файл), а не для класса: код в том же файле может им пользоваться, а другие файлы нет. Приватный именованный конструктор вроде `Cart._()` не даёт другим библиотекам напрямую создавать класс или наследоваться от него.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/dart-has-no-private-keyword/)

### 7. Как работают геттеры и сеттеры в Dart и почему публичное поле можно заменить геттером, не сломав вызывающий код?

У каждого поля уже есть неявный геттер, а если оно не `final`, то и сеттер; `get` и `set` позволяют написать эти методы доступа вручную. Поскольку `cart.total` читается одинаково, будь `total` полем или вычисляемым геттером, одно можно заменить другим, не трогая вызывающий код.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-60205)

### 8. Когда член класса стоит делать `static` и чего статические члены делать не могут?

`static`-член принадлежит самому классу, а не объекту: на всю программу он существует в одном экземпляре. Делайте член статическим, когда он не зависит от конкретного объекта (константы, общий кеш, хелпер вроде `int.parse`).

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-60202)

### 9. В чём разница между `extends`, `implements` и `with` и какое место здесь занимает абстрактный класс?

`extends` наследует реализацию родителя (родитель только один), `implements` берёт только контракт и заставляет написать каждый член заново, а `with` добавляет члены миксина. Абстрактный класс нельзя инстанцировать; его используют либо как базу для `extends`, либо как контракт для `implements`.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/what-is-the-difference-between-extends-implements-and-with/)

### 10. Что такое миксин, когда его выбирают вместо наследования и что делает конструкция `on`?

Миксин представляет собой переиспользуемый набор членов, который добавляется в класс через `with`, даже в несвязанные иерархии. Он нужен для способности, которая есть у нескольких классов, но не выражает отношение «является»; `on Base` разрешает применять миксин только к подклассам `Base`, поэтому внутри можно вызывать члены `Base` и `super`.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/what-is-a-mixin-when-do-you-use-one-instead-of-inheritance/)

### 11. Что такое extension-методы, что они дают по сравнению с функциями-хелперами и когда они не срабатывают?

Extension добавляет методы, геттеры, сеттеры или операторы к типу, который вам не принадлежит (`String`, `DateTime`, `BuildContext`), без наследования. По сравнению с `StringUtils.capitalize(s)` вызов `s.capitalize()` виден в автодополнении и естественно встраивается в цепочки.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/what-are-extension-methods-what-do-they-give-you-over-helper-functions/)

### 12. Как работает перегрузка операторов в Dart и какие операторы можно перегрузить?

Вы объявляете метод экземпляра с ключевым словом `operator`, `Money operator +(Money other)`, и дальше `a + b` вызывает его. Перегрузить можно только фиксированный набор операторов, а составные формы вроде `+=` работают автоматически.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-40)

### 13. Этот `Set` должен был убрать дубликат, но печатает `2`. Чего не хватает и что будет, если изменить объект, который уже лежит в множестве?

```dart
class Point {
  Point(this.x, this.y);
  int x, y;

  @override
  bool operator ==(Object other) =>
      other is Point && other.x == x && other.y == y;
}

void main() {
  final points = {Point(1, 2), Point(1, 2)};
  print(points.length);
}
```

Не хватает `hashCode`: `Set` и `Map` сначала сравнивают хеш-коды и вызывают `==` только при совпадении, а у двух отдельных объектов identity-хеши разные. Контракт: из `a == b` следует `a.hashCode == b.hashCode`.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-60209)

### 14. Что такое callable-класс (класс с методом `call()`) и когда его стоит писать?

Класс с методом `call` можно вызывать как функцию: `getUserName('42')` выполняет `getUserName.call('42')`. Такой класс нужен, когда функции требуется состояние или настройка (use case со своим репозиторием, валидатор со своими ограничениями), но читаться она должна как одно действие.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-60215)

### 15. Почему виджеты и модели во Flutter неизменяемые и как обеспечить неизменяемость в Dart (`final`, `@immutable`, `copyWith`)?

Flutter замечает изменение, сравнивая старый объект с новым; если изменить объект на месте, это один и тот же объект, и `ValueNotifier`, BLoC, `updateShouldNotify` и `select` в Riverpod ничего не заметят. Неизменяемая модель плюс `copyWith` дают новый объект на каждое изменение.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/why-are-flutter-widgets-and-models-immutable/)

### 16. Что такое `const`-конструктор и почему Flutter предпочитает `const`-виджеты?

`const`-конструктор позволяет создать объект на этапе компиляции; одинаковые `const`-выражения канонизируются в один общий экземпляр, поэтому `const Text('Hi')` остаётся одним и тем же объектом при каждом build. Когда перестроенный родитель отдаёт Flutter этот же экземпляр, элемент пропускает перестройку всего поддерева.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/what-is-a-const-constructor/)

### 17. Что контролируют модификаторы классов Dart 3 `base`, `interface`, `final`, `sealed` и `mixin class`?

Они ограничивают, что другие библиотеки могут делать с классом: `base` разрешает только наследование, `interface` разрешает только реализацию, `final` не разрешает ни того ни другого, `sealed` фиксирует набор подтипов, чтобы `switch` мог быть исчерпывающим, а `mixin class` позволяет использовать класс ещё и после `with`.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/what-do-the-dart-3-class-modifiers-base-interface-final-sealed-and-mixin-class/)

### 18. Почему Flutter предпочитает композицию наследованию и как бы вы отрефакторили раздутый базовый класс `BaseScreen`?

Наследование привязывает подкласс к внутренностям и порядку вызовов базового класса, поэтому одно изменение в базе может сломать подклассы, которые вы не трогали (проблема хрупкого базового класса). Flutter её избегает: виджеты оборачивают виджеты, а поведение приходит через child, билдеры и контроллеры.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-60210)

### 19. Найдите баг: в интеграционном тесте `ApiClient(baseUrl: server.url)` всё равно отправляет запросы в продовый API.

```dart
class ApiClient {
  ApiClient._(this.baseUrl);
  final String baseUrl;

  static ApiClient? _instance;

  factory ApiClient({required String baseUrl}) =>
      _instance ??= ApiClient._(baseUrl);

  Uri endpoint(String path) => Uri.parse('$baseUrl$path');
}
```

Фабрика кеширует первый экземпляр в статическом поле и молча игнорирует `baseUrl` при всех следующих вызовах, поэтому тот, кто первым создал `ApiClient`, фиксирует URL для всего изолята: тесты, флейворы и переключатель на стейджинг получают прод.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-60216)

### 20. Что напечатает этот код и почему замена `with Caching, Logging` на `with Logging, Caching` меняет результат?

```dart
class Base {
  String fetch() => 'base';
}

mixin Caching on Base {
  @override
  String fetch() => 'cache(${super.fetch()})';
}
mixin Logging on Base {
  @override
  String fetch() => 'log(${super.fetch()})';
}

class Repo extends Base with Caching, Logging {}

void main() => print(Repo().fetch());
```

Он напечатает `log(cache(base))`. `with` применяет миксины слева направо, и каждый создаёт новый суперкласс, поэтому самый правый миксин ближе всего к `Repo`: вызов сначала попадает в `Logging.fetch`, его `super.fetch()` уходит в `Caching`, а оттуда `super.fetch()` уходит в `Base`.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-60211)

### 21. Вызов `Screen('home')` бросает `LateInitializationError`. В каком порядке Dart создаёт объект и как это исправить?

```dart
class Base {
  Base() { onInit(); }
  void onInit() {}
}

class Screen extends Base {
  Screen(this.title) : upper = title.toUpperCase() {
    controller = 'controller for $title';
  }
  final String title, upper;
  late final String controller;

  @override
  void onInit() => print('$title $upper $controller');
}
```

Когда выполняется тело конструктора `Base`, `Screen` собран только наполовину. Dart выполняет инициализаторы полей и список инициализации `Screen`, затем весь конструктор суперкласса (список инициализации, потом тело) и только после этого тело `Screen`, поэтому `onInit()` видит `title` и `upper`, но не `controller`.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-60212)

### 22. Найдите баг: `cart.contains(item)` для одного и того же товара возвращает то `true`, то `false` в зависимости от того, лежит в корзине обычная версия или версия со скидкой.

```dart
class Product {
  Product(this.id);
  final String id;
  @override
  bool operator ==(Object other) => other is Product && other.id == id;
  @override
  int get hashCode => id.hashCode;
}
class SaleProduct extends Product {
  SaleProduct(super.id, this.discount);
  final int discount;
  @override
  bool operator ==(Object other) =>
      other is SaleProduct && other.id == id && other.discount == discount;
  @override
  int get hashCode => Object.hash(id, discount);
}
```

`Product.==` проверяет `other is Product`, а этому условию удовлетворяет и любой `SaleProduct`, поэтому обычный товар равен своей версии со скидкой только в одну сторону. `==` перестаёт быть симметричным, и `contains`, `indexOf`, `Set` и `Map` отвечают по-разному в зависимости от порядка аргументов.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/#q-60217)
