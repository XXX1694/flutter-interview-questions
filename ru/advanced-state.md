# Состояние на Riverpod: вопросы на собеседовании

Провайдеры Riverpod, AsyncNotifier, ref, кодогенерация. Senior · 25 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/advanced-state/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Какие типы провайдеров есть в Riverpod и когда выбирать `Notifier`, `AsyncNotifier` или обычный `FutureProvider`?

Тип выбирают по тому, как получается состояние и меняет ли его кто-то: `Provider` для вычисляемого или внедряемого значения, `FutureProvider` и `StreamProvider` для асинхронного только на чтение, `Notifier` для синхронного с методами, `AsyncNotifier` для асинхронного, которое меняет пользователь.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/which-provider-types-does-riverpod-offer/)

### 2. Чем отличаются `ref.watch`, `ref.read` и `ref.listen`?

`watch` подписывается и вызывает ребилд, `read` берёт текущее значение один раз без подписки, а `listen` подписывается, но вместо ребилда вызывает колбэк. Путаница между ними остаётся самой частой ошибкой в Riverpod.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/what-is-the-difference-between-ref-watch-ref-read-and-ref-listen/)

### 3. Чем отличаются `ConsumerWidget`, `ConsumerStatefulWidget` и билдер `Consumer`?

Все три дают `WidgetRef`. `ConsumerWidget` представляет собой stateless-виджет, чей `build` получает `ref`, `ConsumerStatefulWidget` даёт `ref` как поле своего `ConsumerState`, а `Consumer` служит билдером, который ограничивает ребилд поддеревом, которое он оборачивает.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62012)

### 4. Чем отличаются `ref.invalidate` и `ref.refresh`?

`ref.invalidate(p)` помечает провайдер устаревшим, и он перестраивается сразу, если есть слушатели, а иначе при следующем чтении; `ref.refresh(p)` делает то же, но перестраивает сразу и возвращает новое значение.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62014)

### 5. Что такое `AsyncValue` и как отрисовать его состояния загрузки, ошибки и данных?

`AsyncValue<T>` является sealed-типом, который отдают асинхронные провайдеры: `AsyncData`, `AsyncLoading` или `AsyncError`. Раз он sealed, компилятор заставляет UI обработать все три случая, а во время перезагрузки он может по-прежнему нести предыдущее значение.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/what-is-asyncvalue-and-how-do-you-render-its-loading-error-and-data-states/)

### 6. Что такое модификатор `family` и каким должен быть его аргумент?

`family` превращает одно объявление в набор провайдеров с ключом-аргументом: `productProvider(42)` и `productProvider(7)` дают отдельные экземпляры с отдельным закешированным состоянием. Его используют для загрузки по id, фильтра по категории или состояния на каждого тенанта.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/what-is-the-family-modifier/)

### 7. Как работает `autoDispose` и когда нужен `ref.keepAlive()`?

По умолчанию провайдер живёт столько же, сколько его контейнер. `.autoDispose` (поведение по умолчанию при кодогенерации) уничтожает его, как только на него никто не подписан, а это то, что нужно для всего, что привязано к экрану.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/how-does-autodispose-work/)

### 8. Как работает кодогенерация Riverpod (`@riverpod`) и зачем она нужна?

`riverpod_generator` работает как шаг `build_runner`: вы помечаете функцию или класс аннотацией `@riverpod`, и он пишет объявление провайдера, выбирая его тип по сигнатуре.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-2003)

### 9. Как ограничить ребилды через `select` и почему это зависит от равенства?

`ref.watch(p.select((s) => s.field))` подписывается на одно производное значение и перестраивает виджет, только когда оно меняется по `==`. Так грубый провайдер сужается до того, что виджет реально показывает.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-2005)

### 10. Ни `add`, ни `addAgain` не обновляют бейдж корзины на экране. Что делает Riverpod и как это исправить?

```dart
class Cart extends Notifier<List<Item>> {
  @override
  List<Item> build() => [];

  void add(Item item) {
    state.add(item);
  }

  void addAgain(Item item) {
    state = state..add(item);
  }
}

final cartProvider = NotifierProvider<Cart, List<Item>>(Cart.new);
```

Riverpod уведомляет слушателей, только когда вы присваиваете новый `state`, который не `==` старому. `add` вообще ничего не присваивает, а `addAgain` присваивает тот же самый экземпляр списка, который всегда равен сам себе, поэтому оба обновления отфильтровываются.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62004)

### 11. Этот экран результатов отправляет новый поисковый запрос на каждом ребилде и никогда не выходит из загрузки. Что не так?

```dart
class SearchQuery {
  SearchQuery(this.text, this.page);
  final String text;
  final int page;
}

final searchProvider = FutureProvider.autoDispose
    .family<List<Hit>, SearchQuery>(
  (ref, q) => ref.watch(apiProvider).search(q.text, q.page),
);

// inside ResultsView.build(context, ref):
final hits = ref.watch(searchProvider(SearchQuery(text, 1)));
```

У `SearchQuery` нет `==` и `hashCode`, поэтому каждый `build` создаёт ключ, который не совпадает ни с одним из существующих экземпляров family. Riverpod создаёт новый провайдер, тот запускает новый запрос, а когда запрос завершается, ребилд создаёт ещё один ключ: бесконечный цикл.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62015)

### 12. Найдите баг: чип фильтра при нажатии подсвечивается, но список переключается на новый фильтр, только когда пользователь отметит какую-нибудь задачу.

```dart
final filterProvider =
    NotifierProvider<FilterNotifier, Filter>(FilterNotifier.new);

final visibleTodosProvider = Provider<List<Todo>>((ref) {
  final todos = ref.watch(todosProvider);
  final filter = ref.read(filterProvider);
  return switch (filter) {
    Filter.all => todos,
    Filter.active => todos.where((t) => !t.done).toList(),
    Filter.done => todos.where((t) => t.done).toList(),
  };
});

// a chip's onSelected: ref.read(filterProvider.notifier).set(f)
```

`visibleTodosProvider` читает фильтр через `ref.read`, который возвращает значение один раз и ни на что не подписывается. Смена фильтра не перезапускает провайдер, поэтому список сохраняет старый фильтр, пока его не пересоберёт следующее изменение `todosProvider`.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62017)

### 13. Как запускать навигацию, снекбары или диалоги по состоянию Riverpod?

Через `ref.listen` в виджете. Сайд-эффект должен сработать один раз на изменение состояния, а `build()` может выполниться много раз для одного и того же состояния, поэтому навигация и снекбары никогда не вызываются в нём напрямую.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-2007)

### 14. Экран пишет состояние провайдера из `initState`, и Riverpod бросает «Tried to modify a provider while the widget tree was building». Где должна быть эта запись?

`initState` выполняется во время фазы build, и изменившийся там провайдер должен был бы уведомить виджеты, которые в этом кадре уже построены, поэтому Riverpod бросает исключение, а не показывает дерево с двумя противоречивыми версиями состояния.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62005)

### 15. Провайдеру для вычислений нужны данные из двух других асинхронных провайдеров. Как написать его без вложенных вызовов `when()`?

Ожидайте future источников внутри производного провайдера, а не сопоставляйте два объекта `AsyncValue` друг с другом.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62002)

### 16. Переключение задачи заставляет весь список мигнуть полноэкранным спиннером, хотя старые строки ещё в памяти. Почему и как оставить их на экране?

Старые строки по-прежнему лежат внутри `AsyncValue`; спиннер появляется потому, что обновление помечено как reload, а `when()` по умолчанию рисует ветку загрузки на reload. Обычно причина в написанном вручную `state = const AsyncLoading()`.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62001)

### 17. Как юнит-тестировать нотифаер Riverpod через `ProviderContainer` и почему его состояние может сброситься между двумя вызовами?

Создайте `ProviderContainer` с override для зависимостей, держите слушателя на тестируемом провайдере и вызывайте настоящий нотифаер через `container.read(p.notifier)`. Без слушателя `autoDispose`-провайдер уничтожается между вашими вызовами, и следующее чтение строит новый.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/how-do-you-unit-test-a-riverpod-notifier-with-providercontainer/)

### 18. QA сообщает, что сумма корзины ломается после одного конкретного перехода, и никто не может воспроизвести. Как заставить Riverpod рассказать, какой провайдер изменился и когда?

Подключите `ProviderObserver` к корневому `ProviderScope`. Riverpod будет по порядку сообщать о каждом провайдере, который создан, обновлён, уничтожен или упал, без единой строки логирования внутри самих провайдеров.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62007)

### 19. Как работают override в `ProviderScope` и что нужно, чтобы ограничить провайдер поддеревом?

Override заменяет то, во что провайдер разрешается внутри одного контейнера: корневой `ProviderScope` нужен для подмен на всё приложение и фейков в тестах, вложенный `ProviderScope` для поддерева. Провайдер остаётся тем же ключом; меняется только его реализация.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-2006)

### 20. Ваш `AsyncNotifier` ждёт медленный запрос, а потом трогает `ref`; пользователь закрывает экран посреди запроса. Что ломается и как написать это безопасно?

Когда экран закрывается, `autoDispose`-провайдер уничтожается, но ваш `await` продолжает выполняться. Код после него обращается к мёртвому `Ref`, и в Riverpod 3 это бросает `UnmountedRefException`.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62003)

### 21. Пользователь наполовину заполнил форму, которая хранится в `AsyncNotifier`, обновился токен сессии, и его правки пропали. Что произошло?

Нотифаер делал watch на сессию внутри `build()`, поэтому обновление токена выбросило состояние и перезапустило `build()` с нуля. Черновик записывался мутатором, а повторная инициализация ничего из этого не сохраняет.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62008)

### 22. После перехода на Riverpod 3 экран, чей запрос возвращает 400, каждые несколько секунд отправляет его снова. Кто это делает и как это остановить?

Riverpod 3 автоматически повторяет упавшие провайдеры: по умолчанию до 10 раз, с экспоненциальной задержкой от 200 мс до 6,4 с. Ответ 400 сам не исправится, поэтому экран продолжает слать запрос, пока вы не скажете Riverpod, какие ошибки стоит повторять.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62009)

### 23. Что изменилось в Riverpod 3 и что ломается при обновлении приложения с 2.x?

Riverpod 3.0 (сентябрь 2025) свёл API к обычным `Notifier` и `AsyncNotifier`, сделал `Ref` нетипизированным и поменял поведение в рантайме: фильтрация по `==` везде, автоматический retry, пауза слушателей у скрытых виджетов и `Ref`, который бросает исключение после dispose.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62016)

### 24. Обработчику пушей на переднем плане и бутстрапу в `main()` нужны те же репозитории, что приложение читает через провайдеры. Как их разделить, не получив две копии состояния?

Создайте `ProviderContainer` сами, пользуйтесь им из обычного Dart и передайте тот же контейнер в дерево виджетов через `UncontrolledProviderScope`. Обычный `ProviderScope` строит собственный контейнер, и именно наличие двух контейнеров дублирует состояние.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62010)

### 25. Riverpod просит объявлять провайдеры как top-level `final` переменные. Разве это не то самое глобальное изменяемое состояние, от которого все предостерегают?

Глобальная переменная не хранит состояния. Объект провайдера представляет собой неизменяемый дескриптор (фабрика плюс модификаторы), а значение, которое он описывает, живёт в том `ProviderContainer`, который его читает.

[Полный ответ →](https://irbisa.com/ru/topic/advanced-state/#q-62011)
