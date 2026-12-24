# Flutter on Web & Desktop interview questions

Web renderers and wasm, deferred loading, PWA, JS interop, desktop windowing, plugin gaps. Senior · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/flutter-web-desktop/)** · [All Flutter topics](../README.md#all-topics)

### 1. How do you add web or desktop support to an existing Flutter project, and what does that generate?

Run `flutter create --platforms=web,macos,windows,linux .` in the project root. It adds one folder per platform with that platform's host project and leaves `lib/` alone; those folders are source you own and commit.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68817)

### 2. What are the limitations of Flutter Web, and when is it a good fit?

Flutter web paints the whole UI into a canvas, so it fits app-like products behind a login (dashboards, internal tools, editors, a web companion to a mobile app) and fits badly where a page must load instantly, be indexed or behave like a document.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/what-are-the-limitations-of-flutter-web/)

### 3. Which renderers does Flutter web use today (CanvasKit or skwasm), and what happened to the HTML renderer?

Two, both Skia compiled to WebAssembly: CanvasKit for the default JavaScript build and skwasm for the `--wasm` build. The DOM-based HTML renderer was deprecated in Flutter 3.27 and removed in 3.29, so there is no lightweight fallback any more.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/which-renderers-does-flutter-web-use-today-canvaskit-or-skwasm/)

### 4. Your lead read that Flutter compiles to WebAssembly and asks why the production build still ships JavaScript. What do you tell them?

Because `--wasm` is opt-in, and even then the output holds a JavaScript build beside the wasm one: `flutter.js` picks per browser, so every user whose browser cannot run the wasm build still gets JS.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68802)

### 5. Users stare at a white page for two seconds before the web app appears. What runs before the first Flutter frame, and how do you shorten it?

The HTML loads, `flutter_bootstrap.js` picks a build, `main.dart.js` and the renderer download and compile, the engine initialises, and only then does `runApp` paint. Everything you `await` in `main()` before `runApp` is added on top.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68803)

### 6. The admin console is imported with `deferred as`, yet `main.dart.js` barely shrank and no part file appeared. Why?

```dart
// main.dart
import 'admin/admin_page.dart' deferred as admin;
import 'routes.dart';

Future<Widget> openAdmin() async {
  await admin.loadLibrary();
  return admin.AdminPage();
}

// routes.dart: imported eagerly by main.dart
import 'package:flutter/material.dart';
import 'admin/admin_page.dart';

final routes = <String, WidgetBuilder>{
  '/': (_) => const HomePage(),
  '/admin': (_) => const AdminPage(),
};
```

dart2js moves a library into its own part file only when every path to it is deferred. Here `routes.dart` imports `admin_page.dart` eagerly, so `AdminPage` and everything it reaches stay in the main bundle and the deferred import splits nothing.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68804)

### 7. Deployed to GitHub Pages under `/my-app/`, the web build shows a blank page and every asset 404s. What does `--base-href` fix, and what else changes?

`index.html` resolves every relative URL against its `<base href>`, which defaults to `/`, so the app requests `/main.dart.js` instead of `/my-app/main.dart.js`. Build with `--base-href /my-app/`; the value must start and end with a slash.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68805)

### 8. Marketing says none of your pages show up in Google and every shared link previews the same title. What can you actually do about that?

Nothing from inside the Flutter app. The content is drawn into a canvas and every route is served the same static `index.html`, so crawlers find little text and link scrapers read one title for every URL.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/marketing-says-none-of-your-pages-show-up-in-google-and-every-shared-link/)

### 9. How do you make a Flutter web app an installable PWA, and make sure users actually get the new build after a deploy?

The generated `manifest.json` and icons already make it installable; offline caching and updates are yours. Flutter's own caching service worker is deprecated, so which build a user runs is decided by your HTTP cache headers and whatever worker you ship.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68807)

### 10. Every request from the web build fails with "XMLHttpRequest error" or "Failed to fetch" and no status code, while iOS works. What is going on?

The browser blocked the response before Dart could see it (almost always CORS, sometimes mixed content). There is no status code because your code never received a response, and no Dart change fixes it: the server has to allow your origin.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68816)

### 11. A helper imports `dart:html` and the wasm build refuses to compile. What replaced it, and how do you call a JS SDK from Dart today?

`dart:html`, `dart:js`, `dart:js_util` and `package:js` are the legacy interop and do not exist for dart2wasm. The DOM now comes from `package:web`, and everything else from `dart:js_interop`; both work under dart2js and dart2wasm.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68809)

### 12. This conditional import works in the JavaScript build, but under `--wasm` the app silently runs the stub. Why?

```dart
// storage.dart
import 'storage_stub.dart'
    if (dart.library.io) 'storage_io.dart'
    if (dart.library.html) 'storage_web.dart';

// storage_web.dart
import 'package:web/web.dart' as web;

String? readToken() => web.window.localStorage.getItem('token');

// storage_stub.dart
String? readToken() => null;
```

The condition asks whether the compilation target has `dart:html`, and dart2wasm does not have it. The third branch is never chosen, the stub compiles cleanly, and nothing fails: the token simply reads as `null`.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68819)

### 13. Find the bug: the editor works on Android, iOS and macOS, but in the web release build the toolbar is just a grey box.

```dart
import 'dart:io' show Platform;
import 'package:flutter/material.dart';

class EditorToolbar extends StatelessWidget {
  const EditorToolbar({super.key, required this.onSave});
  final VoidCallback onSave;

  @override
  Widget build(BuildContext context) {
    final desktop = Platform.isMacOS || Platform.isWindows || Platform.isLinux;
    return Row(children: [
      IconButton(icon: const Icon(Icons.save), onPressed: onSave),
      if (desktop)
        Text(Platform.isMacOS ? 'Cmd+S' : 'Ctrl+S'),
    ]);
  }
}
```

`Platform` comes from `dart:io`, which the web compilers accept but do not implement: `Platform.isMacOS` throws `Unsupported operation: Platform._operatingSystem` inside `build`, and a release build paints the grey `ErrorWidget` instead of the toolbar.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68821)

### 14. The same screen scrolls smoothly on a phone but janks in the browser. Why is Flutter web slower, and how do you find and fix the cost?

In the browser your Dart runs as JavaScript or wasm on the page's main thread, and with CanvasKit the rasterizing happens there too, so build, layout, paint and raster share one thread that mobile splits in two.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68820)

### 15. The marketing site is React and they want your Flutter chart on the page with data flowing both ways. How do you mount it and talk across the boundary?

Flutter web mounts into whatever element you pass the loader as `hostElement`, and the two sides exchange data only through explicit JS interop: no shared state, router or event bus.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/the-marketing-site-is-react-and-they-want-your-flutter-chart-on-the-page/)

### 16. Find the bug: after opening and closing the payment screen a few times, each `postMessage` is handled several times and `setState() called after dispose()` appears.

```dart
class _PaymentFrameState extends State<PaymentFrame> {
  String _status = 'waiting';
  void _onMessage(web.MessageEvent e) {
    if (e.origin == payOrigin) setState(() => _status = '${e.data.dartify()}');
  }
  @override
  void initState() {
    super.initState();
    web.window.addEventListener('message', _onMessage.toJS);
  }
  @override
  void dispose() {
    web.window.removeEventListener('message', _onMessage.toJS);
    super.dispose();
  }
}
```

Every `.toJS` call wraps the tear-off in a new JS function, so `removeEventListener` gets a function the window never saw and removes nothing. Each closed screen leaves its listener behind: a message runs once per screen ever opened, and dead `State`s call `setState`.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68822)

### 17. Export to CSV writes the file on macOS and does nothing at all in the web build. Where exactly does the browser stop you?

There is no filesystem on the web. `dart:io` and `path_provider` do not work there, so a save is a download and every read starts from a file the user handed you through a picker or a drop.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68812)

### 18. The app ships on web next month and pubspec has forty dependencies. How do you find the ones with no web implementation before QA does?

Audit platform support as data before the first web build, because a missing implementation shows up three ways (a failed build, a `MissingPluginException` on the first call, or a silent no-op), and only the first one is loud.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68814)

### 19. The desktop build opens at the runner's default size, has no real menu bar, and Cmd+Q throws away unsaved work. What is framework and what is a plugin?

Very little of the window is Dart. The first window is created by the native runner in your own repo, menus and exit handling are framework APIs, and changing the window at run time needs a package.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68811)

### 20. You have to ship the desktop app outside any store and it must update itself. What does each platform demand before a user can double-click it?

Sign and package per OS: a signed MSIX or installer on Windows, Developer ID signing plus notarization on macOS, a bundle built on the oldest glibc and wrapped as `.deb`, Flatpak or AppImage on Linux. Flutter ships no updater, so that is yours.

[Full answer →](https://irbisa.com/topic/flutter-web-desktop/#q-68815)
