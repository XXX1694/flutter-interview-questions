# Add-to-App & Native Integration interview questions

FlutterEngine, multiple engines, embedding Flutter in an existing iOS or Android app, Pigeon, plugin vs FFI, size and startup. Senior · 16 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/flutter-add-to-app/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is add-to-app, and how is a Flutter module created with `flutter create -t module` different from a Flutter app?

Add-to-app embeds Flutter screens into an existing Android or iOS app instead of rewriting it. A module is a Flutter project built as a library for that host: it has no real app shell of its own, and its `.android` and `.ios` folders are generated wrappers you never edit.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/what-is-add-to-app-and-how-is-a-flutter-module-created-with-flutter-create-t/)

### 2. What is the difference between a `FlutterEngine` and the `FlutterActivity` or `FlutterViewController` that shows it?

The `FlutterEngine` runs your Dart code: the isolate, the channels, the plugins and the renderer. `FlutterActivity`, `FlutterFragment` and `FlutterViewController` are only native containers that give an engine a surface to draw on and pass it input and lifecycle events.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/what-is-the-difference-between-a-flutterengine-and-the-flutteractivity/)

### 3. How do you add a Flutter module to an existing iOS app: SwiftPM, CocoaPods or prebuilt frameworks?

Today the documented route is Swift Package Manager: `flutter build swift-package --platform ios` generates a local package that you link in Xcode. CocoaPods (`podhelper.rb`) and `flutter build ios-framework` xcframeworks still work but are legacy.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/how-do-you-add-a-flutter-module-to-an-existing-ios-app/)

### 4. How do you add a Flutter module to an existing Android app (as a source dependency or as AARs), and what does each cost?

Either include the module's Gradle project in the host build (`include_flutter.groovy`, then `implementation(project(":flutter"))`), or publish AARs with `flutter build aar` into a local Maven repository and depend on them like any other library.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/how-do-you-add-a-flutter-module-to-an-existing-android-app-as-a-source/)

### 5. When do you embed Flutter on Android as a `FlutterActivity`, a `FlutterFragment` or a bare `FlutterView`?

`FlutterActivity` for a full-screen Flutter flow, because it needs the least code; `FlutterFragment` when Flutter is part of a native screen, such as one tab; a bare `FlutterView` only when neither fits, because then you wire the lifecycle yourself.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/when-do-you-embed-flutter-on-android-as-a-flutteractivity-a-flutterfragment/)

### 6. Who registers plugins when you create a `FlutterEngine` yourself, and which plugins break in add-to-app?

On Android a new `FlutterEngine` registers every plugin automatically, via `GeneratedPluginRegistrant`; on iOS nothing is automatic, so you call `GeneratedPluginRegistrant.register(with:)` on each engine you run. Plugins break where they assume the host is a Flutter app.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/#q-71906)

### 7. How does the native host tell the Flutter module which screen to open and with what data, on the first start and on later visits?

Before the engine runs, set its initial route or pick a Dart entrypoint and pass it arguments. Once the engine is running those are already consumed, so later visits push a route or call a typed API on the engine's messenger.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/#q-71907)

### 8. Find the bug: after the cart moved into the app as a Flutter module, this code locks the session every time the user goes back to a native screen.

```dart
class SessionGuard with WidgetsBindingObserver {
  SessionGuard(this.auth) {
    WidgetsBinding.instance.addObserver(this);
  }

  final AuthService auth;

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    // the user left the app: ask for Face ID when they come back
    if (state == AppLifecycleState.paused) auth.lock();
  }
}
```

In add-to-app, `AppLifecycleState` describes the Flutter view, not the app. When the user leaves the Flutter screen for a native one, the engine reports `paused`, and `detached` once the view is gone, although the app never left the foreground.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/#q-71908)

### 9. Find the bug: every time the user opens Profile there is a blank pause, and the Flutter screen has forgotten everything from the last visit.

```swift
@MainActor
final class ProfileCoordinator {
    func showProfile(userId: String, from host: UIViewController) {
        let engine = FlutterEngine(name: "profile")
        engine.run(withEntrypoint: nil, initialRoute: "/profile/\(userId)")
        GeneratedPluginRegistrant.register(with: engine)

        let flutterVC = FlutterViewController(engine: engine, nibName: nil, bundle: nil)
        flutterVC.modalPresentationStyle = .fullScreen
        host.present(flutterVC, animated: true)
    }
}
```

`showProfile` creates and boots a brand-new `FlutterEngine` on every tap, so each visit pays the full engine start before the first frame and begins with an empty Dart heap. Create one engine up front, run it once and reuse it for every visit.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/#q-71909)

### 10. How do you debug and hot reload the Flutter part when the app is launched from Xcode or Android Studio as a native app?

Run the host app in debug from Xcode or Android Studio, then run `flutter attach` in the module directory: it finds the running engine's Dart VM service and gives you hot reload, hot restart, DevTools and Dart breakpoints.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/#q-71910)

### 11. Your app shows Flutter in several places at once: a tab, a card, a full-screen flow. Why use `FlutterEngineGroup`, and what can those engines share?

Engines spawned from one `FlutterEngineGroup` share the loaded AOT code, fonts and GPU context, so each extra engine costs far less memory and starts faster than an independent one. They share no Dart state: each runs its own isolate with its own heap, statics and plugin instances.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/#q-71911)

### 12. A user goes native → Flutter → native → Flutter. Who owns navigation and the Back gesture across that boundary?

The host owns the stack between screens and Flutter owns the stack inside its own view. Each Flutter screen lives in a native container on the host's stack, and Back first pops Flutter's inner routes, then closes the container.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/#q-71912)

### 13. How do you design the API between a native host and a Flutter module so two teams can change it safely?

Treat it as a versioned contract: define it once in a Pigeon file, generate Kotlin, Swift and Dart from it, keep it small and coarse-grained, and make the host the owner of shared state such as the session.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/how-do-you-design-the-api-between-a-native-host-and-a-flutter-module-so-two/)

### 14. The host already ships a C++ core and a Kotlin/Swift SDK. How should the Flutter module call each: Pigeon, `dart:ffi`, `ffigen` or `jnigen`?

Call the C++ core through `dart:ffi`: it is the same code on both platforms and needs no serialisation. Call the platform SDKs through Pigeon by default, and consider `jnigen` or `ffigen` bindings only for wide, synchronous APIs whose threading you control.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/the-host-already-ships-a-c-core-and-a-kotlin-swift-sdk/)

### 15. What does adding a Flutter module cost the host app in download size and start-up time, and how do you keep that cost down?

Size: the engine plus your AOT-compiled Dart, assets and plugins, several megabytes per CPU architecture. Time: nothing until an engine starts, then often a few hundred milliseconds to load it and run `main`, paid when the screen opens or earlier through pre-warming.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/#q-71915)

### 16. You are asked to migrate a large native app to Flutter screen by screen. How would you plan the add-to-app rollout?

Start with a self-contained flow that has few links into the rest of the app, put the build pipeline, a thin host API and an engine strategy in place first, keep the host as owner of auth, navigation and app-wide state, and grow Flutter's share until inverting the hosting is cheaper.

[Full answer →](https://irbisa.com/topic/flutter-add-to-app/#q-71916)
