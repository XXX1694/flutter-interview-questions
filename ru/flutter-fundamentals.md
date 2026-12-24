# Основы Flutter: вопросы на собеседовании

Дерево виджетов, StatelessWidget, StatefulWidget, BuildContext. Junior · 26 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/flutter-fundamentals/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое Flutter, чем он отличается от React Native и других кроссплатформенных фреймворков и какие у него ограничения?

Flutter представляет собой UI-фреймворк от Google для мобильных, веб- и десктопных приложений из одной кодовой базы на Dart. В отличие от React Native он не оборачивает нативные контролы, а рисует каждый пиксель сам своим движком рендеринга.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-is-flutter-how-does-it-differ-from-react-native-and-other-cross-platform/)

### 2. Почему Flutter использует Dart, а не JavaScript или Kotlin?

Dart умеет работать и через JIT (в debug, что даёт hot reload меньше чем за секунду), и через AOT (в release, что даёт быстрый старт и предсказуемую скорость без интерпретатора). К тому же язык развивает Google, поэтому он меняется вместе с фреймворком.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/why-does-flutter-use-dart-rather-than-javascript-or-kotlin/)

### 3. Из каких слоёв состоит архитектура Flutter (framework, engine, embedder) и что делает каждый?

Framework (Dart) содержит виджеты, раскладку, жесты и анимации; engine (C++) запускает рантайм Dart и рендерит кадры через Impeller; embedder представляет собой платформенную оболочку, которая даёт движку поверхность для отрисовки, потоки, ввод и события жизненного цикла.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-are-the-layers-of-flutters-architecture-framework-engine-embedder/)

### 4. В чём разница между императивным и декларативным UI и почему Flutter называют декларативным?

В императивном UI вы шаг за шагом меняете существующие view (`label.setText(...)`); в декларативном вы описываете, как экран должен выглядеть при текущем состоянии, а фреймворк сам вычисляет изменения. Во Flutter такое описание возвращает `build()`: UI = f(state).

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/#q-60319)

### 5. Что значит «всё есть виджет» и почему отступы и прозрачность сделаны отдельными виджетами, а не свойствами?

Любая часть интерфейса (кнопка, но и отступ, выравнивание, тема или обработчик жестов) представляет собой виджет: неизменяемое описание куска экрана, а приложение образует дерево таких виджетов. Flutter делает ставку на композицию: каждый виджет делает одну работу, а раскладка получается их вложением.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-does-everything-is-a-widget-mean/)

### 6. В чём разница между StatelessWidget и StatefulWidget и почему не сделать все виджеты stateful?

`StatelessWidget` не хранит собственных данных и перерисовывается, только когда родитель передал новые значения. `StatefulWidget` хранит меняющиеся данные и перерисовывает себя сам по `setState`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-is-the-difference-between-statelesswidget-and-statefulwidget/)

### 7. Что такое `BuildContext`, что он представляет в дереве и зачем он нужен?

`BuildContext` обозначает место виджета в дереве, а по сути является его `Element`. Каждый вызов `.of(context)` ищет через него **вверх** то, что предоставляет предок: тему, `Navigator`, `Scaffold`, провайдер.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-is-buildcontext-what-does-it-represent-in-the-tree/)

### 8. В каком порядке вызываются методы жизненного цикла State, от создания до уничтожения?

`createState` → `initState` → `didChangeDependencies` → `build`, а в конце `deactivate` → `dispose`. Между ними `build` повторяется после каждого `setState`, а `didUpdateWidget` срабатывает на новые параметры от родителя.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/in-what-order-do-a-state-objects-lifecycle-methods-run-from-creation/)

### 9. Что такое ключи во Flutter и когда нужны `ValueKey`, `ObjectKey`, `UniqueKey` и `GlobalKey`?

Ключ задаёт идентичность виджета. При перестройке Flutter сопоставляет новый виджет с существующим элементом по типу, позиции и ключу, поэтому с ключом элемент и его `State` следуют за виджетом, когда соседи меняются местами.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-are-keys-in-flutter/)

### 10. В чём разница между `main()` и `runApp()` и когда нужен `WidgetsFlutterBinding.ensureInitialized()`?

`main()` служит точкой входа Dart, которую движок вызывает первой; `runApp()` берёт корневой виджет, прикрепляет его к экрану и начинает выдавать кадры. Код до `runApp` выполняется, пока UI Flutter ещё не существует.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-is-the-difference-between-main-and-runapp/)

### 11. Что на самом деле дают MaterialApp и Scaffold и что ломается без них?

`MaterialApp` стоит один раз в корне и даёт то, что нужно всему приложению, а `Scaffold` собирает один экран. Без `MaterialApp` вы получите ошибки вроде «Navigator operation requested with a context that does not include a Navigator» или «No MaterialLocalizations found».

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-do-materialapp-and-scaffold-actually-provide/)

### 12. В чём разница между hot reload, hot restart и полным перезапуском?

Hot reload подставляет изменённый код и сохраняет состояние приложения; hot restart загружает код и заново запускает `main()`, а состояние теряется; полный перезапуск останавливает приложение, пересобирает и переустанавливает его.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-is-the-difference-between-hot-reload-hot-restart-and-full-restart/)

### 13. Для чего нужен `pubspec.yaml` и что означает `^` в версии зависимости?

`pubspec.yaml` служит манифестом проекта: имя, версия, ограничение на SDK, зависимости, dev-зависимости, а также ассеты и шрифты, которые попадут в сборку. `flutter pub get` разрешает его и записывает точные выбранные версии в `pubspec.lock`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-is-pubspec-yaml-for/)

### 14. Приложение работает на мобильных, но в вебе падает на `Platform.isIOS` с «Unsupported operation: Platform._operatingSystem». Как во Flutter правильно ветвиться по платформе?

`Platform` приходит из `dart:io`, у которого нет веб-реализации, поэтому чтение `Platform.isIOS` в браузере бросает `UnsupportedError`. Используйте `kIsWeb` и `defaultTargetPlatform` из `package:flutter/foundation.dart`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/#q-60308)

### 15. Как отлаживать Flutter-приложение и чем отличаются `print`, `debugPrint` и `log`?

Отлаживают брейкпоинтами в IDE, через Flutter DevTools и логи. `print` пишет прямо в stdout, `debugPrint` дробит длинный вывод, чтобы logcat на Android не терял строки, а `log` из `dart:developer` отправляет структурированные записи во вкладку Logging в DevTools.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/how-do-you-debug-a-flutter-app/)

### 16. Как поменять иконку, отображаемое имя и сплеш-скрин Flutter-приложения на Android и iOS?

Всё это живёт в нативных проектах, а не в Dart. Имя задаётся в `android:label` в `AndroidManifest.xml` и в `CFBundleDisplayName` в `ios/Runner/Info.plist`; иконка и сплеш-скрин являются нативными ресурсами, их обычно генерируют пакетами `flutter_launcher_icons` и `flutter_native_splash`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/#q-60326)

### 17. Что такое режимы debug, profile и release во Flutter и как с ними связаны JIT- и AOT-компиляция?

Debug запускает ваш Dart-код на VM с JIT-компилятором: hot reload работает, но приложение медленное и assert включены. Profile и release компилируются AOT в нативный машинный код: release уходит пользователям, а profile добавляет ровно столько трассировки, чтобы измерить производительность.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-are-flutters-debug-profile-and-release-modes/)

### 18. Экран отправляет запрос к API прямо из build() и заваливает сервер. Почему build вызывается так часто и куда переносить вызов?

`build()` обязан быть чистой функцией от входных данных виджета: Flutter вызывает его заново на каждое изменение, иногда много раз в секунду. Всему с побочными эффектами там не место: разовой загрузке место в `initState`, действию пользователя в колбэке.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/a-screen-fires-its-api-request-from-inside-build-and-hammers-the-server/)

### 19. Разбивать длинный build на приватные хелперы `_buildHeader()` или на отдельные классы-виджеты?

Выделяйте отдельный класс-виджет. Метод-хелпер строит прямо в element родителя, поэтому его результат перестраивается вместе с родителем всегда, и пропустить это нельзя.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/#q-60305)

### 20. Счётчик хранится полем прямо в StatefulWidget, setState его меняет, но значение постоянно сбрасывается. Почему?

Объект виджета, в котором лежит это поле, выбрасывается и создаётся заново при каждой перестройке родителя. Переживает её только `State`, а значит, меняющиеся данные должны храниться там.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/#q-60306)

### 21. Экран должен встречать пользователя диалогом при открытии, но вместо этого падает. Что не так и как это исправить?

```dart
class _WelcomeState extends State<Welcome> {
  @override
  void initState() {
    super.initState();
    showDialog<void>(
      context: context,
      builder: (_) => const AlertDialog(title: Text('Welcome!')),
    );
  }

  @override
  Widget build(BuildContext context) => const Scaffold(body: Placeholder());
}
```

`initState` вызывается, когда виджет ещё не до конца встроен в дерево, поэтому его `context` пока не может читать унаследованные виджеты, а `showDialog` они нужны (локализации, тема, `Navigator`). Отложите диалог до окончания первого кадра через `WidgetsBinding.instance.addPostFrameCallback`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/#q-60322)

### 22. Отметьте строку B в этом списке, затем нажмите «Remove first», и галочка переезжает на C. Почему и как это исправить?

```dart
class _TodoListState extends State<TodoList> {
  final items = ['A', 'B', 'C'];

  @override
  Widget build(BuildContext context) => Column(
        children: [
          // CheckTile is stateful: it keeps its own `checked` bool
          for (final item in items) CheckTile(label: item),
          TextButton(
            onPressed: () => setState(() => items.removeAt(0)),
            child: const Text('Remove first'),
          ),
        ],
      );
}
```

Без ключей Flutter сопоставляет новые виджеты с существующими элементами по типу и позиции. После удаления A строка B встаёт в позицию 0 и получает `State` от A, а C получает отмеченный `State` от B. Дайте каждой строке стабильный ключ: `CheckTile(key: ValueKey(item), label: item)`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/#q-82)

### 23. Найдите баг: в планшетной раскладке master–detail выбор другого пользователя в списке по-прежнему показывает данные первого.

```dart
class _UserDetailsState extends State<UserDetails> {
  late Future<User> _user;

  @override
  void initState() {
    super.initState();
    _user = widget.repo.loadUser(widget.userId);
  }

  @override
  Widget build(BuildContext context) => FutureBuilder<User>(
        future: _user,
        builder: (context, snap) => Text(snap.data?.name ?? 'Loading…'),
      );
}
```

`initState` вызывается один раз на `State`, поэтому `_user` загружается только для первого `userId`. Когда родитель перестраивает `UserDetails` с новым id, Flutter оставляет тот же `State` со старым `Future`, и панель продолжает показывать прежнего пользователя.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/#q-60323)

### 24. Найдите баг: после нажатия «Сохранить» в отчётах о сбоях появляется необработанное исключение из обработчика сохранения.

```dart
class _EditNameState extends State<EditName> {
  final _name = TextEditingController();

  Future<void> _save() async {
    await widget.api.saveName(_name.text);
    ScaffoldMessenger.of(context)
        .showSnackBar(const SnackBar(content: Text('Saved')));
    Navigator.of(context).pop();
  }

  @override
  void dispose() {
    _name.dispose();
    super.dispose();
  }
}
```

После `await` экран может быть уже закрыт: его `State` отмонтирован, `context` больше нет, и `ScaffoldMessenger.of(context)` бросает исключение. Сразу после `await`, до обращения к `context` или вызова `setState`, проверьте `if (!mounted) return;`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/#q-60324)

### 25. Как приложение узнаёт, что ушло в фон, и что там нужно делать?

Подмешайте в свой `State` миксин `WidgetsBindingObserver`, и Flutter будет вызывать `didChangeAppLifecycleState` каждый раз, когда приложение уходит в фон и возвращается. Регистрируйтесь в `initState` через `WidgetsBinding.instance.addObserver(this)`, снимайте регистрацию в `dispose`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/how-does-your-app-find-out-that-it-went-to-the-background/)

### 26. CTO спрашивает, на чём делать следующий продукт: на Flutter, на Kotlin Multiplatform с Compose Multiplatform или двумя нативными приложениями. Что вы взвешиваете?

Взвешивают команду, существующий код, степень кастомности UI и долю продукта, которая живёт в платформенных функциях; чистая скорость решает редко. Flutter подходит одной команде с брендовым UI, KMP подходит общей логике под нативным UI, а чистый натив подходит продукту на возможностях платформы.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/a-cto-asks-whether-the-next-product-should-be-flutter-kotlin-multiplatform/)
