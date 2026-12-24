# Dart 3 Patterns & Records interview questions

Records, destructuring, switch expressions, if-case guards, sealed types, exhaustiveness. Middle · 19 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/dart3-patterns/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is a record in Dart 3, and how do positional and named fields differ?

A record is an anonymous, immutable, fixed-size group of values, like `(200, 'ok')` or `(name: 'Ada', age: 36)`. Its type is its shape (the number of fields, their names and types), so `(int, String)` needs no declaration anywhere.

[Full answer →](https://irbisa.com/topic/dart3-patterns/what-is-a-record-in-dart-3/)

### 2. How do you destructure a record into variables, and where else can a destructuring pattern appear?

You write a pattern with the record's shape on the left: `final (code, body) = fetch();` for positional fields, `final (:name, :age) = user;` for named ones. The same patterns work in assignments, `for-in` loops, `switch` and `if-case`.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66202)

### 3. What is the difference between a `switch` statement and a `switch` expression in Dart 3?

A `switch` statement runs code for the matching case; a `switch` expression evaluates to a value, so you can assign it, return it or pass it as an argument. Both match patterns, and both are checked for exhaustiveness on enums and sealed types.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66205)

### 4. What does this code print, and why does the last lookup miss even though the key looks identical?

```dart
void main() {
  print((1, 'a') == (1, 'a'));
  print((x: 1, y: 2) == (y: 2, x: 1));
  print((1, 2) == (x: 1, y: 2));

  final cache = <(int, String), String>{(1, 'en'): 'Hello'};
  print(cache[(1, 'en')]);

  final byTags = <(List<String>, int), String>{(['a'], 1): 'x'};
  print(byTags[(['a'], 1)]);
}
```

It prints `true`, `true`, `false`, `Hello`, `null`. A record's `==` and `hashCode` are built from its fields, so records with equal fields are equal, but only as far as each field's own `==` goes, and a `List` compares by identity.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66203)

### 5. When would you return a record instead of a class or a `Map`, and when is a record the wrong choice?

Use a record for a small, short-lived group of values, typically two or three results of a private function: it is fully typed like a class and needs no declaration. It is the wrong choice once the data has a name in your domain, rules or behaviour.

[Full answer →](https://irbisa.com/topic/dart3-patterns/when-would-you-return-a-record-instead-of-a-class-or-a-map/)

### 6. What is pattern matching in Dart 3, and which older idioms does it replace?

A pattern describes the shape a value should have; matching checks the value against it and binds the parts you name to new variables in one step. It replaces chains of `is` checks and casts, null checks followed by `!`, `switch` limited to constants, and hand-written field extraction.

[Full answer →](https://irbisa.com/topic/dart3-patterns/what-is-pattern-matching-in-dart-3/)

### 7. What is a `sealed` class, how does it enable an exhaustive `switch`, and why is it better than an abstract class for modelling state?

A `sealed` class is an implicitly abstract class whose direct subtypes must all be declared in the same library, so the compiler knows the complete list. A `switch` over it that misses a subtype does not compile, which turns "forgot to handle the error state" from a runtime bug into a compile error.

[Full answer →](https://irbisa.com/topic/dart3-patterns/what-is-a-sealed-class-how-does-it-enable-an-exhaustive-switch/)

### 8. What does `if (value case pattern when condition)` do, and what does it replace?

It matches `value` against a pattern, binds the variables the pattern names, and then checks an extra boolean guard, all in one condition. It replaces "check for null or a type, then cast or add `!`", and the bound variable is a fresh local with an already-narrowed type.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66210)

### 9. What does an object pattern like `Cart(total: > 100)` check, and what code does it run?

It first tests `value is Cart`, then calls the `total` getter and matches the result against `> 100`. Every name before a colon is a getter call, so the pattern pays whatever that getter costs, and an exception thrown inside it propagates out of the `switch`.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66209)

### 10. How does a list pattern like `[first, ..., last]` match, and what does a named rest element `...final rest` cost?

It checks that the value is a `List`, checks its length (exactly the element count without a rest element, at least that count with one) and reads elements by index from both ends. A named rest (`...final rest`) copies the middle into a new list; a bare `...` copies nothing.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66207)

### 11. How does a map pattern match decoded JSON, and what happens with extra keys or a missing key?

A map pattern checks that the value is a `Map`, then looks up each key you listed and matches its value against a subpattern. Extra keys are ignored (it matches a subset), and a missing key or a value of the wrong type simply fails the match, without throwing.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66208)

### 12. What are relational and logical patterns, and when do you need a `when` guard instead?

Relational patterns compare the value with a constant using `==`, `!=`, `<`, `<=`, `>` or `>=`; logical patterns combine patterns with `&&` and `||`. Together they express ranges such as `>= 18 && < 65`. When the bound comes from a variable rather than a constant, use a `when` guard.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66212)

### 13. What does this program print, and why does the order of the `switch` arms matter?

```dart
String describe(Object o) => switch (o) {
      int n when n > 10 => 'big int',
      int() => 'int',
      num n => 'num $n',
      String(isEmpty: true) => 'empty string',
      String s => 'string $s',
      _ => 'other',
    };

void main() {
  for (final v in [42, 7, 2.5, '', 'hi', true]) {
    print(describe(v));
  }
}
```

It prints `big int`, `int`, `num 2.5`, `empty string`, `string hi`, `other`. Arms are tried top to bottom, and the first one whose pattern and guard both match wins; later arms are never checked.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66219)

### 14. Why does this `switch` fail to compile even though every subtype of `Result` appears in it?

```dart
sealed class Result {}

final class Ok extends Result {
  Ok(this.value);
  final int value;
}

final class Err extends Result {
  Err(this.message);
  final String message;
}

String show(Result r) => switch (r) {
      Ok(:final value) when value > 0 => 'positive $value',
      Err(:final message) => 'error: $message',
    };
```

The only `Ok` arm has a `when` guard, and guarded arms do not count towards exhaustiveness. The compiler sees `Ok` values with `value <= 0` matching nothing and reports: "The type 'Result' isn't exhaustively matched by the switch cases since it doesn't match the pattern 'Ok()'".

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66220)

### 15. Find the bug: the loading label never appears; users see "Something went wrong" while data is still loading.

```dart
sealed class LoadState {}
final class Loading extends LoadState {}
final class Loaded extends LoadState {
  Loaded(this.items);
  final List<String> items;
}
final class Failed extends LoadState {}

String label(LoadState state) => switch (state) {
      Loading => 'Loading…',
      Loaded(:final items) => '${items.length} items',
      _ => 'Something went wrong',
    };
```

`Loading =>` is not a type test: a bare type name in a pattern is a constant pattern that compares the state with the `Type` object `Loading` using `==`. No `LoadState` ever equals a `Type`, so loading falls through to `_` and shows the error text.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66222)

### 16. Find the bug: some products from the API are rejected as invalid, although their JSON looks correct.

```dart
class Product {
  Product(this.name, this.price);
  final String name;
  final double price;
}

// `json` comes straight from `jsonDecode(response.body)`
Product? parseProduct(Map<String, Object?> json) {
  if (json case {'name': String name, 'price': double price}) {
    return Product(name, price);
  }
  return null; // reported upstream as "invalid product"
}
```

The pattern requires `price` to be a `double`, but `jsonDecode` turns `12` into an `int` and only `12.5` into a `double`. Every product with a whole-number price fails the match, and `parseProduct` silently returns `null`.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66223)

### 17. Besides records and patterns, which Dart 3.x language features have you used, and what did each one replace?

Dart 3.0 also brought class modifiers such as `sealed` and `final`; later releases added extension types (3.3), digit separators (3.6), wildcard `_` variables (3.7), null-aware collection elements (3.8), dot shorthands (3.10) and primary constructors (3.13). Each removes a small, common piece of boilerplate.

[Full answer →](https://irbisa.com/topic/dart3-patterns/besides-records-and-patterns-which-dart-3-x-language-features-have-you-used/)

### 18. What happens when you add a subtype to a public `sealed` class, and how do you ship that change safely?

Every exhaustive `switch` over that type (in your code and in every package that depends on it) stops compiling until it handles the new case. That is the feature working, but it makes adding a subtype a breaking change: for a published package, a major version bump.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66214)

### 19. What do records and patterns cost at runtime: what allocates, and what code runs during matching?

Matching and destructuring are type tests and getter reads, which allocate nothing; creating a record allocates an object, like any constructor call. The real costs hide in two places: a named rest element copies part of a list, and patterns call your getters and operators.

[Full answer →](https://irbisa.com/topic/dart3-patterns/#q-66216)
