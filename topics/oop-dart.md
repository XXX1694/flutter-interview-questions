# OOP in Dart interview questions

Classes, inheritance, interfaces, mixins, and abstract classes. Junior · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/oop-dart/)** · [All Flutter topics](../README.md#all-topics)

### 1. What are the four OOP principles, and how does each one look in Dart?

Encapsulation hides state behind a public API, inheritance reuses a parent's code, polymorphism lets one call run different implementations, and abstraction exposes what an object does, not how. In Dart they map to `_` privacy, `extends`, overriding and abstract classes.

[Full answer →](https://irbisa.com/topic/oop-dart/#q-60213)

### 2. How do constructors work in Dart (generative, named and initializer lists), and why must `final` fields be set before the body?

A generative constructor creates a new instance; a named one like `Point.origin()` is an extra, descriptively named way to build the same class. `final` fields must be set before the body (via `this.x`, a field initializer or the initializer list) because in the body they are already read-only.

[Full answer →](https://irbisa.com/topic/oop-dart/how-do-constructors-work-in-dart-generative-named-and-initializer-lists/)

### 3. What is a `factory` constructor, how does it differ from a generative one, and can it return `null` or a cached instance?

A `factory` constructor does not have to create a new object: its body decides what to return (a cached instance, a singleton or a subtype). A cached instance is fine, `null` is not: under null safety a factory of `User` must return a non-null `User`.

[Full answer →](https://irbisa.com/topic/oop-dart/what-is-a-factory-constructor-how-does-it-differ-from-a-generative-one/)

### 4. What does `super.key` in a widget constructor do, and when can you not use super parameters?

`super.key` is a super parameter: the constructor takes `key` and forwards it to the superclass constructor. `const Home({super.key})` means exactly `const Home({Key? key}) : super(key: key)`, only shorter, and the type comes from the parent.

[Full answer →](https://irbisa.com/topic/oop-dart/#q-60206)

### 5. Does Dart support method overloading, and how do you get the same effect?

No: a class cannot have two methods or constructors with the same name and different parameters. You get the same effect with optional and named parameters, named constructors, or simply different method names.

[Full answer →](https://irbisa.com/topic/oop-dart/#q-60214)

### 6. Dart has no `private` keyword. How does `_` privacy work, and what does a `._()` constructor mean?

A name starting with `_` is private to its library (usually the file), not to the class: code in the same file can still use it, other files cannot. A private named constructor such as `Cart._()` stops other libraries from creating or extending the class directly.

[Full answer →](https://irbisa.com/topic/oop-dart/dart-has-no-private-keyword/)

### 7. How do getters and setters work in Dart, and why can a public field become a getter without breaking callers?

Every field already has an implicit getter, plus a setter if it is not `final`; `get` and `set` let you write those accessors yourself. Because `cart.total` reads the same whether `total` is a field or a computed getter, you can swap one for the other without touching callers.

[Full answer →](https://irbisa.com/topic/oop-dart/#q-60205)

### 8. When should a member be `static`, and what can static members not do?

A `static` member belongs to the class itself, not to any object: there is one copy for the whole program. Make a member static when it does not depend on a particular instance (constants, a shared cache, a helper like `int.parse`).

[Full answer →](https://irbisa.com/topic/oop-dart/#q-60202)

### 9. What is the difference between `extends`, `implements` and `with`, and where does an abstract class fit in?

`extends` inherits a parent's implementation (one parent only), `implements` takes only its contract and makes you write every member, and `with` adds a mixin's members. An abstract class cannot be instantiated and is used either as a base to extend or as a contract to implement.

[Full answer →](https://irbisa.com/topic/oop-dart/what-is-the-difference-between-extends-implements-and-with/)

### 10. What is a mixin, when do you use one instead of inheritance, and what does the `on` clause do?

A mixin is a reusable set of members you add to a class with `with`, even across unrelated hierarchies. Use it for a capability several classes need that is not an is-a relationship; `on Base` restricts the mixin to subclasses of `Base`, so it may call `Base` members and `super`.

[Full answer →](https://irbisa.com/topic/oop-dart/what-is-a-mixin-when-do-you-use-one-instead-of-inheritance/)

### 11. What are extension methods, what do they give you over helper functions, and when do they not apply?

An extension adds methods, getters, setters or operators to a type you do not own (`String`, `DateTime`, `BuildContext`) without subclassing it. Compared to `StringUtils.capitalize(s)`, `s.capitalize()` shows up in autocomplete and chains naturally.

[Full answer →](https://irbisa.com/topic/oop-dart/what-are-extension-methods-what-do-they-give-you-over-helper-functions/)

### 12. How does operator overloading work in Dart, and which operators can you overload?

You declare an instance method with the `operator` keyword, `Money operator +(Money other)`, and from then on `a + b` calls it. Only a fixed set of operators can be overloaded, and compound forms like `+=` follow automatically.

[Full answer →](https://irbisa.com/topic/oop-dart/#q-40)

### 13. This `Set` was meant to drop the duplicate but prints `2`. What is missing, and what happens if you mutate an object already in the set?

```dart
class Point {
  Point(this.x, this.y);
  int x, y;

  @override
  bool operator ==(Object other) =>
      other is Point && other.x == x && other.y == y;
}

void main() {
  final points = {Point(1, 2), Point(1, 2)};
  print(points.length);
}
```

`hashCode` is missing: a `Set` or `Map` compares hash codes first and calls `==` only on a match, and two separate objects get different identity hashes. The contract is that `a == b` implies `a.hashCode == b.hashCode`.

[Full answer →](https://irbisa.com/topic/oop-dart/#q-60209)

### 14. What is a callable class (a class with a `call()` method), and when would you write one?

A class that defines a `call` method can be invoked like a function: `getUserName('42')` runs `getUserName.call('42')`. Write one when a function needs state or configuration (a use case holding its repository, a validator holding its limits) but should read as a single action.

[Full answer →](https://irbisa.com/topic/oop-dart/#q-60215)

### 15. Why are Flutter widgets and models immutable, and how do you enforce immutability in Dart (`final`, `@immutable`, `copyWith`)?

Flutter detects change by comparing the old object with the new one; mutate in place and they are the same object, so `ValueNotifier`, BLoC, `updateShouldNotify` and Riverpod's `select` see nothing. An immutable model plus `copyWith` gives a new object per change.

[Full answer →](https://irbisa.com/topic/oop-dart/why-are-flutter-widgets-and-models-immutable/)

### 16. What is a `const` constructor, and why does Flutter prefer `const` widgets?

A `const` constructor lets an object be created at compile time; identical `const` expressions are canonicalized into one shared instance, so `const Text('Hi')` is the same object on every build. When a rebuilt parent hands Flutter that same instance, the element skips rebuilding that subtree.

[Full answer →](https://irbisa.com/topic/oop-dart/what-is-a-const-constructor/)

### 17. What do the Dart 3 class modifiers `base`, `interface`, `final`, `sealed` and `mixin class` control?

They restrict what other libraries may do with a class: `base` allows only extending, `interface` only implementing, `final` neither, `sealed` fixes the set of subtypes so a `switch` can be exhaustive, and `mixin class` lets a class also be used after `with`.

[Full answer →](https://irbisa.com/topic/oop-dart/what-do-the-dart-3-class-modifiers-base-interface-final-sealed-and-mixin-class/)

### 18. Why does Flutter favour composition over inheritance, and how would you refactor a bloated `BaseScreen` base class?

Inheritance ties a subclass to the base's internals and call order, so one change in the base can break subclasses you never touched (the fragile base class problem). Flutter avoids it: widgets wrap widgets, and behaviour comes in as children, builders and controllers.

[Full answer →](https://irbisa.com/topic/oop-dart/#q-60210)

### 19. Find the bug: in an integration test, `ApiClient(baseUrl: server.url)` still sends requests to the production API.

```dart
class ApiClient {
  ApiClient._(this.baseUrl);
  final String baseUrl;

  static ApiClient? _instance;

  factory ApiClient({required String baseUrl}) =>
      _instance ??= ApiClient._(baseUrl);

  Uri endpoint(String path) => Uri.parse('$baseUrl$path');
}
```

The factory caches the first instance in a static field and silently ignores `baseUrl` on every later call, so whoever creates `ApiClient` first fixes the URL for the whole isolate: tests, flavors and a staging switch all get production.

[Full answer →](https://irbisa.com/topic/oop-dart/#q-60216)

### 20. What does this code print, and why does swapping `with Caching, Logging` to `with Logging, Caching` change the output?

```dart
class Base {
  String fetch() => 'base';
}

mixin Caching on Base {
  @override
  String fetch() => 'cache(${super.fetch()})';
}
mixin Logging on Base {
  @override
  String fetch() => 'log(${super.fetch()})';
}

class Repo extends Base with Caching, Logging {}

void main() => print(Repo().fetch());
```

It prints `log(cache(base))`. `with` applies mixins left to right, each one creating a new superclass, so the rightmost mixin sits closest to `Repo`: the call reaches `Logging.fetch` first, its `super.fetch()` goes to `Caching`, and that one's `super.fetch()` goes to `Base`.

[Full answer →](https://irbisa.com/topic/oop-dart/#q-60211)

### 21. Calling `Screen('home')` throws `LateInitializationError`. What is Dart's construction order, and how do you fix it?

```dart
class Base {
  Base() { onInit(); }
  void onInit() {}
}

class Screen extends Base {
  Screen(this.title) : upper = title.toUpperCase() {
    controller = 'controller for $title';
  }
  final String title, upper;
  late final String controller;

  @override
  void onInit() => print('$title $upper $controller');
}
```

When `Base`'s constructor body runs, `Screen` is only half built. Dart runs `Screen`'s field initializers and initializer list, then the whole superclass constructor (initializer list, then body), and only then `Screen`'s body, so `onInit()` sees `title` and `upper`, but not `controller`.

[Full answer →](https://irbisa.com/topic/oop-dart/#q-60212)

### 22. Find the bug: `cart.contains(item)` returns `true` or `false` for the same product depending on whether the cart holds the plain or the sale version.

```dart
class Product {
  Product(this.id);
  final String id;
  @override
  bool operator ==(Object other) => other is Product && other.id == id;
  @override
  int get hashCode => id.hashCode;
}
class SaleProduct extends Product {
  SaleProduct(super.id, this.discount);
  final int discount;
  @override
  bool operator ==(Object other) =>
      other is SaleProduct && other.id == id && other.discount == discount;
  @override
  int get hashCode => Object.hash(id, discount);
}
```

`Product.==` checks `other is Product`, which also accepts every `SaleProduct`, so a plain product equals its discounted version one way but not the other. `==` stops being symmetric, and `contains`, `indexOf`, `Set` and `Map` answer differently depending on argument order.

[Full answer →](https://irbisa.com/topic/oop-dart/#q-60217)
