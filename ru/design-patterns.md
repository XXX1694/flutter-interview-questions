# Паттерны проектирования: вопросы на собеседовании

Singleton, Factory, Observer, Builder, Strategy, Command во Flutter. Senior · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/design-patterns/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Этот `Session` задуман как singleton, но токен, сохранённый при логине, на следующем экране равен `null`. Почему?

```dart
class Session {
  Session._();
  static Session get instance => Session._();

  String? token;
}

void onLoggedIn(String token) {
  Session.instance.token = token;
}

void onNextScreen() {
  print(Session.instance.token); // null
}
```

`instance` объявлен как геттер со стрелочным телом, поэтому каждое обращение выполняет `Session._()` и возвращает новый объект: токен записали в объект, который никто не сохранил. Экземпляр нужно хранить один раз: `static final Session instance = Session._();`.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61612)

### 2. Какие паттерны GoF встречаются в самом Flutter и в типичном Flutter-приложении?

Flutter сам построен на них: дерево виджетов устроено как Composite, `ChangeNotifier` и `Stream` реализуют Observer, `ScrollPhysics` служит Strategy, а `Actions`/`Intent` воплощают Command. Код приложения добавляет вокруг данных и SDK Repository, Adapter, Decorator и Factory.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/which-gof-design-patterns-do-you-see-in-flutter-itself-and-in-a-typical-flutter/)

### 3. Как реализовать Singleton в Dart и какие у него недостатки?

Приватный именованный конструктор плюс поле `static final` с экземпляром; Dart создаёт его лениво при первом обращении, а `factory`-конструктор может его возвращать, если вызывающим удобнее писать `Analytics()`. Недостатки идут от глобальной точки доступа, а не от того, что экземпляр один.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/how-do-you-implement-a-singleton-in-dart/)

### 4. Зачем нужен паттерн Repository и как он позволяет переключаться между локальной базой и удалённым API?

Репозиторий прячет источник данных за интерфейсом: приложение просит `User` и не знает, пришёл он из сети, из базы или из кеша. Поэтому сменить или совместить источники означает поменять один класс, а не каждый экран.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/why-use-the-repository-pattern/)

### 5. Найдите баг: включение фильтра «Только со скидкой» в корзине уменьшает и итоговую сумму заказа.

```dart
class CartRepository {
  final _items = <CartItem>[];

  List<CartItem> get items => _items;
  int get totalCents =>
      _items.fold(0, (sum, i) => sum + i.priceCents * i.qty);

  void add(CartItem item) => _items.add(item);
}

// Cart screen, "On sale only" chip
List<CartItem> visibleItems(CartRepository repo, {required bool onSaleOnly}) {
  final visible = repo.items;
  if (onSaleOnly) visible.removeWhere((i) => !i.onSale);
  return visible;
}
```

Геттер `items` возвращает собственный список репозитория, а не копию, поэтому `removeWhere` на экране удаляет товары из самой корзины: фильтр уменьшает `totalCents`, а скрытые товары пропадают насовсем.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61614)

### 6. Как делать внедрение зависимостей во Flutter (`get_it`, `injectable`, Riverpod или обычный constructor injection) и в чём их компромиссы?

Внедрение зависимостей значит, что класс получает зависимости снаружи, а не создаёт их сам, поэтому тест может подсунуть ему фейк. Реальный выбор сводится к тому, чем собирать граф: constructor injection, service locator (`get_it`) или провайдеры Riverpod.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/how-do-you-do-dependency-injection-in-flutter-get-it-injectable-riverpod/)

### 7. Найдите баг: экран входа работает в первый раз, но при следующем заходе нажатие Sign in бросает `StateError`.

```dart
void setupLocator() {
  sl.registerLazySingleton<AuthRepository>(() => AuthRepositoryImpl(sl()));
  sl.registerLazySingleton<LoginBloc>(() => LoginBloc(sl()));
}

class LoginPage extends StatelessWidget {
  const LoginPage({super.key});

  @override
  Widget build(BuildContext context) => BlocProvider(
        create: (_) => sl<LoginBloc>(),
        child: const LoginForm(),
      );
}
```

`LoginBloc` зарегистрирован как lazy singleton, но `BlocProvider(create:)` владеет созданным экземпляром и закрывает его при уходе со страницы. При следующем заходе get_it отдаёт тот же закрытый bloc, и `add` бросает `Bad state: Cannot add new events after calling close`.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61615)

### 8. Что такое паттерн Facade и чем он отличается от Repository?

Facade даёт одну точку входа по форме задачи над несколькими подсистемами: он не хранит данные и не добавляет правил, а лишь знает, как части сочетаются. Repository прячет, откуда берётся один вид данных; фасад прячет, как несколько вещей соединяются ради одного действия пользователя.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61601)

### 9. Как применить паттерн Adapter, чтобы обернуть несогласованный сторонний API?

Adapter оборачивает класс с одним интерфейсом и отдаёт его через тот интерфейс, который нужен вашему приложению. Он нужен, когда форма стороннего SDK не совпадает с вашим кодом, а поменять вы не можете ни одну из сторон.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-1601)

### 10. Как реализовать паттерн Decorator в Dart и когда mixin или extension покрывают ту же задачу?

Decorator оборачивает объект, добавляя поведение и не меняя его класс: обёртка реализует тот же интерфейс, пробрасывает каждый вызов внутреннему объекту и обкладывает его дополнительной логикой.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-1602)

### 11. Два виджета одновременно вызывают `byId('42')` через этот кеширующий декоратор. Сколько запросов уйдёт в сеть и как это исправить?

```dart
class CachingUserRepository implements UserRepository {
  CachingUserRepository(this._inner);
  final UserRepository _inner;
  final _cache = <String, User>{};

  @override
  Future<User> byId(String id) async {
    final hit = _cache[id];
    if (hit != null) return hit;
    final user = await _inner.byId(id);
    _cache[id] = user;
    return user;
  }
}
```

Два. Оба вызова проверяют кеш до того, как пришёл хоть один ответ, поэтому оба промахиваются; map заполняется только после завершения первого `await`. Кешировать нужно `Future`, а не значение, тогда второй вызов присоединится к уже идущему запросу.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61613)

### 12. Функции в Dart являются объектами первого класса, так когда всё же писать интерфейс Strategy вместо колбэка?

Колбэк уже является стратегией, когда поведение сводится к одной операции без состояния и без идентичности. Интерфейс нужен, когда у поведения несколько операций, есть состояние или нужно имя.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61602)

### 13. Как реализовать паттерн Command с поддержкой undo/redo?

Command превращает операцию в объект с методом `execute()` и, если нужна история, с `undo()`. Именно хранение таких объектов вместо простых вызовов функций и делает отмену возможной.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-1603)

### 14. Именованные аргументы, каскады и copyWith уже закрывают почти весь GoF-паттерн Builder. Когда в Dart всё ещё стоит писать настоящий класс-билдер?

Для обычного конструирования практически никогда. Именованные аргументы со значениями по умолчанию и `copyWith` уже дают то читаемое, независимое от порядка и частичное конструирование, ради которого Builder придумывали.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61605)

### 15. Что такое паттерн Template Method и как его использует жизненный цикл `State` во Flutter?

Базовый класс фиксирует порядок алгоритма и оставляет именованные шаги, которые заполняют наследники. `State` устроен именно так: фреймворк решает, когда вызвать `initState`, `build` и `dispose`, а вы только переопределяете хуки.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61606)

### 16. Как паттерн Observer связан с `ChangeNotifier`, `Stream` и BLoC?

`ChangeNotifier`, `ValueNotifier` и `Stream` служат готовыми реализациями Observer: субъект хранит список слушателей и вызывает их при изменении. BLoC представляет собой Observer с правилами сверху: на вход именованные события, на выход неизменяемые состояния, и один класс переводит одно в другое.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/how-does-the-observer-pattern-relate-to-changenotifier-stream-and-bloc/)

### 17. Память растёт каждый раз, когда пользователь открывает и закрывает экран, и все цепочки удержания упираются в глобальный `ChangeNotifier`. Что пошло не так?

Каждый экран подписывался через `addListener` и не вызывал `removeListener` в `dispose`, поэтому долгоживущий `ChangeNotifier` через список слушателей удерживает каждый старый `State`; замыкание, захватившее `this`, тянет за собой всё поддерево.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61607)

### 18. Как паттерн State соотносится с sealed-классами Dart 3?

Оба описывают объект, который ведёт себя по-разному в каждом из нескольких режимов. State-паттерн кладёт поведение внутрь объектов-состояний, а sealed-классы Dart 3 делают состояния просто данными и заставляют компилятор требовать обработки каждого.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/how-does-the-state-pattern-compare-with-dart-3-sealed-classes/)

### 19. API ленты помечает каждый элемент полем `type`, и новые виды появляются каждый спринт. Как это парсить и что делать старой версии приложения с незнакомым типом?

Диспетчеризуйте по полю `type` ровно в одной фабрике, а ветку «неизвестный тип» сделайте настоящей моделью, а не броском исключения: приложение, падающее на невиданном типе, чинится только выпуском новой версии.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61608)

### 20. Как собрать композируемую цепочку middleware в Dart и когда это лучше набора if-ов?

Это Chain of Responsibility: смоделируйте каждую стадию как функцию от запроса и следующей стадии, сверните список в один конвейер; он лучше if-ов, когда важны порядок, набор по окружениям или отдельное тестирование стадий.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61603)

### 21. Как выпустить один API с разными реализациями под мобильные платформы и веб, если `dart:io` в браузере бросает исключение, а `package:web` не компилируется на мобильных?

Спрячьте реализации за один абстрактный интерфейс и выбирайте между ними условным экспортом. Проверка `kIsWeb` даёт лишь ветвление в рантайме: она не убирает импорт, а веб-only импорт ломает компиляцию под мобильные.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61610)

### 22. Вы рендерите AST документа в виджеты, и из того же дерева нужен ещё простой текст для поиска: Visitor или sealed-класс с двумя switch?

В Dart 3 по умолчанию выбирают sealed-switch: он даёт ту же проверку полноты компилятором, что и Visitor, но без шаблонных `accept`/`visit` и двойной диспетчеризации. Visitor остаётся для открытых иерархий, которые нельзя запечатать.

[Полный ответ →](https://irbisa.com/ru/topic/design-patterns/#q-61611)
