# Линты, анализатор и ревью кода: вопросы на собеседовании

analysis_options, наборы линтов, dart fix, dart format, custom_lint, аннотации, ревью PR. Middle · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/lints-and-analysis/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое `analysis_options.yaml` и что в нём можно настроить?

`analysis_options.yaml` лежит в корне пакета и настраивает анализатор Dart: какой набор правил наследуется, какие дополнительные линты включены, с какой строгостью сообщается каждая диагностика, какие файлы пропускаются и какая ширина строки у форматтера.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66601)

### 2. Чем отличаются `dart analyze`, `dart fix` и `dart format`?

`dart analyze` сообщает о проблемах, не трогая код, `dart fix` применяет автоматические исправления, которые анализатор знает для этих проблем, а `dart format` переписывает пробелы и переносы строк в единый официальный стиль.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66617)

### 3. Если включён `flutter_lints`, что `flutter analyze` сообщит об этом виджете и как исправить каждую проблему?

```dart
class Greeting extends StatelessWidget {
  Greeting({this.name});
  final String? name;

  @override
  Widget build(BuildContext context) {
    print('build $name');
    return Column(children: [
      Container(height: 16, child: const Text('Hi')),
      Container(child: Text(name ?? 'guest')),
      const Icon(Icons.star, color: Color(0xFF00)),
    ]);
  }
}
```

Шесть info: нет `key`, конструктор мог бы быть `const`, вызов `print`, `Container`, который служит лишь `SizedBox`, `Container`, который ничего не делает, и цвет со слишком коротким hex. `flutter analyze` считает info фатальными, так что CI упадёт.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66619)

### 4. Чем отличаются `lints`, `flutter_lints` и `very_good_analysis` и как выбрать один из них?

Все три представляют собой пакеты с готовым набором правил, который подключается через `include`: `lints` содержит базовый набор от команды Dart, `flutter_lints` добавляет поверх него правила для Flutter и приходит с `flutter create`, а `very_good_analysis` даёт гораздо более строгий сторонний набор.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66602)

### 5. Как изменить строгость линта и какие правила стоит повышать до `error`?

В секции `analyzer: errors:` любой код диагностики можно перевести в `error`, `warning`, `info` или `ignore`. Повышайте правила, нарушение которых означает баг в рантайме, невидимый ревьюеру в диффе; стилевые правила оставляйте на `info`.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66603)

### 6. Какие линты во Flutter ловят настоящие баги, а не стиль, и что предотвращает каждый из них?

Небольшая группа: линты, которые ловят всегда ложные сравнения, сломанное равенство, future без `await`, `BuildContext` после того, как виджет уже исчез, и секреты, напечатанные в лог устройства. Почти всё остальное касается читаемости.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66607)

### 7. Найдите баг: при ответе 404 экран профиля остаётся на индикаторе загрузки, а в консоли появляется необработанная ошибка.

```dart
enum ApiFailure { notFound, server }

Future<User> fetchUser(http.Client client, Uri url) async {
  final res = await client.get(url);
  if (res.statusCode == 404) throw ApiFailure.notFound;
  if (res.statusCode != 200) throw ApiFailure.server;
  return User.fromJson(jsonDecode(res.body) as Map<String, dynamic>);
}

Future<void> loadProfile(Uri url) async {
  try {
    profile.value = ProfileLoaded(await fetchUser(client, url));
  } on Exception catch (e) {
    profile.value = ProfileError(e);
  }
}
```

`ApiFailure` представляет собой обычный enum, а не `Exception`, поэтому `on Exception catch` его не ловит. Ошибка вылетает из `loadProfile`: экран остаётся в состоянии загрузки, а `ApiFailure.notFound` всплывает как необработанная ошибка.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66621)

### 8. Чем отличаются `// ignore:`, `// ignore_for_file:` и `analyzer: exclude:` и что из этого допустимо в PR?

`// ignore:` глушит одно правило в одной строке, `// ignore_for_file:` глушит его во всём файле, включая код, который напишут позже, а `exclude:` полностью убирает файлы из анализа вместе с ошибками. На ревью принимайте самую узкую форму с причиной рядом.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66604)

### 9. Что делают `@override`, `@immutable`, `@protected`, `@visibleForTesting` и `@mustCallSuper` и что на самом деле их проверяет?

Это метаданные, которые читает анализатор: `@override` из `dart:core`, остальные из `package:meta`, который реэкспортирует `foundation` во Flutter. Нарушение даёт предупреждения анализатора, а не ошибки компиляции: `dart analyze` в CI на них падает, а `flutter run` и `flutter build` код всё равно соберут.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66613)

### 10. Найдите баг: DevTools показывает в памяти на один `ChatViewModel` больше каждый раз, когда пользователь открывает и закрывает чат.

```dart
abstract class ViewModel {
  final _subs = <StreamSubscription<Object?>>[];
  void watch<T>(Stream<T> s, void Function(T) f) => _subs.add(s.listen(f));
  Future<void> dispose() => Future.wait([for (final s in _subs) s.cancel()]);
}

class ChatViewModel extends ViewModel {
  ChatViewModel(ChatRepository repo) {
    watch(repo.messages(), messages.add);
  }
  final messages = <Message>[];
  Timer? _typing;

  @override
  Future<void> dispose() async => _typing?.cancel();
}
```

`ChatViewModel.dispose` переопределяет базовый метод, не вызывая `super.dispose()`, поэтому подписки, созданные через `watch`, никогда не отменяются. Стрим репозитория держит в памяти view model каждого закрытого чата и продолжает добавлять в неё сообщения.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66620)

### 11. Как переименовать публичный метод в пакете, от которого зависят другие приложения, не сломав им сборку?

Добавьте новое имя, оставьте старое как метод-прокладку с `@Deprecated('Use X instead')` и удалите его только в следующей мажорной версии. Положите в пакет `fix_data.yaml`, чтобы `dart fix --apply` переписал вызовы за пользователей пакета.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66612)

### 12. Как поддерживать единое форматирование в команде и что изменилось в `dart format` с Dart 3.7?

Пусть решает инструмент: все запускают `dart format`, CI падает на любом диффе, и никто не спорит о вёрстке кода на ревью. В Dart 3.7 появился новый «высокий» (tall) стиль, который выбирается по языковой версии пакета, поэтому поднятие ограничения SDK переформатирует весь репозиторий.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/how-do-you-keep-formatting-consistent-across-a-team/)

### 13. Что должно быть в pre-commit хуке, а что в CI, и почему хук не может быть главной проверкой качества?

Проверкой служит CI, а хук остаётся удобством: хуки лежат в `.git/hooks`, который не клонируется, а `git commit --no-verify` пропускает их намеренно. В хук идут быстрые самоисправляющие проверки по застейдженным файлам, в CI идёт полный набор.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66614)

### 14. `dart analyze` падает в CI на коде, который IDE показывает чистым. Анализатор тот же. Что отличается?

Инструмент тот же, отличаются входные данные. Смотрите на версию SDK, разрешённые версии пакетов, файлы на диске и на то, какие директории анализируются и с какими флагами.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66605)

### 15. Как найти неиспользуемый код, зависимости и ассеты во Flutter-проекте и чего не найдёт ни один инструмент?

Анализатор доказывает что-то только в пределах одной библиотеки: неиспользуемые импорты, приватные члены и мёртвые ветки. Для публичных классов, пакетов и ассетов нужны инструменты на весь проект, а всё, до чего добираются через строку, невидимо для всех них.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66610)

### 16. Этот `State` проходит анализатор и свой виджет-тест. Что вы отметите на код-ревью?

```dart
class _OrderPageState extends State<OrderPage> {
  final _note = TextEditingController();
  Order? _order;
  @override
  void initState() {
    super.initState();
    _load();
  }
  Future<void> _load() async {
    final order = await OrderRepository().fetch(widget.orderId);
    setState(() => _order = order);
  }
  @override
  Widget build(BuildContext context) =>
      Column(children: [Text(_order?.title ?? 'Loading'), TextField(controller: _note)]);
}
```

Пять проблем, которые не ловит ни один линт: контроллер не освобождается, ошибка загрузки не обрабатывается, `setState` может выполниться после того, как виджет исчез, репозиторий создаётся внутри виджета, а новый `orderId` игнорируется.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66618)

### 17. Половину PR написал ИИ-ассистент. Что вы проверите перед апрувом, помимо того, что ловят `flutter analyze` и тесты?

Планка та же, что для любого PR, но с прицелом на слабые места сгенерированного кода: непроверенные зависимости, код вне соглашений проекта, заглушённые ошибки и проверки безопасности, а также тесты, которые проходят при любом коде. Автор должен уметь объяснить каждую строку.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66622)

### 18. Как вы проводите код-ревью во Flutter-команде: что ищете помимо анализатора и как формулируете комментарии?

Форматирование и линты отдайте инструментам, а человеческое внимание тратьте на то, чего они не видят: стейт и жизненный цикл, пути ошибок, границы слоёв и тесты. У каждого комментария должна быть строгость и причина или вопрос, а не просто вердикт.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66616)

### 19. Как превратить повторяющийся комментарий на ревью в собственное правило линтера и как заставить его работать в CI?

Напишите плагин анализатора, который обходит разрешённое AST и сообщает диагностику. С Dart 3.10 есть официальная система плагинов, которую запускает сам `dart analyze`; многие команды всё ещё используют более старый `custom_lint`, которому нужен отдельный шаг в CI.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66609)

### 20. Ревьюер хочет, чтобы CI падал, когда файл длиннее 300 строк или цикломатическая сложность функции больше 10. Вы согласитесь?

Используйте метрики как сигнал в pull request, а не как жёсткий барьер: число говорит, какой код стоит прочитать, но не говорит, хорош ли он, а жёсткий порог начинают обходить.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66611)

### 21. Строгий набор правил в приложении на 200 000 строк выдаёт 4 000 замечаний. Как внедрить его без одного неревьюабельного диффа?

Включайте поэтапно: сначала `dart fix`, затем оставьте оставшиеся правила видимыми, но неблокирующими для старого кода и блокирующими для кода, который трогает PR, и разбирайте долг по одному правилу небольшими PR.

[Полный ответ →](https://irbisa.com/ru/topic/lints-and-analysis/#q-66615)
