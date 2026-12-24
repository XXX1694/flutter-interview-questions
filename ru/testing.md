# Тестирование: вопросы на собеседовании

Юнит-тесты, тесты виджетов, интеграционные тесты, мокирование. Middle · 25 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/testing/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Какие три вида тестов есть во Flutter и когда применять каждый?

Unit-тесты проверяют одну функцию или класс, widget-тесты рендерят один виджет или экран без устройства, а интеграционные тесты гоняют всё приложение на эмуляторе или телефоне. Unit-тестов пишут много, widget-тестов меньше, а интеграционных пишут единицы.

[Полный ответ →](https://irbisa.com/ru/topic/testing/what-are-the-three-types-of-tests-in-flutter/)

### 2. Как устроен unit-тест в Dart: `test`, `group`, `setUp`/`tearDown` и `expect`?

В тестовом файле есть `main()` с вызовами `test('описание', body)`, сгруппированными через `group`; `setUp` выполняется перед каждым тестом своей группы, `tearDown` выполняется после каждого, а проверка в каждом тесте делается через `expect(actual, matcher)`.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61412)

### 3. Как написать widget-тест: `pumpWidget`, finder-ы, `tester.tap` и матчеры?

`testWidgets` даёт вам `WidgetTester`: строите виджет через `pumpWidget`, находите элементы через `find`, действуете через `tap` или `enterText`, вызываете `pump` для перестроения и проверяете через `expect(finder, findsOneWidget)`.

[Полный ответ →](https://irbisa.com/ru/topic/testing/how-do-you-write-a-widget-test/)

### 4. Чем отличаются mock, stub и fake, и когда стоит написать fake руками вместо mocktail?

Stub возвращает заготовленные ответы, mock ещё и записывает вызовы, чтобы их можно было проверить через `verify`, а fake служит маленькой рабочей реализацией, например репозиторием в памяти. Fake пишут, когда тесту нужно поведение, а mock пишут, когда результатом является сам вызов.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-14001)

### 5. Этот тест на mocktail падает с `type 'Null' is not a subtype of type 'Future<void>'`: почему и как исправить?

```dart
class MockAnalytics extends Mock implements Analytics {}

test('checkout logs a purchase', () async {
  final analytics = MockAnalytics();
  final cart = Cart(analytics);

  await cart.checkout(); // calls analytics.logPurchase(42)

  verify(() => analytics.logPurchase(42)).called(1);
});
```

`logPurchase` не застаблен, а незастабленный метод в mocktail возвращает `null`, который нельзя вернуть там, где объявлен non-nullable `Future<void>`. Застабьте его до действия: `when(() => analytics.logPurchase(42)).thenAnswer((_) async {})`.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61414)

### 6. Найдите баг: этот тест на mocktail падает с `No matching calls`, хотя `buyNow` действительно отправляет `Order('p1', 1)`.

```dart
class Order {
  Order(this.productId, this.qty);
  final String productId;
  final int qty;
}

class MockOrderApi extends Mock implements OrderApi {}

test('Buy now sends one order for one item', () async {
  registerFallbackValue(Order('', 0));
  final api = MockOrderApi();
  when(() => api.send(any())).thenAnswer((_) async {});
  await Checkout(api).buyNow('p1'); // sends one Order

  verify(() => api.send(Order('p1', 1))).called(1);
});
```

У `Order` нет равенства по значению, поэтому `Order('p1', 1)`, созданный внутри `verify`, оказывается другим объектом, не тем, что отправил `buyNow`. mocktail сравнивает аргументы через `==`, а без переопределения это сравнение по ссылке, и подходящий вызов не находится.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61418)

### 7. Как тестировать виджет, который зависит от `Theme`, `MediaQuery` или `Localizations`?

Нужно дать окружение, из которого виджет читает, и обычно это значит обернуть его в `MaterialApp`: если сверху ничего нет, `MediaQuery.of(context)` бросает исключение, а `AppLocalizations.of(context)!` падает на null.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-73)

### 8. Чем отличаются `pump`, `pumpAndSettle`, `pumpFrames` и `runAsync` в widget-тесте?

Widget-тесты идут на фейковых часах: `pump` рисует один кадр и может сдвинуть время, `pumpAndSettle` качает кадры, пока ни один не запланирован, `pumpFrames` проходит фиксированный отрезок, а `runAsync` уходит на настоящие часы ради реального I/O.

[Полный ответ →](https://irbisa.com/ru/topic/testing/what-is-the-difference-between-pump-pumpandsettle-pumpframes-and-runasync/)

### 9. Этот widget-тест падает с `pumpAndSettle timed out`: что происходит и как исправить?

```dart
testWidgets('shows a spinner while the profile loads', (tester) async {
  final pending = Completer<User>();
  final repo = FakeRepo(onLoad: () => pending.future);

  await tester.pumpWidget(MaterialApp(home: ProfilePage(repo: repo)));
  await tester.pumpAndSettle();

  expect(find.byType(CircularProgressIndicator), findsOneWidget);
});
```

Бесконечный (indeterminate) `CircularProgressIndicator` бесконечно планирует новый кадр, поэтому `pumpAndSettle` никогда не видит простоя и сдаётся после десяти минут фейкового времени. Спиннер уже на экране после `pumpWidget`, так что проверяйте сразу или сделайте один `pump()`.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61415)

### 10. Widget-тест падает с `Found 2 widgets with text "Save"`: как сузить finder, не хватаясь за `.first`?

Ограничьте finder тем поддеревом или виджетом, который вы на самом деле имеете в виду. `tester.tap` и `findsOneWidget` требуют ровно одного совпадения, а `.first` просто берёт то, что вёрстка поставила первым.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61404)

### 11. Widget-тест тапает по 40-й строке `ListView` и падает с «nothing found», хотя в приложении экран работает: что происходит?

`ListView.builder` строит только строки, которые помещаются в тестовую поверхность 800×600 плюс небольшой кэш, поэтому строки 40 в дереве нет и ни один finder её не увидит. Сначала прокрутите, как сделал бы пользователь.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61405)

### 12. Как в widget-тесте доказать, что тап по кнопке открыл нужный экран?

Проверьте, что после тапа на экране целевая страница: прокачайте `MaterialApp` с маршрутами, тапните, вызовите `pumpAndSettle` и сделайте `expect(find.byType(CheckoutPage), findsOneWidget)`. Это проверка поведения, она переживёт переход с `Navigator.push` на именованные маршруты.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61401)

### 13. Как тестировать асинхронный код и стримы: `await`, `expectLater` и `emitsInOrder`?

Делайте тело теста `async` и просто ждите future через `await`; для стрима навесьте `expectLater(stream, emitsInOrder([...]))` до того, как запустить работу, а потом дождитесь его. Матчер потребляет события по мере прихода, поэтому задержки не нужны.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61408)

### 14. Как протестировать debounce, retry с backoff или поллинг, не замедляя тесты?

Не вставляйте в тесты реальные паузы. Запускайте код внутри `fakeAsync` и сами двигайте время через `elapse`: тогда пятиминутный backoff занимает микросекунды.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61403)

### 15. Как тестировать код с HTTP-запросами, не обращаясь к реальной сети?

Для widget- и bloc-тестов подменяйте репозиторий fake-ом, а сам HTTP-клиент подменяйте, только когда тестируемый код и есть HTTP-слой. Тест, который ходит на настоящий сервер, медленный, нестабильный и может менять реальные данные.

[Полный ответ →](https://irbisa.com/ru/topic/testing/how-do-you-test-code-that-makes-http-calls-without-hitting-the-real-network/)

### 16. Как написать widget-тест для экрана, состояние которого живёт в Riverpod или BLoC?

Подменяйте то, от чего зависит слой состояния, а не виджеты: переопределите провайдеры в `ProviderScope` или отдайте экрану замоканный блок через `BlocProvider.value`, а затем проверяйте отрисованное.

[Полный ответ →](https://irbisa.com/ru/topic/testing/how-do-you-widget-test-a-screen-whose-state-lives-in-riverpod-or-bloc/)

### 17. Как писать golden-тесты во Flutter и как сделать их стабильными и убрать из быстрого прогона?

Golden-тест рендерит виджет, сравнивает пиксели с закоммиченным PNG через `matchesGoldenFile` и падает при любом расхождении; `flutter test --update-goldens` перегенерирует картинку после намеренного изменения.

[Полный ответ →](https://irbisa.com/ru/topic/testing/how-do-you-write-golden-tests-in-flutter/)

### 18. Как писать интеграционные тесты на `integration_test` и когда нужен patrol?

`integration_test` запускает обычный код `testWidgets` против настоящего приложения на эмуляторе или устройстве, с настоящими плагинами и движком; patrol строится поверх него и умеет управлять ещё и нативным UI вроде диалогов разрешений и уведомлений.

[Полный ответ →](https://irbisa.com/ru/topic/testing/how-do-you-write-integration-tests-with-integration-test/)

### 19. Как измерить покрытие кода во Flutter-проекте и как его стоит использовать в CI?

`flutter test --coverage` пишет `coverage/lcov.info`; уберите из него сгенерированные файлы, а в CI ставьте порог на покрытие изменённых строк, а не на фиксированный общий процент.

[Полный ответ →](https://irbisa.com/ru/topic/testing/how-do-you-measure-code-coverage-in-a-flutter-project/)

### 20. Вы отрефакторили внутренности репозитория, не меняя поведения, и покраснели тридцать тестов: что эти тесты делали не так?

Они проверяли, как код работает, а не что он делает, поэтому рефакторинг (то самое, что тесты должны делать безопасным) их сломал.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61407)

### 21. Практикуете ли вы TDD и как написание тестов первыми меняет то, как вы проектируете классы?

Red, green, refactor: пишете падающий тест на следующее поведение, делаете так, чтобы он прошёл, самым простым кодом, затем чистите. Главная выгода проявляется в дизайне: код, написанный от теста, получает внедрённые зависимости и маленькие модули, которым не нужно дерево виджетов.

[Полный ответ →](https://irbisa.com/ru/topic/testing/do-you-practise-tdd/)

### 22. Ваш виджет бросает исключение в `build` на плохих данных, и тест умирает с этим исключением: как вместо этого проверить его?

Заберите его через `tester.takeException()`. Тестовый биндинг запоминает ошибку, о которой фреймворк сообщил во время теста, и в конце роняет тест, если вы её не забрали.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61410)

### 23. Набор тестов зелёный на вашей машине, а в CI каждый прогон падает один случайный тест: как найти причину?

Подозревайте утёкшее общее состояние раньше, чем тайминги: тесты внутри одного файла делят глобальные переменные, поэтому тест, который проходит один и падает после другого, читает то, что оставил предыдущий.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61409)

### 24. Найдите баг: этот тест с `fakeAsync` остаётся зелёным, даже если код истечения сессии сломан.

```dart
test('session expires after 15 minutes of inactivity', () {
  fakeAsync((async) async {
    final session = Session(FakeAuthApi(), timeout: const Duration(minutes: 15));
    await session.start(); // signs in, then starts the inactivity timer

    async.elapse(const Duration(minutes: 15));
    expect(session.isExpired, isTrue);
  });
});
```

Колбэк `fakeAsync` помечен `async`, поэтому он останавливается на `await session.start()` и возвращает future, которую никто не ждёт. Фейковая зона выполняет микрозадачи только на `elapse` или `flushMicrotasks`, так что остаток не выполняется: ни один `expect` не срабатывает, и тест зелёный.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61419)

### 25. Как бы вы спроектировали стратегию тестирования большого Flutter-приложения: что идёт в unit-, widget-, golden- и интеграционные тесты?

Переносите большую часть проверок вниз, в быстрые unit-тесты доменного слоя и слоя состояния, покройте все состояния каждого экрана widget-тестами против fake, защитите дизайн-систему goldens и держите небольшой набор интеграционных тестов для сценариев, которые приносят деньги.

[Полный ответ →](https://irbisa.com/ru/topic/testing/#q-61417)
