# Продвинутый Dart: вопросы на собеседовании

Обобщения, расширения, примеси, изоляты, продвинутый dart:core. Middle · 15 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/advanced-dart/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое изолят в Dart и когда стоит выносить в него работу?

Изолят представляет собой независимый Dart-воркер со своей памятью и своим event loop, поэтому он выполняется по-настоящему параллельно с UI-изолятом. Выносить в него стоит работу, которая нагружает CPU и на главном изоляте заняла бы дольше кадра (около 16 мс).

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/what-is-an-isolate-in-dart/)

### 2. Что на самом деле делает модификатор `late` и когда он неуместен?

`late` позволяет присвоить non-nullable переменную после объявления. Компилятор перестаёт проверять, что она задана, а чтение до первого присваивания бросает `LateInitializationError` во время выполнения.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/what-does-the-late-modifier-actually-do/)

### 3. В крашлоге `Bad state: No element`, и стектрейс указывает на вызов `firstWhere`. Что произошло и что писать вместо этого?

Ничего не совпало. `firstWhere` должен вернуть элемент типа `E`, поэтому, когда ни один элемент не проходит проверку, он бросает `StateError` («No element»), а не выдумывает значение.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/#q-60904)

### 4. Как работают дженерики и ограничения типов (bounds) в Dart и зачем они переиспользуемым виджетам и data-классам?

Дженерик-класс или функция принимает параметр типа, который подставляет вызывающий код: `Page<T>` превращается в `Page<User>`. Ограничение вроде `T extends Comparable<T>` сужает набор допустимых типов и позволяет телу вызывать методы этого типа.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/how-do-generics-and-type-bounds-work-in-dart/)

### 5. Найдите баг: `markSeen` падает во время выполнения вместо того, чтобы запомнить, что фото просмотрено.

```dart
class Photo { Photo(this.id); final int id; }
class Meta { bool seen = false; }

// Per-photo UI flags without touching Photo.
final _meta = Expando<Meta>('photoMeta');

void markSeen(Photo photo) {
  final meta = _meta[photo.id] ?? Meta();
  meta.seen = true;
  _meta[photo.id] = meta;
}

void main() {
  markSeen(Photo(7));
  print('marked');
}
```

`Expando` привязывает данные к *объекту*, и ключ должен быть настоящим объектом. `photo.id` имеет тип `int`, а числа, строки, булевы значения, records и `null` отвергаются, поэтому уже первое чтение `_meta[photo.id]` бросает `ArgumentError`.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/#q-60918)

### 6. Extension-методы: что выведет эта программа и какое одно правило объясняет все четыре строки?

```dart
class Animal {}
class Dog extends Animal {}
extension AnimalX on Animal { String speak() => 'animal'; }
extension DogX on Dog { String speak() => 'woof'; }

class Cat { String speak() => 'meow'; }
extension CatX on Cat { String speak() => 'purr'; }

void main() {
  final Animal a = Dog();
  print(a.speak());
  print(Dog().speak());
  print(Cat().speak());
  final dynamic d = Dog();
  print(d.speak());
}
```

Она выведет `animal`, `woof`, `meow`, а затем бросит `NoSuchMethodError`. Extension-члены выбираются на этапе компиляции по статическому типу получателя; реальный тип объекта в выборе не участвует.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/#q-1102)

### 7. Почему `list.map(...)` ничего не выполняет до вызова `toList()` и когда эта ленивость бьёт по рукам?

`map`, `where`, `expand`, `take` и `skip` возвращают ленивый `Iterable`, а не список: ваш колбэк выполняется только тогда, когда результат действительно обходят.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/#q-60901)

### 8. Что такое генераторы `sync*` и `async*` и когда их стоит писать?

Генератор выдаёт последовательность по одному значению через `yield`. Функция `sync*` возвращает `Iterable`, значения которого вычисляются по запросу; функция `async*` возвращает `Stream` и может делать `await` между значениями.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/what-are-sync-and-async-generators/)

### 9. Что выведет эта программа с генератором `sync*`?

```dart
Iterable<int> count() sync* {
  print('start');
  for (var i = 1; i <= 3; i++) {
    print('yield $i');
    yield i;
  }
  print('end');
}

void main() {
  final numbers = count();
  print('created');
  print(numbers.first);
  print(numbers.first);
}
```

Она выведет `created`, затем `start`, `yield 1`, `1`, а потом ещё раз `start`, `yield 1`, `1`. Тело `sync*` не выполняется при вызове функции; оно работает, только пока кто-то обходит результат, и каждый новый обход запускает его с начала.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/#q-60912)

### 10. Что такое `Uint8List` и другие typed-data списки и когда использовать их вместо `List<int>`?

`Uint8List`, `Int32List`, `Float64List` и остальные классы `dart:typed_data` представляют собой списки фиксированной длины, хранящиеся одним плотным блоком «сырых» чисел. Используйте их для бинарных данных (файлы, байты изображений, сеть, буферы FFI), где `List<int>` тратил бы память и требовал копий.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/#q-60913)

### 11. Найдите баг: `byId[selected.id]` печатает `null`, хотя `selected` взят из того же самого списка строк.

```dart
class Row {
  Row(this.id, this.text);
  final int id;
  final String text;
}

var _nextId = 0;
Row _toRow(String line) => Row(_nextId++, line);

void main() {
  final rows = ['a', 'b', 'c'].map(_toRow);
  final selected = rows.first;
  final byId = {for (final r in rows) r.id: r};
  print(byId[selected.id]?.text);
}
```

`map` ленив: `rows` не список, а рецепт, который вызывает `_toRow` заново при каждом проходе. `rows.first` создаёт `Row(0)`, затем цикл `for` создаёт ещё три строки с id 1, 2 и 3, поэтому id 0 в `byId` нет.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/#q-60919)

### 12. Что происходит между Dart-исходниками и release-бинарником (kernel, `gen_snapshot`, tree shaking)?

Фронтенд компилятора переводит Dart в kernel (`.dill`); в release `gen_snapshot` превращает всю программу в машинный код (`libapp.so` на Android, `App.framework` на iOS) после того, как tree shaking по всей программе выбросил всё недостижимое.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/#q-60915)

### 13. Как работает сборщик мусора в Dart (молодое и старое поколение) и что это значит для Flutter-кода?

В Dart поколенческий сборщик мусора. Новые объекты попадают в небольшое молодое пространство, которое scavenger чистит, копируя выживших; объекты, прожившие достаточно долго, переводятся в старое пространство, которое в основном конкурентный mark-sweep собирает и иногда уплотняет.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/how-does-darts-garbage-collector-work-young-and-old-generation/)

### 14. Есть ли в Dart рефлексия? Почему `dart:mirrors` недоступен во Flutter и чем его заменяют?

Рефлексия в Dart есть (`dart:mirrors`), но только в standalone VM. Flutter её отключает, потому что рефлексия позволяет добраться до любого класса или члена по имени, а это ломает tree shaking: компилятору пришлось бы оставлять в каждом приложении всю программу вместе с фреймворком.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/#q-60917)

### 15. Как `WeakReference` и `Expando` позволяют GC забрать закешированные объекты и почему `Finalizer` не деструктор?

Обычный `Map` хранит сильные ссылки, поэтому всё в нём живёт столько же, сколько сам кеш. `WeakReference` и `Expando` ссылаются на объект, не удерживая его; `Finalizer` лишь сообщает постфактум, что объект собран, и может не сработать вообще.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/#q-60911)
