# Кодогенерация и build_runner: вопросы на собеседовании

build_runner, part-файлы, json_serializable, freezed, build.yaml, source_gen, время сборки. Middle · 18 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/code-generation/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое `build_runner` и почему Dart генерирует код на этапе сборки, а не использует рефлексию в рантайме?

`build_runner` представляет собой инструмент для разработки, который прогоняет генераторы кода (builders) по пакету и записывает обычные Dart-файлы вроде `user.g.dart`. Flutter опирается на него, потому что в нём нет `dart:mirrors`: рефлексия сломала бы tree shaking и AOT-компиляцию.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/what-is-build-runner-and-why-does-dart-generate-code-at-build-time-instead/)

### 2. Зачем модели на `json_serializable` нужны `part 'user.g.dart';` и методы-обёртки (forwarders) к `_$UserFromJson`?

Сгенерированные функции приватные (начинаются с `_`), поэтому должны лежать в той же библиотеке, что и ваш класс. Файл через `part` разделяет область видимости и импорты библиотеки; файл, подключённый через `import`, был бы отдельной библиотекой и не увидел бы их.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/why-does-a-json-serializable-model-need-part-user-g-dart-and-the-forwarders/)

### 3. Чем отличаются `build_runner build`, `watch` и `clean` и что сегодня делает `--delete-conflicting-outputs`?

`build` генерирует один раз и завершается, `watch` продолжает работать и при каждом сохранении перегенерирует только изменённое, а `clean` удаляет кэш сборки в `.dart_tool/build`. `--delete-conflicting-outputs` (`-d`) с build_runner 2.7 ничего не делает: устаревшие файлы всегда перезаписываются.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/what-is-the-difference-between-build-runner-build-watch-and-clean/)

### 4. Как управлять именами ключей и значениями enum в `json_serializable`: `snake_case`, одно переименованное поле, пропущенное поле, неизвестное значение enum?

Аннотациями: `fieldRename` в `@JsonSerializable` переименовывает все ключи, `@JsonKey(name: ...)` переопределяет одно поле, `includeFromJson`/`includeToJson: false` исключает поле, а `@JsonValue` вместе с `unknownEnumValue` безопасно маппят значения enum.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66419)

### 5. Нужно ли коммитить в git сгенерированные файлы `.g.dart` и `.freezed.dart`?

Для приложения обычно нет: добавьте их в gitignore и генерируйте после каждого клона и в CI. Для публикуемого пакета да: `dart pub publish` пропускает файлы из gitignore, а пользователи пакета ваши билдеры никогда не запускают.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/should-generated-g-dart-and-freezed-dart-files-be-committed-to-git/)

### 6. Что выведет здесь `print(order.toJson())` и почему это может сломать код, который не проходит через `jsonEncode`?

```dart
@JsonSerializable()
class Order {
  const Order(this.id, this.address);
  final String id;
  final Address address; // Address is @JsonSerializable too

  Map<String, dynamic> toJson() => _$OrderToJson(this);
}

void main() {
  final order = Order('42', const Address('Almaty'));
  print(order.toJson());
  print(jsonEncode(order.toJson()));
}
```

Выведется `{id: 42, address: Instance of 'Address'}`: по умолчанию сгенерированный `toJson` кладёт в map сам вложенный объект. `jsonEncode` всё равно даёт правильный JSON лишь потому, что вызывает `toJson()` у любого объекта, который не умеет кодировать.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66404)

### 7. Что произойдёт, если передать каждый из этих трёх ответов в сгенерированный `Profile.fromJson`?

```dart
@JsonSerializable()
class Profile {
  const Profile({required this.name, required this.age, this.bio});
  final String name;
  final int age;
  final String? bio;

  factory Profile.fromJson(Map<String, dynamic> json) =>
      _$ProfileFromJson(json);
}

Profile.fromJson({'name': 'Ann', 'age': 30.0}); // 1
Profile.fromJson({'name': null, 'age': 30}); // 2
Profile.fromJson({'name': 'Ann', 'age': '30'}); // 3
```

Первый сработает, два других бросят `TypeError`. Сгенерированный код только приводит типы: `(json['age'] as num).toInt()` принимает `30.0`, но `json['name'] as String` отвергает `null`, а строка `'30'` не является `num`.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66406)

### 8. Как сериализовать тип, с которым `json_serializable` не справляется, например, время в epoch-миллисекундах или value-объект `Money`?

Напишите `JsonConverter<T, Json>` с `fromJson` и `toJson` и повесьте его на поле, на класс или передайте через `converters:` в `@JsonSerializable`. Тогда генератор вызывает ваш конвертер вместо приведения типа.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66405)

### 9. Найдите баг: пользователь меняет на экране профиля только имя, а на сервере пропадают его био и аватар.

```dart
// PATCH /me: the server updates only the keys present in the body
@JsonSerializable(fieldRename: FieldRename.snake)
class ProfilePatch {
  const ProfilePatch({this.name, this.bio, this.avatarUrl});
  final String? name;
  final String? bio;
  final String? avatarUrl;

  Map<String, dynamic> toJson() => _$ProfilePatchToJson(this);
}

// Edit profile screen: the user changed only the name
Future<void> rename(Dio dio, String name) =>
    dio.patch<void>('/me', data: ProfilePatch(name: name).toJson());
```

Сгенерированный `toJson` пишет все поля, включая `null`, поэтому тело запроса выглядит как `{"name":"Ann","bio":null,"avatar_url":null}`. В PATCH явный `null` означает «очистить поле», поэтому сервер стирает био и аватар.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66420)

### 10. Что генерирует `freezed` и когда достаточно обычного `sealed`-класса или `@JsonSerializable`?

`freezed` генерирует `==` и `hashCode` по всем полям, `toString`, `copyWith`, умеющий и обнулить поле, и классы за factory-конструкторами. Обычного `sealed`-класса или `@JsonSerializable` достаточно, когда не нужны ни равенство по значению, ни `copyWith`.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/what-does-freezed-generate-for-you/)

### 11. Эта модель компилировалась с freezed 2, а после обновления до freezed 3 падает с «Missing concrete implementations». Что изменилось?

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'point.freezed.dart';

@freezed
class Point with _$Point {
  const factory Point({required double x, required double y}) = _Point;
}

// error: Missing concrete implementations of
// 'getter mixin _$Point on Object.x' and 'getter mixin _$Point on Object.y'.
```

Freezed 3 требует, чтобы аннотированный класс был `abstract` (одиночный data-класс) или `sealed` (union). `Point` объявлен конкретным классом с миксином `_$Point`, а в freezed 3 этот миксин объявляет `x` и `y` абстрактными геттерами, поэтому анализатор сообщает о нереализованных членах.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66418)

### 12. Найдите баг: round-trip-тесты для этих событий проходят, но в продакшене каждое событие `screen_view` не декодируется.

```dart
// Server events: {"type": "purchase", "sku": "A1", "cents": 990}
//                {"type": "screen_view", "route": "/home"}
@Freezed(unionKey: 'type')
sealed class Event with _$Event {
  const factory Event.purchase({required String sku, required int cents}) =
      Purchase;
  const factory Event.screenView({required String route}) = ScreenView;

  factory Event.fromJson(Map<String, dynamic> json) => _$EventFromJson(json);
}
```

Freezed использует имя конструктора как значение union, поэтому сгенерированный `fromJson` ждёт `'screenView'`, а не `'screen_view'`. Каждое такое событие бросает `CheckedFromJsonException` с `Invalid union type "screen_view"!`, и ответ, в котором оно есть, не парсится.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66421)

### 13. Для чего нужен `build.yaml` и как ограничить файлы, которые обрабатывает билдер?

`build.yaml` в корне пакета настраивает билдеры этого пакета: какие файлы читает каждый из них (`generate_for`), его опции и запускается ли он вообще (`enabled`). Сузить `generate_for` до папок с аннотированными классами и есть самый дешёвый способ ускорить сборку.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66409)

### 14. Вы добавили строку в ARB-файл и запустили `build_runner`, а в `AppLocalizations` так и нет нового геттера. Почему?

ARB-файлы не входят в пайплайн build_runner. `AppLocalizations` генерирует `flutter gen-l10n`, команда Flutter tool, которую настраивает `l10n.yaml`; она же запускается при `flutter run` и `flutter build`, если в `pubspec.yaml` задано `generate: true`.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66415)

### 15. Полная сборка `build_runner` занимает несколько минут. Куда уходит время и как его сократить?

В основном на то, что анализатор разрешает библиотеки для билдеров: каждый аннотированный файл разрешается вместе со всем, что он импортирует. Время возвращается, если меньше файлов доходит до меньшего числа билдеров, кэш сборки остаётся тёплым, а build_runner свежим.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66410)

### 16. Как написать собственный генератор кода на `source_gen` и как `build_runner` его подхватывает?

Унаследуйтесь от `GeneratorForAnnotation<T>` и верните генерируемый код из `generateForAnnotatedElement`, оберните генератор в `SharedPartBuilder` внутри factory-функции верхнего уровня и объявите эту функцию в `build.yaml` пакета-генератора.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66412)

### 17. Почему в монорепозитории `build_runner` ничего не генерирует для feature-пакета и как настроить генерацию по всем пакетам?

Билдер применяется только к пакетам, которые напрямую зависят от его пакета (`auto_apply: dependents`), а обычный запуск пишет выходные файлы только в тот пакет, где его запустили. Каждому feature-пакету нужна своя dev-зависимость на генератор, а генерация идёт по пакетам или с `--workspace`.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66413)

### 18. Что случилось с макросами Dart и что это значит для кодогенерации в вашем проекте?

Команда Dart отменила макросы в январе 2025 года, до их выхода: выполнение пользовательского кода внутри компилятора и анализатора на каждое нажатие клавиши слишком дорого обходилось скорости IDE и hot reload. Кодогенерация остаётся на build_runner, и усилия ушли в его ускорение.

[Полный ответ →](https://irbisa.com/ru/topic/code-generation/#q-66414)
