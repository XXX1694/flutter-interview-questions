# Platform Channels interview questions

MethodChannel, EventChannel, plugin development, FFI. Senior · 24 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/platform-channels/)** · [All Flutter topics](../README.md#all-topics)

### 1. How do platform channels work (`MethodChannel`, `EventChannel`, `BasicMessageChannel`), and are the calls synchronous?

A platform channel is a named, asynchronous message pipe between Dart and the host platform: Dart encodes a message with a codec, the engine hands it to the native handler registered under the same name, and the reply comes back as a `Future`.

[Full answer →](https://irbisa.com/topic/platform-channels/how-do-platform-channels-work-methodchannel-eventchannel-basicmessagechannel/)

### 2. What is `EventChannel` and when do you use it instead of `MethodChannel`?

`EventChannel` carries a continuous stream of events from native to Dart. Use it when the platform pushes values over time, and `MethodChannel` when Dart asks once and gets one answer.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-1801)

### 3. How should you handle errors across a platform channel?

The native side answers with an error instead of a value (`result.error(code, message, details)`), and Dart receives a `PlatformException` whose `code` it can branch on.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-1804)

### 4. Dart throws a type error casting a channel result to `Map<String, dynamic>`, and Kotlin crashes casting a timestamp to `Int`. What is going on?

Both crashes assert a type the standard codec never promised: Dart receives `Map<Object?, Object?>`, and Kotlin receives `Integer` or `Long` depending on the value, so read values as `Object?` and `Number` and convert them yourself.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61804)

### 5. Which types can cross a platform channel, and how do you send your own objects?

The standard codec carries `null`, `bool`, `int`, `double`, `String`, typed data such as `Uint8List` and `Float64List`, and `List` and `Map` of those. Your own class must become one of them: a map, bytes, or a type you teach the codec.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61811)

### 6. What is Pigeon and why use it over hand-written `MethodChannel` code?

Pigeon is a code generator: you describe the interface once in Dart, and it writes matching, typed Dart, Kotlin and Swift (or C++, Objective-C) that talk over an ordinary channel.

[Full answer →](https://irbisa.com/topic/platform-channels/what-is-pigeon-and-why-use-it-over-hand-written-methodchannel-code/)

### 7. How do you request runtime permissions such as camera or location in a Flutter app?

Declare the permission in each platform's config, then request it at runtime at the moment the feature needs it (usually with `permission_handler`), and handle granted, denied and permanently denied as different cases.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61813)

### 8. You add a plugin, run the app, and every call throws `MissingPluginException`. How do you work out why?

It means the message reached the platform and nobody there had registered a handler for that channel name, so the platform answered "not implemented".

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61802)

### 9. Some Dart calls to this Android handler never complete, and others crash the app. What is wrong?

```kotlin
override fun onMethodCall(call: MethodCall, result: MethodChannel.Result) {
    when (call.method) {
        "readFile" -> scope.launch(Dispatchers.IO) {
            val path = call.argument<String>("path")!!
            result.success(File(path).readText())
        }
        "clearCache" -> {
            cacheDir.deleteRecursively()
            result.success(null)
            result.success(true)
        }
        "ping" -> if (connected) result.success("pong")
    }
}
```

Every call must get exactly one reply on every path, and this handler breaks that rule four ways: a failure path with no reply, a double reply, a conditional reply and no fallback branch.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61814)

### 10. Find the bug: the inbox badge stops updating as soon as a chat is opened, and after the chat is closed no screen receives pushes at all.

```dart
class PushListener {
  PushListener(this.onMessage) {
    _channel.setMethodCallHandler((call) async {
      if (call.method == 'onMessage') onMessage(call.arguments as String);
    });
  }

  static const _channel = MethodChannel('com.example/push');
  final void Function(String text) onMessage;

  void dispose() => _channel.setMethodCallHandler(null);
}

// InboxBadge and ChatScreen each create one in initState
// and call dispose() in their own dispose()
```

A channel name has exactly one Dart handler: each `setMethodCallHandler` replaces the previous one, so the chat's listener silently evicts the badge's, and the chat's `dispose()` then sets it to `null`, leaving nobody to receive pushes.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61818)

### 11. Each time this screen rebuilds, the native log shows `onCancel` then `onListen`, and readings pause. Why?

```dart
class HeartRate extends StatelessWidget {
  const HeartRate({super.key, required this.unit});
  final String unit;

  static const _channel = EventChannel('com.example/heart_rate');

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<int>(
      stream: _channel.receiveBroadcastStream().cast<int>(),
      builder: (context, snap) => Text('${snap.data ?? '--'} $unit'),
    );
  }
}
```

`build` creates a new stream on every rebuild. `StreamBuilder` sees a different stream object, cancels the old subscription and subscribes to the new one, so native gets `onCancel` followed by `onListen` and restarts the sensor each time.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61815)

### 12. Find the bug: after the user leaves the run screen, the location indicator stays on and the battery keeps draining.

```dart
class _RunMapState extends State<RunMap> {
  static const _location = EventChannel('com.example/location');
  late final StreamSubscription<Object?> _sub;
  Map<Object?, Object?>? _last;

  @override
  void initState() {
    super.initState();
    _sub = _location.receiveBroadcastStream().listen((event) {
      setState(() => _last = event as Map<Object?, Object?>);
    });
  }

  @override
  Widget build(BuildContext context) => Text('${_last?['lat']}, ${_last?['lng']}');
}
```

The subscription is never cancelled: there is no `dispose`, so after the screen closes the stream still has a listener, native never receives `onCancel`, and GPS keeps running; and every new fix calls `setState` on a disposed `State`.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61819)

### 13. An accelerometer `EventChannel` at 200 Hz makes the UI hitch, and the values lag further behind the longer the screen is open. Where is the problem?

Lag that keeps growing means something accumulates: events queue faster than the UI isolate drains them, or your code does work per event that grows with time. Every event already pays for encoding, a thread hop and a turn of the Dart event loop.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61807)

### 14. How do you build a Flutter plugin from scratch, and when do you split it into a federated plugin?

Run `flutter create --template=plugin --platforms=android,ios` for a Dart API, native code and an `example/` app; split into a federated plugin only when platforms are owned or released separately.

[Full answer →](https://irbisa.com/topic/platform-channels/how-do-you-build-a-flutter-plugin-from-scratch/)

### 15. Which threads do platform channel calls run on, and how do you keep a slow native handler from freezing the UI?

For Dart a channel call is always asynchronous, but the native handler runs on the platform main thread by default. Since Flutter 3.29 that is also the thread running your Dart UI code on Android and iOS, so a slow handler stalls frames directly.

[Full answer →](https://irbisa.com/topic/platform-channels/which-threads-do-platform-channel-calls-run-on/)

### 16. A feature runs a C++ filter on every camera frame and also shows the system photo permission dialog. What goes over `dart:ffi` and what over a channel?

The filter goes over FFI and the permission over a channel. FFI is a direct synchronous call into C with no serialisation, which suits hot pure computation; a channel reaches Kotlin and Swift, which you need for system UI and Activity-bound APIs.

[Full answer →](https://irbisa.com/topic/platform-channels/a-feature-runs-a-c-filter-on-every-camera-frame-and-also-shows-the-system-photo/)

### 17. Native decodes a 12-megapixel photo and returns raw pixels over a `MethodChannel`; the app stutters and sometimes runs out of memory. What do you change?

Stop moving pixels across the boundary. Every channel message is copied on both sides, and the native handler decodes on the platform main thread by default.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61806)

### 18. How do you call platform code from a background isolate?

A channel needs a `BinaryMessenger`, and only the root isolate has one. A channel used in a spawned isolate fails until you lend it the root's messenger with `BackgroundIsolateBinaryMessenger.ensureInitialized(token)`.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-1806)

### 19. A designer wants a native map inside a Flutter screen. How do platform views work, and what do they cost?

A platform view embeds a real native view (a map, a WebView, an ad) in the widget tree through `AndroidView` or `UiKitView`. The price is that the engine must combine two rendering systems in every frame.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61801)

### 20. Your Android plugin needs the Activity to request a permission. How do you get it without leaking it?

The Activity arrives through the `ActivityAware` callbacks, and the rule that stops the leak is simple: hold it only between attach and detach.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61803)

### 21. How do you run Dart code in the background on Android and iOS (a periodic sync, a background fetch, location tracking)?

Flutter has no background scheduler of its own: the OS wakes the app through its own API (`WorkManager` on Android, `BGTaskScheduler` on iOS), and a plugin starts a headless Flutter engine that runs a top-level Dart entry point.

[Full answer →](https://irbisa.com/topic/platform-channels/how-do-you-run-dart-code-in-the-background-on-android-and-ios-a-periodic-sync/)

### 22. How do you add Flutter to an existing native app, and why do you pre-warm and cache a `FlutterEngine`?

You build the Flutter part as a module that the native app consumes as a library, and show it through `FlutterActivity`, `FlutterFragment` or `FlutterViewController`. Each is backed by a `FlutterEngine`, and starting that engine is the expensive part.

[Full answer →](https://irbisa.com/topic/platform-channels/how-do-you-add-flutter-to-an-existing-native-app/)

### 23. A cold start from a notification tap loses the payload: native calls `invokeMethod` and Dart never hears it. Why, and what do you ship instead?

At that moment no Dart handler exists on the channel yet, so the message goes into the engine's channel buffer, which holds one message per channel by default and drops the rest with a warning.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61808)

### 24. A C library reports progress by calling your callback from its own worker thread. How do you deliver that into Dart without crashing the process?

Use `NativeCallable.listener`. It is the only callback form that may be invoked from a thread the Dart isolate does not own.

[Full answer →](https://irbisa.com/topic/platform-channels/#q-61809)
