# Система типов Dart в глубину: вопросы на собеседовании

Верхние и нижние типы, reified-дженерики, вариантность, вывод типов, FutureOr, extension type. Senior · 18 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/dart-type-system/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. В Dart три top-типа: `Object?`, `dynamic` и `void`. Чем они отличаются и почему `Object` к ним не относится?

Все три вмещают любое значение, включая `null`; разница только в том, что компилятор позволяет с ним делать. `Object?` сохраняет статическую проверку, `dynamic` её отключает, а `void` запрещает использовать значение вообще.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66501)

### 2. Что такое тип `Never` и когда функция должна возвращать `Never`, а не `void`?

`Never` называют bottom-типом: это подтип любого типа без единого значения, поэтому выражение типа `Never` никогда не завершается; оно бросает исключение или зацикливается. Объявите хелпер как `Never`, если он всегда бросает, и тогда flow analysis знает, что код после вызова недостижим.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66502)

### 3. Что значит, что система типов Dart является sound, и какие проверки типов всё ещё выполняются во время выполнения?

Sound означает, что статический тип никогда не врёт: выражение типа `String` всегда вычисляется в `String`, или программа бросает исключение до того, как неверное значение будет использовано. Dart добивается этого проверками при компиляции плюс коротким списком проверок во время выполнения.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66517)

### 4. Как flow analysis решает, что продвигают проверка на null и `is`, и что отменяет продвижение?

Flow analysis сужает статический тип локальной переменной или параметра после проверки вроде `x is String` или `x != null`, чтобы использовать её как более узкий тип без приведения. Продвижение действует, только пока Dart может доказать, что переменная не менялась после проверки.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66512)

### 5. Дженерики в Dart реифицированы, в отличие от Java. Что можно делать с аргументом типа во время выполнения и чего по-прежнему нельзя?

Каждый дженерик-объект хранит свои аргументы типа во время выполнения, поэтому `is List<String>` и `as Map<String, int>` выполняют настоящие проверки, а параметр типа `T` внутри тела обозначает настоящий тип. По-прежнему нельзя создать экземпляр `T` или вызвать его статические члены.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66503)

### 6. В чём разница между `x is T` и `x.runtimeType == T` и почему `runtimeType` не стоит использовать в логике?

`is` задаёт вопрос о подтипе и продвигает переменную; `runtimeType == T` сравнивает точный класс вместе с аргументами типа. Подкласс, приватный класс реализации или другой аргумент типа никогда не совпадут, поэтому используйте `is`, паттерны или `switch` по sealed-классу, а `runtimeType` оставьте для логов.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66514)

### 7. Как работает вывод типов в Dart и когда он молча откатывается к `dynamic`?

Вывод типов достраивает типы, которые вы не написали, в двух направлениях: сверху вниз, из контекстного типа (`List<String> a = [];`), и снизу вверх, из самих выражений (`[1, 2]` даёт `List<int>`). Если ни одно направление ничего не даёт, выбирается `dynamic`, по умолчанию без предупреждения.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/how-does-darts-type-inference-work/)

### 8. Этот код присваивает `List<Dog>` переменной `List<Animal>` и добавляет `Cat`. Скомпилируется ли он и что произойдёт при запуске?

```dart
class Animal {}
class Dog extends Animal {}
class Cat extends Animal {}

void addStray(List<Animal> animals) => animals.add(Cat());

void main() {
  final dogs = <Dog>[Dog()];
  final List<Animal> animals = dogs;
  print(animals.length);
  addStray(animals);
  print(dogs.length);
}
```

Он компилируется, печатает `1`, а затем `addStray` бросает `type 'Cat' is not a subtype of type 'Dog' of 'value'`. Дженерик-классы в Dart ковариантны, поэтому `List<Dog>` является подтипом `List<Animal>`, и рантайм платит за это проверкой типа при каждой записи.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66504)

### 9. Что делает ключевое слово `covariant` у параметра и почему `operator ==` должен принимать `Object other`?

`covariant` позволяет переопределению сузить параметр до подтипа, что обычное правило переопределения запрещает. Компилятор принимает сужение и вместо этого вставляет проверку типа во время выполнения в начало метода.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66505)

### 10. В этом парсере нигде нет `as`, но он падает с `type 'Null' is not a subtype of type 'int'`. Откуда взялся каст?

```dart
class User {
  final int id;
  final String name;
  User(this.id, this.name);

  factory User.fromJson(Map<String, dynamic> json) {
    final int id = json['id'];
    return User(id, json['name']);
  }
}

void main() {
  print(User.fromJson({'name': 'Ada'}).name);
}
```

У `json['id']` статический тип `dynamic`, а присваивание `dynamic` переменной `int` означает неявный даункаст: компилятор вставляет ту же проверку, что дал бы `as int`. Ключа нет, значение равно `null`, и эта проверка бросает исключение.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66511)

### 11. Найдите баг: `get<AuthRepository>()` бросает «AuthRepository is not registered» сразу после того, как приложение зарегистрировало репозиторий.

```dart
abstract interface class AuthRepository {}
class HttpAuthRepository implements AuthRepository {}

class Locator {
  final _services = <Type, Object>{};

  void register<T extends Object>(T service) => _services[T] = service;

  T get<T extends Object>() =>
      _services[T] as T? ?? (throw StateError('$T is not registered'));
}

void main() {
  final locator = Locator()..register(HttpAuthRepository());
  print(locator.get<AuthRepository>());
}
```

`register(HttpAuthRepository())` выводит `T` из аргумента, поэтому сервис сохраняется под ключом `HttpAuthRepository`. Ключ типа `Type` совпадает только с точно таким же типом, а не с супертипом, поэтому поиск по `AuthRepository` промахивается и бросает исключение.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66518)

### 12. Почему `void Function(Object)` можно передать туда, где ожидается `void Function(Dog)`, а `void Function(Dog)` не подходит на место `void Function(Animal)`?

Функциональные типы контравариантны по параметрам и ковариантны по возвращаемому типу: замена может принимать больше, чем обещает слот, и возвращать что-то более узкое.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66510)

### 13. Ваш `maxOf<T extends Comparable<T>>` работает для `DateTime` и собственного `Money`, но `maxOf<int>` не компилируется. Почему и что написать вместо этого?

`int` реализует лишь `Comparable<num>`, а `Comparable<int>` является подтипом `Comparable<num>`, но не наоборот, поэтому `T extends Comparable<T>` отвергает `int`. Для чисел принимайте `Comparator<T>` или пишите версию для `num`.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66506)

### 14. Что такое extension type, чем он отличается от класса-обёртки и где его гарантия исчезает во время выполнения?

Extension type (Dart 3.3) описывает представление существующего типа, на этапе компиляции: `extension type UserId(String value)` даёт `String` собственный статический тип и API без объекта-обёртки. Во время выполнения он стирается до representation-типа, так что `UserId` оказывается просто `String`.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66513)

### 15. Найдите баг: в логах видны полные номера телефонов, хотя каждое поле лога проходит через `mask`.

```dart
extension type Email(String value) {}
extension type Phone(String value) {}

// Masks personal data before a log field is written.
String mask(Object? field) {
  if (field is Email) {
    return '***@${field.value.split('@').last}';
  }
  if (field is Phone) {
    return '***${field.value.substring(field.value.length - 4)}';
  }
  return '***';
}

void main() => print(mask(Phone('+77011234567')));
```

Extension types стираются во время выполнения, поэтому `field is Email` проверяет лишь `is String` и даёт `true` для любой `String`. Номер телефона попадает в ветку `Email`, `split('@').last` возвращает его целиком, и в лог уходит полный номер.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66519)

### 16. Что напечатает этот код и что он говорит о `FutureOr<T>` как о типе?

```dart
import 'dart:async';

FutureOr<Object> load() => Future<String>.value('data');

Future<void> main() async {
  final raw = load();
  print(raw is Future);
  final v = await raw;
  print(v.runtimeType);
  print(<FutureOr<Object?>>[] is List<Object?>);
}
```

Он печатает `true`, `String`, `true`. `FutureOr<T>` представляет собой неразмеченное объединение (untagged union) `T` и `Future<T>`, и при `T = Object` ветви пересекаются: нигде не записано, из какой ветви пришло значение, поэтому `await` разворачивает future, даже если вы задумывали его как данные.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66509)

### 17. Код, полный `Map<String, dynamic>`, проходит анализ без замечаний и всё равно падает на кастах. Что ловят `strict-casts`, `strict-raw-types` и `strict-inference`?

Эти падения ловит `strict-casts`: он запрещает неявные даункасты из `dynamic`, и `String name = json['name'];` становится ошибкой анализатора. Два других флага показывают места, где анализатор молча откатился к `dynamic`.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66515)

### 18. Вы публикуете пакет, главный класс которого является дженериком. Как сделать его публичный API типобезопасным для вызывающих?

Ограничивайте параметры типа границей `Object`, чтобы null не значил две вещи, не пускайте `dynamic` и «сырые» типы в публичные сигнатуры, принимайте `Iterable<T>` только для чтения и возвращайте копии, а не внутренние коллекции.

[Полный ответ →](https://irbisa.com/ru/topic/dart-type-system/#q-66516)
