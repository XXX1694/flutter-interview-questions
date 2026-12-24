# Состояние на BLoC: вопросы на собеседовании

Паттерн BLoC, Cubit, Events, States, BlocBuilder, BlocConsumer. Middle · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/bloc/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое паттерн BLoC и чем `Bloc` отличается от `Cubit`?

BLoC выносит бизнес-логику из виджетов: UI передаёт ввод внутрь, блок выпускает наружу неизменяемые состояния, а виджеты перестраиваются по последнему из них. `Cubit` принимает ввод вызовами методов, а `Bloc` принимает его объектами событий, которые обрабатывает `on<Event>`.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/what-is-the-bloc-pattern/)

### 2. Что делают `BlocBuilder`, `BlocListener`, `BlocConsumer` и `BlocSelector`, и зачем нужны `buildWhen` и `listenWhen`?

Все четыре подписываются на один и тот же блок: `BlocBuilder` и `BlocSelector` перестраивают UI, `BlocListener` выполняет побочные эффекты без перестройки, а `BlocConsumer` делает и то и другое. `buildWhen` и `listenWhen` получают `(previous, current)` и решают, дойдёт ли это изменение до builder или до listener.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/what-do-blocbuilder-bloclistener-blocconsumer-and-blocselector-do/)

### 3. Найдите баг: ввод в поле поиска перестраивает список открытых задач, хотя `state.todos` остаётся тем же списком.

```dart
class OpenTodos extends StatelessWidget {
  const OpenTodos({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocSelector<TodoCubit, TodoState, List<Todo>>(
      selector: (state) => state.todos.where((t) => !t.done).toList(),
      builder: (context, open) => ListView.builder(
        itemCount: open.length,
        itemBuilder: (context, i) => TodoTile(open[i]),
      ),
    );
  }
}
```

`BlocSelector` перестраивается, когда выбранное значение не `==` предыдущему, а этот selector каждый раз возвращает новый `List` из `.toList()`. Списки в Dart сравниваются по ссылке, поэтому любое изменение состояния, даже новый поисковый запрос, перестраивает весь список.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-61114)

### 4. Чем `BlocProvider(create:)` отличается от `BlocProvider.value` и как передать существующий блок на новый маршрут?

`BlocProvider(create:)` создаёт блок и владеет им: блок закрывается, когда этот провайдер уходит из дерева. `BlocProvider.value` одалживает экземпляр, которым владеет кто-то другой, и никогда его не закрывает, а именно это и нужно открытому маршруту или диалогу.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-11003)

### 5. Зачем BLoC нужно равенство по значению (`Equatable`, `freezed`) для состояний и что ломается без него?

`emit` отбрасывает новое состояние, если оно `==` текущему (после первого emit), и `BlocSelector`, `buildWhen` и `bloc_test` тоже сравнивают через `==`. Без равенства по значению `==` означает идентичность, и те же данные в новом объекте всегда считаются новым состоянием.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/why-does-bloc-need-value-equality-equatable-freezed-for-states/)

### 6. Этот Cubit добавляет товар, но после первого товара корзина на экране перестаёт обновляться. Почему?

```dart
class CartState extends Equatable {
  const CartState(this.items);
  final List<Item> items;

  @override
  List<Object?> get props => [items];
}

class CartCubit extends Cubit<CartState> {
  CartCubit() : super(CartState([]));

  void add(Item item) {
    state.items.add(item);
    emit(state);
  }
}
```

`emit` пропускает состояние, которое `==` текущему. `state.items.add(item)` меняет список, который уже лежит в текущем состоянии, а `emit(state)` передаёт тот же самый экземпляр, поэтому каждый emit после первого отбрасывается и ничего не перестраивается.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-61101)

### 7. `SessionBloc` подписывается на поток авторизации в конструкторе, но приложение не реагирует, пока пользователь не откроет Settings: почему?

`BlocProvider` по умолчанию ленивый: `create` не выполняется, пока блок кто-нибудь не прочитает, а блок, который подписывается в конструкторе, до этого момента просто не существует.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-61104)

### 8. Снекбар «Сохранено» появляется второй раз, когда пользователь просто переключает фильтр: что не так с состоянием?

Разовый эффект лежит в состоянии обычным полем, поэтому все следующие состояния тащат его за собой, и `BlocListener` показывает его снова.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/your-saved-snackbar-shows-up-a-second-time-when-the-user-merely-toggles/)

### 9. Вы вызываете `bloc.add(SaveTapped())` и на следующей же строке читаете `bloc.state`, чтобы решить, закрывать ли экран: почему там всегда старое состояние?

`add` лишь кладёт событие в поток событий блока. Обработчик запустится в лучшем случае через микротаск, поэтому на следующей строке ещё ничего не выпущено.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-61109)

### 10. В debug-сборке этот обработчик падает с «emit was called after an event handler completed normally». Что он сделал не так?

```dart
on<ProfileRequested>((event, emit) {
  emit(const ProfileLoading());
  _repo.fetch(event.id).then((profile) {
    emit(ProfileLoaded(profile));
  });
});
```

Обработчик вернул управление раньше, чем закончил работу. `Emitter` действителен только до завершения future, который вернул обработчик, а колбэк вызвал `emit` уже после этого.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-61108)

### 11. Что произойдёт, когда в этот блок добавят `LoggedIn`, и почему общий обработчик считается багом?

```dart
class AuthBloc extends Bloc<AuthEvent, AuthState> {
  AuthBloc(this._repo, this._analytics) : super(const AuthInitial()) {
    // "a spinner and a log line for every auth action"
    on<AuthEvent>((event, emit) async {
      emit(const AuthLoading());
      await _analytics.log('$event');
    });
    on<LoggedIn>((event, emit) async {
      emit(Authenticated(await _repo.signIn(event.credentials)));
    });
    on<LoggedOut>((event, emit) async {
      await _repo.signOut();
      emit(const Unauthenticated());
    });
  }
}
```

Выполнятся оба обработчика: `LoggedIn` выпустит `AuthLoading` из общего обработчика, а затем `Authenticated` из конкретного. Общий обработчик ошибочен, потому что он заодно поглощает все будущие события, у которых нет своего обработчика.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-61106)

### 12. Как обрабатывать ошибки в Bloc: `try`/`catch`, `addError` и `onError`?

Ожидаемые сбои становятся состоянием, а неожиданные уходят в телеметрию. Первое делает `try`/`catch` внутри обработчика, а второе обеспечивают `addError` и `onError`.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-11007)

### 13. Репозиторий отдаёт `Stream` обновлений. Как завести его в Bloc?

Подписка должна жить внутри блока: либо ею владеет emitter внутри обработчика, либо сам блок, превращая данные в приватные события.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-61102)

### 14. Что такое `BlocObserver` и как использовать его для логирования и отчётов о падениях?

`BlocObserver` работает как один глобальный слушатель всех Bloc и Cubit в приложении. Его назначают один раз (`Bloc.observer = AppBlocObserver();` в `main()` до `runApp()`), и он видит всё, а сами блоки о нём не знают.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/what-is-blocobserver-and-how-do-you-use-it-for-logging-and-crash-reporting/)

### 15. Как тестировать Bloc или Cubit через `bloc_test` с замоканным репозиторием?

`bloc_test` даёт хелпер `blocTest`: он собирает блок, отправляет в него события и проверяет точную последовательность выпущенных состояний, без дерева виджетов.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/how-do-you-test-a-bloc-or-cubit-with-bloc-test-and-a-mocked-repository/)

### 16. Как сохранить состояние блока между перезапусками приложения через `hydrated_bloc`?

`hydrated_bloc` сохраняет состояние блока в локальное хранилище как JSON и восстанавливает при следующем запуске; так переживают перезапуск тема, язык или черновик.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/how-do-you-persist-bloc-state-across-app-restarts-with-hydrated-bloc/)

### 17. Как BLoC соотносится с Riverpod и Provider с `ChangeNotifier`, и что бы вы выбрали для чата?

BLoC самый явный и прослеживаемый, но требует больше всего классов, Riverpod гибок и с меньшим количеством церемоний, `ChangeNotifier` проще всего и слабее всего на масштабе. Для чата я бы выбрал BLoC (стримы, порядок сообщений, лог переходов); Riverpod будет таким же разумным выбором для команды, которая его знает.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/how-does-bloc-compare-with-riverpod-and-provider-with-changenotifier/)

### 18. Что такое трансформеры событий в BLoC и что делают `concurrent`, `sequential`, `droppable` и `restartable`?

Трансформер решает, как события выстраиваются в очередь к одному обработчику `on<Event>`. По умолчанию `concurrent()` запускает их параллельно; `sequential()` ставит в очередь, `droppable()` игнорирует новые, пока занят, `restartable()` отменяет текущий.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/what-are-event-transformers-in-bloc/)

### 19. Найдите баг: если быстро нажать «Добавить» на двух товарах подряд, в корзине иногда оказывается только один из них.

```dart
class CartCubit extends Cubit<CartState> {
  CartCubit(this._api) : super(const CartState());
  final CartApi _api;

  Future<void> add(Product product) async {
    final current = state;
    final saved = await _api.addToCart(product.id);
    emit(current.copyWith(items: [...current.items, saved]));
  }
}
```

`current` хранит снимок `state`, сделанный до `await`. Когда два вызова `add` пересекаются, оба строят список из одного и того же старого снимка, поэтому вызов, завершившийся последним, затирает другой, и один товар молча пропадает из корзины.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-61115)

### 20. Как организовать коммуникацию между Bloc-ами без жёсткой связи?

Не давайте одному блоку звать другой напрямую: так ни один из них нельзя протестировать отдельно. Координировать должен кто-то снаружи.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-11006)

### 21. Pull-to-refresh очищает список, потому что bloc выпускает `Loading`. Как смоделировать состояние иначе?

Держите данные и статус в одном объекте состояния, чтобы обновление меняло статус, не выбрасывая уже показанные элементы.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-61103)

### 22. После выхода и входа под другим аккаунтом экран профиля всё ещё показывает данные первого пользователя: что не так с блоками уровня приложения?

Блоки, объявленные выше `MaterialApp`, живут всё время работы приложения. Выход из аккаунта лишь сменил маршрут, а каждый блок сохранил состояние, подписки и кеши прошлого пользователя.

[Полный ответ →](https://irbisa.com/ru/topic/bloc/#q-61110)
