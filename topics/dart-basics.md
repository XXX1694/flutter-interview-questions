# Dart Basics interview questions

Variables, types, functions, null safety, and core Dart syntax. Junior · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/dart-basics/)** · [All Flutter topics](../README.md#all-topics)

### 1. What are the built-in types in Dart, and what does "everything is an object" mean?

Dart's core types are `int` and `double` (both subtypes of `num`), `String`, `bool`, and the collections `List`, `Set` and `Map`. Every value is an object, even `3` and `null`, so numbers have methods like `3.isOdd`.

[Full answer →](https://irbisa.com/topic/dart-basics/#q-2)

### 2. What is the difference between `var`, `dynamic` and `Object?` in Dart?

`var` asks the compiler to infer a static type from the initializer; `dynamic` switches static type checking off; `Object?` is a real type that accepts any value but lets you call almost nothing until you check what it is.

[Full answer →](https://irbisa.com/topic/dart-basics/what-is-the-difference-between-var-dynamic-and-object-in-dart/)

### 3. What is the difference between `final` and `const` in Dart?

Both mean the variable is assigned once. `final` gets its value at runtime, when that line executes; `const` must be a compile-time constant, and the object it creates is deeply immutable and canonicalized: one shared instance.

[Full answer →](https://irbisa.com/topic/dart-basics/what-is-the-difference-between-final-and-const-in-dart/)

### 4. What is sound null safety in Dart, and how do nullable and non-nullable types differ?

A type without `?` can never hold `null`, and the compiler enforces it; `String?` explicitly allows `null`. "Sound" means the guarantee also holds at runtime, so a non-nullable variable is never `null` and the compiler can rely on that.

[Full answer →](https://irbisa.com/topic/dart-basics/what-is-sound-null-safety-in-dart/)

### 5. What do the null-aware operators `?.`, `??`, `??=`, `?..`, `...?` and the `!` operator do?

They handle `null` without writing `if` statements: `?.` accesses a member only when the receiver is not null, `??` supplies a fallback, `??=` assigns only when the variable is null, and `!` asserts that a value is not null and throws if it is.

[Full answer →](https://irbisa.com/topic/dart-basics/what-do-the-null-aware-operators-and-the-operator-do/)

### 6. What do `is`, `is!` and `as` do in Dart, and why can `as` crash at runtime while `is` cannot?

`is` and `is!` test a value's runtime type and return a `bool`, and a successful check promotes the variable to that type. `as` is a cast: it tells the compiler to treat the value as that type and throws a `TypeError` at runtime if the guess is wrong.

[Full answer →](https://irbisa.com/topic/dart-basics/#q-60114)

### 7. What is the difference between positional, named and optional parameters in Dart, and what does `required` do?

By default a parameter is positional and required. Parameters in `[ ]` are optional positional; parameters in `{ }` are named, optional unless marked `required`, and passed by name in any order.

[Full answer →](https://irbisa.com/topic/dart-basics/what-is-the-difference-between-positional-named-and-optional-parameters-in-dart/)

### 8. What are arrow functions, anonymous functions and closures in Dart?

In Dart a function is a value: you can store it in a variable, pass it to another function and return it. An arrow function is a short body syntax, an anonymous function has no name, and a closure is a function that keeps using variables from the scope it was created in.

[Full answer →](https://irbisa.com/topic/dart-basics/what-are-arrow-functions-anonymous-functions-and-closures-in-dart/)

### 9. What is a `typedef` in Dart, and how do you declare a function type?

A function type describes a signature: `void Function(String)` means "takes a `String`, returns nothing". A `typedef` gives any type a name, most often a callback signature, so you write it once instead of repeating it everywhere.

[Full answer →](https://irbisa.com/topic/dart-basics/what-is-a-typedef-in-dart/)

### 10. What can a Dart `enum` hold since Dart 2.17 (fields, a `const` constructor, methods, `implements`), and how do you turn one into a `String` and back?

Since Dart 2.17 an enum is a class with a fixed set of constant instances: it can have `final` fields, a `const` constructor, methods and getters, and can implement interfaces. `value.name` gives the `String`, and `Plan.values.byName(s)` turns it back.

[Full answer →](https://irbisa.com/topic/dart-basics/what-can-a-dart-enum-hold-since-dart-2-17-fields-a-const-constructor-methods/)

### 11. What is the difference between `List`, `Set` and `Map`, and which collection methods should every Dart developer know?

Choose by how you read the data: `List` keeps order and allows duplicates, `Set` holds unique values with a fast `contains`, `Map` looks values up by a unique key. All three are generic, and `List` and `Set` share the `Iterable` methods.

[Full answer →](https://irbisa.com/topic/dart-basics/what-is-the-difference-between-list-set-and-map/)

### 12. How do the cascade `..`, the spread `...` and collection `if` / `for` work in Dart?

The cascade `..` performs several operations on the same object and evaluates to that object. The spread `...` inserts every element of one collection into a collection literal, and collection `if` / `for` add elements conditionally or in a loop right inside the literal.

[Full answer →](https://irbisa.com/topic/dart-basics/how-do-the-cascade-the-spread-and-collection-if-for-work-in-dart/)

### 13. What does this code print, and how does Dart pass objects to variables and functions?

```dart
void reassign(List<int> items) {
  items = [99];
}

void mutate(List<int> items) {
  items.add(4);
}

void main() {
  final a = [1, 2, 3];
  final b = a;
  b.add(0);
  reassign(a);
  mutate(b);
  print(a);
}
```

It prints `[1, 2, 3, 0, 4]`. Variables hold references, and Dart passes a copy of the reference: `b` and both parameters point at the same list, so `add` changes it, while `items = [99]` only rebinds the local parameter.

[Full answer →](https://irbisa.com/topic/dart-basics/#q-60104)

### 14. If each of lines A–E ran on its own, which would throw at runtime, and what kind of list is each variable?

```dart
void main() {
  final a = [1, 2];
  a.add(3);                    // line A

  const b = [1, 2];
  b.add(3);                    // line B

  final c = List.unmodifiable(a);
  c[0] = 9;                    // line C

  final d = List.filled(2, 0);
  d[0] = 9;                    // line D
  d.add(1);                    // line E
}
```

Lines B, C and E throw an `UnsupportedError`; A and D work. `final` only freezes the variable, `const` and `List.unmodifiable` freeze the contents, and `List.filled` makes a fixed-length list whose elements can change but whose length cannot.

[Full answer →](https://irbisa.com/topic/dart-basics/#q-60105)

### 15. Find the bug: placing one `X` on this board puts an `X` in every row.

```dart
class Board {
  Board(this.size) : cells = List.filled(size, List.filled(size, '.'));

  final int size;
  final List<List<String>> cells;

  void place(int row, int col, String mark) => cells[row][col] = mark;

  String render() => cells.map((row) => row.join()).join('\n');
}

void main() {
  final board = Board(3)..place(0, 1, 'X');
  print(board.render());
}
```

`List.filled` evaluates its fill value once, so every row is the same inner list object. Writing to `cells[0][1]` changes that one list, and the `X` shows up in every row.

[Full answer →](https://irbisa.com/topic/dart-basics/#q-60115)

### 16. How does error handling work in Dart, and what is the difference between an `Exception` and an `Error`?

You wrap risky code in `try`, handle specific types with `on Type`, get the object and stack trace with `catch (e, st)`, and clean up in `finally`. An `Exception` is an expected failure you should handle; an `Error` signals a bug you should fix, not catch.

[Full answer →](https://irbisa.com/topic/dart-basics/how-does-error-handling-work-in-dart/)

### 17. What is `assert` for in Dart, and why must production validation use `throw` and debug-only branches use `kDebugMode`?

`assert(condition, message)` checks your own assumptions during development. It runs only in debug builds and is stripped from profile and release, so a bad value that an assert catches on your machine passes silently in the store build.

[Full answer →](https://irbisa.com/topic/dart-basics/what-is-assert-for-in-dart/)

### 18. What does this code print, and why do the `for` loop and the `while` loop behave differently?

```dart
void main() {
  final callbacks = <void Function()>[];

  for (var i = 0; i < 3; i++) {
    callbacks.add(() => print(i));
  }

  var j = 0;
  while (j < 3) {
    callbacks.add(() => print(j));
    j++;
  }

  for (final cb in callbacks) cb();
}
```

It prints `0 1 2 3 3 3`, one number per line. A `for` loop in Dart creates a fresh `i` for every iteration, so each closure keeps its own value; the `while` loop uses one `j` declared outside, so all three closures share it and see its final value, `3`.

[Full answer →](https://irbisa.com/topic/dart-basics/#q-60113)

### 19. Find the bug: this controller sometimes crashes with "Null check operator used on a null value" in `refreshAvatar`.

```dart
class ProfileController {
  ProfileController(this.api);
  final AvatarApi api;
  User? user; // cleared on logout

  Future<void> refreshAvatar() async {
    if (user == null) return;
    final url = await api.fetchAvatarUrl(user!.id);
    user!.avatarUrl = url;
  }

  void logout() => user = null;
}
```

`user` is a field, and the `await` lets other code run: if `logout()` sets it to `null` while the request is in flight, `user!` on the last line throws. The null check before the `await` proves nothing about the field after it.

[Full answer →](https://irbisa.com/topic/dart-basics/#q-60116)

### 20. What is the difference between `==` and `identical()` in Dart, and how does `const` canonicalization affect it?

`identical(a, b)` checks whether two references point to the same object in memory; `==` checks equality as the class defines it. By default `==` is identity, until a class overrides it, as `String`, `int` and value classes do.

[Full answer →](https://irbisa.com/topic/dart-basics/what-is-the-difference-between-and-identical-in-dart/)

### 21. Why is `0.1 + 0.2 == 0.3` false in Dart, and how should you store and calculate money?

`double` is a 64-bit binary floating-point number, and values like 0.1 have no exact binary form, so small rounding errors appear and add up. Store money as an `int` count of the smallest unit (cents, tiyn) or use a decimal type, and format it only for display.

[Full answer →](https://irbisa.com/topic/dart-basics/#q-60108)

### 22. How do UTC and local `DateTime` values differ in Dart, and how do you store and compare dates so users abroad see the right time?

A `DateTime` holds an instant (microseconds since 1970 UTC) plus an `isUtc` flag; it stores no time zone. Store and send UTC with an explicit `Z`, call `toLocal()` only for display, and compare instants with `isAtSameMomentAs`.

[Full answer →](https://irbisa.com/topic/dart-basics/how-do-utc-and-local-datetime-values-differ-in-dart/)
