# Flutter в вебе и на десктопе: вопросы на собеседовании

Рендереры и wasm, отложенная загрузка, PWA, JS-интероп, окна десктопа, пробелы в плагинах. Senior · 20 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/flutter-web-desktop/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Как добавить поддержку веба или десктопа в существующий Flutter-проект и что при этом генерируется?

Выполнить `flutter create --platforms=web,macos,windows,linux .` в корне проекта. Команда добавит по папке на платформу с хост-проектом этой платформы и не тронет `lib/`; эти папки входят в ваш исходный код, их коммитят.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68817)

### 2. Какие ограничения у Flutter Web и когда он подходит?

Flutter web рисует весь UI в canvas, поэтому он хорош для продуктов-приложений за логином (дашбордов, внутренних инструментов, редакторов, веб-версии мобильного приложения) и плохо подходит там, где страница должна открываться мгновенно, индексироваться или вести себя как документ.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/what-are-the-limitations-of-flutter-web/)

### 3. Какие рендереры использует Flutter web сегодня (CanvasKit или skwasm) и что стало с HTML-рендерером?

Два, и оба представляют собой Skia, скомпилированную в WebAssembly: CanvasKit для сборки по умолчанию на JavaScript и skwasm для сборки с `--wasm`. HTML-рендерер на DOM объявили устаревшим во Flutter 3.27 и удалили в 3.29, так что лёгкого запасного варианта больше нет.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/which-renderers-does-flutter-web-use-today-canvaskit-or-skwasm/)

### 4. Тимлид прочитал, что Flutter компилируется в WebAssembly, и спрашивает, почему прод всё ещё отдаёт JavaScript. Что вы ответите?

Потому что `--wasm` включается явно, и даже тогда в сборке рядом с wasm лежит JavaScript-версия: `flutter.js` выбирает её по браузеру, и каждый, чей браузер не может запустить wasm-сборку, всё равно получает JS.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68802)

### 5. Пользователи две секунды смотрят на белую страницу, прежде чем появится веб-приложение. Что выполняется до первого кадра Flutter и как это сократить?

Загружается HTML, `flutter_bootstrap.js` выбирает сборку, скачиваются и компилируются `main.dart.js` и рендерер, инициализируется движок, и только потом `runApp` рисует. Всё, что вы `await`-ите в `main()` до `runApp`, добавляется сверху.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68803)

### 6. Админка импортирована через `deferred as`, но `main.dart.js` почти не похудел, а part-файл не появился. Почему?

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

dart2js выносит библиотеку в отдельный part-файл, только когда каждый путь к ней отложенный. Здесь `routes.dart` импортирует `admin_page.dart` обычным импортом, поэтому `AdminPage` и всё, до чего он дотягивается, остаются в основном бандле, и deferred-импорт ничего не отделяет.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68804)

### 7. На GitHub Pages под `/my-app/` веб-сборка показывает пустую страницу, и все ассеты отдают 404. Что исправляет `--base-href` и что ещё меняется?

`index.html` разрешает каждый относительный URL от своего `<base href>`, который по умолчанию равен `/`, поэтому приложение запрашивает `/main.dart.js` вместо `/my-app/main.dart.js`. Собирайте с `--base-href /my-app/`; значение должно начинаться и заканчиваться слешем.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68805)

### 8. Маркетинг говорит, что ни одна страница не появляется в Google, а любая расшаренная ссылка показывает один и тот же заголовок. Что с этим реально можно сделать?

Изнутри Flutter-приложения ничего не сделать. Контент нарисован в canvas, а на каждый маршрут отдаётся один и тот же статический `index.html`, поэтому краулеры находят мало текста, а сборщики превью читают один заголовок для любого URL.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/marketing-says-none-of-your-pages-show-up-in-google-and-every-shared-link/)

### 9. Как сделать Flutter-веб-приложение устанавливаемым PWA и добиться, чтобы пользователи действительно получали новую сборку после деплоя?

Сгенерированные `manifest.json` и иконки уже делают его устанавливаемым; офлайн-кэш и обновления остаются вашей заботой. Собственный кэширующий service worker Flutter объявлен устаревшим, так что какую сборку видит пользователь, решают ваши HTTP-заголовки кэша и тот воркер, который вы выкатите сами.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68807)

### 10. Каждый запрос из веб-сборки падает с «XMLHttpRequest error» или «Failed to fetch» без кода статуса, а на iOS всё работает. Что происходит?

Браузер заблокировал ответ раньше, чем его увидел Dart; почти всегда это CORS, иногда смешанный контент. Кода статуса нет, потому что ваш код ответа так и не получил, и никакая правка в Dart это не исправит: сервер должен разрешить ваш origin.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68816)

### 11. Хелпер импортирует `dart:html`, и wasm-сборка не компилируется. Чем это заменили и как сегодня вызывать JS-SDK из Dart?

`dart:html`, `dart:js`, `dart:js_util` и `package:js` относятся к устаревшему interop, и для dart2wasm их нет. DOM теперь берётся из `package:web`, а всё остальное из `dart:js_interop`; оба работают и под dart2js, и под dart2wasm.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68809)

### 12. Этот условный импорт работает в JavaScript-сборке, но под `--wasm` приложение молча использует заглушку. Почему?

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

Условие спрашивает, есть ли у цели компиляции `dart:html`, а у dart2wasm его нет. Третья ветка никогда не выбирается, заглушка спокойно компилируется, и ничего не падает: токен просто читается как `null`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68819)

### 13. Найдите баг: редактор работает на Android, iOS и macOS, но в релизной веб-сборке вместо тулбара виден серый прямоугольник.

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

`Platform` берётся из `dart:io`, который веб-компиляторы принимают, но не реализуют: `Platform.isMacOS` бросает `Unsupported operation: Platform._operatingSystem` прямо в `build`, и релизная сборка рисует серый `ErrorWidget` вместо тулбара.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68821)

### 14. Тот же экран плавно прокручивается на телефоне, но дёргается в браузере. Почему Flutter web медленнее и как найти и убрать эту стоимость?

В браузере ваш Dart выполняется как JavaScript или wasm в главном потоке страницы, а с CanvasKit там же идёт и растеризация, так что build, layout, paint и raster делят один поток, который на мобильных разделён надвое.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68820)

### 15. Маркетинговый сайт на React, и они хотят ваш Flutter-график на странице с обменом данными в обе стороны. Как его смонтировать и как общаться через границу?

Flutter web монтируется в тот элемент, который вы передали загрузчику как `hostElement`, а стороны обмениваются данными только через явный JS interop, без общего состояния, роутера или шины событий.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/the-marketing-site-is-react-and-they-want-your-flutter-chart-on-the-page/)

### 16. Найдите баг: после нескольких открытий и закрытий экрана оплаты каждый `postMessage` обрабатывается по несколько раз и появляется `setState() called after dispose()`.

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

Каждый `.toJS` оборачивает tear-off в новую JS-функцию, и `removeEventListener` получает функцию, которую `window` не видел, поэтому ничего не снимается. Закрытый экран оставляет свой слушатель: сообщение обрабатывается столько раз, сколько экран открывали, а мёртвые `State` вызывают `setState`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68822)

### 17. Экспорт в CSV на macOS пишет файл, а в веб-сборке не делает ровно ничего. Где именно вас останавливает браузер?

В вебе нет файловой системы. `dart:io` и `path_provider` там не работают, поэтому сохранение превращается в скачивание, а любое чтение начинается с файла, который пользователь сам отдал через пикер или перетаскивание.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68812)

### 18. Через месяц приложение выходит в вебе, а в pubspec сорок зависимостей. Как найти те, у которых нет веб-реализации, раньше, чем это сделает QA?

Проверяйте поддержку платформ как данные ещё до первой веб-сборки, потому что отсутствующая реализация проявляется тремя способами (упавшей сборкой, `MissingPluginException` на первом вызове или тихим бездействием), и громкий из них только первый.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68814)

### 19. Десктопная сборка открывается в размере по умолчанию из runner, без нормального меню, а Cmd+Q выбрасывает несохранённую работу. Где здесь фреймворк, а где плагин?

Окно почти не принадлежит Dart. Первое окно создаёт нативный runner в вашем же репозитории, меню и обработку выхода даёт API фреймворка, а менять окно в рантайме можно только пакетом.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68811)

### 20. Десктопное приложение надо выпускать мимо сторов, и оно должно само обновляться. Что требует каждая платформа, прежде чем пользователь его запустит?

Подписывайте и пакуйте под каждую ОС: подписанный MSIX или инсталлятор на Windows, подпись Developer ID плюс нотаризация на macOS, бандл, собранный на самой старой glibc и упакованный в `.deb`, Flatpak или AppImage на Linux. Обновлялки во Flutter нет, так что она на вас.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-web-desktop/#q-68815)
