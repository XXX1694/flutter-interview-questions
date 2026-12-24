# Isolates & True Concurrency interview questions

Isolate.run, spawn, ports, message copying, worker pools, TransferableTypedData, DevTools. Senior · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/dart-isolates/)** · [All Flutter topics](../README.md#all-topics)

### 1. How do `ReceivePort` and `SendPort` let two isolates talk, and why is that safer than threads sharing memory?

Each isolate has its own heap and event loop, so no object is ever shared mutably; two isolates talk only by sending copied messages through ports. A `ReceivePort` is the inbox, its `sendPort` is the address you give the other side.

[Full answer →](https://irbisa.com/topic/dart-isolates/how-do-receiveport-and-sendport-let-two-isolates-talk/)

### 2. Is Flutter single-threaded? Which threads does a Flutter app run, and which one executes your Dart code?

Not quite: the engine uses several threads, but your Dart code runs on exactly one, the root isolate. Since Flutter 3.29 on Android and iOS that is the platform main thread; the raster thread draws on the GPU and spawned isolates run on other threads.

[Full answer →](https://irbisa.com/topic/dart-isolates/is-flutter-single-threaded-which-threads-does-a-flutter-app-run-and-which-one/)

### 3. What is the difference between `compute()`, `Isolate.run()` and `Isolate.spawn()`, and when do you need `spawn`?

`compute` and `Isolate.run` are one-shot helpers: start a worker, run one function, return one result, exit; on native platforms Flutter's `compute` simply calls `Isolate.run`. `Isolate.spawn` is the low-level primitive that gives you a long-lived isolate you talk to through ports.

[Full answer →](https://irbisa.com/topic/dart-isolates/what-is-the-difference-between-compute-isolate-run-and-isolate-spawn/)

### 4. Find the bug: the loading spinner freezes for half a second when the report arrives, even though `load` is `async`.

```dart
class ReportRepository {
  ReportRepository(this._api);
  final ReportApi _api;

  Future<Report> load() async {
    final body = await _api.fetchReport(); // ~8 MB of JSON
    return _parse(body);
  }

  Future<Report> _parse(String body) async {
    final json = await Future(() => jsonDecode(body) as Map<String, dynamic>);
    return Report.fromJson(json);
  }
}
```

`Future(() => ...)` moves nothing off the UI isolate: it only queues the callback on the same event loop, so `jsonDecode` and `fromJson` still run there as one long event and every frame waits for them. Run the parse in `Isolate.run`.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66318)

### 5. What does this code print, and why doesn't the worker see the value the main isolate set?

```dart
import 'dart:isolate';

int counter = 0;

Future<void> main() async {
  counter = 7;
  final fromWorker = await Isolate.run(() {
    counter += 100;
    return counter;
  });
  print(fromWorker);
  print(counter);
}
```

It prints `100` and then `7`. Every isolate gets its own fresh copy of every top-level and static variable, so the worker starts from the initializer `0`, adds 100 to its own copy, and the main isolate's `counter` never changes.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66307)

### 6. This `Isolate.run` call inside a `State` throws "object is unsendable": what is it actually trying to send?

```dart
class _ReportPageState extends State<ReportPage> {
  final _scroll = ScrollController();
  String _raw = '';
  List<OrderRow> _rows = const [];

  Future<void> _parse() async {
    final rows = await Isolate.run(() => parseRows(_raw));
    setState(() => _rows = rows);
  }

  // build() omitted
}
```

The whole `State`. `_raw` is really `this._raw`, so the closure captures `this`, and sending it deep-copies the State, its element, the widget tree and the `ScrollController`, until the VM reaches a native resource it cannot copy and throws.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66302)

### 7. This worker handshake throws "Bad state: Stream has already been listened to". What is wrong, and how should the handshake look?

```dart
Future<SendPort> startWorker() async {
  final fromWorker = ReceivePort();
  await Isolate.spawn(workerMain, fromWorker.sendPort);

  final toWorker = await fromWorker.first as SendPort;
  fromWorker.listen((reply) => handleReply(reply));
  return toWorker;
}

void workerMain(SendPort toMain) {
  final inbox = ReceivePort();
  toMain.send(inbox.sendPort);
  inbox.listen((job) => toMain.send(process(job)));
}
```

A `ReceivePort` is a single-subscription stream: `first` subscribes, takes one message and cancels, which also closes the port, so the second `listen` throws. Listen once and treat the first message (the worker's `SendPort`) as the handshake.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66304)

### 8. An exception inside a spawned isolate never reaches your `try`/`catch` and the screen spins forever: where did that error go?

It killed the worker and was printed to the console. An uncaught error never crosses into the isolate that spawned it, so the reply you `await` never arrives; that is the spinner.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66305)

### 9. You call `isolate.kill()` on a worker stuck in a two-second loop and it finishes the loop anyway: what does `kill` actually promise?

`kill()` defaults to `priority: Isolate.beforeNextEvent`: stop when control next returns to the event loop. A synchronous loop is one single event, so the worker finishes it first; `Isolate.immediate` interrupts it mid-loop.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66306)

### 10. Find the bug: every time the user opens and leaves the scan screen, the app's memory and CPU use climb and never come back down.

```dart
class _LiveScanState extends State<LiveScan> {
  final _results = ReceivePort();
  final _search = TextEditingController();
  int _found = 0;
  @override
  void initState() {
    super.initState();
    _results.listen((msg) => setState(() => _found = msg as int));
    Isolate.spawn(scanFolder, _results.sendPort, debugName: 'scanner');
  }
  @override
  void dispose() {
    _search.dispose();
    super.dispose();
  }
}
```

`dispose` never closes `_results` or kills the worker, so every visit leaves a scanner isolate running and an open port whose listener keeps the dead `State` alive and calls `setState` on it. Close the port and kill the isolate in `dispose`.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66319)

### 11. What does `SendPort.send` do with your object, and why is a 40 MB `Uint8List` far slower to send than a 40 MB `String`?

`send` deep-copies the whole object graph synchronously, on the sending isolate. Deeply immutable values (strings, numbers, booleans, `null`, constants) are shared instead of copied, so the string costs almost nothing while the byte array is a full memory copy.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66303)

### 12. What is an isolate group, and how does `Isolate.exit` return a big result without copying it?

Since Dart 2.15, `Isolate.spawn` creates the new isolate in the caller's isolate group: the isolates share the loaded program and one managed heap, though each sees only its own objects. Because the heap is shared, `Isolate.exit` can hand its last message over instead of copying it.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66312)

### 13. What does `TransferableTypedData` actually save you, and when is a plain `send` of a `Uint8List` just as good?

It makes each send a constant-time handover of an off-heap buffer, but `TransferableTypedData.fromList` copies the bytes once when you create it. For a single hop that is the same one copy a plain `send` makes, so the gain comes from several hops or a `spawnUri` boundary.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66311)

### 14. You call `Isolate.run` for every list row and the grid still stutters: when does a long-lived worker beat spawning per task?

When the work per call is small compared with what a spawn costs and throws away. Each `Isolate.run` starts an isolate, copies the captured inputs and discards everything warm; a long-lived worker pays the startup once and keeps its caches.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66309)

### 15. An export takes thirty seconds and needs a progress bar and a working Cancel button: how do you get both out of a spawned isolate?

Progress is a `SendPort` the worker writes to as it goes. Cancel is a message the worker must check for, because nothing outside an isolate can interrupt a running Dart loop except killing it.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66314)

### 16. One 40-megapixel image ties up your thumbnail pool and the whole grid stops: how do you size and schedule that pool?

Size the pool from `Platform.numberOfProcessors` and the memory budget, and let each worker pull the next job from one shared queue when it goes idle. Assigning jobs to workers up front is exactly what lets one huge image block the jobs queued behind it.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66310)

### 17. `compute()` on Flutter web returns the right answer and still freezes the tab for two seconds: what is it doing there?

The web has no Dart isolates. Flutter's web `compute` is just `await null;` followed by `return callback(message);`: one microtask yield, then your function on the browser's main thread.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66313)

### 18. Memory keeps growing while your export worker runs, yet the CPU profiler shows an idle app: how do you profile a spawned isolate?

DevTools inspects one isolate at a time: the CPU profiler, the debugger and heap snapshots all follow the isolate picked in the isolate selector, which defaults to the main one. Your worker's work and memory are simply not on screen until you select it.

[Full answer →](https://irbisa.com/topic/dart-isolates/#q-66315)
