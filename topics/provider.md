# State with Provider interview questions

Provider package, ChangeNotifier, Consumer, context.watch/read/select. Middle · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/provider/)** · [All Flutter topics](../README.md#all-topics)

### 1. What are `ChangeNotifier` and `ChangeNotifierProvider`? Build a counter with them.

`ChangeNotifier` is a class that holds state and calls `notifyListeners()` after each change; `ChangeNotifierProvider` creates it, puts it into the widget tree and disposes it when it leaves.

[Full answer →](https://irbisa.com/topic/provider/what-are-changenotifier-and-changenotifierprovider/)

### 2. Tapping +1 never changes the number on screen, and in debug the tap throws. What is wrong with this widget?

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

The two calls are swapped: `read` in `build` takes the value once without subscribing, and `watch` in `onPressed` is a listen call outside the build phase, so it asserts before `increment()` ever runs.

[Full answer →](https://irbisa.com/topic/provider/#q-61013)

### 3. What is `MultiProvider`, and what does the `lazy` flag on a provider control?

`MultiProvider` is a flat way to write nested providers (the same tree, just readable). `lazy` controls when `create` runs: on the first read (the default) or as soon as the provider is mounted.

[Full answer →](https://irbisa.com/topic/provider/what-is-multiprovider-and-what-does-the-lazy-flag-on-a-provider-control/)

### 4. The switch below never moves when tapped, although `darkMode` does change. Why?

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

`Provider<T>` only holds a value and never listens to it. It rebuilds dependents only when the instance itself is replaced, and changing a field inside the same instance is invisible to it.

[Full answer →](https://irbisa.com/topic/provider/#q-61004)

### 5. What is the difference between `context.watch`, `context.read`, `context.select` and `Consumer`?

`watch` returns the value and rebuilds the whole widget on every notification, `read` returns it once with no subscription, `select` rebuilds only when one derived value changes, and `Consumer` rebuilds only its builder. Rule: `read` in callbacks, the other three in `build`.

[Full answer →](https://irbisa.com/topic/provider/what-is-the-difference-between-context-watch-context-read-context-select/)

### 6. What is the difference between `Provider`, `ChangeNotifierProvider`, `FutureProvider` and `StreamProvider`?

They differ in what makes dependents rebuild: `Provider` exposes a value and never listens, `ChangeNotifierProvider` rebuilds on `notifyListeners()`, and `FutureProvider` and `StreamProvider` expose the latest result of a `Future` or a `Stream`.

[Full answer →](https://irbisa.com/topic/provider/what-is-the-difference-between-provider-changenotifierprovider-futureprovider/)

### 7. What is the difference between `ChangeNotifierProvider(create: ...)` and `ChangeNotifierProvider.value`, and who disposes the object?

`create` builds the object and makes the provider its owner: built once, disposed when the provider leaves the tree. `.value` exposes an object that already exists and never disposes it; whoever created it does.

[Full answer →](https://irbisa.com/topic/provider/#q-61005)

### 8. What do `Selector` and `context.select` do, and how do they cut rebuilds compared with `Consumer`?

Both subscribe to one value derived from the provider and rebuild only when that value changes, while `Consumer` and `watch` rebuild on every `notifyListeners()`, whatever changed.

[Full answer →](https://irbisa.com/topic/provider/what-do-selector-and-context-select-do/)

### 9. Find the bug: after `add()`, the cart list never shows the new item, although the notifier does change.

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

`add()` mutates the same `List` in place, and `select` compares the list it returned last time with the one it returns now. Both are the same object, so they are always equal and `CartList` never rebuilds.

[Full answer →](https://irbisa.com/topic/provider/#q-61014)

### 10. What is `ProxyProvider`, and what goes wrong if `ChangeNotifierProxyProvider.update` returns a new notifier every time?

`ProxyProvider` builds a value from other providers and calls `update` again whenever one of them changes. For a notifier, `update` must reconfigure the `previous` instance: a new one replaces the old, which is disposed together with its state.

[Full answer →](https://irbisa.com/topic/provider/#q-49)

### 11. What causes "A ChangeNotifier was used after being disposed", and how do you prevent it?

Something called `notifyListeners()` on a notifier whose `dispose()` already ran: almost always an async callback that finished after the screen was gone.

[Full answer →](https://irbisa.com/topic/provider/#q-61003)

### 12. This page crashes with "setState() or markNeedsBuild() called during build". Why, and where should `load()` be called instead?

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

`load()` calls `notifyListeners()` synchronously, before its first `await`. That marks the provider above the page dirty while the page is still being built, and Flutter forbids dirtying an ancestor during build.

[Full answer →](https://irbisa.com/topic/provider/#q-61006)

### 13. A dialog opened with `showDialog` throws `ProviderNotFoundException`. Why, and how do you fix it?

A dialog is a new route built by the `Navigator`'s overlay, not by the widget that called `showDialog`, so its context does not descend from a provider you placed inside the page.

[Full answer →](https://irbisa.com/topic/provider/#q-61002)

### 14. Where do you show a snackbar or navigate when a notifier's state changes, given Provider has no `BlocListener`?

Outside `build`: subscribe with `addListener` in `initState` and react to transitions, or model the event as data the widget consumes once. `build` must stay a pure function of state.

[Full answer →](https://irbisa.com/topic/provider/#q-61008)

### 15. Find the bug: this page throws every time the user leaves it.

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

`dispose()` looks the notifier up through `context`, but by then the element is deactivated and may no longer search its ancestors. The lookup throws, so `removeListener` never runs and the notifier keeps calling `_onChanged` for a dead page.

[Full answer →](https://irbisa.com/topic/provider/#q-61015)

### 16. How do you test a screen that depends on Provider?

At two levels: the notifier on its own as plain Dart with mocked dependencies, and the screen in a widget test with the notifier injected through `ChangeNotifierProvider.value`.

[Full answer →](https://irbisa.com/topic/provider/how-do-you-test-a-screen-that-depends-on-provider/)

### 17. How does Riverpod differ from Provider, which Provider problems does it fix, and when would you still pick Provider?

Riverpod is the redesign by the same author: providers are global typed objects, not looked up through the widget tree by type, so there is no `ProviderNotFoundException` and no `BuildContext` requirement. For new code pick Riverpod; on a working Provider app, stay.

[Full answer →](https://irbisa.com/topic/provider/how-does-riverpod-differ-from-provider-which-provider-problems-does-it-fix/)

### 18. Walk me through what actually happens when a widget calls `context.watch<T>()`.

`watch<T>()` registers your element as a dependent of the provider's inherited element, which itself listens to the value. When the value notifies, the provider element rebuilds in the next frame and marks each dependent dirty.

[Full answer →](https://irbisa.com/topic/provider/#q-61001)

### 19. After one user signs out and another signs in, the app still shows the first user's data. How do you reset providers that live above `MaterialApp`?

Destroy the subtree that owns them instead of resetting each notifier by hand: put user-scoped providers under a widget keyed by the user id, so a new id unmounts the old ones, disposes them and runs `create` again.

[Full answer →](https://irbisa.com/topic/provider/#q-61009)

### 20. A method mutates ten fields and calls `notifyListeners()` after each one. How many widget rebuilds does that cause, and what does it really cost?

Usually one rebuild per dependent: a notification only marks things dirty, and a dirty element is rebuilt once in the next frame. The real cost is ten synchronous passes over every listener, and not all listeners are widgets.

[Full answer →](https://irbisa.com/topic/provider/#q-61010)

### 21. A notifier above `MaterialApp` ticks once a second, several screens watch it, and the app gets janky the deeper users navigate. Why does stack depth matter?

Pushing a route does not unmount the screens under it. With `maintainState: true`, the default, they stay mounted and subscribed, so every tick rebuilds each watching screen in the stack, not just the visible one.

[Full answer →](https://irbisa.com/topic/provider/#q-61011)
