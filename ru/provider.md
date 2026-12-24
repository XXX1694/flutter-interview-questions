# Состояние на Provider: вопросы на собеседовании

Пакет Provider, ChangeNotifier, Consumer, context.watch/read/select. Middle · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/provider/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое `ChangeNotifier` и `ChangeNotifierProvider`? Напишите на них счётчик.

`ChangeNotifier` представляет собой класс, который хранит состояние и после каждого изменения вызывает `notifyListeners()`; `ChangeNotifierProvider` создаёт его, кладёт в дерево виджетов и вызывает `dispose`, когда уходит из дерева.

[Полный ответ →](https://irbisa.com/ru/topic/provider/what-are-changenotifier-and-changenotifierprovider/)

### 2. Нажатие на +1 не меняет число на экране, а в debug нажатие падает. Что не так с этим виджетом?

```dart
class CounterView extends StatelessWidget {
  const CounterView({super.key});

  @override
  Widget build(BuildContext context) {
    final counter = context.read<Counter>();
    return Column(children: [
      Text('${counter.value}'),
      ElevatedButton(
        onPressed: () => context.watch<Counter>().increment(),
        child: const Text('+1'),
      ),
    ]);
  }
}
```

Вызовы перепутаны местами: `read` в `build` берёт значение один раз без подписки, а `watch` в `onPressed` подписывается вне фазы build, поэтому срабатывает ассерт, и `increment()` даже не вызывается.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61013)

### 3. Что такое `MultiProvider` и за что отвечает флаг `lazy` у провайдера?

`MultiProvider` даёт плоскую запись вложенных провайдеров (то же дерево, только читаемое). `lazy` определяет, когда вызывается `create`: при первом чтении (по умолчанию) или сразу при монтировании провайдера.

[Полный ответ →](https://irbisa.com/ru/topic/provider/what-is-multiprovider-and-what-does-the-lazy-flag-on-a-provider-control/)

### 4. Переключатель ниже не двигается при нажатии, хотя `darkMode` действительно меняется. Почему?

```dart
class Settings {
  bool darkMode = false;
}
// above the app
Provider<Settings>(create: (_) => Settings(), child: const App());
// in the settings screen
@override
Widget build(BuildContext context) {
  final settings = context.watch<Settings>();
  return SwitchListTile(
    title: const Text('Dark mode'),
    value: settings.darkMode,
    onChanged: (v) => settings.darkMode = v,
  );
}
```

`Provider<T>` только хранит значение и не подписывается на него. Он перестраивает зависимые виджеты, только когда заменяется сам экземпляр, а изменение поля внутри того же экземпляра он не видит.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61004)

### 5. Чем отличаются `context.watch`, `context.read`, `context.select` и `Consumer`?

`watch` возвращает значение и перестраивает весь виджет на каждое уведомление, `read` возвращает его один раз без подписки, `select` перестраивает только когда меняется одно производное значение, а `Consumer` перестраивает только свой builder. Правило: `read` используют в колбэках, а остальные три в `build`.

[Полный ответ →](https://irbisa.com/ru/topic/provider/what-is-the-difference-between-context-watch-context-read-context-select/)

### 6. Чем отличаются `Provider`, `ChangeNotifierProvider`, `FutureProvider` и `StreamProvider`?

Они отличаются тем, что заставляет зависимые виджеты перестраиваться: `Provider` отдаёт значение и не подписывается на него, `ChangeNotifierProvider` перестраивает по `notifyListeners()`, а `FutureProvider` и `StreamProvider` отдают последний результат `Future` или `Stream`.

[Полный ответ →](https://irbisa.com/ru/topic/provider/what-is-the-difference-between-provider-changenotifierprovider-futureprovider/)

### 7. Чем отличается `ChangeNotifierProvider(create: ...)` от `ChangeNotifierProvider.value` и кто вызывает `dispose` у объекта?

`create` создаёт объект и делает провайдер его владельцем: объект строится один раз и уничтожается, когда провайдер уходит из дерева. `.value` отдаёт уже существующий объект и никогда его не уничтожает; это делает тот, кто его создал.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61005)

### 8. Что делают `Selector` и `context.select` и как они сокращают перестройки по сравнению с `Consumer`?

Оба подписываются на одно значение, вычисленное из провайдера, и перестраивают только когда это значение меняется, а `Consumer` и `watch` перестраивают на каждый `notifyListeners()`, что бы ни изменилось.

[Полный ответ →](https://irbisa.com/ru/topic/provider/what-do-selector-and-context-select-do/)

### 9. Найдите баг: после `add()` новый товар так и не появляется в списке корзины, хотя нотифаер меняется.

```dart
class CartNotifier extends ChangeNotifier {
  final List<String> _items = [];
  List<String> get items => _items;

  void add(String item) {
    _items.add(item);
    notifyListeners();
  }
}

// in CartList.build
Widget build(BuildContext context) {
  final items = context.select<CartNotifier, List<String>>((c) => c.items);
  return Column(children: [for (final name in items) Text(name)]);
}
```

`add()` меняет тот же `List` на месте, а `select` сравнивает список, который вернул в прошлый раз, с тем, что возвращает сейчас. Это один и тот же объект, поэтому они всегда равны, и `CartList` не перестраивается.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61014)

### 10. Что такое `ProxyProvider` и что сломается, если `ChangeNotifierProxyProvider.update` каждый раз возвращает новый нотифаер?

`ProxyProvider` строит значение из других провайдеров и снова вызывает `update`, когда меняется любой из них. Для нотифаера `update` должен перенастроить экземпляр `previous`: новый экземпляр заменит старый, а старый будет уничтожен вместе со своим состоянием.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-49)

### 11. Из-за чего возникает «A ChangeNotifier was used after being disposed» и как это предотвратить?

Кто-то вызвал `notifyListeners()` у нотифаера, у которого уже отработал `dispose()`: почти всегда это асинхронный колбэк, завершившийся после того, как экран закрыли.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61003)

### 12. Эта страница падает с «setState() or markNeedsBuild() called during build». Почему и где вместо этого вызывать `load()`?

```dart
class FeedNotifier extends ChangeNotifier {
  FeedNotifier(this._repo);
  final FeedRepository _repo;
  List<Post> posts = const [];
  Future<void> load() async {
    notifyListeners(); // e.g. show a spinner
    posts = await _repo.fetch();
    notifyListeners();
  }
}
// FeedList watches FeedNotifier
Widget build(BuildContext context) {
  context.read<FeedNotifier>().load();
  return const FeedList();
}
```

`load()` вызывает `notifyListeners()` синхронно, ещё до первого `await`. Это помечает грязным провайдер над страницей, пока сама страница ещё строится, а Flutter запрещает помечать предка грязным во время build.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61006)

### 13. Диалог, открытый через `showDialog`, выбрасывает `ProviderNotFoundException`. Почему и как это исправить?

Диалог представляет собой новый маршрут, который строит оверлей `Navigator`, а не виджет, вызвавший `showDialog`, поэтому его контекст не находится под провайдером, который вы разместили внутри страницы.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61002)

### 14. Где показывать snackbar или делать навигацию при изменении состояния нотифаера, если в Provider нет `BlocListener`?

Вне `build`: подпишитесь через `addListener` в `initState` и реагируйте на переходы между состояниями или представьте событие как данные, которые виджет обработает один раз. `build` должен оставаться чистой функцией от состояния.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61008)

### 15. Найдите баг: эта страница падает каждый раз, когда пользователь с неё уходит.

```dart
class _OrdersPageState extends State<OrdersPage> {
  @override
  void initState() {
    super.initState();
    context.read<OrdersNotifier>().addListener(_onChanged);
  }
  void _onChanged() {
    if (!context.read<OrdersNotifier>().failed) return;
    ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Failed')));
  }
  @override
  void dispose() {
    context.read<OrdersNotifier>().removeListener(_onChanged);
    super.dispose();
  }
}
```

`dispose()` ищет нотифаер через `context`, но к этому моменту элемент уже деактивирован и не может искать предков. Поиск падает, `removeListener` так и не вызывается, и нотифаер продолжает дёргать `_onChanged` у мёртвой страницы.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61015)

### 16. Как тестировать экран, который зависит от Provider?

На двух уровнях: нотифаер отдельно, как обычный Dart-код с моками зависимостей, и экран в виджет-тесте с нотифаером, подставленным через `ChangeNotifierProvider.value`.

[Полный ответ →](https://irbisa.com/ru/topic/provider/how-do-you-test-a-screen-that-depends-on-provider/)

### 17. Чем Riverpod отличается от Provider, какие проблемы Provider он решает и когда всё же стоит выбрать Provider?

Автор тот же: Riverpod представляет собой переработку, в которой поиск зависимостей больше не идёт через дерево виджетов. Провайдеры являются глобальными типизированными объектами, поэтому нет `ProviderNotFoundException` и не нужен `BuildContext`. Для нового кода берите Riverpod; в работающем приложении на Provider оставайтесь.

[Полный ответ →](https://irbisa.com/ru/topic/provider/how-does-riverpod-differ-from-provider-which-provider-problems-does-it-fix/)

### 18. Расскажите, что на самом деле происходит, когда виджет вызывает `context.watch<T>()`.

`watch<T>()` регистрирует ваш элемент как зависимого от inherited-элемента провайдера, а тот сам подписан на значение. Когда значение уведомляет, элемент провайдера перестраивается в следующем кадре и помечает грязным каждого зависимого.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61001)

### 19. После выхода одного пользователя и входа другого приложение всё ещё показывает данные первого. Как сбросить провайдеры, которые живут выше `MaterialApp`?

Уничтожьте поддерево, которое ими владеет, вместо того чтобы сбрасывать каждый нотифаер вручную: положите провайдеры пользователя под виджет с ключом из id пользователя, и новый id размонтирует старые, вызовет у них `dispose` и заново запустит `create`.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61009)

### 20. Метод меняет десять полей и вызывает `notifyListeners()` после каждого. Сколько перестроек виджетов это вызовет и во что это обходится на самом деле?

Обычно одну перестройку на каждого зависимого: уведомление только помечает элементы грязными, а грязный элемент перестраивается один раз в следующем кадре. Настоящая цена складывается из десяти синхронных проходов по всем слушателям, и не все слушатели являются виджетами.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61010)

### 21. Нотифаер над `MaterialApp` тикает раз в секунду, на него подписаны несколько экранов, и чем глубже пользователь уходит в навигацию, тем сильнее тормозит приложение. Почему важна глубина стека?

Открытие маршрута не размонтирует экраны под ним. С `maintainState: true` (по умолчанию) они остаются смонтированными и подписанными, поэтому каждый тик перестраивает каждый подписанный экран в стеке, а не только видимый.

[Полный ответ →](https://irbisa.com/ru/topic/provider/#q-61011)
