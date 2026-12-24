# Design Patterns interview questions

Singleton, Factory, Observer, Builder, Strategy, Command in Flutter. Senior · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/design-patterns/)** · [All Flutter topics](../README.md#all-topics)

### 1. This `Session` is meant to be a singleton, yet the token saved at login is `null` on the next screen. Why?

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

`instance` is a getter with an arrow body, so every read runs `Session._()` and returns a new object: the token went into an object nobody kept. Store the instance once: `static final Session instance = Session._();`.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61612)

### 2. Which GoF design patterns do you see in Flutter itself and in a typical Flutter app?

Flutter is built from them: the widget tree is Composite, `ChangeNotifier` and `Stream` are Observer, `ScrollPhysics` is Strategy, and `Actions`/`Intent` is Command. App code adds Repository, Adapter, Decorator and Factory around data and SDKs.

[Full answer →](https://irbisa.com/topic/design-patterns/which-gof-design-patterns-do-you-see-in-flutter-itself-and-in-a-typical-flutter/)

### 3. How do you implement a Singleton in Dart, and what are its drawbacks?

A private named constructor plus a `static final` field holding the instance; Dart creates it lazily on first access, and a `factory` constructor can return it if callers should write `Analytics()`. The drawbacks come from the global access point, not from having one instance.

[Full answer →](https://irbisa.com/topic/design-patterns/how-do-you-implement-a-singleton-in-dart/)

### 4. Why use the Repository pattern, and how does it let you switch between a local database and a remote API?

A repository hides where data comes from behind an interface: the app asks for a `User` and never learns whether it came from the network, a database or a cache. Switching or combining sources then changes one class, not every screen.

[Full answer →](https://irbisa.com/topic/design-patterns/why-use-the-repository-pattern/)

### 5. Find the bug: switching on the cart's "On sale only" filter also lowers the checkout total.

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

The `items` getter returns the repository's own list, not a copy, so `removeWhere` on the screen deletes items from the cart itself: the filter lowers `totalCents`, and the hidden items are gone for good.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61614)

### 6. How do you do dependency injection in Flutter (`get_it`, `injectable`, Riverpod or plain constructor injection), and what are the trade-offs?

Dependency injection means a class receives its dependencies from outside instead of creating them, so a test can hand it a fake. The real choice is how you build the graph: constructor injection, a service locator (`get_it`) or Riverpod providers.

[Full answer →](https://irbisa.com/topic/design-patterns/how-do-you-do-dependency-injection-in-flutter-get-it-injectable-riverpod/)

### 7. Find the bug: the login screen works the first time, but on the next visit tapping Sign in throws a `StateError`.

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

`LoginBloc` is a lazy singleton, yet `BlocProvider(create:)` owns what it creates and closes it when the page is popped. The next visit gets the same closed bloc, so `add` throws `Bad state: Cannot add new events after calling close`.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61615)

### 8. What is the Facade pattern, and how does it differ from a Repository?

A facade is one entry point shaped like a task, sitting over several subsystems: it holds no data and adds no rules, it only knows how the pieces fit. A repository hides where one kind of data comes from; a facade hides how several things are combined for one user action.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61601)

### 9. How do you apply the Adapter pattern to wrap an inconsistent third-party API?

An adapter wraps a class that speaks one interface and re-exposes it through the interface your app wants. You reach for it when a third-party SDK's shape does not match your code and you control neither side.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-1601)

### 10. How do you implement the Decorator pattern in Dart, and when do mixins or extensions cover the same need?

A decorator wraps an object to add behaviour without changing its class: the wrapper implements the same interface, forwards every call to the inner object, and puts extra logic around it.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-1602)

### 11. Two widgets call `byId('42')` at the same moment through this caching decorator. How many network requests go out, and how do you fix it?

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

Two. Both calls check the cache before either response has arrived, so both miss; the map fills only after the first `await` completes. Cache the `Future` instead of the value, so the second caller joins the request already in flight.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61613)

### 12. Functions are first-class in Dart, so when do you still write a Strategy interface instead of passing a callback?

A callback already is a Strategy when the behaviour is one operation with no state and no identity. Write an interface once the behaviour has several operations, carries state or needs a name.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61602)

### 13. How do you implement the Command pattern with undo/redo support?

A command turns an operation into an object with an `execute()` method and, when you need history, an `undo()`. Storing those objects instead of just calling functions is what makes undo possible.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-1603)

### 14. Named arguments, cascades and copyWith already cover most of the GoF Builder, so when is a real builder class still worth writing in Dart?

Almost never for plain construction. Named arguments with defaults and `copyWith` already give you the readable, order-free, partly specified construction that Builder was invented for.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61605)

### 15. What is the Template Method pattern, and how does Flutter's `State` lifecycle use it?

A base class fixes the order of an algorithm and leaves named steps for subclasses to fill in. `State` works exactly this way: the framework decides when `initState`, `build` and `dispose` run, and you only override the hooks.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61606)

### 16. How does the Observer pattern relate to `ChangeNotifier`, `Stream` and BLoC?

`ChangeNotifier`, `ValueNotifier` and `Stream` are ready-made Observers: a subject keeps a list of listeners and calls them on change. BLoC is Observer with rules on top: named events in, immutable states out, and one class mapping one into the other.

[Full answer →](https://irbisa.com/topic/design-patterns/how-does-the-observer-pattern-relate-to-changenotifier-stream-and-bloc/)

### 17. Memory grows each time users open and close a screen, and every retaining path ends at an app-wide `ChangeNotifier`. What went wrong?

Each screen subscribed with `addListener` and never called `removeListener` in `dispose`, so the long-lived `ChangeNotifier` keeps every old `State` alive through its listener list; a closure that captured `this` drags in the whole subtree.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61607)

### 18. How does the State pattern compare with Dart 3 sealed classes?

Both model an object that behaves differently in each of several modes. The State pattern puts the behaviour inside the state objects; Dart 3 sealed classes make states plain data and let the compiler force you to handle every one.

[Full answer →](https://irbisa.com/topic/design-patterns/how-does-the-state-pattern-compare-with-dart-3-sealed-classes/)

### 19. Your feed API tags each item with a `type` and new kinds ship every sprint. How do you parse it, and what does an old app do with an unknown type?

Dispatch on the `type` field in exactly one factory, and make the unknown branch a real model instead of a throw: an app that crashes on a type it has never seen can only be fixed by shipping a release.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61608)

### 20. How would you build a composable middleware chain in Dart, and when is that better than a list of if-statements?

This is Chain of Responsibility: model each stage as a function that takes the request and the next stage, fold the list into one pipeline, and prefer it to ifs when order, per-environment sets or testing each stage matter.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61603)

### 21. How do you ship one API with different implementations for mobile and web when `dart:io` throws in the browser and `package:web` does not compile on mobile?

Put the implementations behind one abstract interface and choose between them with a conditional export. A `kIsWeb` check is only a runtime branch: it cannot remove an import, and a web-only import breaks the mobile compile.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61610)

### 22. You render a document AST to widgets and also need plain text out of the same tree for search: Visitor, or a sealed class with two switches?

In Dart 3 the sealed switch is the default answer: it gives the same compiler-checked completeness as a Visitor, without `accept`/`visit` boilerplate or double dispatch. Visitor stays for open hierarchies you cannot seal.

[Full answer →](https://irbisa.com/topic/design-patterns/#q-61611)
