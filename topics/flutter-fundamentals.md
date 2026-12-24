# Flutter Fundamentals interview questions

Widget tree, StatelessWidget, StatefulWidget, BuildContext. Junior · 26 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/flutter-fundamentals/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is Flutter, how does it differ from React Native and other cross-platform frameworks, and what are its limitations?

Flutter is Google's UI toolkit for building mobile, web and desktop apps from one Dart codebase. Unlike React Native it does not wrap native controls; it draws every pixel itself with its own rendering engine.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-is-flutter-how-does-it-differ-from-react-native-and-other-cross-platform/)

### 2. Why does Flutter use Dart rather than JavaScript or Kotlin?

Dart runs both JIT (in debug, which gives sub-second hot reload) and AOT (in release, which gives fast startup and predictable speed with no interpreter). Google also owns the language, so it evolves together with the framework.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/why-does-flutter-use-dart-rather-than-javascript-or-kotlin/)

### 3. What are the layers of Flutter's architecture (framework, engine, embedder) and what does each one do?

The framework (Dart) holds widgets, layout, gestures and animation; the engine (C++) runs the Dart runtime and renders frames with Impeller; the embedder is the per-platform host that gives the engine a surface, threads, input and lifecycle events.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-are-the-layers-of-flutters-architecture-framework-engine-embedder/)

### 4. What is the difference between imperative and declarative UI, and why is Flutter called declarative?

In imperative UI you change existing views step by step (`label.setText(...)`); in declarative UI you describe what the screen should look like for the current state and the framework works out the changes. In Flutter, `build()` returns that description: UI = f(state).

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/#q-60319)

### 5. What does "everything is a widget" mean, and why are padding and opacity separate widgets instead of properties?

Every piece of UI (a button, but also padding, alignment, a theme or a gesture handler) is a widget: an immutable description of part of the screen, and the app is a tree of them. Flutter favours composition: each widget does one job, and you get the layout by nesting them.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-does-everything-is-a-widget-mean/)

### 6. What is the difference between StatelessWidget and StatefulWidget, and why not make every widget stateful?

`StatelessWidget` has no data of its own and redraws only when the parent gives it new values. `StatefulWidget` holds data that changes and redraws itself when you call `setState`.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-is-the-difference-between-statelesswidget-and-statefulwidget/)

### 7. What is `BuildContext`, what does it represent in the tree, and why do you need it?

`BuildContext` is a widget's position in the tree; in fact it is that widget's `Element`. Every `.of(context)` call uses it to search **upwards** for something an ancestor provides: a theme, a `Navigator`, a `Scaffold`, a provider.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-is-buildcontext-what-does-it-represent-in-the-tree/)

### 8. In what order do a State object's lifecycle methods run, from creation to disposal?

`createState` → `initState` → `didChangeDependencies` → `build`, then `deactivate` → `dispose`. In between, `build` reruns after every `setState`, and `didUpdateWidget` fires when the parent passes new props.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/in-what-order-do-a-state-objects-lifecycle-methods-run-from-creation/)

### 9. What are keys in Flutter, and when do you need a `ValueKey`, `ObjectKey`, `UniqueKey` or `GlobalKey`?

A key is a widget's identity. On a rebuild Flutter matches a new widget to an existing element by type, position and key, so with a key the element and its `State` follow the widget when its siblings move.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-are-keys-in-flutter/)

### 10. What is the difference between `main()` and `runApp()`, and when do you need `WidgetsFlutterBinding.ensureInitialized()`?

`main()` is the Dart entry point the engine calls first; `runApp()` takes your root widget, attaches it to the screen and starts producing frames. Code before `runApp` runs while no Flutter UI exists yet.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-is-the-difference-between-main-and-runapp/)

### 11. What do MaterialApp and Scaffold actually provide, and what breaks without them?

`MaterialApp` sits once at the root and supplies what the whole app needs; `Scaffold` lays out one screen. Without `MaterialApp` you get errors like "Navigator operation requested with a context that does not include a Navigator" or "No MaterialLocalizations found".

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-do-materialapp-and-scaffold-actually-provide/)

### 12. What is the difference between hot reload, hot restart, and full restart?

Hot reload injects the changed code and keeps your app's state; hot restart reloads the code and re-runs `main()` with all state lost; a full restart stops the app and rebuilds and reinstalls it.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-is-the-difference-between-hot-reload-hot-restart-and-full-restart/)

### 13. What is `pubspec.yaml` for, and what does `^` mean in a dependency version?

`pubspec.yaml` is the project manifest: name, version, SDK constraint, dependencies, dev dependencies, and the assets and fonts to bundle. `flutter pub get` resolves it and records the exact chosen versions in `pubspec.lock`.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-is-pubspec-yaml-for/)

### 14. The app runs on mobile but crashes on the web at `Platform.isIOS` with "Unsupported operation: Platform._operatingSystem". How should a Flutter app branch on platform?

`Platform` comes from `dart:io`, which has no web implementation, so reading `Platform.isIOS` throws `UnsupportedError` in a browser. Use `kIsWeb` and `defaultTargetPlatform` from `package:flutter/foundation.dart`.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/#q-60308)

### 15. How do you debug a Flutter app, and what is the difference between `print`, `debugPrint` and `log`?

Debug with IDE breakpoints, Flutter DevTools and logs. `print` writes straight to stdout, `debugPrint` throttles long output so Android's logcat does not drop lines, and `log` from `dart:developer` sends structured entries to the DevTools Logging view.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/how-do-you-debug-a-flutter-app/)

### 16. How do you change a Flutter app's launcher icon, display name and splash screen on Android and iOS?

They live in the native projects, not in Dart. The name is `android:label` in `AndroidManifest.xml` and `CFBundleDisplayName` in `ios/Runner/Info.plist`; the icon and the splash screen are native resources, usually generated with `flutter_launcher_icons` and `flutter_native_splash`.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/#q-60326)

### 17. What are Flutter's debug, profile and release modes, and how do JIT and AOT compilation fit into them?

Debug runs your Dart code on a VM with a JIT compiler, so hot reload works but the app is slow and asserts are on. Profile and release are AOT-compiled to native machine code: release is what ships, profile adds just enough tracing to measure performance.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-are-flutters-debug-profile-and-release-modes/)

### 18. A screen fires its API request from inside build() and hammers the server. Why does build run so often, and where does the call belong?

`build()` must be a pure function of the widget's inputs: Flutter calls it again on every change, sometimes many times a second. Anything with a side effect belongs outside it: a one-off load in `initState`, a user action in a callback.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/a-screen-fires-its-api-request-from-inside-build-and-hammers-the-server/)

### 19. Should a long build method be split into private `_buildHeader()` helpers or into separate widget classes?

Prefer a separate widget class. A helper method builds into the parent's own element, so its output is rebuilt every time the parent rebuilds and can never be skipped.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/#q-60305)

### 20. A counter is kept as a field on the StatefulWidget itself and setState updates it, but the number keeps resetting. Why?

The widget object holding that field is thrown away and rebuilt every time the parent rebuilds. Only the `State` survives, so data that changes has to live there.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/#q-60306)

### 21. This screen should greet the user with a dialog when it opens, but it throws instead. What is wrong and how do you fix it?

```dart
class _WelcomeState extends State<Welcome> {
  @override
  void initState() {
    super.initState();
    showDialog<void>(
      context: context,
      builder: (_) => const AlertDialog(title: Text('Welcome!')),
    );
  }

  @override
  Widget build(BuildContext context) => const Scaffold(body: Placeholder());
}
```

`initState` runs before the widget is fully in the tree, so its `context` cannot read inherited widgets yet, and `showDialog` needs them (localizations, theme, the `Navigator`). Schedule the dialog for after the first frame with `WidgetsBinding.instance.addPostFrameCallback`.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/#q-60322)

### 22. Tick row B in this list, then tap "Remove first", and the tick jumps to C. Why, and what is the fix?

```dart
class _TodoListState extends State<TodoList> {
  final items = ['A', 'B', 'C'];

  @override
  Widget build(BuildContext context) => Column(
        children: [
          // CheckTile is stateful: it keeps its own `checked` bool
          for (final item in items) CheckTile(label: item),
          TextButton(
            onPressed: () => setState(() => items.removeAt(0)),
            child: const Text('Remove first'),
          ),
        ],
      );
}
```

Without keys Flutter matches new widgets to existing elements by type and position. After A is removed, B lands in slot 0 and reuses A's `State`, C reuses B's ticked `State`. Give each row a stable key: `CheckTile(key: ValueKey(item), label: item)`.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/#q-82)

### 23. Find the bug: in a tablet master–detail layout, picking another user in the list still shows the first user's details.

```dart
class _UserDetailsState extends State<UserDetails> {
  late Future<User> _user;

  @override
  void initState() {
    super.initState();
    _user = widget.repo.loadUser(widget.userId);
  }

  @override
  Widget build(BuildContext context) => FutureBuilder<User>(
        future: _user,
        builder: (context, snap) => Text(snap.data?.name ?? 'Loading…'),
      );
}
```

`initState` runs once per `State`, so `_user` is loaded only for the first `userId`. When the parent rebuilds `UserDetails` with a new id, Flutter keeps the same `State` and its old `Future`, so the pane keeps showing the previous user.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/#q-60323)

### 24. Find the bug: after tapping Save, crash reports show an unhandled exception from the save handler.

```dart
class _EditNameState extends State<EditName> {
  final _name = TextEditingController();

  Future<void> _save() async {
    await widget.api.saveName(_name.text);
    ScaffoldMessenger.of(context)
        .showSnackBar(const SnackBar(content: Text('Saved')));
    Navigator.of(context).pop();
  }

  @override
  void dispose() {
    _name.dispose();
    super.dispose();
  }
}
```

After the `await` the screen may already be closed: its `State` is unmounted, `context` is gone, and `ScaffoldMessenger.of(context)` throws. Check `if (!mounted) return;` right after the `await`, before you touch `context` or call `setState`.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/#q-60324)

### 25. How does your app find out that it went to the background, and what should you do there?

Mix `WidgetsBindingObserver` into your `State` and Flutter calls `didChangeAppLifecycleState` whenever the app moves between foreground and background. Register in `initState` with `WidgetsBinding.instance.addObserver(this)`, remove it in `dispose`.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/how-does-your-app-find-out-that-it-went-to-the-background/)

### 26. A CTO asks whether the next product should be Flutter, Kotlin Multiplatform with Compose Multiplatform, or two native apps. What do you weigh?

Weigh the team, the existing code, how custom the UI is and how much of the product lives in platform features; raw speed rarely decides it. Flutter fits one team with one branded UI, KMP fits shared logic under native UI, and fully native fits a product built on platform features.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/a-cto-asks-whether-the-next-product-should-be-flutter-kotlin-multiplatform/)
