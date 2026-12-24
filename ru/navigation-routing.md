# Навигация и маршрутизация: вопросы на собеседовании

Navigator, именованные маршруты, go_router, передача данных между экранами. Junior · 24 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/navigation-routing/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое `Navigator`, что такое маршрут (route) и как работают `push` и `pop`?

`Navigator` представляет собой виджет, который управляет стеком объектов `Route`: `push` кладёт новый экран наверх, `pop` снимает верхний и снова показывает экран под ним.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/what-is-the-navigator-what-is-a-route/)

### 2. Чем отличаются `push`, `pushReplacement`, `pushAndRemoveUntil` и `popUntil` и что использовать после логина?

`push` кладёт маршрут наверх, `pushReplacement` заменяет верхний, `pushAndRemoveUntil` кладёт новый и снимает маршруты под ним, пока предикат не скажет «хватит», а `popUntil` возвращается к маршруту, который уже есть в стеке. После логина нужен `pushAndRemoveUntil(home, (r) => false)`.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/what-is-the-difference-between-push-pushreplacement-pushandremoveuntil/)

### 3. Как передать данные на новый экран и получить результат обратно?

Вперёд данные передаются через конструктор нового экрана, а результат возвращается через `pop` со значением: `push` возвращает `Future`, который завершается тем, что второй экран передал в `pop`.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/how-do-you-pass-data-to-a-new-screen-and-get-a-result-back/)

### 4. `ColorPickerPage` закрывается через `Navigator.pop(context, 'red')`, но пользователь уходит системной кнопкой «назад». Что выведет этот код?

```dart
Future<void> pickColor(BuildContext context) async {
  final color = await Navigator.push<String>(
    context,
    MaterialPageRoute(builder: (_) => const ColorPickerPage()),
  );
  print('picked: $color');
}
```

Выведет `picked: null`. `Future` от `push` всегда завершается, когда маршрут снят, и если значение никто не передал (системное «назад», свайп в iOS, стрелка в app bar), он завершается с `null`.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/#q-60513)

### 5. Как работают именованные маршруты и как обработать маршрут с параметром вроде `/product/42` через `onGenerateRoute`?

`MaterialApp.routes` сопоставляет точные имена с экранами; любое имя, которого там нет, уходит в `onGenerateRoute`, где вы сами разбираете имя и возвращаете `Route`. Всё, что осталось, ловит `onUnknownRoute`.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/how-do-named-routes-work/)

### 6. Нажатие на эту кнопку падает с «Navigator operation requested with a context that does not include a Navigator»: почему?

```dart
class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: ElevatedButton(
          onPressed: () => Navigator.of(context).push(
            MaterialPageRoute(builder: (_) => const NextPage()),
          ),
          child: const Text('Go'),
        ),
      ),
    );
  }
}
```

`context` принадлежит `App`, который находится **выше** `MaterialApp`, а `MaterialApp` создаёт Navigator внутри себя. `Navigator.of` ищет только вверх по дереву, поэтому из этого контекста Navigator не найти.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/#q-60504)

### 7. Как `showDialog`, `showModalBottomSheet` и `showMenu` вписываются в стек навигации?

Все три кладут модальный **маршрут** в Navigator, так что то, что выглядит как оверлей, оказывается настоящей записью в стеке: «назад» сначала закрывает его, а возвращает он то, что вы передали в `Navigator.pop`.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/#q-504)

### 8. Как перехватить кнопку «назад», чтобы подтвердить уход с экрана с несохранёнными изменениями (`PopScope`, ранее `WillPopScope`)?

Оберните экран в `PopScope` с `canPop: false`, пока есть несохранённые изменения; тогда pop отклоняется, `onPopInvokedWithResult` вызывается с `didPop == false`, и вы спрашиваете пользователя и закрываете экран сами, если он подтвердил.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/#q-501)

### 9. Что такое Navigator 2.0 (Router API), чем он отличается от Navigator 1.0 и зачем его ввели?

Navigator 1.0 императивный: вы вызываете `push` и `pop`. Navigator 2.0 декларативный: вы отдаёте `Navigator` список `pages`, построенный из состояния приложения, а `Router` синхронизирует его с URL. Он появился, потому что deep links, web-URL и пересборка стека императивно давались тяжело.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/what-is-navigator-2-0-the-router-api-how-does-it-differ-from-navigator-1-0/)

### 10. В `go_router` чем отличаются `context.go()` и `context.push()`?

`go` заменяет весь стек тем, который ваша таблица маршрутов задаёт для этой локации; `push` кладёт одну страницу поверх того, что уже есть.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/in-go-router-what-is-the-difference-between-context-go-and-context-push/)

### 11. Как сделать нижнюю навигацию, где каждая вкладка сохраняет своё состояние и свой стек «назад»?

Дайте каждой вкладке свой Navigator и держите все вкладки живыми: в `go_router` это `StatefulShellRoute.indexedStack`, который держит по ветке на вкладку и переключается между ними, ничего не уничтожая.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/how-do-you-build-bottom-navigation-where-each-tab-keeps-its-state-and-its-own/)

### 12. Найдите баг: после переезда `OrderPage` во вкладку нижней навигации нажатие No закрывает экран заказа, а диалог остаётся открытым.

```dart
Future<bool?> confirmCancel(BuildContext context) => showDialog<bool>(
      context: context,
      builder: (_) => AlertDialog(
        title: const Text('Cancel this order?'),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context, false),
            child: const Text('No'),
          ),
          TextButton(
            onPressed: () => Navigator.pop(context, true),
            child: const Text('Yes'),
          ),
        ],
      ),
    );
```

Кнопки делают `pop` с `context` страницы, а не диалога. `showDialog` кладёт диалог в корневой Navigator, но внутри вкладки ближайшим к странице оказывается собственный Navigator вкладки, поэтому `pop` снимает `OrderPage`, а диалог остаётся на экране.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/#q-60516)

### 13. Как защитить маршруты авторизацией в `go_router`?

Через `redirect`: `go_router` вызывает его перед показом любой локации, и вы возвращаете другой путь, чтобы отправить пользователя туда, или `null`, чтобы пропустить. Передайте состояние авторизации как `refreshListenable`, чтобы redirect запускался заново при каждом входе и выходе.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/how-do-you-guard-routes-for-authentication-with-go-router/)

### 14. Найдите баг: после переключения на тёмную тему на экране настроек приложение возвращается на главный экран.

```dart
class App extends StatelessWidget {
  const App({super.key, required this.theme});
  final ValueNotifier<ThemeMode> theme;

  @override
  Widget build(BuildContext context) => ValueListenableBuilder(
        valueListenable: theme,
        builder: (context, mode, _) => MaterialApp.router(
          themeMode: mode,
          routerConfig: GoRouter(routes: [
            GoRoute(path: '/', builder: (_, __) => const HomePage()),
            GoRoute(path: '/settings', builder: (_, __) => const SettingsPage()),
          ]),
        ),
      );
}
```

Новый `GoRouter` создаётся внутри `build`, поэтому каждая перестройка `App` (здесь смена темы) передаёт в `MaterialApp.router` свежий роутер, который стартует со своей начальной локации, и весь стек навигации теряется.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/#q-60517)

### 15. Каким будет стек после выполнения этого кода, какой экран окажется сверху и что покажет следующее «назад»?

```dart
// the stack starts as [Home]
final nav = Navigator.of(context);
nav.pushNamed('/a');
nav.pushNamed('/b');
nav.pushNamed('/c');
nav.pushReplacementNamed('/d');
nav.pop();
```

Стек будет `[Home, A, B]`, сверху `B`: `pushReplacement` заменил `C` на `D`, поэтому последний `pop` снял `D` и открыл `B`. Следующее «назад» покажет `A`.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/#q-60514)

### 16. Как настроить deep links, Android App Links и iOS Universal Links во Flutter-приложении?

Используйте проверяемые https-ссылки: разместите `assetlinks.json` и `apple-app-site-association` в `/.well-known/` на своём домене, объявите домен в приложении и дайте `MaterialApp.router` получить путь; с версии 3.27 Flutter по умолчанию передаёт deep links в роутер.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/how-do-you-set-up-deep-links-android-app-links-and-ios-universal-links/)

### 17. Пользователь тапнул push-уведомление, и нужно открыть конкретный экран. Как навигировать, если под рукой нет `BuildContext`?

Навигируйте через объект, который живёт вне дерева виджетов: `GlobalKey<NavigatorState>`, переданный в `MaterialApp.navigatorKey`, или (с `go_router`) сам экземпляр `GoRouter`, лежащий в DI-контейнере.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/#q-60503)

### 18. Flutter web-приложение показывает URL вида `example.com/#/orders/42`, а после перехода на чистые пути обновление страницы даёт 404: что происходит?

По умолчанию Flutter web использует hash-стратегию: всё после `#` на сервер не отправляется, поэтому подходит любой статический хостинг. Чистые пути (`usePathUrlStrategy()`) отправляют на сервер полный путь, и сервер должен отвечать на неизвестные пути файлом `index.html`.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/#q-60507)

### 19. Как сделать свой переход между страницами и что такое `animation` и `secondaryAnimation`?

Используйте `PageRouteBuilder` (или `CustomTransitionPage` в `go_router`) и оберните страницу в свой переход внутри `transitionsBuilder`; `animation` ведёт этот маршрут при появлении и уходе, а `secondaryAnimation` ведёт его, пока поверх него кладут другой маршрут.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/how-do-you-build-a-custom-page-transition/)

### 20. Как работают Hero-анимации и какие у них типичные подводные камни?

Оберните виджет в `Hero` с **одинаковым `tag`** на обоих экранах; во время перехода Flutter поднимает его в оверлей и анимирует из старой позиции и размера в новые.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/how-do-hero-animations-work/)

### 21. Как экран узнаёт, что поверх него положили другой маршрут, например, чтобы поставить видео на паузу?

Используйте `RouteObserver` и подмешайте `RouteAware` в `State` экрана: `didPushNext` вызывается, когда маршрут перекрывают, а `didPopNext` вызывается, когда он снова виден. Перекрытый экран не уничтожается, поэтому без этого его видео продолжит играть.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/#q-60506)

### 22. На медленном телефоне пользователь дважды тапает по строке списка, и в стек попадают два одинаковых экрана деталей: как это предотвратить?

Защитите навигацию сами: Navigator никогда не убирает дубликаты, потому что два маршрута из одного виджета действительно остаются двумя маршрутами. Достаточно флага, который блокирует второй тап, пока первая навигация не закончилась.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/#q-60508)

### 23. Deep link на товар открывает экран товара, но «назад» закрывает приложение вместо перехода в каталог. Как восстановить нормальный стек «назад»?

Сделайте так, чтобы URL описывал иерархию, и пусть роутер построит все страницы над целевой: в `go_router` вложите маршрут товара в маршрут каталога, тогда `/catalog/product/42` даст `[Home, Catalog, Product]`, и «назад» пойдёт вверх, а не наружу.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/#q-60515)

### 24. Android убивает приложение в фоне, и когда пользователь возвращается, стек глубиной в три экрана пропал. Как его восстановить?

Включите state restoration во Flutter: задайте приложению `restorationScopeId` и открывайте экраны через `restorable*`-методы Navigator, тогда фреймворк сохранит стек маршрутов в ОС и пересоберёт его после убийства процесса.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/android-kills-your-app-in-the-background/)
