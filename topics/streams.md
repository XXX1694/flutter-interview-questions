# Streams & Rx interview questions

Streams, StreamController, StreamBuilder, broadcast streams. Middle · 23 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/streams/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is the difference between a `Future` and a `Stream`, and when do you use each?

A `Future` delivers one result or one error, once; a `Stream` delivers any number of values and errors over time and may then finish. Use a `Future` for one-shot work and a `Stream` when values keep arriving.

[Full answer →](https://irbisa.com/topic/streams/what-is-the-difference-between-a-future-and-a-stream/)

### 2. What is a `Stream` in Dart, and how do single-subscription and broadcast streams differ?

A `Stream<T>` is an asynchronous sequence of events: data, errors and a final done. A single-subscription stream allows one listener for its whole life and buffers events until it arrives; a broadcast stream allows many listeners but drops events nobody is listening to.

[Full answer →](https://irbisa.com/topic/streams/what-is-a-stream-in-dart/)

### 3. What does this code print, and what changes if you remove `.broadcast()`?

```dart
import 'dart:async';

Future<void> main() async {
  final controller = StreamController<String>.broadcast();
  controller.add('hello');
  controller.stream.listen(print);
  controller.add('world');
  await controller.close();
}
```

It prints only `world`: a broadcast controller with no listeners discards `hello` on the spot. Without `.broadcast()` it prints `hello` and then `world`, because a single-subscription controller buffers events until its one listener arrives.

[Full answer →](https://irbisa.com/topic/streams/#q-60813)

### 4. What is the difference between `FutureBuilder` and `StreamBuilder`?

`FutureBuilder` waits for one `Future` and rebuilds when it completes; `StreamBuilder` subscribes to a `Stream` and rebuilds on every event until it closes. Both hand the builder an `AsyncSnapshot` with `connectionState`, `data` and `error`.

[Full answer →](https://irbisa.com/topic/streams/what-is-the-difference-between-futurebuilder-and-streambuilder/)

### 5. What does a `StreamController` give you, and how do you use it to turn a callback API (a sensor, a socket) into a `Stream`?

A `StreamController` pairs a sink you push into (`add`, `addError`, `close`) with a `stream` you hand out. To wrap a callback API, register the callback in `onListen`, forward each call with `add`, and unregister it in `onCancel`.

[Full answer →](https://irbisa.com/topic/streams/what-does-a-streamcontroller-give-you/)

### 6. What is a `StreamSubscription`, and how do you manage its lifecycle in a widget?

`StreamSubscription` is the handle `listen` returns: through it you pause, resume and cancel delivery. In a `State` you keep it in a field, create it in `initState` and cancel it in `dispose`, or the callback keeps firing after the widget is gone.

[Full answer →](https://irbisa.com/topic/streams/what-is-a-streamsubscription/)

### 7. When do you use `await for` instead of `listen` on a stream?

`await for` consumes events one at a time inside an `async` function and does not take the next event until the loop body finishes; `listen` registers a callback, returns at once and gives you a `StreamSubscription` to cancel later.

[Full answer →](https://irbisa.com/topic/streams/#q-802)

### 8. What does this code print, and in what order?

```dart
Stream<int> numbers() async* {
  print('start');
  yield 1;
  yield 2;
}

void main() {
  final stream = numbers();
  print('created');
  stream.listen(print);
  print('listened');
}
```

It prints `created`, `listened`, `start`, `1`, `2`. Calling an `async*` function only creates the stream; the body starts after someone listens, and even then in a later microtask, so the synchronous code after `listen` runs first.

[Full answer →](https://irbisa.com/topic/streams/#q-60814)

### 9. What does `StreamBuilder` do for you, and what do `connectionState` and the snapshot tell you?

`StreamBuilder` subscribes to a stream for you, rebuilds its `builder` on every event and cancels the subscription when the widget leaves the tree. Everything it knows arrives in an `AsyncSnapshot`.

[Full answer →](https://irbisa.com/topic/streams/what-does-streambuilder-do-for-you/)

### 10. Two widgets listen to the same stream and you get "Bad state: Stream has already been listened to". What is happening?

The stream is single-subscription: it allows exactly one listener for its whole life, and cancelling that listener does not free the slot. The second widget's `listen` is the one that throws.

[Full answer →](https://irbisa.com/topic/streams/#q-60803)

### 11. How do errors travel through a `Stream`, and what happens to an error nobody handles?

Errors are events: `addError`, or a `throw` inside an `async*` body, sends them down the same pipeline as data to the listener's `onError`. If the listener has no `onError`, the error goes to the zone's uncaught-error handler (in Flutter, `PlatformDispatcher.instance.onError`).

[Full answer →](https://irbisa.com/topic/streams/#q-803)

### 12. Find the bug: the progress bar reaches 100%, but the "Upload complete" message never appears.

```dart
Stream<double> upload(Uploader client, File file) {
  final progress = StreamController<double>();
  client
      .send(file, onProgress: (sent, total) => progress.add(sent / total))
      .catchError((Object e, StackTrace s) => progress.addError(e, s));
  return progress.stream;
}

Future<void> finish(Uploader client, File file) async {
  await for (final p in upload(client, file)) {
    setProgress(p);
  }
  showDone();
}
```

The `StreamController` is never closed, so the stream never sends done: after 100% the `await for` keeps waiting and `showDone()` never runs, nor does anything after `await finish(...)`, such as hiding a spinner or a `finally` block.

[Full answer →](https://irbisa.com/topic/streams/#q-60817)

### 13. What is a `StreamTransformer`, and how do you write your own stream operator without rxdart?

A `StreamTransformer<S, T>` turns one stream into another and is applied with `stream.transform(...)`; `utf8.decoder` and `LineSplitter` are transformers. For your own operator, `StreamTransformer.fromHandlers` covers per-event logic, and an extension method with `async*` covers stateful logic.

[Full answer →](https://irbisa.com/topic/streams/#q-60815)

### 14. How do you combine several streams: `merge`, `zip`, `combineLatest`?

`merge` forwards every event from every stream as it arrives; `zip` pairs the first event of each stream, then the second, and so on; `combineLatest` emits the latest value of every stream whenever any one of them emits.

[Full answer →](https://irbisa.com/topic/streams/#q-805)

### 15. What does rxdart add on top of `dart:async` (`BehaviorSubject`, `debounceTime`, `switchMap`)?

`rxdart` adds `BehaviorSubject` (a stream with a current value), `debounceTime` (wait for a pause) and `switchMap` (cancel the previous inner stream); all of them still return a normal `Stream`.

[Full answer →](https://irbisa.com/topic/streams/what-does-rxdart-add-on-top-of-dart-async-behaviorsubject-debouncetime/)

### 16. Your repository re-emits an identical list on every poll and the page rebuilds each time; you added `distinct()` and nothing changed: why?

A `List` (and any model without `==`) is compared by identity, so every freshly decoded poll result counts as a new value and `distinct()` lets it through. Compare by content with your own `equals` or give the elements value equality.

[Full answer →](https://irbisa.com/topic/streams/#q-60806)

### 17. You call `await feed.quotes.first` to read the current price and the call never returns: what did you assume that a `Stream` does not provide?

You assumed a stream has a current value. It does not: `first` subscribes and waits for the next event *after* that moment, so on a broadcast stream that already emitted the price you are waiting for the next one, which may never come.

[Full answer →](https://irbisa.com/topic/streams/#q-60807)

### 18. Sign-in success shows its `SnackBar` three times because it is fired inside the `builder` of a `StreamBuilder`: what rule is being broken?

The rule is that `builder` only draws: Flutter may call it any number of times, so a side effect like a SnackBar or navigation belongs in a subscription callback, not in the build.

[Full answer →](https://irbisa.com/topic/streams/#q-60804)

### 19. Find the bug: after switching between chats, messages from the chat you left keep appearing in the open one.

```dart
class ChatController {
  ChatController(this._repo);
  final ChatRepository _repo;
  final messages = ValueNotifier<List<Message>>(const []);
  StreamSubscription<Message>? _sub;
  void open(String chatId) {
    messages.value = const [];
    _sub = _repo
        .watch(chatId)
        .listen((m) => messages.value = [...messages.value, m]);
  }
  void dispose() {
    _sub?.cancel();
    messages.dispose();
  }
}
```

`open` overwrites `_sub` without cancelling the previous subscription, so every chat opened so far keeps listening and its messages land in the same list. `dispose` cancels only the last one; the others leak for as long as their streams live.

[Full answer →](https://irbisa.com/topic/streams/#q-60818)

### 20. How are streams used for state management in Flutter, and why do apps rarely keep state in a raw `StreamController`?

Streams model state as a sequence of values: the source emits a new immutable state and widgets rebuild through `StreamBuilder`. Bloc is built on this, but a raw stream has no current value, no replay for late widgets and no owner, so apps use Bloc, Riverpod or a `BehaviorSubject`.

[Full answer →](https://irbisa.com/topic/streams/how-are-streams-used-for-state-management-in-flutter/)

### 21. What is backpressure, and how do single-subscription and broadcast streams handle it?

Backpressure is a slow consumer making a faster producer wait. In Dart it works only for single-subscription streams whose producer actually waits: an `async*` generator suspends at `yield` while the listener is paused; a broadcast stream cannot pause its source, so a slow listener just buffers.

[Full answer →](https://irbisa.com/topic/streams/#q-806)

### 22. A WebSocket price feed goes quiet on a flaky mobile network, the stream never errors, and the UI shows a stale price forever: what do you add?

Add `stream.timeout` so that silence becomes an event: if no price arrives within the window, the pipeline gets a `TimeoutException` and the UI can show "stale" and reconnect. Nothing else in the pipeline can notice that events stopped.

[Full answer →](https://irbisa.com/topic/streams/#q-60805)

### 23. A test adds an event to a `StreamController`, asserts on the listener immediately, and nothing has run yet: is `sync: true` the fix?

No. Asynchronous delivery is the contract: `add` schedules the event and the listener runs in a later microtask, so the code after `add` always finishes first. `sync: true` hides the symptom by running arbitrary listener code in the middle of your own `add` call.

[Full answer →](https://irbisa.com/topic/streams/#q-60808)
