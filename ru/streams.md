# Потоки (Streams): вопросы на собеседовании

Streams, StreamController, StreamBuilder, широковещательные потоки. Middle · 23 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/streams/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Чем `Future` отличается от `Stream` и когда что использовать?

`Future` отдаёт один результат или одну ошибку, один раз; `Stream` отдаёт сколько угодно значений и ошибок со временем и потом может завершиться. `Future` подходит для разовой операции, `Stream` нужен, когда значения продолжают приходить.

[Полный ответ →](https://irbisa.com/ru/topic/streams/what-is-the-difference-between-a-future-and-a-stream/)

### 2. Что такое `Stream` в Dart и чем single-subscription стрим отличается от broadcast?

`Stream<T>` представляет собой асинхронную последовательность событий: данные, ошибки и финальное завершение (done). Single-subscription стрим допускает одного слушателя за всю жизнь и копит события, пока тот не появится; broadcast допускает много слушателей, но теряет события, которые никто не слушает.

[Полный ответ →](https://irbisa.com/ru/topic/streams/what-is-a-stream-in-dart/)

### 3. Что напечатает этот код и что изменится, если убрать `.broadcast()`?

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

Напечатается только `world`: broadcast-контроллер без слушателей сразу выбрасывает `hello`. Без `.broadcast()` напечатается `hello`, а затем `world`, потому что single-subscription контроллер копит события, пока не появится его единственный слушатель.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-60813)

### 4. Чем `FutureBuilder` отличается от `StreamBuilder`?

`FutureBuilder` ждёт один `Future` и перестраивается, когда тот завершится; `StreamBuilder` подписывается на `Stream` и перестраивается на каждом событии, пока стрим не закроется. Оба передают в builder `AsyncSnapshot` с `connectionState`, `data` и `error`.

[Полный ответ →](https://irbisa.com/ru/topic/streams/what-is-the-difference-between-futurebuilder-and-streambuilder/)

### 5. Что даёт `StreamController` и как с его помощью превратить колбэк-API (датчик, сокет) в `Stream`?

`StreamController` объединяет sink, в который вы пушите события (`add`, `addError`, `close`), и `stream`, который вы отдаёте наружу. Чтобы обернуть колбэк-API, регистрируйте колбэк в `onListen`, пересылайте каждый вызов через `add` и снимайте колбэк в `onCancel`.

[Полный ответ →](https://irbisa.com/ru/topic/streams/what-does-a-streamcontroller-give-you/)

### 6. Что такое `StreamSubscription` и как управлять её жизненным циклом в виджете?

`StreamSubscription` и есть хэндл, который возвращает `listen`: через него доставку ставят на паузу, возобновляют и отменяют. В `State` её хранят в поле, создают в `initState` и отменяют в `dispose`, иначе колбэк продолжит срабатывать после того, как виджета уже нет.

[Полный ответ →](https://irbisa.com/ru/topic/streams/what-is-a-streamsubscription/)

### 7. Когда использовать `await for`, а когда `listen` на стриме?

`await for` обрабатывает события по одному внутри `async`-функции и не берёт следующее, пока не закончится тело цикла; `listen` регистрирует колбэк, сразу возвращает управление и даёт `StreamSubscription`, чтобы потом отменить подписку.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-802)

### 8. Что напечатает этот код и в каком порядке?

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

Напечатается `created`, `listened`, `start`, `1`, `2`. Вызов `async*`-функции только создаёт стрим; тело начинает выполняться после подписки, и даже тогда в следующей микрозадаче, поэтому синхронный код после `listen` выполняется раньше.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-60814)

### 9. Что делает за вас `StreamBuilder` и о чём говорят `connectionState` и snapshot?

`StreamBuilder` сам подписывается на стрим, перестраивает `builder` на каждом событии и отменяет подписку, когда виджет уходит из дерева. Всё, что он знает, приходит в `AsyncSnapshot`.

[Полный ответ →](https://irbisa.com/ru/topic/streams/what-does-streambuilder-do-for-you/)

### 10. Два виджета слушают один и тот же стрим, и прилетает «Bad state: Stream has already been listened to». Что происходит?

Стрим single-subscription: он допускает ровно одного слушателя за всю жизнь, и отмена подписки место не освобождает. Падает `listen` второго виджета.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-60803)

### 11. Как ошибки проходят через `Stream` и что происходит с ошибкой, которую никто не обработал?

Ошибки передаются как события: `addError` или `throw` внутри тела `async*` отправляют их по тому же конвейеру, что и данные, в `onError` слушателя. Если `onError` у слушателя нет, ошибка уходит в обработчик неперехваченных ошибок зоны (во Flutter это `PlatformDispatcher.instance.onError`).

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-803)

### 12. Найдите баг: прогресс-бар доходит до 100%, но сообщение «Upload complete» так и не появляется.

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

`StreamController` никогда не закрывается, поэтому стрим так и не отправляет done: после 100% `await for` продолжает ждать, и `showDone()` не вызывается, как и всё, что идёт после `await finish(...)` (скрытие индикатора, блок `finally`).

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-60817)

### 13. Что такое `StreamTransformer` и как написать свой оператор для стрима без rxdart?

`StreamTransformer<S, T>` превращает один стрим в другой через `stream.transform(...)`; `utf8.decoder` и `LineSplitter` тоже являются трансформерами. Своё: `fromHandlers` для логики по событиям, метод-расширение с `async*` для логики с состоянием.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-60815)

### 14. Как объединить несколько стримов: `merge`, `zip`, `combineLatest`?

`merge` пропускает каждое событие каждого стрима по мере прихода; `zip` спаривает первые события всех стримов, потом вторые и так далее; `combineLatest` отдаёт последние значения всех стримов каждый раз, когда любой из них что-то выдаёт.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-805)

### 15. Что добавляет пакет rxdart поверх `dart:async`: зачем нужны `BehaviorSubject`, `debounceTime` и `switchMap`?

`rxdart` добавляет `BehaviorSubject` (стрим с текущим значением), `debounceTime` (ждать паузу) и `switchMap` (отменять предыдущий внутренний стрим); все они по-прежнему возвращают обычный `Stream`.

[Полный ответ →](https://irbisa.com/ru/topic/streams/what-does-rxdart-add-on-top-of-dart-async-behaviorsubject-debouncetime/)

### 16. Репозиторий на каждом опросе присылает идентичный список, и страница каждый раз перестраивается; вы добавили `distinct()`, но ничего не изменилось: почему?

`List` (и любая модель без `==`) сравнивается по ссылке, поэтому каждый свежераспарсенный результат опроса считается новым значением, и `distinct()` его пропускает. Сравнивайте по содержимому своим `equals` или дайте элементам равенство по значению.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-60806)

### 17. Вы пишете `await feed.quotes.first`, чтобы прочитать текущую цену, и вызов не возвращается никогда: что вы предположили о `Stream` такого, чего у него нет?

Вы решили, что у стрима есть текущее значение. Его нет: `first` подписывается и ждёт следующее событие *после* этого момента, поэтому на broadcast-стриме, который уже отдал цену, вы ждёте следующую, а она может не прийти никогда.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-60807)

### 18. Снекбар (`SnackBar`) об успешном входе показывается три раза, потому что его вызывают внутри `builder` у `StreamBuilder`: какое правило нарушено?

Правило такое: `builder` только рисует. Flutter может вызвать его сколько угодно раз, поэтому побочный эффект вроде снекбара или навигации должен жить в колбэке подписки, а не в build.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-60804)

### 19. Найдите баг: после переключения между чатами в открытом чате продолжают появляться сообщения из чата, который вы покинули.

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

`open` перезаписывает `_sub`, не отменяя предыдущую подписку, поэтому каждый открытый до этого чат продолжает слушать, и его сообщения попадают в тот же список. `dispose` отменяет только последнюю подписку, остальные утекают, пока живы их стримы.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-60818)

### 20. Как стримы используются для управления состоянием во Flutter и почему состояние редко держат в голом `StreamController`?

Стримы описывают состояние как последовательность значений: источник выдаёт новое неизменяемое состояние, виджеты перестраиваются через `StreamBuilder`. У голого стрима нет текущего значения, воспроизведения для поздних виджетов и владельца, поэтому берут Bloc, Riverpod или `BehaviorSubject`.

[Полный ответ →](https://irbisa.com/ru/topic/streams/how-are-streams-used-for-state-management-in-flutter/)

### 21. Что такое backpressure и как с ним работают single-subscription и broadcast стримы?

Backpressure возникает, когда медленный потребитель заставляет быстрый источник ждать. В Dart он работает только у single-subscription стримов с источником, который умеет ждать, например `async*` на `yield`; broadcast-стрим источник не тормозит, и медленный слушатель просто копит события.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-806)

### 22. Лента котировок по WebSocket затихает на нестабильной мобильной сети, стрим не отдаёт ошибку, а UI бесконечно показывает старую цену: что добавить?

Добавьте `stream.timeout`, чтобы тишина стала событием: если за окно не пришло ни одной цены, конвейер получит `TimeoutException`, а UI сможет показать «устарело» и переподключиться. Больше ничто в конвейере не заметит, что события кончились.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-60805)

### 23. Тест добавляет событие в `StreamController` и сразу проверяет слушателя, но тот ещё не отработал: решается ли это флагом `sync: true`?

Нет. Асинхронная доставка входит в контракт: `add` планирует событие, а слушатель выполняется в следующей микрозадаче, поэтому код после `add` всегда завершается первым. `sync: true` прячет симптом, запуская чужой код слушателя прямо посреди вашего `add`.

[Полный ответ →](https://irbisa.com/ru/topic/streams/#q-60808)
