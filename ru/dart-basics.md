# Основы Dart: вопросы на собеседовании

Переменные, типы, функции, null safety и базовый синтаксис Dart. Junior · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/dart-basics/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Какие встроенные типы есть в Dart и что значит «всё является объектом»?

Основные типы Dart: `int` и `double` (оба подтипы `num`), `String`, `bool` и коллекции `List`, `Set` и `Map`. Любое значение является объектом, даже `3` и `null`, поэтому у чисел есть методы вроде `3.isOdd`.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/#q-2)

### 2. В чём разница между `var`, `dynamic` и `Object?` в Dart?

`var` просит компилятор вывести статический тип из инициализатора; `dynamic` выключает статическую проверку типов; `Object?` является настоящим типом, который принимает любое значение, но почти ничего не даёт вызвать, пока вы не проверите, что внутри.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-is-the-difference-between-var-dynamic-and-object-in-dart/)

### 3. В чём разница между `final` и `const` в Dart?

Оба значат, что переменной присваивают значение один раз. `final` получает значение в рантайме, когда выполняется эта строка; `const` должен быть константой времени компиляции, а созданный объект глубоко неизменяем и канонизирован: это один общий экземпляр.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-is-the-difference-between-final-and-const-in-dart/)

### 4. Что такое sound null safety в Dart и чем отличаются nullable и non-nullable типы?

Тип без `?` никогда не может содержать `null`, и компилятор это гарантирует; `String?` явно разрешает `null`. «Sound» (надёжная) означает, что гарантия действует и в рантайме: non-nullable переменная никогда не бывает `null`, и компилятор может на это опираться.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-is-sound-null-safety-in-dart/)

### 5. Что делают null-aware операторы `?.`, `??`, `??=`, `?..`, `...?` и оператор `!`?

Они обрабатывают `null` без `if`: `?.` обращается к члену, только если получатель не null, `??` подставляет запасное значение, `??=` присваивает, только если переменная null, а `!` утверждает, что значение не null, и бросает исключение, если это не так.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-do-the-null-aware-operators-and-the-operator-do/)

### 6. Что делают `is`, `is!` и `as` в Dart и почему `as` может упасть в рантайме, а `is` не может?

`is` и `is!` проверяют тип значения в рантайме и возвращают `bool`, а успешная проверка продвигает переменную до этого типа. `as` выполняет приведение: оно велит компилятору считать значение этим типом и бросает `TypeError` в рантайме, если догадка неверна.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/#q-60114)

### 7. Чем отличаются позиционные, именованные и необязательные параметры в Dart и что делает `required`?

По умолчанию параметр позиционный и обязательный. Параметры в `[ ]` необязательные и позиционные; параметры в `{ }` именованные, необязательные, если не помечены `required`, и передаются по имени в любом порядке.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-is-the-difference-between-positional-named-and-optional-parameters-in-dart/)

### 8. Что такое стрелочные функции, анонимные функции и замыкания в Dart?

В Dart функция является значением: её можно положить в переменную, передать в другую функцию и вернуть. Стрелочная функция использует короткий синтаксис тела, у анонимной функции нет имени, а замыканием называют функцию, которая продолжает пользоваться переменными той области, где её создали.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-are-arrow-functions-anonymous-functions-and-closures-in-dart/)

### 9. Что такое `typedef` в Dart и как объявить тип функции?

Тип функции описывает сигнатуру: `void Function(String)` значит «принимает `String`, ничего не возвращает». `typedef` даёт имя любому типу, чаще всего сигнатуре колбэка, чтобы написать её один раз, а не повторять везде.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-is-a-typedef-in-dart/)

### 10. Что может содержать `enum` в Dart начиная с Dart 2.17 (поля, `const`-конструктор, методы, `implements`) и как превратить значение в `String` и обратно?

Начиная с Dart 2.17 enum является классом с фиксированным набором константных экземпляров: у него бывают `final`-поля, `const`-конструктор, методы и геттеры, и он может реализовать интерфейсы. `value.name` даёт `String`, а `Plan.values.byName(s)` превращает строку обратно.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-can-a-dart-enum-hold-since-dart-2-17-fields-a-const-constructor-methods/)

### 11. Чем отличаются `List`, `Set` и `Map` и какие методы коллекций должен знать каждый Dart-разработчик?

Выбирайте по тому, как будете читать данные: `List` хранит порядок и допускает дубликаты, `Set` хранит уникальные значения с быстрым `contains`, `Map` ищет значения по уникальному ключу. Все три обобщённые, а у `List` и `Set` общие методы `Iterable`.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-is-the-difference-between-list-set-and-map/)

### 12. Как работают каскад `..`, spread `...` и collection `if` / `for` в Dart?

Каскад `..` выполняет несколько операций над одним объектом и возвращает этот объект. Spread `...` вставляет все элементы одной коллекции в литерал другой, а collection `if` / `for` добавляют элементы по условию или в цикле прямо внутри литерала.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/how-do-the-cascade-the-spread-and-collection-if-for-work-in-dart/)

### 13. Что выведет этот код и как Dart передаёт объекты в переменные и функции?

```dart
void reassign(List<int> items) {
  items = [99];
}

void mutate(List<int> items) {
  items.add(4);
}

void main() {
  final a = [1, 2, 3];
  final b = a;
  b.add(0);
  reassign(a);
  mutate(b);
  print(a);
}
```

Выведет `[1, 2, 3, 0, 4]`. Переменные хранят ссылки, и Dart передаёт копию ссылки: `b` и оба параметра указывают на один и тот же список, поэтому `add` его меняет, а `items = [99]` лишь перепривязывает локальный параметр.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/#q-60104)

### 14. Если бы каждая из строк A–E выполнялась отдельно, какие из них бросят исключение в рантайме и какой список в каждой переменной?

```dart
void main() {
  final a = [1, 2];
  a.add(3);                    // line A

  const b = [1, 2];
  b.add(3);                    // line B

  final c = List.unmodifiable(a);
  c[0] = 9;                    // line C

  final d = List.filled(2, 0);
  d[0] = 9;                    // line D
  d.add(1);                    // line E
}
```

Строки B, C и E бросят `UnsupportedError`; A и D отработают. `final` замораживает только переменную, `const` и `List.unmodifiable` замораживают содержимое, а `List.filled` создаёт список фиксированной длины: элементы менять можно, а длину нельзя.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/#q-60105)

### 15. Найдите баг: после одного хода `X` появляется в каждой строке этой доски.

```dart
class Board {
  Board(this.size) : cells = List.filled(size, List.filled(size, '.'));

  final int size;
  final List<List<String>> cells;

  void place(int row, int col, String mark) => cells[row][col] = mark;

  String render() => cells.map((row) => row.join()).join('\n');
}

void main() {
  final board = Board(3)..place(0, 1, 'X');
  print(board.render());
}
```

`List.filled` вычисляет значение-заполнитель один раз, поэтому все строки указывают на один и тот же объект внутреннего списка. Запись в `cells[0][1]` меняет этот единственный список, и `X` появляется в каждой строке.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/#q-60115)

### 16. Как устроена обработка ошибок в Dart и чем `Exception` отличается от `Error`?

Опасный код оборачивают в `try`, конкретные типы обрабатывают через `on Type`, объект и стек-трейс получают через `catch (e, st)`, а очистку делают в `finally`. `Exception` обозначает ожидаемый сбой, который нужно обработать; `Error` служит признаком бага, который надо чинить, а не ловить.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/how-does-error-handling-work-in-dart/)

### 17. Для чего в Dart нужен `assert` и почему проверку данных в продакшене нужно делать через `throw`, а ветки только для debug оформлять через `kDebugMode`?

`assert(condition, message)` проверяет ваши собственные допущения во время разработки. Он работает только в debug-сборке и вырезается из profile и release, поэтому плохое значение, которое assert ловит у вас на машине, в сборке из стора проходит молча.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-is-assert-for-in-dart/)

### 18. Что выведет этот код и почему цикл `for` и цикл `while` ведут себя по-разному?

```dart
void main() {
  final callbacks = <void Function()>[];

  for (var i = 0; i < 3; i++) {
    callbacks.add(() => print(i));
  }

  var j = 0;
  while (j < 3) {
    callbacks.add(() => print(j));
    j++;
  }

  for (final cb in callbacks) cb();
}
```

Выведет `0 1 2 3 3 3`, по одному числу на строку. Цикл `for` в Dart создаёт свежую `i` на каждой итерации, поэтому каждое замыкание хранит своё значение; цикл `while` использует одну `j`, объявленную снаружи, поэтому все три замыкания делят её и видят итоговое значение `3`.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/#q-60113)

### 19. Найдите баг: этот контроллер иногда падает с «Null check operator used on a null value» в `refreshAvatar`.

```dart
class ProfileController {
  ProfileController(this.api);
  final AvatarApi api;
  User? user; // cleared on logout

  Future<void> refreshAvatar() async {
    if (user == null) return;
    final url = await api.fetchAvatarUrl(user!.id);
    user!.avatarUrl = url;
  }

  void logout() => user = null;
}
```

`user` является полем, а `await` даёт выполниться другому коду: если `logout()` обнулит его, пока запрос в пути, `user!` в последней строке бросит исключение. Проверка на `null` до `await` ничего не гарантирует про поле после него.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/#q-60116)

### 20. В чём разница между `==` и `identical()` в Dart и как на неё влияет канонизация `const`?

`identical(a, b)` проверяет, указывают ли две ссылки на один и тот же объект в памяти; `==` проверяет равенство так, как его определил класс. По умолчанию `==` проверяет идентичность, пока класс его не переопределит, как это делают `String`, `int` и value-классы.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-is-the-difference-between-and-identical-in-dart/)

### 21. Почему `0.1 + 0.2 == 0.3` в Dart даёт false и как хранить и считать деньги?

`double` является 64-битным двоичным числом с плавающей точкой: у 0.1 нет точного двоичного представления, и ошибки округления накапливаются. Деньги храните как `int` в минимальных единицах (центы, тиыны) или в десятичном типе, форматируя только для вывода.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/#q-60108)

### 22. Чем отличаются UTC и локальные значения `DateTime` в Dart и как хранить и сравнивать даты, чтобы пользователи за границей видели верное время?

`DateTime` хранит момент времени (микросекунды с 1970 года по UTC) и флаг `isUtc`; часового пояса в нём нет. Храните и передавайте UTC с явным `Z`, вызывайте `toLocal()` только для отображения, а моменты сравнивайте через `isAtSameMomentAs`.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/how-do-utc-and-local-datetime-values-differ-in-dart/)
