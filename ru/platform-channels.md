# Платформенные каналы: вопросы на собеседовании

MethodChannel, EventChannel, разработка плагинов, FFI. Senior · 24 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/platform-channels/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Как работают платформенные каналы (`MethodChannel`, `EventChannel`, `BasicMessageChannel`) и синхронны ли вызовы?

Платформенный канал работает как именованная асинхронная труба для сообщений между Dart и платформой: Dart кодирует сообщение кодеком, движок передаёт его нативному обработчику, зарегистрированному на то же имя, а ответ возвращается как `Future`.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/how-do-platform-channels-work-methodchannel-eventchannel-basicmessagechannel/)

### 2. Что такое `EventChannel` и когда он нужен вместо `MethodChannel`?

`EventChannel` передаёт непрерывный поток событий из нативного кода в Dart. Он нужен, когда платформа сама присылает значения со временем, а `MethodChannel` нужен, когда Dart спрашивает один раз и получает один ответ.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-1801)

### 3. Как правильно обрабатывать ошибки через платформенный канал?

Нативная сторона отвечает ошибкой вместо значения (`result.error(code, message, details)`), и Dart получает `PlatformException`, по `code` которого можно ветвиться.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-1804)

### 4. Dart падает с ошибкой типа при касте результата канала к `Map<String, dynamic>`, а Kotlin падает при касте таймстемпа к `Int`. Что происходит?

Оба падения утверждают тип, которого стандартный кодек не обещал: Dart получает `Map<Object?, Object?>`, а Kotlin получает `Integer` или `Long` в зависимости от значения, поэтому читайте значения как `Object?` и `Number` и приводите их сами.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61804)

### 5. Какие типы можно передавать через платформенный канал и как отправить собственный объект?

Стандартный кодек умеет `null`, `bool`, `int`, `double`, `String`, типизированные данные вроде `Uint8List` и `Float64List`, а также `List` и `Map` из них. Ваш класс должен превратиться в одно из этого: в карту, в байты или в тип, которому вы научили кодек.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61811)

### 6. Что такое Pigeon и зачем он нужен вместо рукописного кода на `MethodChannel`?

Pigeon работает как генератор кода: вы один раз описываете интерфейс на Dart, а он пишет согласованный типизированный код на Dart, Kotlin и Swift (или C++, Objective-C), который общается через обычный канал.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/what-is-pigeon-and-why-use-it-over-hand-written-methodchannel-code/)

### 7. Как запросить runtime-разрешения, например камеру или геолокацию, во Flutter-приложении?

Объявите разрешение в конфиге каждой платформы, затем запрашивайте его в рантайме в момент, когда оно нужно фиче (обычно через `permission_handler`), и обрабатывайте «выдано», «отказано» и «отказано навсегда» как разные случаи.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61813)

### 8. Вы добавили плагин, запустили приложение, и каждый вызов бросает `MissingPluginException`. Как найти причину?

Это значит, что сообщение дошло до платформы, но там никто не зарегистрировал обработчик на это имя канала, и платформа ответила «не реализовано».

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61802)

### 9. Часть вызовов из Dart к этому Android-обработчику никогда не завершается, а другие роняют приложение. Что не так?

```kotlin
override fun onMethodCall(call: MethodCall, result: MethodChannel.Result) {
    when (call.method) {
        "readFile" -> scope.launch(Dispatchers.IO) {
            val path = call.argument<String>("path")!!
            result.success(File(path).readText())
        }
        "clearCache" -> {
            cacheDir.deleteRecursively()
            result.success(null)
            result.success(true)
        }
        "ping" -> if (connected) result.success("pong")
    }
}
```

Каждый вызов должен получить ровно один ответ на каждом пути, а этот обработчик нарушает правило четырьмя способами: путь ошибки без ответа, двойной ответ, условный ответ и отсутствие запасной ветки.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61814)

### 10. Найдите баг: бейдж входящих перестаёт обновляться, как только открывают чат, а после закрытия чата пуши не получает вообще ни один экран.

```dart
class PushListener {
  PushListener(this.onMessage) {
    _channel.setMethodCallHandler((call) async {
      if (call.method == 'onMessage') onMessage(call.arguments as String);
    });
  }

  static const _channel = MethodChannel('com.example/push');
  final void Function(String text) onMessage;

  void dispose() => _channel.setMethodCallHandler(null);
}

// InboxBadge and ChatScreen each create one in initState
// and call dispose() in their own dispose()
```

У имени канала ровно один Dart-обработчик: каждый `setMethodCallHandler` заменяет предыдущий, поэтому слушатель чата молча вытесняет слушатель бейджа, а `dispose()` чата затем ставит `null`, и пуши больше никто не получает.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61818)

### 11. При каждой перестройке этого экрана нативный лог показывает `onCancel`, затем `onListen`, и показания прерываются. Почему?

```dart
class HeartRate extends StatelessWidget {
  const HeartRate({super.key, required this.unit});
  final String unit;

  static const _channel = EventChannel('com.example/heart_rate');

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<int>(
      stream: _channel.receiveBroadcastStream().cast<int>(),
      builder: (context, snap) => Text('${snap.data ?? '--'} $unit'),
    );
  }
}
```

`build` создаёт новый стрим при каждой перестройке. `StreamBuilder` видит другой объект стрима, отменяет старую подписку и подписывается на новую, поэтому нативная сторона получает `onCancel`, а следом `onListen`, и каждый раз перезапускает сенсор.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61815)

### 12. Найдите баг: после того как пользователь уходит с экрана пробежки, индикатор геолокации не гаснет и батарея продолжает садиться.

```dart
class _RunMapState extends State<RunMap> {
  static const _location = EventChannel('com.example/location');
  late final StreamSubscription<Object?> _sub;
  Map<Object?, Object?>? _last;

  @override
  void initState() {
    super.initState();
    _sub = _location.receiveBroadcastStream().listen((event) {
      setState(() => _last = event as Map<Object?, Object?>);
    });
  }

  @override
  Widget build(BuildContext context) => Text('${_last?['lat']}, ${_last?['lng']}');
}
```

Подписка никогда не отменяется: `dispose` нет, поэтому после закрытия экрана у стрима остаётся слушатель, нативная сторона не получает `onCancel`, и GPS продолжает работать, а каждая новая точка вызывает `setState` у уже уничтоженного `State`.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61819)

### 13. `EventChannel` акселерометра на 200 Гц вызывает подтормаживания UI, а значения отстают тем сильнее, чем дольше открыт экран. Где проблема?

Отставание, которое только растёт, означает, что что-то копится: события встают в очередь быстрее, чем UI-изолят их разбирает, или ваш код делает на каждое событие работу, растущую со временем. Каждое событие и так платит за кодирование, переход между потоками и оборот event loop в Dart.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61807)

### 14. Как написать Flutter-плагин с нуля и когда делить его на federated-плагин?

Запустите `flutter create --template=plugin --platforms=android,ios`, и получите Dart API, нативный код и приложение `example/`; делите на federated-плагин, только когда платформы ведут или выпускают отдельно.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/how-do-you-build-a-flutter-plugin-from-scratch/)

### 15. На каких потоках выполняются вызовы платформенных каналов и как не дать медленному нативному обработчику заморозить UI?

Для Dart вызов канала всегда асинхронный, но нативный обработчик по умолчанию выполняется на главном потоке платформы. Начиная с Flutter 3.29 на Android и iOS это ещё и поток, на котором работает ваш Dart UI-код, так что медленный обработчик напрямую срывает кадры.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/which-threads-do-platform-channel-calls-run-on/)

### 16. Фича применяет C++-фильтр к каждому кадру камеры и показывает системный диалог доступа к фото. Что идёт через `dart:ffi`, а что через канал?

Фильтр идёт через FFI, разрешение идёт через канал. FFI даёт прямой синхронный вызов в C без сериализации, он подходит для горячих чистых вычислений; канал доходит до Kotlin и Swift, а они нужны для системного UI и API, привязанных к Activity.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/a-feature-runs-a-c-filter-on-every-camera-frame-and-also-shows-the-system-photo/)

### 17. Нативный код декодирует фото на 12 мегапикселей и возвращает сырые пиксели через `MethodChannel`; приложение тормозит и иногда падает по памяти. Что менять?

Перестаньте гонять пиксели через границу. Каждое сообщение канала копируется с обеих сторон, а нативный обработчик по умолчанию декодирует на главном потоке платформы.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61806)

### 18. Как вызвать платформенный код из фонового изолята?

Каналу нужен `BinaryMessenger`, и он есть только у корневого изолята. Канал в порождённом изоляте не работает, пока вы не одолжите ему messenger корневого через `BackgroundIsolateBinaryMessenger.ensureInitialized(token)`.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-1806)

### 19. Дизайнер хочет нативную карту внутри Flutter-экрана. Как работают platform views и чего они стоят?

Platform view встраивает настоящий нативный view (карту, WebView, рекламу) в дерево виджетов через `AndroidView` или `UiKitView`. Цена в том, что движку приходится совмещать две системы отрисовки в каждом кадре.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61801)

### 20. Android-плагину нужна Activity, чтобы запросить разрешение. Как получить её без утечки?

Activity приходит через колбэки `ActivityAware`, и правило против утечки простое: держать её можно только между attach и detach.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61803)

### 21. Как выполнять Dart-код в фоне на Android и iOS (периодическую синхронизацию, background fetch, отслеживание геолокации)?

Собственного фонового планировщика у Flutter нет: ОС будит приложение через свой API (`WorkManager` на Android, `BGTaskScheduler` на iOS), а плагин запускает headless-движок Flutter, который выполняет top-level точку входа на Dart.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/how-do-you-run-dart-code-in-the-background-on-android-and-ios-a-periodic-sync/)

### 22. Как встроить Flutter в существующее нативное приложение и зачем заранее прогревать и кешировать `FlutterEngine`?

Flutter-часть собирается как модуль, который нативное приложение подключает как библиотеку, и показывается через `FlutterActivity`, `FlutterFragment` или `FlutterViewController`. За каждым стоит `FlutterEngine`, и его запуск составляет самую дорогую часть.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/how-do-you-add-flutter-to-an-existing-native-app/)

### 23. При холодном старте по тапу на уведомление теряется payload: нативный код вызывает `invokeMethod`, а Dart его не слышит. Почему и что сделать вместо этого?

В этот момент Dart-обработчика на канале ещё нет, поэтому сообщение попадает в буфер каналов движка, а он по умолчанию хранит одно сообщение на канал и остальные выбрасывает с предупреждением.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61808)

### 24. C-библиотека сообщает о прогрессе, вызывая ваш колбэк со своего рабочего потока. Как доставить это в Dart, не уронив процесс?

Используйте `NativeCallable.listener`. Это единственная форма колбэка, которую можно вызывать с потока, не принадлежащего Dart-изоляту.

[Полный ответ →](https://irbisa.com/ru/topic/platform-channels/#q-61809)
