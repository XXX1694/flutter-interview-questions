# State with BLoC interview questions

BLoC pattern, Cubit, Events, States, BlocBuilder, BlocConsumer. Middle · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/bloc/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is the BLoC pattern, and what is the difference between `Bloc` and `Cubit`?

BLoC moves business logic out of widgets: the UI sends input in, the bloc emits immutable states out, and widgets rebuild from the latest state. A `Cubit` takes input as method calls; a `Bloc` takes it as event objects handled by `on<Event>`.

[Full answer →](https://irbisa.com/topic/bloc/what-is-the-bloc-pattern/)

### 2. What do `BlocBuilder`, `BlocListener`, `BlocConsumer` and `BlocSelector` do, and what are `buildWhen` and `listenWhen` for?

All four subscribe to the same bloc: `BlocBuilder` and `BlocSelector` rebuild UI, `BlocListener` runs side effects without rebuilding, and `BlocConsumer` does both. `buildWhen` and `listenWhen` take `(previous, current)` and return whether this change should reach the builder or the listener.

[Full answer →](https://irbisa.com/topic/bloc/what-do-blocbuilder-bloclistener-blocconsumer-and-blocselector-do/)

### 3. Find the bug: typing in the search field rebuilds the open-todos list, though `state.todos` is the same list.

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

`BlocSelector` rebuilds when the selected value is not `==` to the previous one, and this selector returns a new `List` from `.toList()` every time. Dart lists compare by identity, so every state change, even a new search query, rebuilds the whole list.

[Full answer →](https://irbisa.com/topic/bloc/#q-61114)

### 4. What is the difference between `BlocProvider(create:)` and `BlocProvider.value`, and how do you pass an existing bloc to a pushed route?

`BlocProvider(create:)` builds a bloc and owns it: the bloc is closed when that provider leaves the tree. `BlocProvider.value` lends an instance someone else owns and never closes it, which is exactly what a pushed route or a dialog needs.

[Full answer →](https://irbisa.com/topic/bloc/#q-11003)

### 5. Why does BLoC need value equality (`Equatable`, `freezed`) for states, and what goes wrong without it?

`emit` drops a new state that is `==` to the current one (after the first emit), and `BlocSelector`, `buildWhen` and `bloc_test` compare with `==` too. Without value equality `==` means identity, so the same data in a new object always counts as a new state.

[Full answer →](https://irbisa.com/topic/bloc/why-does-bloc-need-value-equality-equatable-freezed-for-states/)

### 6. This Cubit adds an item, but after the first one the cart on screen stops updating. Why?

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

`emit` skips a state that is `==` to the current one. `state.items.add(item)` mutates the list the current state already holds and `emit(state)` passes that same instance, so every emit after the first is dropped and nothing rebuilds.

[Full answer →](https://irbisa.com/topic/bloc/#q-61101)

### 7. Your `SessionBloc` subscribes to the auth stream in its constructor, but nothing reacts until the user opens Settings: why?

`BlocProvider` is lazy by default: `create` does not run until something first reads the bloc, so a bloc that subscribes in its constructor does not exist until Settings reads it.

[Full answer →](https://irbisa.com/topic/bloc/#q-61104)

### 8. Your "Saved" snackbar shows up a second time when the user merely toggles a filter: what is wrong with that state?

The one-shot effect is stored as an ordinary field in the state, so every later state still carries it and `BlocListener` delivers it again.

[Full answer →](https://irbisa.com/topic/bloc/your-saved-snackbar-shows-up-a-second-time-when-the-user-merely-toggles/)

### 9. You call `bloc.add(SaveTapped())` and read `bloc.state` on the very next line to decide whether to pop: why is it always the previous state?

`add` only puts the event on the bloc's event stream. The handler runs a microtask later at the earliest, so on the next line nothing has emitted yet.

[Full answer →](https://irbisa.com/topic/bloc/#q-61109)

### 10. In a debug build this handler fails with "emit was called after an event handler completed normally". What did it do wrong?

```dart
on<ProfileRequested>((event, emit) {
  emit(const ProfileLoading());
  _repo.fetch(event.id).then((profile) {
    emit(ProfileLoaded(profile));
  });
});
```

The handler returned before its work finished. An `Emitter` is valid only until the future the handler returns completes, and the callback called `emit` after that moment.

[Full answer →](https://irbisa.com/topic/bloc/#q-61108)

### 11. What happens when `LoggedIn` is added to this bloc, and why is the catch-all handler a bug?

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

Both handlers run: `LoggedIn` emits `AuthLoading` from the catch-all and then `Authenticated` from the specific one. The catch-all is a bug because it also swallows every future event that has no handler of its own.

[Full answer →](https://irbisa.com/topic/bloc/#q-61106)

### 12. How do you handle errors in a Bloc: `try`/`catch`, `addError` and `onError`?

Expected failures become a state; unexpected ones become telemetry. `try`/`catch` inside the handler does the first, `addError` and `onError` do the second.

[Full answer →](https://irbisa.com/topic/bloc/#q-11007)

### 13. Your repository exposes a `Stream` of updates. How do you feed it into a Bloc?

The subscription belongs inside the bloc: either owned by the emitter inside a handler, or owned by the bloc and turned into private events.

[Full answer →](https://irbisa.com/topic/bloc/#q-61102)

### 14. What is `BlocObserver` and how do you use it for logging and crash reporting?

`BlocObserver` is one global listener for every Bloc and Cubit in the app. You assign it once (`Bloc.observer = AppBlocObserver();` in `main()` before `runApp()`), and it sees everything without any bloc knowing about it.

[Full answer →](https://irbisa.com/topic/bloc/what-is-blocobserver-and-how-do-you-use-it-for-logging-and-crash-reporting/)

### 15. How do you test a Bloc or Cubit with `bloc_test` and a mocked repository?

`bloc_test` gives you a `blocTest` helper that builds a bloc, fires events at it and asserts the exact sequence of states it emits, with no widget tree involved.

[Full answer →](https://irbisa.com/topic/bloc/how-do-you-test-a-bloc-or-cubit-with-bloc-test-and-a-mocked-repository/)

### 16. How do you persist bloc state across app restarts with `hydrated_bloc`?

`hydrated_bloc` saves a bloc's state to local storage as JSON and restores it on the next launch, so a theme, a language or a draft survives a restart.

[Full answer →](https://irbisa.com/topic/bloc/how-do-you-persist-bloc-state-across-app-restarts-with-hydrated-bloc/)

### 17. How does BLoC compare with Riverpod and Provider with `ChangeNotifier`, and which would you pick for a chat app?

BLoC is the most explicit and traceable but needs the most classes, Riverpod is flexible with less ceremony, `ChangeNotifier` is the simplest and weakest at scale. For a chat app I would pick BLoC (streams, message ordering, transition log); Riverpod is an equally sound choice for a team that knows it.

[Full answer →](https://irbisa.com/topic/bloc/how-does-bloc-compare-with-riverpod-and-provider-with-changenotifier/)

### 18. What are event transformers in BLoC, and what do `concurrent`, `sequential`, `droppable` and `restartable` do?

A transformer decides how events queue up for one `on<Event>` handler. The default `concurrent()` runs them in parallel; `sequential()` queues, `droppable()` ignores new ones while busy, `restartable()` cancels the running one.

[Full answer →](https://irbisa.com/topic/bloc/what-are-event-transformers-in-bloc/)

### 19. Find the bug: tapping "Add" on two products in quick succession sometimes leaves only one of them in the cart.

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

`current` is a snapshot of `state` taken before the `await`. When two `add` calls overlap, both build their list from the same old snapshot, so the call that finishes last overwrites the other and one item silently disappears from the cart.

[Full answer →](https://irbisa.com/topic/bloc/#q-61115)

### 20. How do you communicate between Blocs without coupling them?

Never let one bloc call another directly; that makes each untestable without the other. Something outside them should do the coordinating.

[Full answer →](https://irbisa.com/topic/bloc/#q-11006)

### 21. Pull-to-refresh blanks the list because the bloc emits `Loading`. How would you model the state instead?

Keep the data and the status in one state object, so a refresh can flip the status without throwing the items away.

[Full answer →](https://irbisa.com/topic/bloc/#q-61103)

### 22. After signing out and signing in as another account the profile screen still shows the first user's data: what is wrong with app-scoped blocs here?

Blocs provided above `MaterialApp` live for the whole app run. Signing out only changed the route, while every bloc kept the previous user's state, subscriptions and caches.

[Full answer →](https://irbisa.com/topic/bloc/#q-61110)
