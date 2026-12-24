# Async & Futures interview questions

Future, async/await, then/catchError, FutureBuilder. Junior · 23 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/async-futures/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is a `Future`, how do `async` and `await` work, and how do you handle errors from a Future?

A `Future<T>` is a value, or an error, that will arrive later. `async` marks a function that returns a Future, and `await` pauses that function until the Future completes, then gives you the value or throws its error.

[Full answer →](https://irbisa.com/topic/async-futures/what-is-a-future-how-do-async-and-await-work/)

### 2. Does `async`/`await` run your code on another thread?

No. `await` only lets the event loop do other work while something outside your isolate is pending: a network call, a file read, a timer. Your own Dart code still runs on the same single thread, between the awaits.

[Full answer →](https://irbisa.com/topic/async-futures/does-async-await-run-your-code-on-another-thread/)

### 3. What does this code print, and which part of `load()` runs before `main()` moves on?

```dart
Future<void> load() async {
  print('2');
  await Future<void>.delayed(Duration.zero);
  print('4');
}

void main() {
  print('1');
  load();
  print('3');
}
```

It prints `1 2 3 4`. An `async` function runs synchronously, on the caller's stack, up to its first `await`; there it returns an unfinished Future, the caller continues, and the rest of the body runs later.

[Full answer →](https://irbisa.com/topic/async-futures/#q-60704)

### 4. What is the difference between `.then()` chaining and `async`/`await`, and how does `whenComplete()` differ from `then()`?

Both build the same Future, so it is a readability choice, and `async`/`await` usually wins. `.then` runs on success, `.catchError` on failure, and `.whenComplete` runs in both cases, like `finally`, without seeing or changing the value.

[Full answer →](https://irbisa.com/topic/async-futures/what-is-the-difference-between-then-chaining-and-async-await/)

### 5. What is `Timer` / `Timer.periodic`, how do you cancel it, and what happens if you forget to cancel it in `dispose()`?

`Timer(duration, callback)` runs a callback once after a delay, and `Timer.periodic` runs it repeatedly; both return a `Timer` you stop with `cancel()`. Forget that in `dispose()` and the callback keeps firing after the screen is gone.

[Full answer →](https://irbisa.com/topic/async-futures/#q-60714)

### 6. What does `FutureBuilder` do, and why should you not create its Future inside `build()`?

`FutureBuilder` rebuilds part of the UI from a Future's state: waiting, done with data, or done with an error. It does not own the Future, so a Future created inside `build()` is a new request on every rebuild.

[Full answer →](https://irbisa.com/topic/async-futures/#q-705)

### 7. Why should an `async` function return `Future<void>` instead of `void`?

Because with `void` the caller gets nothing to await: it cannot wait for the work to finish, and errors thrown inside skip the caller's `try`/`catch` and surface as uncaught errors. `Future<void>` costs nothing and gives the caller both.

[Full answer →](https://irbisa.com/topic/async-futures/#q-60715)

### 8. What happens if you forget to `await` a Future, and when is fire-and-forget with `unawaited()` acceptable?

The function carries on before the work finishes, and an error from that Future has no listener, so it becomes an uncaught async error instead of reaching your `try`/`catch`. Fire-and-forget is fine only for work whose result nobody needs, with its own error handler.

[Full answer →](https://irbisa.com/topic/async-futures/#q-703)

### 9. Find the bug: the "All photos synced" toast appears while photos are still uploading.

```dart
Future<void> syncPhotos(List<Photo> photos) async {
  photos.forEach((photo) async {
    await api.upload(photo);
    await db.markSynced(photo.id);
  });
  showToast('All ${photos.length} photos synced');
}
```

`forEach` ignores what its callback returns, so the Futures of the `async` closure are dropped: `syncPhotos` shows the toast and completes before any upload ends, and a failed upload becomes an uncaught error instead of reaching the caller.

[Full answer →](https://irbisa.com/topic/async-futures/#q-60716)

### 10. How do you run several Futures concurrently, and what happens when one of them fails?

Start all the Futures first and wait for them together: `Future.wait([...])`, or in Dart 3 a record, `await (fetchUser(), fetchPrefs()).wait`. Awaiting them one by one makes the total time the sum of the calls instead of the longest one.

[Full answer →](https://irbisa.com/topic/async-futures/how-do-you-run-several-futures-concurrently/)

### 11. How does Dart's event loop work, and what is the difference between the microtask queue and the event queue?

Each isolate runs one thread with an event loop and two queues. The loop takes one event, runs it to completion, then drains the entire microtask queue before taking the next event, so microtasks always run first.

[Full answer →](https://irbisa.com/topic/async-futures/how-does-darts-event-loop-work/)

### 12. In what order does this code print, and why?

```dart
void main() {
  print('A');
  Future(() => print('B'));
  Future.delayed(Duration.zero, () => print('C'));
  scheduleMicrotask(() => print('D'));
  Future.value(1).then((_) => print('E'));
  Future.sync(() => print('F'));
  print('G');
}
```

`A F G D E B C`. Synchronous code runs first (`Future.sync` calls its function immediately), then the whole microtask queue (`D`, `E`), then the event queue in order (`B`, `C`).

[Full answer →](https://irbisa.com/topic/async-futures/#q-60712)

### 13. What is a `Completer`, and when would you use one?

A `Completer<T>` creates a Future that you complete by hand: you hand out `completer.future`, then call `complete(value)` or `completeError(error, stackTrace)` when the result arrives. Use it to turn a callback-based API into a Future.

[Full answer →](https://irbisa.com/topic/async-futures/what-is-a-completer/)

### 14. What is `FutureOr<T>` and when would a function return it instead of `Future<T>`?

`FutureOr<T>` is a type that means either a `T` or a `Future<T>`. A function returns it when the result is sometimes ready at once and sometimes not, such as a cache hit versus a network fetch, so the fast path skips a trip through the event loop.

[Full answer →](https://irbisa.com/topic/async-futures/#q-60701)

### 15. Why does `catchError` here never run when `id` is empty, and how do you fix it?

```dart
Future<User> load(String id) {
  if (id.isEmpty) throw ArgumentError.value(id, 'id');
  return api.getUser(id);
}

void onTap(String id) {
  load(id).catchError((Object e) {
    log('failed: $e');
    return User.guest();
  });
}
```

`load` is not `async`, so the `throw` happens on the caller's stack before any Future exists. The exception leaves the `load(id)` expression itself, and `.catchError` is never even attached.

[Full answer →](https://irbisa.com/topic/async-futures/#q-60709)

### 16. Find the bug: when the device is offline, `loadProfile` throws instead of returning the cached profile.

```dart
Future<Profile> loadProfile(String id) async {
  try {
    return api.fetchProfile(id);
  } on NetworkException {
    return cache.read(id);
  }
}
```

`return api.fetchProfile(id)` hands back the Future without awaiting it, so the `try` block is left before the request fails. The error arrives later, outside the `try`: the `on NetworkException` branch never runs and the caller gets the exception instead of the cache.

[Full answer →](https://irbisa.com/topic/async-futures/#q-60717)

### 17. How do you add a timeout and retries to a Future?

`future.timeout(duration)` returns a new Future that fails with a `TimeoutException` if the original takes too long, or returns a fallback from `onTimeout`. Retries you write yourself or take from a package such as `retry`: a loop with a growing delay and a cap.

[Full answer →](https://irbisa.com/topic/async-futures/how-do-you-add-a-timeout-and-retries-to-a-future/)

### 18. How do you catch all uncaught errors in a Flutter app, and why does wrapping `runApp()` in try/catch not work?

Set two hooks in `main()`: `FlutterError.onError` for errors the framework catches in build, layout, paint and gestures, and `PlatformDispatcher.instance.onError` for uncaught async errors. A `try`/`catch` around `runApp()` only sees synchronous throws during that one call.

[Full answer →](https://irbisa.com/topic/async-futures/how-do-you-catch-all-uncaught-errors-in-a-flutter-app/)

### 19. What is a `Zone` in Dart, and what are zones used for?

A `Zone` is an execution context that Dart carries across async calls: every timer, microtask and `Future` callback runs in the zone that was current when it was scheduled. With a zone you can intercept uncaught errors, timers and `print`, or keep values shared by a whole async chain.

[Full answer →](https://irbisa.com/topic/async-futures/what-is-a-zone-in-dart/)

### 20. Dart Futures cannot be cancelled. How do you stop work the user has already navigated away from?

You cancel whatever is doing the work, not the Future: a Future is only a handle to a result. If the source cannot be stopped, you let it finish and ignore the result when it arrives.

[Full answer →](https://irbisa.com/topic/async-futures/#q-60702)

### 21. You store a Future in a field and await it in a try/catch a second later, yet the app still logs an unhandled exception. Why?

A Future reports its error as unhandled at the moment it completes if no listener is attached yet. Your `await` a second later attaches to a Future that has already sent the error to `PlatformDispatcher.onError`, so you see it both in your `catch` and in the crash log.

[Full answer →](https://irbisa.com/topic/async-futures/#q-60711)

### 22. Crash reports show a stack trace that ends at the event loop instead of the failing line. What loses the origin of an async error?

Any place that rethrows or wraps an error without its original `StackTrace`. The VM already stitches async frames together across `await`, so the trace usually breaks in your own `catch` blocks, `catchError` callbacks and Completers.

[Full answer →](https://irbisa.com/topic/async-futures/#q-60710)

### 23. Dart is single-threaded, so how can two async calls still race, and how do you serialize access to a shared resource?

Every `await` is a gap where other code runs, so two calls that read, await, then write can interleave even on one thread. The fix is to make the second caller wait for, or share, the first call's work instead of starting its own.

[Full answer →](https://irbisa.com/topic/async-futures/#q-706)
