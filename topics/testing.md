# Testing interview questions

Unit tests, widget tests, integration tests, mocking. Middle · 25 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/testing/)** · [All Flutter topics](../README.md#all-topics)

### 1. What are the three types of tests in Flutter, and when do you use each?

Unit tests check one function or class, widget tests render one widget or screen without a device, and integration tests drive the whole app on an emulator or phone. Write many unit tests, fewer widget tests and a handful of integration tests.

[Full answer →](https://irbisa.com/topic/testing/what-are-the-three-types-of-tests-in-flutter/)

### 2. How do you structure a unit test in Dart: `test`, `group`, `setUp`/`tearDown` and `expect`?

A test file has a `main()` with `test('description', body)` calls grouped by `group`; `setUp` runs before every test in its group, `tearDown` after each, and every test asserts with `expect(actual, matcher)`.

[Full answer →](https://irbisa.com/topic/testing/#q-61412)

### 3. How do you write a widget test: `pumpWidget`, finders, `tester.tap` and matchers?

`testWidgets` gives you a `WidgetTester`: build the widget with `pumpWidget`, locate elements with `find`, act with `tap` or `enterText`, call `pump` to rebuild, and assert with `expect(finder, findsOneWidget)`.

[Full answer →](https://irbisa.com/topic/testing/how-do-you-write-a-widget-test/)

### 4. What is the difference between a mock, a stub and a fake, and when do you hand-write a fake instead of using mocktail?

A stub returns canned answers, a mock also records calls so you can `verify` them, and a fake is a small working implementation such as an in-memory repository. Write a fake when the test needs behaviour; use a mock when the call itself is the outcome.

[Full answer →](https://irbisa.com/topic/testing/#q-14001)

### 5. This mocktail test crashes with `type 'Null' is not a subtype of type 'Future<void>'`: why, and what is the fix?

```dart
class MockAnalytics extends Mock implements Analytics {}

test('checkout logs a purchase', () async {
  final analytics = MockAnalytics();
  final cart = Cart(analytics);

  await cart.checkout(); // calls analytics.logPurchase(42)

  verify(() => analytics.logPurchase(42)).called(1);
});
```

`logPurchase` was never stubbed, and an unstubbed mocktail method returns `null`, which cannot be returned where a non-nullable `Future<void>` is declared. Stub it before acting: `when(() => analytics.logPurchase(42)).thenAnswer((_) async {})`.

[Full answer →](https://irbisa.com/topic/testing/#q-61414)

### 6. Find the bug: this mocktail test fails with `No matching calls`, although `buyNow` really sends `Order('p1', 1)`.

```dart
class Order {
  Order(this.productId, this.qty);
  final String productId;
  final int qty;
}

class MockOrderApi extends Mock implements OrderApi {}

test('Buy now sends one order for one item', () async {
  registerFallbackValue(Order('', 0));
  final api = MockOrderApi();
  when(() => api.send(any())).thenAnswer((_) async {});
  await Checkout(api).buyNow('p1'); // sends one Order

  verify(() => api.send(Order('p1', 1))).called(1);
});
```

`Order` has no value equality, so the `Order('p1', 1)` built inside `verify` is a different object from the one `buyNow` sent. mocktail compares arguments with `==`, which falls back to identity, and finds no matching call.

[Full answer →](https://irbisa.com/topic/testing/#q-61418)

### 7. How do you test a widget that depends on `Theme`, `MediaQuery` or `Localizations`?

Provide the scope the widget reads from, usually by wrapping it in a `MaterialApp`: with nothing above it, `MediaQuery.of(context)` throws and `AppLocalizations.of(context)!` crashes on null.

[Full answer →](https://irbisa.com/topic/testing/#q-73)

### 8. What is the difference between `pump`, `pumpAndSettle`, `pumpFrames` and `runAsync` in a widget test?

Widget tests run on a fake clock: `pump` renders one frame and can move time forward, `pumpAndSettle` pumps until no frame is scheduled, `pumpFrames` steps through a fixed span, and `runAsync` escapes to the real clock for real I/O.

[Full answer →](https://irbisa.com/topic/testing/what-is-the-difference-between-pump-pumpandsettle-pumpframes-and-runasync/)

### 9. This widget test fails with `pumpAndSettle timed out`: what is going on, and how do you fix it?

```dart
testWidgets('shows a spinner while the profile loads', (tester) async {
  final pending = Completer<User>();
  final repo = FakeRepo(onLoad: () => pending.future);

  await tester.pumpWidget(MaterialApp(home: ProfilePage(repo: repo)));
  await tester.pumpAndSettle();

  expect(find.byType(CircularProgressIndicator), findsOneWidget);
});
```

An indeterminate `CircularProgressIndicator` schedules a new frame forever, so `pumpAndSettle` never sees an idle frame and gives up after ten minutes of fake time. The spinner is already on screen after `pumpWidget`, so assert right away or use a single `pump()`.

[Full answer →](https://irbisa.com/topic/testing/#q-61415)

### 10. A widget test fails with `Found 2 widgets with text "Save"`: how do you narrow the finder without reaching for `.first`?

Scope the finder to the subtree or the widget you actually mean. `tester.tap` and `findsOneWidget` both demand exactly one match, and `.first` just follows whatever the layout happens to put first.

[Full answer →](https://irbisa.com/topic/testing/#q-61404)

### 11. A widget test taps the 40th row of a `ListView` and fails with "nothing found", but the screen works fine in the app: what is happening?

`ListView.builder` only builds the rows that fit the 800×600 test surface plus a small cache, so row 40 does not exist in the tree and no finder can see it. Scroll first, the way a user would.

[Full answer →](https://irbisa.com/topic/testing/#q-61405)

### 12. In a widget test, how do you prove that tapping a button navigated to the right screen?

Assert that the destination is on screen after the tap: pump a `MaterialApp` with your routes, tap, `pumpAndSettle` to finish the transition, then `expect(find.byType(CheckoutPage), findsOneWidget)`. That tests behaviour, so it survives a switch from `Navigator.push` to named routes.

[Full answer →](https://irbisa.com/topic/testing/#q-61401)

### 13. How do you test async code and streams: `await`, `expectLater` and `emitsInOrder`?

Make the test body `async` and `await` futures directly; for a stream, attach `expectLater(stream, emitsInOrder([...]))` before triggering the work, then await it. The matcher consumes events as they arrive, so no delays are needed.

[Full answer →](https://irbisa.com/topic/testing/#q-61408)

### 14. How do you test a debounce, a retry with backoff, or a poll without making the suite slow?

Never sleep in a test. Run the code inside `fakeAsync` and move time forward yourself with `elapse`, so a five-minute backoff takes microseconds.

[Full answer →](https://irbisa.com/topic/testing/#q-61403)

### 15. How do you test code that makes HTTP calls without hitting the real network?

Fake your repository for widget and bloc tests, and swap the HTTP client itself only when the code under test is the HTTP layer. A test that reaches a real server is slow, flaky and can change real data.

[Full answer →](https://irbisa.com/topic/testing/how-do-you-test-code-that-makes-http-calls-without-hitting-the-real-network/)

### 16. How do you widget-test a screen whose state lives in Riverpod or BLoC?

Replace what the state layer depends on, not the widgets: override providers in a `ProviderScope`, or hand the screen a mocked bloc through `BlocProvider.value`, then assert on what is rendered.

[Full answer →](https://irbisa.com/topic/testing/how-do-you-widget-test-a-screen-whose-state-lives-in-riverpod-or-bloc/)

### 17. How do you write golden tests in Flutter, and how do you keep them stable and out of the fast test loop?

A golden test renders a widget, compares the pixels with a committed PNG through `matchesGoldenFile`, and fails on any difference; `flutter test --update-goldens` regenerates the image after an intended change.

[Full answer →](https://irbisa.com/topic/testing/how-do-you-write-golden-tests-in-flutter/)

### 18. How do you write integration tests with `integration_test`, and when do you need patrol?

`integration_test` runs ordinary `testWidgets` code against the real app on an emulator or device, with real plugins and the real engine; patrol builds on it to also drive native UI such as permission dialogs and notifications.

[Full answer →](https://irbisa.com/topic/testing/how-do-you-write-integration-tests-with-integration-test/)

### 19. How do you measure code coverage in a Flutter project, and how should CI use it?

`flutter test --coverage` writes `coverage/lcov.info`; strip generated files from it, then gate in CI on coverage of the changed lines rather than on a fixed total percentage.

[Full answer →](https://irbisa.com/topic/testing/how-do-you-measure-code-coverage-in-a-flutter-project/)

### 20. You refactored a repository's internals without changing behaviour and thirty tests went red: what were those tests doing wrong?

They asserted on how the code works instead of what it does, so a refactor (the very thing tests are supposed to make safe) broke them.

[Full answer →](https://irbisa.com/topic/testing/#q-61407)

### 21. Do you practise TDD, and how does writing tests first change the way you design classes?

Red, green, refactor: write a failing test for the next behaviour, make it pass with the simplest code, then clean up. The bigger payoff is design: code written test-first ends up with injected dependencies and small units that need no widget tree.

[Full answer →](https://irbisa.com/topic/testing/do-you-practise-tdd/)

### 22. Your widget throws inside `build` on bad data, and the test dies with that exception: how do you assert on it instead?

Claim it with `tester.takeException()`. The test binding records the error the framework reported during the test and fails the test at the end unless you took it.

[Full answer →](https://irbisa.com/topic/testing/#q-61410)

### 23. The suite is green on your machine and fails one random test per CI run: how do you track that down?

Suspect leaked shared state before timing: tests inside one file share globals, so a test that passes alone and fails after another one is reading what the earlier test left behind.

[Full answer →](https://irbisa.com/topic/testing/#q-61409)

### 24. Find the bug: this `fakeAsync` test stays green even when the expiry code is broken.

```dart
test('session expires after 15 minutes of inactivity', () {
  fakeAsync((async) async {
    final session = Session(FakeAuthApi(), timeout: const Duration(minutes: 15));
    await session.start(); // signs in, then starts the inactivity timer

    async.elapse(const Duration(minutes: 15));
    expect(session.isExpired, isTrue);
  });
});
```

The `fakeAsync` callback is `async`, so it stops at `await session.start()` and hands back a future nobody waits for. The fake zone runs microtasks only on `elapse` or `flushMicrotasks`, so the rest never runs: no `expect` executes and the test is green.

[Full answer →](https://irbisa.com/topic/testing/#q-61419)

### 25. How would you design the testing strategy for a large Flutter app: what goes into unit, widget, golden and integration tests?

Push most checks down to fast unit tests of the domain and state layers, cover every screen's states with widget tests against fakes, guard the design system with goldens, and keep a small set of integration tests for the journeys that make money.

[Full answer →](https://irbisa.com/topic/testing/#q-61417)
