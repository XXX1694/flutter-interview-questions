# Изображения, видео и камера: вопросы на собеседовании

Пайплайн изображений, ImageCache, декодирование, video_player, камера, аудио, EXIF, превью. Middle · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/flutter-media/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Как Flutter выбирает между версиями ассета 1x, 2x и 3x и что пойдёт не так, если положить только одну?

`AssetImage` находит в манифесте ассетов все варианты пути, выбирает тот, чей коэффициент папки (`2.0x`, `3.0x`) ближе всего к device pixel ratio экрана, и выставляет картинке `scale`, поэтому она занимает одинаковый логический размер на любом экране.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68905)

### 2. Как показать SVG во Flutter и почему виджет `Image` не умеет его отображать?

Через пакет `flutter_svg`: `SvgPicture.asset`, `SvgPicture.network` или `SvgPicture.string`. `Image` не показывает SVG: кодеки Flutter декодируют растровые форматы (PNG, JPEG, WebP, GIF) в пиксели, а SVG представляет собой XML, который нужно разобрать в команды рисования.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68917)

### 3. Как воспроизвести аудиофайл во Flutter и что нужно сделать с плеером, когда экран закрывается?

Взять пакет вроде `just_audio` или `audioplayers`: создать `AudioPlayer`, задать источник (ассет, файл или URL), вызвать `play()` и вызвать `dispose()`, когда владелец уходит, потому что плеер держит нативный декодер и аудиофокус.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68919)

### 4. Как `Image.network` загружает и кеширует картинку и какую роль играют `ImageProvider`, `ImageStream` и `ImageCache`?

`Image.network` создаёт `NetworkImage` (`ImageProvider`, то есть ключ кеша плюс загрузчик). Виджет превращает его в `ImageStream`; при промахе в памяти `ImageCache` провайдер скачивает и декодирует байты, а готовый кадр приходит через стрим.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68901)

### 5. Сетка фотографий в полном разрешении съедает всю память, хотя `imageCache` ограничен 100 МБ. Почему и как это исправить?

Лимит управляет лишь тем, что кеш держит про запас; картинку на экране удерживает сам виджет, и вытеснение её не освобождает. Декодированное фото стоит ширина × высота × 4 байта, поэтому лечится это декодированием в меньший размер через `cacheWidth` или `ResizeImage`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/a-grid-of-full-resolution-photos-runs-out-of-memory-even-though-imagecache/)

### 6. Аватар чёткий на старом телефоне, но мыльный на новом, а некоторые фото выглядят сплющенными. Что не так с этим кодом?

```dart
Widget avatar(String url) {
  return ClipOval(
    child: Image.network(
      url,
      width: 96,
      height: 96,
      fit: BoxFit.cover,
      cacheWidth: 96,
      cacheHeight: 96,
    ),
  );
}
```

`cacheWidth` и `cacheHeight` задаются в физических пикселях: на экране 3x круг в 96 логических пикселей требует 288, поэтому bitmap в 96 пикселей растягивается и мылится. А если передать оба параметра, фото декодируется ровно в 96×96 без учёта пропорций и сплющивается.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68903)

### 7. Вы прогреваете кеш hero-картинки вот так, но экран деталей всё равно сначала показывает плейсхолдер. Почему?

```dart
Future<void> openDetails(BuildContext context, Product p) async {
  await precacheImage(NetworkImage(p.heroUrl), context);
  if (!context.mounted) return;
  Navigator.of(context).push(MaterialPageRoute(
    builder: (_) => Image.network(
      p.heroUrl,
      cacheWidth: 1080,
      loadingBuilder: (context, child, progress) =>
          progress == null ? child : const HeroPlaceholder(),
    ),
  ));
}
```

Прогрев положил в кеш ключ `NetworkImage(url)`, а экран просит `ResizeImage(NetworkImage(url), width: 1080)`: `cacheWidth` меняет ключ кеша, поэтому экран промахивается мимо кеша и начинает загрузку заново.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68906)

### 8. Что `cached_network_image` добавляет поверх `Image.network` и что всё равно приходится настраивать самому?

Дисковый кеш: через `flutter_cache_manager` он сохраняет скачанные файлы в кеш-директорию приложения, и после перезапуска картинки грузятся с диска, а не из сети. Сверху по-прежнему работает `ImageCache` в памяти, а декодированный размер остаётся вашей заботой.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68904)

### 9. Найдите баг: после загрузки нового аватара профиль показывает старое фото, пока приложение не перезапустят.

```dart
class _ProfileHeaderState extends State<ProfileHeader> {
  late User _user = widget.user;

  Future<void> _changeAvatar(Uint8List cropped) async {
    // The server overwrites users/<id>/avatar.jpg and returns the updated user.
    final updated = await widget.api.uploadAvatar(_user.id, cropped);
    if (!mounted) return;
    setState(() => _user = updated);
  }

  @override
  Widget build(BuildContext context) => CircleAvatar(
        radius: 48,
        backgroundImage: NetworkImage(_user.avatarUrl),
      );
}
```

URL не меняется, а `NetworkImage` использует URL (и scale) как ключ кэша: после `setState` аватар получает равный провайдер, поэтому Flutter берёт старое декодированное изображение и новый файл вообще не скачивает.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68920)

### 10. Как дать пользователю выбрать фото или сделать снимок через `image_picker` и какие разрешения для этого нужны на iOS и Android?

`ImagePicker().pickImage(source: ...)` открывает системный выбор фото или камеру и возвращает `XFile` с копией во временной директории либо `null`, если пользователь отменил выбор. Системный пикер работает вне приложения, поэтому доступ к хранилищу для галереи не нужен.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68908)

### 11. Фото, загруженные с телефона, на сайте отображаются повёрнутыми. Почему и как это исправить до загрузки?

Камера хранит пиксели в ориентации сенсора, а поворот записывает в EXIF-тег `Orientation`. Flutter и галерея его применяют, а сервер, который перекодирует картинку или вырезает метаданные без учёта тега, показывает её боком. Запекайте поворот в пиксели до загрузки.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68909)

### 12. Сжатие фото перед загрузкой замораживает UI на секунду-две. Почему `await` не помогает и как это исправить?

Декодирование, ресайз и перекодирование 12-мегапиксельного фото чистым Dart-пакетом `image` занимают секунды работы процессора, а `async`-функция всё равно выполняет её на UI-изоляте: `await` отдаёт управление только в настоящих асинхронных паузах. Перенесите работу в нативный код или в другой изолят.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68910)

### 13. Как воспроизвести видео через `video_player` и что нужно учесть в жизненном цикле контроллера?

Создать `VideoPlayerController` (`networkUrl`, `asset` или `file`) в `initState`, вызвать `initialize()`, показывать `VideoPlayer(controller)` внутри `AspectRatio`, когда `value.isInitialized` станет true, и вызвать `dispose()` в `dispose`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68911)

### 14. Этот ролик начинается сначала и память растёт при каждой перестройке родителя. Что не так с виджетом?

```dart
class ClipView extends StatelessWidget {
  const ClipView({super.key, required this.url});
  final Uri url;

  @override
  Widget build(BuildContext context) {
    final controller = VideoPlayerController.networkUrl(url)
      ..initialize()
      ..play();
    return AspectRatio(
      aspectRatio: 16 / 9,
      child: VideoPlayer(controller),
    );
  }
}
```

Контроллер, а с ним и нативный плеер, создаётся внутри `build`, поэтому каждая перестройка создаёт новый, который стартует с нуля, а у старых никто не вызывает `dispose()`. Ресурсы, которыми владеет виджет, должны жить в `State`: создаются в `initState`, освобождаются в `dispose`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68918)

### 15. Что нужно, чтобы аудио продолжало играть при заблокированном экране и показывало управление на экране блокировки: на iOS, Android и в Dart?

Три вещи: система должна знать, что вы играете аудио в фоне, должна существовать медиасессия, к которой система подцепит элементы управления, а плеер должен жить вне дерева виджетов. Во Flutter это обычно `just_audio` плюс `audio_service`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68913)

### 16. Найдите баг: после возврата приложения из фона превью камеры остаётся чёрным, а в логе появляется `CameraException`.

```dart
class _ScannerState extends State<Scanner> with WidgetsBindingObserver {
  late final _camera =
      CameraController(widget.camera, ResolutionPreset.medium)
        ..initialize().then((_) => mounted ? setState(() {}) : null);
  // initState: addObserver. dispose: removeObserver, _camera.dispose()
  // build: CameraPreview(_camera)

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    // free the camera for other apps
    if (state == AppLifecycleState.inactive) _camera.dispose();
    if (state == AppLifecycleState.resumed) {
      _camera.initialize(); // take it back
    }
  }
}
```

На `resumed` код вызывает `initialize()` у контроллера, который сам же освободил на `inactive`. Освобождённый `CameraController` нельзя использовать повторно: `initialize()` бросает `CameraException('Disposed CameraController')`, а превью остаётся на чёрной текстуре закрытой камеры.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68921)

### 17. Где должен происходить ресайз картинок (на клиенте, в CDN-сервисе изображений или в пайплайне загрузки) и почему?

До того, как байты попадут на телефон: CDN-сервис изображений или пайплайн загрузки готовит варианты нужных размеров, а клиент запрашивает наименьший, который покрывает его слот. `cacheWidth` на клиенте экономит память и время декодирования, но ни одного скачанного байта.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68907)

### 18. Покрывает ли `video_player` адаптивный стриминг (HLS/DASH) и DRM и что использовать, когда не покрывает?

Адаптивный стриминг есть: дайте ему HLS-манифест, и ExoPlayer или AVPlayer сами переключают битрейт. DRM, офлайн-загрузок и выбора качества или битрейта в его API нет, и здесь вы переходите на плеерный SDK с поддержкой DRM или на собственный нативный плагин.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68912)

### 19. Как с плагином `camera` анализировать кадры из `startImageStream`, чтобы превью не дёргалось?

Подтормаживания возникают от тяжёлой работы с кадром на UI-изоляте; обрабатывайте по одному кадру вне его, остальные кадры, пришедшие тем временем, отбрасывайте.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68914)

### 20. Когда для показа кадров видео или камеры использовать `Texture`, а когда platform view и сколько каждый стоит на кадр?

По умолчанию берут `Texture`: нативный код рисует кадры в GPU-поверхность движка, и Flutter композитит её как обычный слой, без копирования в Dart. Platform view берут, только когда нужен сам нативный view, например для DRM, ценой лишней работы композитинга на каждом кадре.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68915)

### 21. Как бы вы спроектировали офлайн-загрузку видео или выпусков подкаста: что скачивать, где хранить и как ограничить занимаемое место?

Скачивать одну выбранную версию каждого выпуска целым файлом, который принадлежит вам, класть его в директорию приложения, которую система не чистит и не бэкапит, и учитывать каждый файл в небольшом индексе с бюджетом в байтах и вытеснением давно не прослушанного.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-media/#q-68916)
