# Flutter Interview Questions and Answers

[Русская версия](README.ru.md)

987 Flutter and Dart interview questions across 47 topics, from junior to senior, each with a short answer. Every question links to its full answer and code on **[irbisa.com](https://irbisa.com/flutter/)**, where you can also practice them with spaced repetition, timed mock interviews and a 5-minute diagnostic that finds your weak topics.

**By level:** [Junior Flutter](https://irbisa.com/flutter/junior/) · [Middle Flutter](https://irbisa.com/flutter/middle/) · [Senior Flutter](https://irbisa.com/flutter/senior/)

## Contents

- [Most asked questions](#most-asked-questions)
- [All topics](#all-topics)
- [Practice](#practice)

## Most asked questions

The Flutter questions that come up most often in real interviews.

### 1. What is the difference between `final` and `const` in Dart?

Both mean the variable is assigned once. `final` gets its value at runtime, when that line executes; `const` must be a compile-time constant, and the object it creates is deeply immutable and canonicalized: one shared instance.

[Full answer →](https://irbisa.com/topic/dart-basics/what-is-the-difference-between-final-and-const-in-dart/) · [Dart Basics](topics/dart-basics.md)

### 2. What is sound null safety in Dart, and how do nullable and non-nullable types differ?

A type without `?` can never hold `null`, and the compiler enforces it; `String?` explicitly allows `null`. "Sound" means the guarantee also holds at runtime, so a non-nullable variable is never `null` and the compiler can rely on that.

[Full answer →](https://irbisa.com/topic/dart-basics/what-is-sound-null-safety-in-dart/) · [Dart Basics](topics/dart-basics.md)

### 3. What is a mixin, when do you use one instead of inheritance, and what does the `on` clause do?

A mixin is a reusable set of members you add to a class with `with`, even across unrelated hierarchies. Use it for a capability several classes need that is not an is-a relationship; `on Base` restricts the mixin to subclasses of `Base`, so it may call `Base` members and `super`.

[Full answer →](https://irbisa.com/topic/oop-dart/what-is-a-mixin-when-do-you-use-one-instead-of-inheritance/) · [OOP in Dart](topics/oop-dart.md)

### 4. What are extension methods, what do they give you over helper functions, and when do they not apply?

An extension adds methods, getters, setters or operators to a type you do not own (`String`, `DateTime`, `BuildContext`) without subclassing it. Compared to `StringUtils.capitalize(s)`, `s.capitalize()` shows up in autocomplete and chains naturally.

[Full answer →](https://irbisa.com/topic/oop-dart/what-are-extension-methods-what-do-they-give-you-over-helper-functions/) · [OOP in Dart](topics/oop-dart.md)

### 5. What is Flutter, how does it differ from React Native and other cross-platform frameworks, and what are its limitations?

Flutter is Google's UI toolkit for building mobile, web and desktop apps from one Dart codebase. Unlike React Native it does not wrap native controls; it draws every pixel itself with its own rendering engine.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-is-flutter-how-does-it-differ-from-react-native-and-other-cross-platform/) · [Flutter Fundamentals](topics/flutter-fundamentals.md)

### 6. What is the difference between StatelessWidget and StatefulWidget, and why not make every widget stateful?

`StatelessWidget` has no data of its own and redraws only when the parent gives it new values. `StatefulWidget` holds data that changes and redraws itself when you call `setState`.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-is-the-difference-between-statelesswidget-and-statefulwidget/) · [Flutter Fundamentals](topics/flutter-fundamentals.md)

### 7. What is `BuildContext`, what does it represent in the tree, and why do you need it?

`BuildContext` is a widget's position in the tree; in fact it is that widget's `Element`. Every `.of(context)` call uses it to search **upwards** for something an ancestor provides: a theme, a `Navigator`, a `Scaffold`, a provider.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-is-buildcontext-what-does-it-represent-in-the-tree/) · [Flutter Fundamentals](topics/flutter-fundamentals.md)

### 8. In what order do a State object's lifecycle methods run, from creation to disposal?

`createState` → `initState` → `didChangeDependencies` → `build`, then `deactivate` → `dispose`. In between, `build` reruns after every `setState`, and `didUpdateWidget` fires when the parent passes new props.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/in-what-order-do-a-state-objects-lifecycle-methods-run-from-creation/) · [Flutter Fundamentals](topics/flutter-fundamentals.md)

### 9. What are keys in Flutter, and when do you need a `ValueKey`, `ObjectKey`, `UniqueKey` or `GlobalKey`?

A key is a widget's identity. On a rebuild Flutter matches a new widget to an existing element by type, position and key, so with a key the element and its `State` follow the widget when its siblings move.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-are-keys-in-flutter/) · [Flutter Fundamentals](topics/flutter-fundamentals.md)

### 10. What is the difference between hot reload, hot restart, and full restart?

Hot reload injects the changed code and keeps your app's state; hot restart reloads the code and re-runs `main()` with all state lost; a full restart stops the app and rebuilds and reinstalls it.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-is-the-difference-between-hot-reload-hot-restart-and-full-restart/) · [Flutter Fundamentals](topics/flutter-fundamentals.md)

### 11. What is `pubspec.yaml` for, and what does `^` mean in a dependency version?

`pubspec.yaml` is the project manifest: name, version, SDK constraint, dependencies, dev dependencies, and the assets and fonts to bundle. `flutter pub get` resolves it and records the exact chosen versions in `pubspec.lock`.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-is-pubspec-yaml-for/) · [Flutter Fundamentals](topics/flutter-fundamentals.md)

### 12. What are Flutter's debug, profile and release modes, and how do JIT and AOT compilation fit into them?

Debug runs your Dart code on a VM with a JIT compiler, so hot reload works but the app is slow and asserts are on. Profile and release are AOT-compiled to native machine code: release is what ships, profile adds just enough tracing to measure performance.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/what-are-flutters-debug-profile-and-release-modes/) · [Flutter Fundamentals](topics/flutter-fundamentals.md)

### 13. How does your app find out that it went to the background, and what should you do there?

Mix `WidgetsBindingObserver` into your `State` and Flutter calls `didChangeAppLifecycleState` whenever the app moves between foreground and background. Register in `initState` with `WidgetsBinding.instance.addObserver(this)`, remove it in `dispose`.

[Full answer →](https://irbisa.com/topic/flutter-fundamentals/how-does-your-app-find-out-that-it-went-to-the-background/) · [Flutter Fundamentals](topics/flutter-fundamentals.md)

### 14. What is the difference between `Container`, `SizedBox`, `Padding` and `ColoredBox`?

`SizedBox`, `Padding` and `ColoredBox` each do one job. `Container` is a convenience widget that combines size, padding, margin, decoration and transform, and builds those single-purpose widgets for you.

[Full answer →](https://irbisa.com/topic/basic-widgets/what-is-the-difference-between-container-sizedbox-padding-and-coloredbox/) · [Basic Widgets](topics/basic-widgets.md)

### 15. In `Row` and `Column`, what do `mainAxisAlignment`, `crossAxisAlignment` and `mainAxisSize` control?

The main axis is the direction the children are laid out in (horizontal for `Row`, vertical for `Column`); the cross axis is perpendicular to it. `mainAxisAlignment` places children along the main axis, `crossAxisAlignment` across it.

[Full answer →](https://irbisa.com/topic/basic-widgets/in-row-and-column-what-do-mainaxisalignment-crossaxisalignment-and-mainaxissize/) · [Basic Widgets](topics/basic-widgets.md)

### 16. What is the `Navigator`, what is a route, and how do `push` and `pop` work?

`Navigator` is a widget that manages a stack of `Route` objects: `push` puts a new screen on top, `pop` removes the top one and shows the screen underneath again.

[Full answer →](https://irbisa.com/topic/navigation-routing/what-is-the-navigator-what-is-a-route/) · [Navigation & Routing](topics/navigation-routing.md)

### 17. Which state-management approaches do you know in Flutter, and how do you choose one for a project?

Built in: `setState`, `InheritedWidget`, `ValueNotifier`/`ChangeNotifier`; packages: Provider, Riverpod, BLoC/Cubit, rarely MobX, Redux, GetX. Rule of thumb: `setState` for local UI, Provider or Riverpod for shared state, BLoC for large teams that want strict events.

[Full answer →](https://irbisa.com/topic/basic-state/which-state-management-approaches-do-you-know-in-flutter/) · [Basic State Management](topics/basic-state.md)

### 18. How does `setState()` work, what happens when you call it, and why must you not call it inside `build()`?

`setState` runs your closure right away, then marks this `State`'s element dirty and schedules a frame. On that frame Flutter calls `build()` again and compares the new widgets with the existing elements.

[Full answer →](https://irbisa.com/topic/basic-state/how-does-setstate-work-what-happens-when-you-call-it/) · [Basic State Management](topics/basic-state.md)

### 19. What problem does `InheritedWidget` solve, and how does `updateShouldNotify` work?

`InheritedWidget` hands data to everything below it without passing it through every constructor, and rebuilds only the widgets that read it. `Theme.of`, `MediaQuery` and Provider are built on it; `updateShouldNotify` decides whether readers rebuild.

[Full answer →](https://irbisa.com/topic/basic-state/what-problem-does-inheritedwidget-solve/) · [Basic State Management](topics/basic-state.md)

### 20. What is a `Future`, how do `async` and `await` work, and how do you handle errors from a Future?

A `Future<T>` is a value, or an error, that will arrive later. `async` marks a function that returns a Future, and `await` pauses that function until the Future completes, then gives you the value or throws its error.

[Full answer →](https://irbisa.com/topic/async-futures/what-is-a-future-how-do-async-and-await-work/) · [Async & Futures](topics/async-futures.md)

### 21. How does Dart's event loop work, and what is the difference between the microtask queue and the event queue?

Each isolate runs one thread with an event loop and two queues. The loop takes one event, runs it to completion, then drains the entire microtask queue before taking the next event, so microtasks always run first.

[Full answer →](https://irbisa.com/topic/async-futures/how-does-darts-event-loop-work/) · [Async & Futures](topics/async-futures.md)

### 22. Introduce yourself as a Flutter developer: what do you ship today, and what brought you to cross-platform work?

Give a **two-minute pitch** in three beats: the Flutter app you work on now and your part in it, the road that led you to cross-platform work, and why this team is the logical next step.

[Full answer →](https://irbisa.com/topic/flutter-behavioral-interview/introduce-yourself-as-a-flutter-developer/) · [Behavioral Interview](topics/flutter-behavioral-interview.md)

### 23. Why do you want to leave your current Flutter role, and what made you apply to our team?

Name one honest **pull factor**, something this team offers that your current job lacks, and back it with a specific detail about their app or their Flutter stack.

[Full answer →](https://irbisa.com/topic/flutter-behavioral-interview/why-do-you-want-to-leave-your-current-flutter-role/) · [Behavioral Interview](topics/flutter-behavioral-interview.md)

### 24. Which Flutter project are you proudest of, and which part of it did you personally build?

Pick one shipped project, give the **user problem** it solved in a sentence, then spend most of the answer on decisions you made yourself and the number that proves it worked.

[Full answer →](https://irbisa.com/topic/flutter-behavioral-interview/which-flutter-project-are-you-proudest-of/) · [Behavioral Interview](topics/flutter-behavioral-interview.md)

### 25. What salary range are you targeting for a Flutter position at this level?

State a **researched range** for Flutter developers at your level in this market, say whether it is gross or net and per month or per year, and add that the whole offer matters.

[Full answer →](https://irbisa.com/topic/flutter-behavioral-interview/what-salary-range-are-you-targeting-for-a-flutter-position-at-this-level/) · [Behavioral Interview](topics/flutter-behavioral-interview.md)

### 26. What is the difference between a `Future` and a `Stream`, and when do you use each?

A `Future` delivers one result or one error, once; a `Stream` delivers any number of values and errors over time and may then finish. Use a `Future` for one-shot work and a `Stream` when values keep arriving.

[Full answer →](https://irbisa.com/topic/streams/what-is-the-difference-between-a-future-and-a-stream/) · [Streams & Rx](topics/streams.md)

### 27. What is a `Stream` in Dart, and how do single-subscription and broadcast streams differ?

A `Stream<T>` is an asynchronous sequence of events: data, errors and a final done. A single-subscription stream allows one listener for its whole life and buffers events until it arrives; a broadcast stream allows many listeners but drops events nobody is listening to.

[Full answer →](https://irbisa.com/topic/streams/what-is-a-stream-in-dart/) · [Streams & Rx](topics/streams.md)

### 28. What is an isolate in Dart, and when should you move work into one?

An isolate is an independent Dart worker with its own memory and its own event loop, so it runs truly in parallel with the UI isolate. Move work into one when it is CPU-heavy and would take longer than a frame (about 16 ms) on the main isolate.

[Full answer →](https://irbisa.com/topic/advanced-dart/what-is-an-isolate-in-dart/) · [Advanced Dart](topics/advanced-dart.md)

### 29. What is the difference between `context.watch`, `context.read`, `context.select` and `Consumer`?

`watch` returns the value and rebuilds the whole widget on every notification, `read` returns it once with no subscription, `select` rebuilds only when one derived value changes, and `Consumer` rebuilds only its builder. Rule: `read` in callbacks, the other three in `build`.

[Full answer →](https://irbisa.com/topic/provider/what-is-the-difference-between-context-watch-context-read-context-select/) · [State with Provider](topics/provider.md)

### 30. How does Riverpod differ from Provider, which Provider problems does it fix, and when would you still pick Provider?

Riverpod is the redesign by the same author: providers are global typed objects, not looked up through the widget tree by type, so there is no `ProviderNotFoundException` and no `BuildContext` requirement. For new code pick Riverpod; on a working Provider app, stay.

[Full answer →](https://irbisa.com/topic/provider/how-does-riverpod-differ-from-provider-which-provider-problems-does-it-fix/) · [State with Provider](topics/provider.md)

## All topics

| Topic | Level | Questions |
|---|---|---:|
| [Dart Basics](topics/dart-basics.md) | Junior | 22 |
| [OOP in Dart](topics/oop-dart.md) | Junior | 22 |
| [Flutter Fundamentals](topics/flutter-fundamentals.md) | Junior | 26 |
| [Basic Widgets](topics/basic-widgets.md) | Junior | 24 |
| [Navigation & Routing](topics/navigation-routing.md) | Junior | 24 |
| [Basic State Management](topics/basic-state.md) | Junior | 23 |
| [Async & Futures](topics/async-futures.md) | Junior | 23 |
| [Forms, Input & Focus](topics/forms-and-input.md) | Junior | 21 |
| [Git & Team Workflow](topics/flutter-git-workflow.md) | Junior | 18 |
| [Behavioral Interview](topics/flutter-behavioral-interview.md) | Junior | 17 |
| [Streams & Rx](topics/streams.md) | Middle | 23 |
| [Advanced Dart](topics/advanced-dart.md) | Middle | 15 |
| [State with Provider](topics/provider.md) | Middle | 21 |
| [State with BLoC](topics/bloc.md) | Middle | 22 |
| [Networking & REST](topics/networking.md) | Middle | 25 |
| [Local Storage](topics/local-storage.md) | Middle | 25 |
| [Testing](topics/testing.md) | Middle | 25 |
| [Architecture Patterns](topics/architecture.md) | Middle | 22 |
| [Animations & Motion](topics/animations.md) | Middle | 21 |
| [Responsive & Adaptive UI](topics/adaptive-layout.md) | Middle | 20 |
| [Firebase & Backend Services](topics/firebase-flutter.md) | Middle | 24 |
| [Theming & Design Systems](topics/theming-design-system.md) | Middle | 22 |
| [Accessibility & Localization](topics/accessibility-i18n.md) | Middle | 21 |
| [Modelling App State](topics/state-modeling.md) | Middle | 19 |
| [Dart 3 Patterns & Records](topics/dart3-patterns.md) | Middle | 19 |
| [Code Generation & build_runner](topics/code-generation.md) | Middle | 18 |
| [Lints, Analyzer & Code Review](topics/lints-and-analysis.md) | Middle | 21 |
| [Packages & Dependencies](topics/dart-packages.md) | Middle | 19 |
| [Live Coding Round in Dart](topics/coding-round.md) | Middle | 19 |
| [Images, Video & Camera](topics/flutter-media.md) | Middle | 21 |
| [Gestures & Pointer Input](topics/gestures-input.md) | Middle | 20 |
| [In-App Purchases in Flutter](topics/flutter-in-app-purchases.md) | Middle | 18 |
| [SOLID & Design Principles](topics/flutter-solid-principles.md) | Middle | 18 |
| [Design Patterns](topics/design-patterns.md) | Senior | 22 |
| [Data Structures & Algo](topics/dsa.md) | Senior | 24 |
| [Platform Channels](topics/platform-channels.md) | Senior | 24 |
| [Performance](topics/performance.md) | Senior | 18 |
| [State with Riverpod](topics/advanced-state.md) | Senior | 25 |
| [Security](topics/security.md) | Senior | 24 |
| [CI/CD & DevOps](topics/cicd.md) | Senior | 19 |
| [Flutter Internals](topics/flutter-internals.md) | Senior | 22 |
| [Slivers & Scrolling](topics/slivers-scrolling.md) | Senior | 22 |
| [Isolates & True Concurrency](topics/dart-isolates.md) | Senior | 18 |
| [Dart Type System in Depth](topics/dart-type-system.md) | Senior | 18 |
| [Flutter on Web & Desktop](topics/flutter-web-desktop.md) | Senior | 20 |
| [Add-to-App & Native Integration](topics/flutter-add-to-app.md) | Senior | 16 |
| [Flutter System Design](topics/flutter-system-design.md) | Senior | 17 |

## Practice

Reading answers is not the same as giving one. On [irbisa.com](https://irbisa.com/flutter/) you answer first, then check yourself against the answer; the questions you miss come back until they stick.

---

Questions and answers are written and kept up to date at [irbisa.com](https://irbisa.com/). This list is generated from the same source.
