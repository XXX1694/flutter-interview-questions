# SOLID & Design Principles interview questions

The SOLID principles in Dart and Flutter, DRY, KISS and YAGNI, coupling and cohesion, the Law of Demeter, dependency injection vs service locator, code smells and refactoring. Middle · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/flutter-solid-principles/)** · [All Flutter topics](../README.md#all-topics)

### 1. What do DRY, KISS and YAGNI mean, and when does removing duplication make code worse?

DRY: every piece of knowledge has one home. KISS: pick the simplest design that works. YAGNI: do not build for a need you do not have yet. Removing duplication hurts when two pieces of code only look alike but change for different reasons.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75401)

### 2. What are coupling and cohesion, and why do you want low coupling and high cohesion?

Coupling is how much one module depends on another's details; cohesion is how closely the things inside one module belong together. Low coupling lets you change one part on its own; high cohesion puts each change in one place.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75402)

### 3. What is a code smell, and which ones do you meet most often in Flutter code?

A code smell is a surface sign that the design may be wrong: the code works, but it will be hard to change. It is a reason to look closer, not a bug and not an automatic refactor.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75403)

### 4. What is refactoring, and how do you keep a refactor from changing behaviour?

Refactoring changes the structure of code without changing what it does. You keep it safe with tests that pin the current behaviour, small steps that each leave the app working, and refactor commits kept apart from feature changes.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75404)

### 5. Your checkout `State` is 1,000 lines: it validates the form, calls the API, formats prices and builds the UI. How do you apply Single Responsibility?

Split it by reason to change: the validation rules, the API call, the price format and the layout change at different times for different people. Give each its own home (a state holder, a repository, a formatter, small widgets) so the `State` only connects them to the screen.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/your-checkout-state-is-1-000-lines/)

### 6. What does the Open/Closed Principle look like in Flutter, for a reusable widget and for a service?

Open for extension, closed for modification: a new case arrives as new code plugged into an existing extension point, not as another edit to code that already works. In widgets that means slots and builders instead of flags; in services, an interface you add implementations to.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/what-does-the-open-closed-principle-look-like-in-flutter-for-a-reusable-widget/)

### 7. Which SOLID principle does `LimitedCart` break, and why does `buyAgain` return 5 for a five-item order when a `LimitedCart(3)` holds only 3?

```dart
class Cart {
  final _items = <String>[];
  int get count => _items.length;
  void add(String sku) => _items.add(sku);
}

class LimitedCart extends Cart {
  LimitedCart(this.max);
  final int max;
  @override
  void add(String sku) {
    if (count < max) super.add(sku); // full: quietly does nothing
  }
}

// "Buy again" re-adds a past order and reports how many items went in
int buyAgain(Cart cart, List<String> skus) {
  skus.forEach(cart.add);
  return skus.length;
}
```

Liskov Substitution. `LimitedCart` is accepted wherever a `Cart` is, but its `add` quietly does nothing once the cart is full, so `buyAgain`, written against `Cart`, counts items it never added: it returns 5 while `count` is 3.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75407)

### 8. Your widget tests pass against a fake repository, but the real one behaves differently in production. How do you keep the fake substitutable?

Treat the fake as one more implementation that must honour the same contract, and prove it: write the contract once as a shared test suite and run it against both the fake and the real repository.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75408)

### 9. Your model has `PremiumUser extends User`, and screens check `user is PremiumUser`. What breaks when a user upgrades mid-session, and how would you model it?

An object cannot change its class, so an upgrade means replacing the `User`, and every screen, cache and provider holding the old one keeps showing ads. The plan is changing state, not a kind of user: make it a field (`user.plan`) and ask about capabilities, not types.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75409)

### 10. How does the Interface Segregation Principle apply in Dart, where every class is already an implicit interface?

Clients should not depend on methods they do not call. In Dart, `implements SomeClass` takes that class's whole public surface, so a fake for one screen ends up with twenty methods; give each client a small role interface, and let one class implement several.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/how-does-the-interface-segregation-principle-apply-in-dart-where-every-class/)

### 11. What is the difference between Dependency Inversion, dependency injection and a service locator?

Dependency Inversion is a design rule: high-level code owns an abstraction and low-level code implements it, so the dependency points at the policy. Dependency injection and a service locator are two ways to hand over the implementation: pushed in from outside, or pulled by the class itself.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/what-is-the-difference-between-dependency-inversion-dependency-injection/)

### 12. Every Dart class is already an implicit interface. When is a separate `abstract interface class` with one `Impl` worth writing, and when is it ceremony?

Write the interface where it marks a boundary that has to stay clean or is likely to change: a vendor SDK, a backend, a platform split, or a domain that must not import the data layer. Inside a feature a concrete class is enough, because a test can already implement or mock it.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75412)

### 13. What do the Law of Demeter and tell-don't-ask say, and what is wrong with `context.read<Session>().user!.cart.items.add(item)`?

Talk only to your direct collaborators, and tell them what to do instead of pulling out their data and deciding for them. That chain reaches through three objects into a raw list, so the button depends on how the session is built and skips every rule the cart should enforce.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75413)

### 14. Find the bug: the settings screen throws `LateInitializationError`, but only when the app is opened from a push notification.

```dart
class Prefs {
  late SharedPreferences _prefs;
  Future<void> init() async => _prefs = await SharedPreferences.getInstance();
  bool get darkMode => _prefs.getBool('dark_mode') ?? false;
}

final prefs = Prefs(); // SettingsPage reads prefs.darkMode in build

class _HomePageState extends State<HomePage> {
  @override
  void initState() {
    super.initState();
    prefs.init();
  }

  @override
  Widget build(BuildContext context) => const FeedView();
}
```

`Prefs` works only after `init()`, and only `HomePage` calls it. A notification opens the settings screen directly, `HomePage` is never built, and the first read of the `late` field throws. Make a half-built `Prefs` impossible: load it in `main` and pass the ready object down.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75414)

### 15. Which code smells do you see in this `placeOrder` call, and which refactoring fixes each one?

```dart
Future<String> placeOrder(String userId, String productId, int quantity,
    String street, String city, String zip, double price, String currency,
    bool isGift, bool express) async {
  return 'order-1'; // creates the order and returns its id
}

Future<String> onBuyPressed(User user, Product product) =>
    placeOrder(user.id, product.id, 1, 'Abay Ave 10', 'Almaty', '050000',
        19.99, 'USD', true, false);
```

A long parameter list, a data clump, primitive obsession and flag arguments. Give ids their own types, group the address and the price into value objects, replace the two positional `bool`s with an enum and a named flag, and pass one `OrderRequest`.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75415)

### 16. A `utils.dart` file has grown to 2,000 lines and every feature imports it. What is wrong with it, and where should its functions go?

It has no cohesion: dates, prices, validators and dialog helpers share a file only because none of them had a home, and every feature now depends on all of them. Move each function next to the code that owns its knowledge, often as an extension or a method on its type.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75416)

### 17. Every repository extends a generic `BaseRepository<T>` with five CRUD methods. A year later half the overrides throw `UnimplementedError`. What went wrong?

The abstraction was built from what the first repositories looked like, not from what their callers need, and every entity that did not fit was forced into a CRUD contract it could not keep. Inline it back into concrete repositories, then extract only what they really share.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75417)

### 18. You are extracting a `payments` package used by three apps. How do you design its public API so the internals can change without a major release?

Expose the smallest surface that covers the apps' use cases and hide every decision likely to change: the vendor SDK, the HTTP client, the storage. One library file exports the public types, everything else lives in `lib/src`, and no third-party type appears in a public signature.

[Full answer →](https://irbisa.com/topic/flutter-solid-principles/#q-75418)
