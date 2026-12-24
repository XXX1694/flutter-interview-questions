# Code Generation & build_runner interview questions

build_runner, part files, json_serializable, freezed, build.yaml, source_gen, build times. Middle · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/code-generation/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is `build_runner`, and why does Dart generate code at build time instead of using runtime reflection?

`build_runner` is the dev-time tool that runs code generators (builders) over your package and writes plain Dart files such as `user.g.dart`. Flutter relies on it because it has no `dart:mirrors`: reflection would defeat tree shaking and AOT compilation.

[Full answer →](https://irbisa.com/topic/code-generation/what-is-build-runner-and-why-does-dart-generate-code-at-build-time-instead/)

### 2. Why does a `json_serializable` model need `part 'user.g.dart';` and the forwarders to `_$UserFromJson`?

The generated functions are private (they start with `_`), so they must live in the same library as your class. A `part` file shares that library's scope and imports; a file pulled in with `import` would be a separate library and could not see them.

[Full answer →](https://irbisa.com/topic/code-generation/why-does-a-json-serializable-model-need-part-user-g-dart-and-the-forwarders/)

### 3. What is the difference between `build_runner build`, `watch` and `clean`, and what does `--delete-conflicting-outputs` do today?

`build` generates once and exits, `watch` keeps running and regenerates only what changed on each save, and `clean` deletes the build cache in `.dart_tool/build`. `--delete-conflicting-outputs` (`-d`) has been a no-op since build_runner 2.7: stale outputs are always overwritten now.

[Full answer →](https://irbisa.com/topic/code-generation/what-is-the-difference-between-build-runner-build-watch-and-clean/)

### 4. How do you control key names and enum values with `json_serializable`: `snake_case`, one renamed field, a skipped field, an unknown enum value?

With annotations: `fieldRename` on `@JsonSerializable` renames every key, `@JsonKey(name: ...)` overrides one field, `includeFromJson`/`includeToJson: false` leaves a field out, and `@JsonValue` plus `unknownEnumValue` map enum values safely.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66419)

### 5. Should generated `.g.dart` and `.freezed.dart` files be committed to git?

For an app, usually not: gitignore them and generate them after every clone and in CI. For a published package, yes: `dart pub publish` skips gitignored files, and the people using your package never run your builders.

[Full answer →](https://irbisa.com/topic/code-generation/should-generated-g-dart-and-freezed-dart-files-be-committed-to-git/)

### 6. What does `print(order.toJson())` show here, and why can that break code that does not go through `jsonEncode`?

```dart
@JsonSerializable()
class Order {
  const Order(this.id, this.address);
  final String id;
  final Address address; // Address is @JsonSerializable too

  Map<String, dynamic> toJson() => _$OrderToJson(this);
}

void main() {
  final order = Order('42', const Address('Almaty'));
  print(order.toJson());
  print(jsonEncode(order.toJson()));
}
```

It prints `{id: 42, address: Instance of 'Address'}`: by default the generated `toJson` puts the nested object itself into the map. `jsonEncode` still produces correct JSON only because it calls `toJson()` on any object it cannot encode.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66404)

### 7. What happens when each of these three payloads is passed to the generated `Profile.fromJson`?

```dart
@JsonSerializable()
class Profile {
  const Profile({required this.name, required this.age, this.bio});
  final String name;
  final int age;
  final String? bio;

  factory Profile.fromJson(Map<String, dynamic> json) =>
      _$ProfileFromJson(json);
}

Profile.fromJson({'name': 'Ann', 'age': 30.0}); // 1
Profile.fromJson({'name': null, 'age': 30}); // 2
Profile.fromJson({'name': 'Ann', 'age': '30'}); // 3
```

The first works, the other two throw a `TypeError`. The generated code only casts: `(json['age'] as num).toInt()` accepts `30.0`, but `json['name'] as String` rejects `null`, and the string `'30'` is not a `num`.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66406)

### 8. How do you serialize a type `json_serializable` cannot handle, such as an epoch-millis timestamp or a `Money` value object?

Write a `JsonConverter<T, Json>` with `fromJson` and `toJson`, and attach it to the field, to the class, or through `converters:` in `@JsonSerializable`. The generator then calls your converter instead of emitting a cast.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66405)

### 9. Find the bug: a user edits only their name on the profile screen, and their bio and avatar disappear on the server.

```dart
// PATCH /me: the server updates only the keys present in the body
@JsonSerializable(fieldRename: FieldRename.snake)
class ProfilePatch {
  const ProfilePatch({this.name, this.bio, this.avatarUrl});
  final String? name;
  final String? bio;
  final String? avatarUrl;

  Map<String, dynamic> toJson() => _$ProfilePatchToJson(this);
}

// Edit profile screen: the user changed only the name
Future<void> rename(Dio dio, String name) =>
    dio.patch<void>('/me', data: ProfilePatch(name: name).toJson());
```

The generated `toJson` writes every field, `null` included, so the body is `{"name":"Ann","bio":null,"avatar_url":null}`. In a PATCH an explicit `null` means "clear this field", so the server erases the bio and the avatar.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66420)

### 10. What does `freezed` generate for you, and when is a plain `sealed` class or `@JsonSerializable` enough?

`freezed` generates field-by-field `==`/`hashCode`, `toString`, a `copyWith` that can also set a field to `null`, and the classes behind factory constructors. A plain `sealed` class or `@JsonSerializable` is enough when you need neither value equality nor `copyWith`.

[Full answer →](https://irbisa.com/topic/code-generation/what-does-freezed-generate-for-you/)

### 11. This model compiled with freezed 2, but after upgrading to freezed 3 it fails with "Missing concrete implementations". What changed?

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'point.freezed.dart';

@freezed
class Point with _$Point {
  const factory Point({required double x, required double y}) = _Point;
}

// error: Missing concrete implementations of
// 'getter mixin _$Point on Object.x' and 'getter mixin _$Point on Object.y'.
```

Freezed 3 requires the annotated class to be `abstract` (a single data class) or `sealed` (a union). `Point` is a concrete class that mixes in `_$Point`, and in freezed 3 that mixin declares `x` and `y` as abstract getters, so the analyzer reports missing implementations.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66418)

### 12. Find the bug: the round-trip tests for these events pass, but in production every `screen_view` event fails to decode.

```dart
// Server events: {"type": "purchase", "sku": "A1", "cents": 990}
//                {"type": "screen_view", "route": "/home"}
@Freezed(unionKey: 'type')
sealed class Event with _$Event {
  const factory Event.purchase({required String sku, required int cents}) =
      Purchase;
  const factory Event.screenView({required String route}) = ScreenView;

  factory Event.fromJson(Map<String, dynamic> json) => _$EventFromJson(json);
}
```

Freezed uses the constructor name as the union value, so the generated `fromJson` matches `'screenView'`, never `'screen_view'`. Every such event throws `CheckedFromJsonException` with `Invalid union type "screen_view"!`, and a response that contains one fails to parse.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66421)

### 13. What is `build.yaml` used for, and how do you limit which files a builder processes?

`build.yaml` at the package root configures the builders for that package: which files each one reads (`generate_for`), its options, and whether it runs at all (`enabled`). Narrowing `generate_for` to the folders that hold annotated classes is the cheapest build-time win.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66409)

### 14. You add a string to an ARB file and run `build_runner`, but `AppLocalizations` gets no new getter. Why?

ARB files are not part of the build_runner pipeline. `AppLocalizations` is generated by `flutter gen-l10n`, a Flutter tool command configured by `l10n.yaml`, which also runs on `flutter run` and `flutter build` when `generate: true` is set in `pubspec.yaml`.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66415)

### 15. A full `build_runner` build takes several minutes. Where does the time go, and how do you bring it down?

Mostly into the analyzer resolving libraries for the builders: each annotated file is resolved together with everything it imports. You win time back by letting fewer files reach fewer builders, keeping the build cache warm, and staying on a current build_runner.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66410)

### 16. How would you write your own code generator with `source_gen`, and how does `build_runner` pick it up?

Subclass `GeneratorForAnnotation<T>` and return the code to emit from `generateForAnnotatedElement`, wrap it in a `SharedPartBuilder` inside a top-level factory function, and declare that factory in the generator package's `build.yaml`.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66412)

### 17. In a monorepo, why does `build_runner` generate nothing for a feature package, and how do you set up generation across packages?

A builder applies only to packages that depend on its package directly (`auto_apply: dependents`), and a plain run writes source outputs only for the package it runs in. Each feature package needs its own dev dependency on the generator, and generation runs per package or with `--workspace`.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66413)

### 18. What happened to Dart macros, and what does that mean for code generation in your project?

The Dart team cancelled macros in January 2025 before they shipped: running user code inside the compiler and analyzer on every keystroke cost too much in IDE speed and hot reload. Code generation stays on build_runner, and that effort went into making it faster.

[Full answer →](https://irbisa.com/topic/code-generation/#q-66414)
