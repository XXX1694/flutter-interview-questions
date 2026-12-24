# Add-to-app и нативная интеграция: вопросы на собеседовании

FlutterEngine, несколько engine, встраивание в существующее iOS/Android-приложение, Pigeon, плагин или FFI, размер и запуск. Senior · 16 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/flutter-add-to-app/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое add-to-app и чем Flutter-модуль, созданный через `flutter create -t module`, отличается от Flutter-приложения?

Add-to-app встраивает Flutter-экраны в существующее Android- или iOS-приложение вместо переписывания. Модуль представляет собой Flutter-проект, собираемый как библиотека для хоста: своей оболочки приложения у него нет, а `.android` и `.ios` лишь сгенерированные обёртки, которые не редактируют.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/what-is-add-to-app-and-how-is-a-flutter-module-created-with-flutter-create-t/)

### 2. Чем `FlutterEngine` отличается от `FlutterActivity` или `FlutterViewController`, который его показывает?

`FlutterEngine` выполняет ваш Dart-код: изолят, каналы, плагины и рендерер. `FlutterActivity`, `FlutterFragment` и `FlutterViewController` служат лишь нативными контейнерами, которые дают engine поверхность для отрисовки и передают ему ввод и события жизненного цикла.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/what-is-the-difference-between-a-flutterengine-and-the-flutteractivity/)

### 3. Как добавить Flutter-модуль в существующее iOS-приложение: через SwiftPM, CocoaPods или готовые фреймворки?

Сегодня документированный путь ведёт через Swift Package Manager: `flutter build swift-package --platform ios` создаёт локальный пакет, который вы подключаете в Xcode. CocoaPods (`podhelper.rb`) и xcframework из `flutter build ios-framework` ещё работают, но считаются устаревшими.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/how-do-you-add-a-flutter-module-to-an-existing-ios-app/)

### 4. Как добавить Flutter-модуль в существующее Android-приложение (как зависимость на исходники или как AAR) и чем платите в каждом случае?

Либо подключите Gradle-проект модуля в сборку хоста (`include_flutter.groovy`, затем `implementation(project(":flutter"))`), либо опубликуйте AAR командой `flutter build aar` в локальный Maven-репозиторий и зависьте от них, как от любой другой библиотеки.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/how-do-you-add-a-flutter-module-to-an-existing-android-app-as-a-source/)

### 5. Когда встраивать Flutter на Android как `FlutterActivity`, как `FlutterFragment`, а когда как голый `FlutterView`?

`FlutterActivity` берут для полноэкранного Flutter-флоу, потому что кода нужно меньше всего; `FlutterFragment` подходит, когда Flutter является частью нативного экрана, например одной вкладкой; голый `FlutterView` нужен, только когда не подходит ни то ни другое, потому что жизненный цикл тогда подключаете вы сами.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/when-do-you-embed-flutter-on-android-as-a-flutteractivity-a-flutterfragment/)

### 6. Кто регистрирует плагины, когда вы сами создаёте `FlutterEngine`, и какие плагины ломаются в add-to-app?

На Android новый `FlutterEngine` регистрирует все плагины автоматически, через `GeneratedPluginRegistrant`; на iOS автоматически не происходит ничего, поэтому `GeneratedPluginRegistrant.register(with:)` вызывают на каждом запущенном engine. Ломаются плагины, считающие хост Flutter-приложением.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/#q-71906)

### 7. Как нативный хост сообщает Flutter-модулю, какой экран открыть и с какими данными, при первом запуске и при последующих заходах?

До запуска engine задайте ему initial route или выберите Dart entrypoint и передайте аргументы. Когда engine уже работает, они уже израсходованы, поэтому при следующих заходах пушат маршрут или вызывают типизированный API через messenger этого engine.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/#q-71907)

### 8. Найдите баг: после того как корзину перенесли в приложение Flutter-модулем, этот код блокирует сессию каждый раз, когда пользователь уходит на нативный экран.

```dart
class SessionGuard with WidgetsBindingObserver {
  SessionGuard(this.auth) {
    WidgetsBinding.instance.addObserver(this);
  }

  final AuthService auth;

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    // the user left the app: ask for Face ID when they come back
    if (state == AppLifecycleState.paused) auth.lock();
  }
}
```

В add-to-app `AppLifecycleState` описывает Flutter view, а не приложение. Когда пользователь уходит с Flutter-экрана на нативный, engine сообщает `paused`, а после ухода view сообщает `detached`, хотя приложение из foreground не уходило.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/#q-71908)

### 9. Найдите баг: каждый раз при открытии профиля появляется пустая пауза, а Flutter-экран забывает всё с прошлого захода.

```swift
@MainActor
final class ProfileCoordinator {
    func showProfile(userId: String, from host: UIViewController) {
        let engine = FlutterEngine(name: "profile")
        engine.run(withEntrypoint: nil, initialRoute: "/profile/\(userId)")
        GeneratedPluginRegistrant.register(with: engine)

        let flutterVC = FlutterViewController(engine: engine, nibName: nil, bundle: nil)
        flutterVC.modalPresentationStyle = .fullScreen
        host.present(flutterVC, animated: true)
    }
}
```

`showProfile` на каждое нажатие создаёт и запускает новый `FlutterEngine`, поэтому каждый заход платит полный старт engine до первого кадра и начинается с пустой Dart-кучи. Создайте один engine заранее, запустите его один раз и переиспользуйте на каждом заходе.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/#q-71909)

### 10. Как отлаживать Flutter-часть и делать hot reload, если приложение запускается из Xcode или Android Studio как нативное?

Запустите хост-приложение в debug из Xcode или Android Studio, затем выполните `flutter attach` в папке модуля: он найдёт Dart VM service работающего engine и даст hot reload, hot restart, DevTools и точки останова в Dart.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/#q-71910)

### 11. Приложение показывает Flutter в нескольких местах сразу: во вкладке, в карточке, в полноэкранном флоу. Зачем нужен `FlutterEngineGroup` и что эти engine могут разделять?

Engine одной `FlutterEngineGroup` разделяют AOT-код, шрифты и GPU-контекст, поэтому лишний engine дешевле по памяти и стартует быстрее независимого. Dart-состояние не разделяется: у каждого свой изолят, куча, статика и плагины.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/#q-71911)

### 12. Пользователь идёт native → Flutter → native → Flutter. Кто владеет навигацией и жестом «назад» на этой границе?

Стеком между экранами владеет хост, а стеком внутри своего view владеет Flutter. Каждый Flutter-экран живёт в нативном контейнере в стеке хоста, и Back сначала снимает внутренние маршруты Flutter, а потом закрывает контейнер.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/#q-71912)

### 13. Как спроектировать API между нативным хостом и Flutter-модулем, чтобы две команды могли безопасно его менять?

Относитесь к нему как к версионированному контракту: опишите его один раз в Pigeon-файле, сгенерируйте из него Kotlin, Swift и Dart, держите его небольшим, с немногими укрупнёнными вызовами, а общим состоянием вроде сессии пусть владеет хост.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/how-do-you-design-the-api-between-a-native-host-and-a-flutter-module-so-two/)

### 14. В хосте уже есть ядро на C++ и SDK на Kotlin/Swift. Как Flutter-модулю вызывать каждое: через Pigeon, `dart:ffi`, `ffigen` или `jnigen`?

Ядро на C++ вызывайте через `dart:ffi`: это один и тот же код на обеих платформах, и сериализация не нужна. Платформенные SDK по умолчанию вызывайте через Pigeon, а биндинги `jnigen` или `ffigen` рассматривайте только для широких синхронных API, потоками которых вы управляете.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/the-host-already-ships-a-c-core-and-a-kotlin-swift-sdk/)

### 15. Во что хост-приложению обходится Flutter-модуль по размеру загрузки и времени старта и как держать эту цену низкой?

Размер: engine плюс ваш AOT-скомпилированный Dart, ассеты и плагины занимают несколько мегабайт на каждую архитектуру процессора. Время: ничего, пока engine не стартовал, а затем обычно несколько сотен миллисекунд на его загрузку и выполнение `main`, при открытии экрана или раньше, если engine прогрет.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/#q-71915)

### 16. Вам поручили переводить большое нативное приложение на Flutter экран за экраном. Как вы спланируете внедрение add-to-app?

Начните с самодостаточного флоу, мало связанного с остальным приложением, сначала наладьте сборку, тонкий API хоста и стратегию engine, оставьте хосту владение авторизацией, навигацией и состоянием уровня приложения и наращивайте долю Flutter, пока не станет дешевле перевернуть схему встраивания.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-add-to-app/#q-71916)
