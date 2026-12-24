# Асинхронность и Future: вопросы на собеседовании

Future, async/await, then/catchError, FutureBuilder. Junior · 23 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/async-futures/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое `Future`, как работают `async` и `await` и как обрабатывать ошибки Future?

`Future<T>` представляет значение или ошибку, которые придут позже. `async` помечает функцию, возвращающую Future, а `await` приостанавливает эту функцию до завершения Future и затем отдаёт значение или бросает его ошибку.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/what-is-a-future-how-do-async-and-await-work/)

### 2. Выполняет ли `async`/`await` ваш код в другом потоке?

Нет. `await` лишь позволяет event loop заняться другой работой, пока ожидается что-то вне вашего изолята: сетевой запрос, чтение файла, таймер. Ваш собственный Dart-код по-прежнему выполняется в том же единственном потоке, между `await`.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/does-async-await-run-your-code-on-another-thread/)

### 3. Что выведет этот код и какая часть `load()` выполнится до того, как `main()` пойдёт дальше?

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

Он выведет `1 2 3 4`. `async`-функция выполняется синхронно, на стеке вызывающего, до первого `await`; там она возвращает незавершённый Future, вызывающий код продолжает работу, а остаток тела выполняется позже.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-60704)

### 4. Чем цепочка `.then()` отличается от `async`/`await` и чем `whenComplete()` отличается от `then()`?

Оба способа строят один и тот же Future, так что это вопрос читаемости, и `async`/`await` обычно выигрывает. `.then` срабатывает при успехе, `.catchError` срабатывает при ошибке, а `.whenComplete` вызывается в обоих случаях, как `finally`, не видя и не меняя значения.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/what-is-the-difference-between-then-chaining-and-async-await/)

### 5. Что такое `Timer` / `Timer.periodic`, как его отменить и что будет, если забыть отменить его в `dispose()`?

`Timer(duration, callback)` вызывает колбэк один раз после задержки, а `Timer.periodic` вызывает его многократно; оба возвращают `Timer`, который останавливают через `cancel()`. Если забыть сделать это в `dispose()`, колбэк продолжит срабатывать после ухода с экрана.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-60714)

### 6. Что делает `FutureBuilder` и почему его Future нельзя создавать внутри `build()`?

`FutureBuilder` перестраивает часть UI по состоянию Future: ожидание, завершён с данными или завершён с ошибкой. Он не владеет Future, поэтому Future, созданный внутри `build()`, означает новый запрос на каждый ребилд.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-705)

### 7. Почему `async`-функция должна возвращать `Future<void>`, а не `void`?

Потому что с `void` вызывающему нечего ожидать: он не может дождаться окончания работы, а ошибки изнутри минуют его `try`/`catch` и всплывают как необработанные. `Future<void>` ничего не стоит и даёт вызывающему и то и другое.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-60715)

### 8. Что будет, если забыть `await` у Future, и когда допустим fire-and-forget через `unawaited()`?

Функция идёт дальше, не дождавшись окончания работы, а у ошибки этого Future нет слушателя, поэтому она становится необработанной асинхронной ошибкой и не доходит до вашего `try`/`catch`. Fire-and-forget допустим только для работы, чей результат никому не нужен, и со своим обработчиком ошибок.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-703)

### 9. Найдите баг: тост «All photos synced» появляется, пока фото ещё загружаются.

```dart
Future<void> syncPhotos(List<Photo> photos) async {
  photos.forEach((photo) async {
    await api.upload(photo);
    await db.markSynced(photo.id);
  });
  showToast('All ${photos.length} photos synced');
}
```

`forEach` игнорирует то, что возвращает колбэк, поэтому Future `async`-замыкания теряются: `syncPhotos` показывает тост и завершается раньше, чем закончится хоть одна загрузка, а упавшая загрузка становится неперехваченной ошибкой вместо того, чтобы дойти до вызывающего.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-60716)

### 10. Как запустить несколько Future одновременно и что происходит, если один из них падает?

Сначала запустите все Future, а затем ждите их вместе: `Future.wait([...])` или, в Dart 3, через запись (record), например `await (fetchUser(), fetchPrefs()).wait`. Если ждать их по одному, общее время станет суммой вызовов, а не временем самого долгого.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/how-do-you-run-several-futures-concurrently/)

### 11. Как работает event loop в Dart и чем очередь микрозадач отличается от очереди событий?

Каждый изолят работает в одном потоке с event loop и двумя очередями. Цикл берёт одно событие, выполняет его до конца, затем полностью опустошает очередь микрозадач и только потом берёт следующее событие, поэтому микрозадачи всегда идут первыми.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/how-does-darts-event-loop-work/)

### 12. В каком порядке выведет строки этот код и почему?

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

`A F G D E B C`. Сначала выполняется синхронный код (`Future.sync` вызывает свою функцию сразу), затем вся очередь микрозадач (`D`, `E`), затем очередь событий по порядку (`B`, `C`).

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-60712)

### 13. Что такое `Completer` и когда его использовать?

`Completer<T>` создаёт Future, который вы завершаете вручную: отдаёте наружу `completer.future`, а когда придёт результат, вызываете `complete(value)` или `completeError(error, stackTrace)`. Его используют, чтобы превратить API на колбэках во Future.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/what-is-a-completer/)

### 14. Что такое `FutureOr<T>` и когда функция возвращает его вместо `Future<T>`?

Тип `FutureOr<T>` означает «либо `T`, либо `Future<T>`». Функция возвращает его, когда результат то готов сразу, то нет (например, попадание в кэш против запроса в сеть), и быстрый путь обходится без прохода через event loop.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-60701)

### 15. Почему `catchError` здесь не срабатывает при пустом `id` и как это исправить?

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

`load` не помечена `async`, поэтому `throw` происходит на стеке вызывающего ещё до того, как появился какой-либо Future. Исключение вылетает из самого выражения `load(id)`, и `.catchError` даже не успевает подписаться.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-60709)

### 16. Найдите баг: без сети `loadProfile` бросает исключение вместо того, чтобы вернуть профиль из кэша.

```dart
Future<Profile> loadProfile(String id) async {
  try {
    return api.fetchProfile(id);
  } on NetworkException {
    return cache.read(id);
  }
}
```

`return api.fetchProfile(id)` возвращает Future без `await`, поэтому выход из блока `try` происходит раньше, чем запрос упадёт. Ошибка приходит позже, уже вне `try`: ветка `on NetworkException` не выполняется, и вызывающий получает исключение вместо кэша.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-60717)

### 17. Как добавить к Future таймаут и повторные попытки?

`future.timeout(duration)` возвращает новый Future, который падает с `TimeoutException`, если исходный выполняется слишком долго, или возвращает фолбэк из `onTimeout`. Повторы пишут сами или берут из пакета вроде `retry`: цикл с растущей паузой и ограничением.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/how-do-you-add-a-timeout-and-retries-to-a-future/)

### 18. Как перехватить все необработанные ошибки во Flutter-приложении и почему не работает `try`/`catch` вокруг `runApp()`?

Установите в `main()` два хука: `FlutterError.onError` для ошибок, которые фреймворк ловит в build, layout, paint и жестах, и `PlatformDispatcher.instance.onError` для необработанных асинхронных ошибок. `try`/`catch` вокруг `runApp()` видит только синхронные исключения самого вызова.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/how-do-you-catch-all-uncaught-errors-in-a-flutter-app/)

### 19. Что такое `Zone` в Dart и для чего используются зоны?

`Zone` означает контекст выполнения, который Dart переносит через асинхронные вызовы: каждый таймер, микротаска и колбэк `Future` выполняется в той зоне, что была текущей, когда его запланировали. Через зону можно перехватить необработанные ошибки, таймеры и `print` или хранить значения, общие для всей асинхронной цепочки.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/what-is-a-zone-in-dart/)

### 20. Future в Dart нельзя отменить. Как остановить работу, когда пользователь уже ушёл с экрана?

Отменяют то, что выполняет работу, а не Future: Future служит лишь дескриптором результата. Если источник остановить нельзя, дайте ему завершиться и проигнорируйте результат, когда он придёт.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-60702)

### 21. Вы сохраняете Future в поле и через секунду ожидаете его в `try`/`catch`, но приложение всё равно логирует необработанное исключение. Почему?

Future сообщает об ошибке как о необработанной в момент завершения, если к нему ещё не подключён слушатель. Ваш `await` секундой позже подписывается на Future, который уже отправил ошибку в `PlatformDispatcher.onError`, поэтому вы видите её и в своём `catch`, и в крэш-логе.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-60711)

### 22. В крэш-репортах стек-трейс обрывается на event loop, а не на строке сбоя. Что теряет источник асинхронной ошибки?

Любое место, где ошибку пробрасывают дальше или оборачивают без исходного `StackTrace`. VM и так сшивает асинхронные фреймы через `await`, поэтому трейс обычно рвётся в ваших собственных блоках `catch`, колбэках `catchError` и Completer.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-60710)

### 23. Dart однопоточный. Как два асинхронных вызова всё равно могут устроить гонку и как сериализовать доступ к общему ресурсу?

Каждый `await` создаёт паузу, в которую выполняется другой код, поэтому два вызова вида «прочитать, подождать, записать» могут перемешаться даже в одном потоке. Решение: заставить второго вызывающего дождаться работы первого или разделить её, а не запускать свою.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/#q-706)
