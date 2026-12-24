# Изоляты и настоящая многопоточность: вопросы на собеседовании

Isolate.run, spawn, порты, копирование сообщений, пулы воркеров, TransferableTypedData. Senior · 18 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/dart-isolates/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Как `ReceivePort` и `SendPort` позволяют двум изолятам общаться и почему это безопаснее потоков с общей памятью?

У каждого изолята своя куча и свой event loop, поэтому ни один объект никогда не разделяется как изменяемый; два изолята общаются только скопированными сообщениями через порты. `ReceivePort` работает как входящий ящик, а его `sendPort` служит адресом, который вы отдаёте другой стороне.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/how-do-receiveport-and-sendport-let-two-isolates-talk/)

### 2. Flutter однопоточный? Какие потоки есть у Flutter-приложения и какой из них выполняет ваш Dart-код?

Не совсем: движок использует несколько потоков, но ваш Dart-код выполняется ровно в одном, а именно в корневом изоляте. Начиная с Flutter 3.29 на Android и iOS это главный platform-поток; raster-поток рисует на GPU, а запущенные изоляты работают в других потоках.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/is-flutter-single-threaded-which-threads-does-a-flutter-app-run-and-which-one/)

### 3. В чём разница между `compute()`, `Isolate.run()` и `Isolate.spawn()` и когда нужен именно `spawn`?

`compute` и `Isolate.run` работают как одноразовые помощники: запустить воркер, выполнить одну функцию, вернуть один результат, завершиться; на нативных платформах `compute` во Flutter просто вызывает `Isolate.run`. `Isolate.spawn` представляет собой низкоуровневый примитив, который даёт долгоживущий изолят и общение через порты.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/what-is-the-difference-between-compute-isolate-run-and-isolate-spawn/)

### 4. Найдите баг: индикатор загрузки замирает на полсекунды, когда приходит отчёт, хотя `load` объявлен `async`.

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

`Future(() => ...)` ничего не уносит с UI-изолята: он лишь ставит колбэк в очередь того же event loop, поэтому `jsonDecode` и `fromJson` всё так же выполняются там одним длинным событием, и каждый кадр ждёт их окончания. Парсинг нужно запускать в `Isolate.run`.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66318)

### 5. Что выведет этот код и почему воркер не видит значение, которое выставил главный изолят?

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

Он выведет `100`, а затем `7`. Каждый изолят получает собственную свежую копию всех top-level и статических переменных, поэтому воркер начинает с инициализатора `0`, прибавляет 100 к своей копии, а `counter` главного изолята не меняется.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66307)

### 6. Вызов `Isolate.run` внутри `State` падает с «object is unsendable»: что он на самом деле пытается отправить?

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

Весь `State`. `_raw` на деле означает `this._raw`, поэтому замыкание захватывает `this`, и его отправка глубоко копирует State, его элемент, дерево виджетов и `ScrollController`, пока VM не дойдёт до нативного ресурса, который скопировать нельзя, и не бросит ошибку.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66302)

### 7. Этот handshake с воркером падает с «Bad state: Stream has already been listened to». Что не так и как должен выглядеть handshake?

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

`ReceivePort` является стримом с одной подпиской: `first` подписывается, берёт одно сообщение и отписывается, а это ещё и закрывает порт, поэтому второй `listen` бросает ошибку. Слушайте порт один раз и считайте первое сообщение (`SendPort` воркера) handshake.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66304)

### 8. Исключение внутри запущенного изолята не доходит до вашего `try`/`catch`, а экран крутит лоадер вечно: куда делась ошибка?

Она убила воркер и напечаталась в консоль. Необработанная ошибка никогда не переходит в изолят, из которого запустили воркер, поэтому ответ, который вы ждёте через `await`, так и не приходит; отсюда бесконечный лоадер.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66305)

### 9. Вы вызываете `isolate.kill()` для воркера, застрявшего в двухсекундном цикле, а он всё равно доводит цикл до конца: что на самом деле обещает `kill`?

`kill()` по умолчанию использует `priority: Isolate.beforeNextEvent`: остановиться, когда управление в следующий раз вернётся в event loop. Синхронный цикл считается одним событием, поэтому воркер сначала его заканчивает; `Isolate.immediate` прерывает его посреди цикла.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66306)

### 10. Найдите баг: каждый раз, когда пользователь открывает и закрывает экран сканирования, расход памяти и CPU растёт и больше не падает.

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

`dispose` не закрывает `_results` и не убивает воркер, поэтому после каждого визита остаются работающий изолят-сканер и открытый порт, чей слушатель держит мёртвый `State` живым и вызывает у него `setState`. Порт нужно закрыть, а изолят убить в `dispose`.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66319)

### 11. Что `SendPort.send` делает с вашим объектом и почему 40 МБ в `Uint8List` отправляются намного дольше, чем 40 МБ в `String`?

`send` синхронно и глубоко копирует весь граф объектов на отправляющем изоляте. Глубоко неизменяемые значения (строки, числа, булевы, `null`, константы) не копируются, а разделяются, поэтому строка почти ничего не стоит, а массив байтов требует полного копирования памяти.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66303)

### 12. Что такое группа изолятов и как `Isolate.exit` возвращает большой результат без копирования?

Начиная с Dart 2.15, `Isolate.spawn` создаёт новый изолят в группе вызывающего: изоляты разделяют загруженную программу и одну управляемую кучу, хотя каждый видит только свои объекты. Раз куча общая, `Isolate.exit` может передать последнее сообщение, не копируя его.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66312)

### 13. Что на самом деле экономит `TransferableTypedData` и когда обычный `send` с `Uint8List` ничем не хуже?

Он делает каждую отправку передачей буфера вне кучи за постоянное время, но `TransferableTypedData.fromList` один раз копирует байты при создании. Для одного перехода это та же одна копия, что делает обычный `send`, поэтому выигрыш появляется на нескольких переходах или на границе `spawnUri`.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66311)

### 14. Вы вызываете `Isolate.run` на каждую строку списка, а сетка всё равно дёргается: когда долгоживущий воркер лучше, чем запуск изолята на каждую задачу?

Когда работа одного вызова мала по сравнению с тем, что стоит и выбрасывает запуск изолята. Каждый `Isolate.run` поднимает изолят, копирует захваченные входные данные и теряет всё прогретое; долгоживущий воркер платит за старт один раз и сохраняет свои кеши.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66309)

### 15. Экспорт идёт тридцать секунд, и ему нужен прогресс-бар и рабочая кнопка «Отмена»: как получить и то, и другое от запущенного изолята?

Прогресс передают через `SendPort`, в который воркер пишет по ходу работы. Отмена приходит сообщением, которое воркер должен сам проверять, потому что снаружи изолята прервать работающий цикл Dart нельзя ничем, кроме убийства.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66314)

### 16. Одно изображение на 40 мегапикселей занимает пул генерации миниатюр, и вся сетка встаёт: как выбрать размер пула и распределять задачи?

Размер пула выбирайте по `Platform.numberOfProcessors` и бюджету памяти, а освободившийся воркер пусть сам берёт следующую задачу из одной общей очереди. Именно заранее закреплённые за воркерами задачи позволяют одному огромному изображению заблокировать всё, что стоит за ним.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66310)

### 17. `compute()` во Flutter web возвращает правильный ответ, но вешает вкладку на две секунды: что он там делает?

На вебе нет изолятов Dart. `compute` во Flutter web просто выполняет `await null;`, а затем `return callback(message);`: одна уступка микрозадаче, а потом ваша функция в главном потоке браузера.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66313)

### 18. Память растёт, пока работает воркер экспорта, а CPU-профайлер показывает простаивающее приложение: как профилировать запущенный изолят?

DevTools смотрит на один изолят за раз: CPU-профайлер, отладчик и снимки кучи следуют за изолятом, выбранным в селекторе изолятов, а по умолчанию это главный. Работы и памяти вашего воркера просто нет на экране, пока вы его не выберете.

[Полный ответ →](https://irbisa.com/ru/topic/dart-isolates/#q-66315)
