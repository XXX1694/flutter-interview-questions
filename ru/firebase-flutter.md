# Firebase и бэкенд-сервисы: вопросы на собеседовании

FlutterFire, Auth, Firestore, FCM, Remote Config, Crashlytics, App Check, Supabase. Middle · 24 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/firebase-flutter/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Как подключить Firebase к Flutter-приложению и что `main()` должен дождаться до `runApp`?

Запустите `flutterfire configure`, чтобы зарегистрировать приложения и сгенерировать `firebase_options.dart`, добавьте `firebase_core` и по плагину на каждый продукт, а в `main()` до `runApp` дожидайтесь только `Firebase.initializeApp()`.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/how-do-you-add-firebase-to-a-flutter-app/)

### 2. Как читать и писать данные Firestore во Flutter и чем `get()` отличается от `snapshots()`?

`get()` читает один раз и возвращает `Future`; `snapshots()` возвращает `Stream`, который выдаёт значение сразу и потом при каждом изменении, пока вы не отмените подписку. Для записи служат `add`, `set`, `update` и `delete` на ссылке на коллекцию или документ.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/how-do-you-read-and-write-firestore-data-in-flutter/)

### 3. Чем Cloud Firestore отличается от Realtime Database и когда выбирать каждую?

Firestore хранит документы в коллекциях, умеет составные запросы по индексам и берёт плату за каждую операцию с документом; Realtime Database представляет собой одно JSON-дерево с очень низкой задержкой и простыми запросами, оплата идёт за хранение и трафик. Для новых приложений по умолчанию берут Firestore.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65818)

### 4. Как реализовать вход через Google с Firebase Auth и почему он часто работает в debug, но ломается в сборке из Play Store?

Пакет `google_sign_in` получает Google ID-токен, `GoogleAuthProvider.credential` оборачивает его, а `signInWithCredential` обменивает на пользователя Firebase. Поломка только в сторовой сборке почти всегда означает, что не добавлен SHA-отпечаток ключа подписи Play.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/how-do-you-implement-google-sign-in-with-firebase-auth/)

### 5. На холодном старте приложение на кадр показывает экран логина, а потом прыгает на ленту. Что на самом деле делает `authStateChanges()`?

`authStateChanges()` отдаёт первый `User?` только после того, как SDK восстановит сохранённую сессию с диска. Первый кадр отрисовался раньше, чем появился ответ, и вы приняли `null` за «не залогинен», отсюда экран логина.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/at-cold-start-the-app-shows-the-login-screen-for-a-frame-and-then-jumps/)

### 6. Стейджинговая сборка пишет в продовый Firestore, хотя `firebase_options.dart` вы подменили. Что всё ещё смотрит в прод?

`flutterfire configure` создаёт три конфига, а не один: `lib/firebase_options.dart` плюс нативные `google-services.json` (Android) и `GoogleService-Info.plist` (iOS). Вы подменили только Dart-файл, и нативные SDK по-прежнему смотрят в прод.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65801)

### 7. Гость неделю играл, потом вошёл через Google, и всё сохранённое исчезло. Что сделал этот вход?

`signInWithCredential` залогинил пользователя в **другой аккаунт**. У анонимной сессии был свой uid, вход через Google создал новый, и все документы, привязанные к старому uid, остались без хозяина.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65804)

### 8. Лента должна показывать три свежих комментария под каждым постом. Как это требование меняет вашу модель данных в Firestore?

В Firestore нет джойнов, поэтому экрану, который должен отрисоваться за один поход в сеть, нужен документ под этот экран: скопируйте три свежих комментария прямо в документ поста.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65805)

### 9. Только что отправленное сообщение мгновенно появляется в списке, а через секунду прыгает на другую позицию. О чём говорят снапшоты?

Вы видите два события снапшота на одну запись: сначала локальное, с `hasPendingWrites` true и ещё пустым `createdAt`, потом серверное, с настоящим временем. Строка прыгает, когда ваша собственная сортировка трактует null не так, как итоговое значение.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65806)

### 10. В авиарежиме ваш `await docRef.set(...)` не возвращается никогда, но новая строка уже на экране. Это баг?

Нет. Future от `set()` завершается только после подтверждения сервера, а локальный кеш применил запись сразу; настоящий баг здесь в самом `await` записи в UI.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65807)

### 11. Два пользователя одновременно нажимают «Купить» на последнем товаре, и оба получают заказ. Что не так с этим кодом?

```dart
Future<void> buy(String itemId, String uid) async {
  final item = db.doc('items/$itemId');
  final snap = await item.get();
  final stock = snap.get('stock') as int;
  if (stock <= 0) throw const SoldOut();

  await item.update({'stock': stock - 1});
  await db.collection('orders').add({'itemId': itemId, 'uid': uid});
}
```

Это гонка read-modify-write: оба клиента читают `stock: 1`, оба проходят проверку, оба пишут `0`, и на один товар получается два заказа. Чтение, проверка и обе записи должны выполняться в одном `runTransaction`.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65820)

### 12. Этот запрос работает на эмуляторе, а в проде стрим падает с `failed-precondition`. Почему и как исправить это раз и навсегда?

```json
Stream<List<Order>> openOrders(String uid) => db
    .collection('orders')
    .where('userId', isEqualTo: uid)
    .where('status', isEqualTo: 'open')
    .orderBy('createdAt', descending: true)
    .limit(20)
    .snapshots()
    .map((s) => s.docs.map(Order.fromDoc).toList());
```

Запросу нужен составной индекс по `userId`, `status` и `createdAt`. Однопольные индексы Firestore строит сам, но запрос, которому нужен составной, отклоняет, а эмулятор индексы вообще не проверяет, поэтому он вас и не предупредил.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65821)

### 13. Как работают security rules в Firestore и почему их не заменить тем, что кнопка «Удалить» спрятана от не-авторов?

Правила выполняются на серверах Google для каждого запроса и решают по `request.auth`, сохранённому документу (`resource`) и входящему (`request.resource`). Клиент ничего не гарантирует: SDK ходит в Firestore напрямую, а ваш конфиг лежит внутри бинарника.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65808)

### 14. Пуши приходят, когда приложение закрыто, но ничего не появляется, пока пользователь держит его открытым. Как `firebase_messaging` обрабатывает каждое состояние приложения?

Сообщение с блоком `notification` рисует операционная система, и она намеренно не рисует его, пока приложение на переднем плане; оно приходит в `FirebaseMessaging.onMessage` как данные, и показать его должны вы сами.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/push-notifications-show-up-when-the-app-is-closed-but-nothing-appears-while/)

### 15. Найдите баг: после нескольких переходов по экранам один пуш в foreground показывает один и тот же баннер два-три раза.

```dart
class _InboxScreenState extends State<InboxScreen> {
  int _unread = 0;

  @override
  void initState() {
    super.initState();
    FirebaseMessaging.onMessage.listen((message) {
      showLocalBanner(message.notification?.title);
      setState(() => _unread++);
    });
  }

  @override
  Widget build(BuildContext context) => Text('Unread: $_unread');
}
```

Подписка на `onMessage` никогда не отменяется. Каждое открытие входящих добавляет ещё одного слушателя, который переживает свой экран, поэтому один пуш запускает все обработчики: по баннеру на каждое открытие, плюс `setState() called after dispose()` от уже мёртвых стейтов.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65823)

### 16. Crashlytics подключён, пользователи каждый день жалуются на вылеты, а дашборд пустой. Чего не хватает в обвязке?

Подключение плагина ловит только нативные краши. Ошибки Dart попадают в Crashlytics, только если вы сами передаёте их через `FlutterError.onError` и `PlatformDispatcher.instance.onError`.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/crashlytics-is-in-the-app-users-report-crashes-every-day-and-the-dashboard/)

### 17. Что вы логируете в Firebase Analytics во Flutter-приложении и что туда попадать не должно никогда?

Логируйте события, которые отвечают на продуктовые вопросы (шаги воронки, использование функций, покупки), с несколькими типизированными параметрами, явно отслеживайте экраны и никогда не отправляйте персональные данные: ни email, ни имён, ни телефонов, ни свободного текста.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/what-do-you-log-with-firebase-analytics-in-a-flutter-app/)

### 18. На слабой сети сплэш висит восемь секунд, потому что старт ждёт Remote Config. Как это должно быть устроено?

Никогда не ждите сетевой fetch до первого кадра. Задайте defaults, сделайте `activate()` того, что скачал прошлый запуск, отрисуйте экран и дайте новым значениям приехать в фоне.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65811)

### 19. Callable-функция работает на эмуляторе, а в проде возвращает `internal` без сообщения. Что происходит?

Callable пробрасывает клиенту только `HttpsError` (код, сообщение и `details`). Любое другое исключение схлопывается в `internal` без сообщения (намеренно, чтобы stack trace не утёк публичному клиенту).

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65812)

### 20. Счёт за Firestore за месяц вырос до пятизначного, а число пользователей не изменилось. Куда смотреть во Flutter-коде в первую очередь?

Firestore тарифицирует чтение по документам, поэтому ищите код, который читает намного больше документов, чем показывает экран: запросы без ограничения, слушатель на каждую строку списка, фильтрацию или подсчёт в Dart и слушатели, которые утекают или пересоздаются.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65813)

### 21. Найдите баг в этом `OrdersRepository`: `watchMyOrders()` должен следить за тем, кто вошёл в аккаунт прямо сейчас.

```dart
class OrdersRepository {
  OrdersRepository(this._auth, this._db);
  final FirebaseAuth _auth;
  final FirebaseFirestore _db;

  // Orders of whoever is signed in right now.
  Stream<List<Order>> watchMyOrders() =>
      _auth.authStateChanges().asyncExpand((user) {
        if (user == null) return Stream.value(const <Order>[]);
        return _db
            .collection('orders')
            .where('userId', isEqualTo: user.uid)
            .snapshots()
            .map((s) => s.docs.map(Order.fromDoc).toList());
      });
}
```

`asyncExpand` не переходит к следующему событию авторизации, пока не завершится внутренний стрим, а стрим `snapshots()` не завершается никогда. После выхода и входа под другим аккаунтом экран продолжает показывать заказы первого пользователя от слушателя, который всё ещё подключён.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65824)

### 22. Любой может вытащить API-ключ из APK и обратиться к Firestore напрямую. Что добавляет App Check и от чего он всё равно не защищает?

App Check подтверждает, что запрос пришёл из вашего настоящего, неизменённого приложения на настоящем устройстве. Он отвечает на «это моё приложение?», но никогда на «можно ли этому пользователю?»; за это по-прежнему отвечают security rules.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65814)

### 23. Как тестировать Flutter-приложение на Firebase так, чтобы ни один прогон не трогал прод и ни одному widget-тесту не нужна была сеть?

Три слоя: интерфейс репозитория, чтобы widget-тесты вообще не видели Firebase, Emulator Suite для кода, который реально ходит в Firestore, и JavaScript-библиотека для тестов самих правил.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65815)

### 24. Клиент спрашивает, строить на Firebase, на Supabase или на своём бэкенде. Как выбирать и как оставить себе путь к отступлению?

Firestore подходит для realtime и offline-first приложений с чтениями «по экрану»; Supabase выбирают, когда данные реляционные и нужен SQL; свой бэкенд нужен, когда решают размещение данных, готовая серверная команда или нестандартная логика. И не пускайте SDK вендора в виджеты: это и есть весь путь отступления.

[Полный ответ →](https://irbisa.com/ru/topic/firebase-flutter/#q-65816)
