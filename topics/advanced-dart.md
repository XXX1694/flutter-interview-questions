# Advanced Dart interview questions

Generics, extensions, mixins, isolates, dart:core advanced. Middle · 15 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/advanced-dart/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is an isolate in Dart, and when should you move work into one?

An isolate is an independent Dart worker with its own memory and its own event loop, so it runs truly in parallel with the UI isolate. Move work into one when it is CPU-heavy and would take longer than a frame (about 16 ms) on the main isolate.

[Full answer →](https://irbisa.com/topic/advanced-dart/what-is-an-isolate-in-dart/)

### 2. What does the `late` modifier actually do, and when is it the wrong tool?

`late` lets a non-nullable variable be assigned after its declaration. The compiler stops checking that it is set, and reading it before the first assignment throws `LateInitializationError` at run time.

[Full answer →](https://irbisa.com/topic/advanced-dart/what-does-the-late-modifier-actually-do/)

### 3. A crash report says `Bad state: No element` and points at a `firstWhere` call. What happened and what do you write instead?

Nothing matched. `firstWhere` must return an element of type `E`, so when no element passes the test it throws a `StateError` ("No element") instead of inventing a value.

[Full answer →](https://irbisa.com/topic/advanced-dart/#q-60904)

### 4. How do generics and type bounds work in Dart, and why do reusable widgets and data classes need them?

A generic class or function takes a type parameter that the caller fills in: `Page<T>` becomes `Page<User>`. A bound such as `T extends Comparable<T>` limits which types are allowed and lets the body call that type's members.

[Full answer →](https://irbisa.com/topic/advanced-dart/how-do-generics-and-type-bounds-work-in-dart/)

### 5. Find the bug: `markSeen` throws at run time instead of remembering that the photo was seen.

```dart
class Photo { Photo(this.id); final int id; }
class Meta { bool seen = false; }

// Per-photo UI flags without touching Photo.
final _meta = Expando<Meta>('photoMeta');

void markSeen(Photo photo) {
  final meta = _meta[photo.id] ?? Meta();
  meta.seen = true;
  _meta[photo.id] = meta;
}

void main() {
  markSeen(Photo(7));
  print('marked');
}
```

`Expando` attaches data to an *object*, and the key must be a real object. `photo.id` is an `int`, and numbers, strings, booleans, records and `null` are rejected, so the very first read `_meta[photo.id]` throws `ArgumentError`.

[Full answer →](https://irbisa.com/topic/advanced-dart/#q-60918)

### 6. Extension methods: what does this program print, and what single rule explains all four lines?

```dart
class Animal {}
class Dog extends Animal {}
extension AnimalX on Animal { String speak() => 'animal'; }
extension DogX on Dog { String speak() => 'woof'; }

class Cat { String speak() => 'meow'; }
extension CatX on Cat { String speak() => 'purr'; }

void main() {
  final Animal a = Dog();
  print(a.speak());
  print(Dog().speak());
  print(Cat().speak());
  final dynamic d = Dog();
  print(d.speak());
}
```

It prints `animal`, `woof`, `meow`, then throws `NoSuchMethodError`. Extension members are chosen at compile time from the receiver's static type; the object's runtime type never takes part.

[Full answer →](https://irbisa.com/topic/advanced-dart/#q-1102)

### 7. Why does `list.map(...)` run nothing until you call `toList()`, and when does that laziness bite?

`map`, `where`, `expand`, `take` and `skip` return a lazy `Iterable`, not a list: your callback runs only when something actually iterates the result.

[Full answer →](https://irbisa.com/topic/advanced-dart/#q-60901)

### 8. What are `sync*` and `async*` generators, and when would you write one?

A generator produces a sequence one value at a time with `yield`. A `sync*` function returns an `Iterable` whose values are computed on demand; an `async*` function returns a `Stream` and may `await` between values.

[Full answer →](https://irbisa.com/topic/advanced-dart/what-are-sync-and-async-generators/)

### 9. What does this program with a `sync*` generator print?

```dart
Iterable<int> count() sync* {
  print('start');
  for (var i = 1; i <= 3; i++) {
    print('yield $i');
    yield i;
  }
  print('end');
}

void main() {
  final numbers = count();
  print('created');
  print(numbers.first);
  print(numbers.first);
}
```

It prints `created`, then `start`, `yield 1`, `1`, and then `start`, `yield 1`, `1` again. A `sync*` body does not run when the function is called; it runs only as something iterates the result, and each new iteration starts it from the top.

[Full answer →](https://irbisa.com/topic/advanced-dart/#q-60912)

### 10. What are `Uint8List` and the other typed-data lists, and when do you use them instead of `List<int>`?

`Uint8List`, `Int32List`, `Float64List` and the rest of `dart:typed_data` are fixed-length lists stored as one packed block of raw numbers. Use them for binary data (file contents, image bytes, network payloads, FFI buffers), where a `List<int>` would waste memory and force copies.

[Full answer →](https://irbisa.com/topic/advanced-dart/#q-60913)

### 11. Find the bug: `byId[selected.id]` prints `null` although `selected` comes from the very same list of rows.

```dart
class Row {
  Row(this.id, this.text);
  final int id;
  final String text;
}

var _nextId = 0;
Row _toRow(String line) => Row(_nextId++, line);

void main() {
  final rows = ['a', 'b', 'c'].map(_toRow);
  final selected = rows.first;
  final byId = {for (final r in rows) r.id: r};
  print(byId[selected.id]?.text);
}
```

`map` is lazy: `rows` is not a list but a recipe that calls `_toRow` again on every pass. `rows.first` builds `Row(0)`, then the `for` loop builds three more rows with ids 1, 2 and 3, so id 0 is not in `byId`.

[Full answer →](https://irbisa.com/topic/advanced-dart/#q-60919)

### 12. What happens between your Dart source and a release binary (kernel, `gen_snapshot`, tree shaking)?

The front end compiles Dart to kernel (`.dill`); in release `gen_snapshot` turns the whole program into machine code (`libapp.so` on Android, `App.framework` on iOS), after whole-program tree shaking removes everything unreachable.

[Full answer →](https://irbisa.com/topic/advanced-dart/#q-60915)

### 13. How does Dart's garbage collector work (young and old generation), and what does it mean for Flutter code?

Dart uses a generational collector. New objects go into a small young space that a scavenger cleans by copying out the survivors; objects that survive long enough are promoted to the old space, which a mostly concurrent mark-sweep collects and occasionally compacts.

[Full answer →](https://irbisa.com/topic/advanced-dart/how-does-darts-garbage-collector-work-young-and-old-generation/)

### 14. Does Dart have reflection? Why is `dart:mirrors` unavailable in Flutter, and what do you use instead?

Dart has reflection in `dart:mirrors`, but only on the standalone VM. Flutter disables it because reflection lets code reach any class or member by name, which defeats tree shaking: the compiler would have to keep the whole program, framework included, in every app.

[Full answer →](https://irbisa.com/topic/advanced-dart/#q-60917)

### 15. How do `WeakReference` and `Expando` let the GC reclaim cached objects, and why is a `Finalizer` not a destructor?

A normal `Map` holds strong references, so everything in it stays alive as long as the cache does. `WeakReference` and `Expando` point at an object without keeping it alive; `Finalizer` only tells you afterwards that something was collected, and may never run at all.

[Full answer →](https://irbisa.com/topic/advanced-dart/#q-60911)
