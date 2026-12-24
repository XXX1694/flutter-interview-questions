# Lints, Analyzer & Code Review interview questions

analysis_options, lint rulesets, dart fix, dart format, custom_lint, annotations, PR review. Middle · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/lints-and-analysis/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is `analysis_options.yaml`, and what can you configure in it?

`analysis_options.yaml` sits at the package root and configures the Dart analyzer: which ruleset you inherit, which extra lints run, how severe each diagnostic is, which files are skipped, and the formatter's page width.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66601)

### 2. What is the difference between `dart analyze`, `dart fix` and `dart format`?

`dart analyze` reports problems without touching the code, `dart fix` applies the automated fixes the analyzer knows for those problems, and `dart format` rewrites whitespace and line breaks into the one official style.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66617)

### 3. With `flutter_lints` enabled, what does `flutter analyze` report for this widget, and how do you fix each issue?

```dart
class Greeting extends StatelessWidget {
  Greeting({this.name});
  final String? name;

  @override
  Widget build(BuildContext context) {
    print('build $name');
    return Column(children: [
      Container(height: 16, child: const Text('Hi')),
      Container(child: Text(name ?? 'guest')),
      const Icon(Icons.star, color: Color(0xFF00)),
    ]);
  }
}
```

Six infos: a missing `key`, a constructor that could be `const`, a `print`, a `Container` that is only a sized box, a `Container` that does nothing, and a colour with too few hex digits. `flutter analyze` treats infos as fatal, so CI fails.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66619)

### 4. What is the difference between `lints`, `flutter_lints` and `very_good_analysis`, and how do you choose one?

All three are packages with a ready-made ruleset you `include`: `lints` is the Dart team's baseline, `flutter_lints` adds Flutter rules on top and comes with `flutter create`, and `very_good_analysis` is a much stricter third-party set.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66602)

### 5. How do you change a lint's severity, and which rules are worth promoting to `error`?

Under `analyzer: errors:` you map any diagnostic code to `error`, `warning`, `info` or `ignore`. Promote the rules whose violations are runtime bugs a reviewer cannot see in a diff; leave style rules at `info`.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66603)

### 6. Which Flutter lints catch real bugs rather than style, and what does each one prevent?

A small group: lints that catch comparisons that are always false, broken equality, futures nobody awaits, `BuildContext` used after the widget is gone, and secrets printed to the device log. Most of the rest is readability.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66607)

### 7. Find the bug: on a 404 the profile screen stays on the spinner and the console shows an unhandled error.

```dart
enum ApiFailure { notFound, server }

Future<User> fetchUser(http.Client client, Uri url) async {
  final res = await client.get(url);
  if (res.statusCode == 404) throw ApiFailure.notFound;
  if (res.statusCode != 200) throw ApiFailure.server;
  return User.fromJson(jsonDecode(res.body) as Map<String, dynamic>);
}

Future<void> loadProfile(Uri url) async {
  try {
    profile.value = ProfileLoaded(await fetchUser(client, url));
  } on Exception catch (e) {
    profile.value = ProfileError(e);
  }
}
```

`ApiFailure` is a plain enum, not an `Exception`, so `on Exception catch` does not match it. The error escapes `loadProfile`: the screen stays in its loading state and `ApiFailure.notFound` surfaces as an uncaught error.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66621)

### 8. What is the difference between `// ignore:`, `// ignore_for_file:` and `analyzer: exclude:`, and which do you accept in a PR?

`// ignore:` silences one rule on one line, `// ignore_for_file:` silences it for the whole file including code written later, and `exclude:` drops files from analysis entirely, errors included. In review, accept the narrowest form with a reason beside it.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66604)

### 9. What do `@override`, `@immutable`, `@protected`, `@visibleForTesting` and `@mustCallSuper` do, and what actually enforces them?

They are metadata the analyzer reads: `@override` comes from `dart:core`, the others from `package:meta`, which Flutter's `foundation` re-exports. Breaking them gives analyzer warnings, not compile errors: `dart analyze` fails CI on them, but `flutter run` and `flutter build` still compile the code.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66613)

### 10. Find the bug: DevTools shows one more `ChatViewModel` in memory each time the user opens and closes a chat.

```dart
abstract class ViewModel {
  final _subs = <StreamSubscription<Object?>>[];
  void watch<T>(Stream<T> s, void Function(T) f) => _subs.add(s.listen(f));
  Future<void> dispose() => Future.wait([for (final s in _subs) s.cancel()]);
}

class ChatViewModel extends ViewModel {
  ChatViewModel(ChatRepository repo) {
    watch(repo.messages(), messages.add);
  }
  final messages = <Message>[];
  Timer? _typing;

  @override
  Future<void> dispose() async => _typing?.cancel();
}
```

`ChatViewModel.dispose` overrides the base method without calling `super.dispose()`, so the subscriptions made by `watch` are never cancelled. The repository's stream keeps every closed chat's view model alive and keeps adding messages to it.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66620)

### 11. How do you rename a public method in a package other apps depend on without breaking their builds?

Add the new name, keep the old one as a forwarding member marked `@Deprecated('Use X instead')`, and delete it only in the next major version. Ship a `fix_data.yaml` so `dart fix --apply` rewrites the callers for them.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66612)

### 12. How do you keep formatting consistent across a team, and what changed in `dart format` with Dart 3.7?

Let the tool decide: everyone runs `dart format`, CI fails on any diff, and nobody argues about layout in review. Dart 3.7 introduced a new "tall" style picked by the package's language version, so raising the SDK constraint reformats the whole repository.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/how-do-you-keep-formatting-consistent-across-a-team/)

### 13. What belongs in a pre-commit hook and what belongs in CI, and why can't the hook be your quality gate?

CI is the gate and the hook is a convenience: hooks live in `.git/hooks`, which is never cloned, and `git commit --no-verify` skips them by design. Put fast, self-fixing checks on staged files in the hook and the full checks in CI.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66614)

### 14. `dart analyze` fails in CI on code your IDE shows as clean. It is the same analyzer, so what differs?

The tool is the same; its inputs differ. Look at the SDK version, the resolved package versions, the files on disk, and which directories are analysed with which flags.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66605)

### 15. How do you find unused code, dependencies and assets in a Flutter project, and what can no tool detect?

The analyzer only proves things inside one library: unused imports, private members and dead branches. Public classes, packages and assets need whole-project tools, and anything reached through a string stays invisible to all of them.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66610)

### 16. This `State` passes the analyzer and its widget test. What would you flag in code review?

```dart
class _OrderPageState extends State<OrderPage> {
  final _note = TextEditingController();
  Order? _order;
  @override
  void initState() {
    super.initState();
    _load();
  }
  Future<void> _load() async {
    final order = await OrderRepository().fetch(widget.orderId);
    setState(() => _order = order);
  }
  @override
  Widget build(BuildContext context) =>
      Column(children: [Text(_order?.title ?? 'Loading'), TextField(controller: _note)]);
}
```

Five problems no lint catches: the controller is never disposed, a failed fetch is never handled, `setState` can run after the widget is gone, the repository is built inside the widget, and a new `orderId` is ignored.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66618)

### 17. Half of a PR was written by an AI assistant. What do you check before approving it, beyond what `flutter analyze` and the tests catch?

Hold it to the same bar as any PR, aimed at where generated code goes wrong: unvetted dependencies, code that ignores the project's conventions, silenced errors and security checks, and tests that pass whatever the code does. The author must be able to explain every line.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66622)

### 18. How do you run code review on a Flutter team: what do you look for beyond the analyzer, and how do you phrase comments?

Let tools own formatting and lints, and spend human attention on what they cannot see: state and lifecycle, failure paths, layer boundaries and tests. Give every comment a severity and a reason or a question, not just a verdict.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66616)

### 19. How do you turn a recurring review comment into a custom lint rule, and how do you make it run in CI?

Write an analyzer plugin that walks the resolved AST and reports a diagnostic. Since Dart 3.10 there is an official plugin system run by `dart analyze` itself; many teams still use the older `custom_lint`, which needs its own CI step.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66609)

### 20. A reviewer wants CI to fail when a file passes 300 lines or a function's cyclomatic complexity passes 10. Would you agree?

Use metrics as a signal on the pull request, not as a hard gate: a number tells you which code is worth reading, not whether it is good, and a hard threshold gets gamed.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66611)

### 21. Enabling a strict ruleset in a 200,000-line app reports 4,000 issues. How do you land it without one unreviewable diff?

Turn it on in stages: apply `dart fix` first, keep the remaining rules visible but non-blocking for old code and blocking for code the PR touches, and burn the backlog down rule by rule in small PRs.

[Full answer →](https://irbisa.com/topic/lints-and-analysis/#q-66615)
