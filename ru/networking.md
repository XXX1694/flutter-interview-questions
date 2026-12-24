# Сеть и REST: вопросы на собеседовании

http, Dio, REST API, сериализация JSON, интерцепторы. Middle · 25 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/networking/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Какие HTTP-методы и коды ответа нужно знать и как приложение должно реагировать на 401, 403, 404 и 5xx?

`GET` читает, `POST` создаёт, `PUT` заменяет, `PATCH` меняет часть, `DELETE` удаляет; 2xx означает успех, 3xx редирект, 4xx ошибку клиента, 5xx ошибку сервера. Реакция по коду: на 401 обновить токен один раз, на 403 и 404 не повторять, на 429 и 5xx повторять с backoff.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61212)

### 2. Как загрузить данные из API при открытии экрана и показать состояния загрузки, ошибки и данных?

Запустите запрос один раз (в `initState` или в слое управления состоянием), храните `Future` в поле и отдайте `FutureBuilder` отрисовку трёх состояний по его снапшоту.

[Полный ответ →](https://irbisa.com/ru/topic/networking/how-do-you-load-data-from-an-api-when-a-screen-opens-and-show-loading-error/)

### 3. Этот `fetchUser` работает в демо и падает в продакшене, как только пользователя удаляют: что в нём не так?

```dart
Future<User> fetchUser(int id) async {
  final res = await http.get(Uri.parse('$baseUrl/users/$id'));
  final json = jsonDecode(res.body) as Map<String, dynamic>;
  return User.fromJson(json);
}
```

`package:http` не бросает исключение на 4xx и 5xx, поэтому код декодирует любое пришедшее тело и отдаёт его в `User.fromJson`. Разбор тела 404 вроде `{"error":"not found"}` падает глубоко внутри модели с `TypeError`, далеко от настоящей причины.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61215)

### 4. Поиск начинает возвращать чушь, как только пользователь вводит «C# & Java»: что не так со способом сборки URL этого запроса?

Значение подставляется в строку URL интерполяцией, поэтому `#` начинает фрагмент, и всё после него, включая `&`, до сервера не доходит: он видит только `q=C`.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61205)

### 5. Какой HTTP-клиент и способ сериализации JSON вы выберете для Flutter-приложения и почему?

Когда эндпоинтов больше нескольких, берите `dio`: интерцепторы, отмена, multipart и base URL у него из коробки. Для JSON берите кодогенерацию: `json_serializable`, а если нужны ещё иммутабельность, `copyWith` и `==`, то `freezed`.

[Полный ответ →](https://irbisa.com/ru/topic/networking/which-http-client-and-json-serialization-approach-would-you-pick-for-a-flutter/)

### 6. Найдите баг: `fetchOrders` падает на каждом вызове, хотя сервер возвращает валидный JSON с нужными полями.

```dart
class Order {
  Order({required this.id, required this.total});
  final int id;
  final double total;

  factory Order.fromJson(Map<String, dynamic> json) =>
      Order(id: json['id'] as int, total: (json['total'] as num).toDouble());
}

Future<List<Order>> fetchOrders(Dio dio) async {
  final res = await dio.get<Map<String, dynamic>>('/orders');
  final items = res.data!['items'] as List<Map<String, dynamic>>;
  return items.map(Order.fromJson).toList();
}
```

`jsonDecode` создаёт каждый JSON-массив как `List<dynamic>`, поэтому `as List<Map<String, dynamic>>` в рантайме бросает `type 'List<dynamic>' is not a subtype of ...` на любом ответе, каким бы валидным ни был JSON.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61217)

### 7. На плохой сети приложение две минуты крутит спиннер, прежде чем хоть что-то упадёт: какие таймауты Dio это лечат и что покрывает каждый?

Задайте все три: `connectTimeout` на установку соединения, `sendTimeout` на отправку тела, `receiveTimeout` на ответ. По умолчанию в Dio их нет, поэтому зависший запрос ждёт столько, сколько позволяет сокет ОС.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61204)

### 8. Как реализовать интерцепторы запросов/ответов во Flutter?

В Dio наследуйтесь от `Interceptor` и переопределите `onRequest`, `onResponse`, `onError`; каждый вызывает `handler.next`, `resolve` или `reject`. Он срабатывает на каждом запросе, ответе и ошибке, поэтому заголовки авторизации, логи, ретраи, маппинг ошибок и обновление токена живут в одном месте.

[Полный ответ →](https://irbisa.com/ru/topic/networking/how-do-you-implement-request-response-interceptors-in-flutter/)

### 9. Разлогиненные пользователи жалуются, что публичный каталог крутится бесконечно, а у залогиненных всё работает: что не так с этим интерцептором?

```dart
dio.interceptors.add(InterceptorsWrapper(
  onRequest: (options, handler) async {
    final token = await storage.read(key: 'access_token');
    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
      handler.next(options);
    }
  },
));
```

Когда токена нет, колбэк не вызывает `handler.next`, поэтому запрос застревает в цепочке интерцепторов, и его future никогда не завершается. Каждая ветка интерцептора должна вызвать `next`, `resolve` или `reject` ровно один раз.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61216)

### 10. Как маппить типы DioException в типизированные доменные ошибки?

Маппинг делайте один раз и в одном месте, чтобы HTTP не протекал в бизнес-логику: `DioException` превращается в типизированный сбой, с которым репозитории и вью-модели работают, не зная про статус-коды.

[Полный ответ →](https://irbisa.com/ru/topic/networking/how-do-you-map-dioexception-types-into-typed-domain-errors/)

### 11. Пользователь уходит с экрана, пока его запрос ещё выполняется. Как отменить запрос?

Дайте экрану собственный `CancelToken`, передавайте его в каждый запрос этого экрана и вызывайте `token.cancel()` в `dispose`.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61201)

### 12. Найдите баг: после быстрого ввода список поиска иногда показывает результаты, которые не совпадают с текстом в поле.

```dart
class _SearchState extends State<SearchScreen> {
  List<Product> _results = [];

  Future<void> _onQueryChanged(String query) async {
    final results = await widget.api.search(query);
    if (!mounted) return;
    setState(() => _results = results);
  }

  @override
  Widget build(BuildContext context) => Column(children: [
        TextField(onChanged: _onQueryChanged),
        Expanded(child: ProductList(_results)),
      ]);
}
```

Каждое нажатие клавиши запускает запрос, и побеждает ответ, пришедший последним: если ответ на «p» медленнее ответа на «phone», он затирает более новые результаты, и список перестаёт совпадать с полем.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61218)

### 13. Коллега создаёт новый Dio внутри каждого метода репозитория, и задержка выросла на пару сотен миллисекунд на вызов: за что платит приложение?

Новый клиент означает новый пул соединений, поэтому каждый вызов заново делает DNS-резолв и рукопожатия TCP и TLS вместо переиспользования уже открытого сокета.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61209)

### 14. На нестабильной мобильной сети падает примерно один запрос из двадцати: как добавить ретраи, не перегрузив сервер и не списав с пользователя деньги дважды?

Повторяйте только то, что безопасно повторить, отступайте экспоненциально с джиттером и давайте серверному `Retry-After` перебивать ваше расписание.

[Полный ответ →](https://irbisa.com/ru/topic/networking/one-call-in-twenty-fails-on-a-flaky-mobile-network/)

### 15. Пять экранов одновременно отправляют запросы с протухшим access-токеном, и пользователя выкидывает на экран логина: что не так сделал интерцептор обновления токена?

Все пять ответов 401 запустили собственное обновление: первый выполнил ротацию refresh-токена, а остальные четыре предъявили токен, который сервер только что отозвал.

[Полный ответ →](https://irbisa.com/ru/topic/networking/five-screens-fire-requests-at-once-with-an-expired-access-token-and-the-user/)

### 16. Как загружать файлы (multipart/form-data) во Flutter?

Оберните каждый файл в `MultipartFile`, сложите поля и файлы в `FormData` и отправьте это. В `dio` это `FormData`, в `http` это `MultipartRequest`; API у Dio удобнее.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-12001)

### 17. Как скачать большой файл с прогресс-баром и возобновить загрузку после обрыва связи?

Пишите ответ потоком во временный файл, показывайте прогресс из колбэка полученных байт и возобновляйте загрузку, запрашивая у сервера оставшийся диапазон.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61202)

### 18. Offset или cursor-пагинация: что просить у бэкенда и когда клиенту запрашивать следующую страницу?

Просите cursor-пагинацию: сервер возвращает непрозрачный `nextCursor`, клиент отправляет его обратно, и строки, добавленные или удалённые между страницами, не повторяются и не пропадают. Запрашивайте следующую страницу за несколько экранов до конца и никогда не больше одной за раз.

[Полный ответ →](https://irbisa.com/ru/topic/networking/offset-or-cursor-pagination/)

### 19. Как кэшировать HTTP-ответы во Flutter-приложении?

Три слоя, каждый под свой случай: HTTP-заголовки кэша, кэш разобранных моделей на уровне приложения и кэш картинок.

[Полный ответ →](https://irbisa.com/ru/topic/networking/how-do-you-cache-http-responses-in-a-flutter-app/)

### 20. Как понять, что устройство ушло в офлайн, и почему одного `connectivity_plus` для этого мало?

`connectivity_plus` сообщает, какой сетевой интерфейс поднят, а не доступен ли интернет: Wi-Fi за captive portal отдаёт `wifi`. Используйте его как подсказку, чтобы показать баннер или разбудить синхронизацию, а настоящим сигналом считайте упавший запрос.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61214)

### 21. Когда GraphQL стоит добавлять во Flutter-приложение?

GraphQL работает через один эндпоинт, где клиент описывает ровно те данные, которые ему нужны, и получает не больше и не меньше. Он окупается, когда бэкенд уже на нём говорит, а экранам нужны разные вложенные формы данных.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-12006)

### 22. Как подключиться к WebSocket и обрабатывать переподключение?

Откройте канал через `web_socket_channel`, исходите из того, что он оборвётся, и переподключайтесь с экспоненциальным backoff и джиттером; добавьте ping, чтобы заметить мёртвый сокет, и переоткрывайте соединение при возврате приложения.

[Полный ответ →](https://irbisa.com/ru/topic/networking/how-do-you-connect-to-a-websocket-and-handle-reconnection/)

### 23. Эндпоинт чата стримит токены через server-sent events, вы читаете его через Dio, и поток умирает через десять секунд: что происходит и как его правильно разбирать?

`receiveTimeout` измеряет паузу между порциями данных, а не длину ответа, поэтому поток, молчащий дольше таймаута, например пока модель думает, в него упирается. Отключите его для этого запроса и разбирайте тело построчно.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61211)

### 24. Экрану нужны детали по 200 элементам: `Future.wait` на 200 запросов упирается в рейт-лимит или теряет 199 удачных ответов из-за одной ошибки. Что делать вместо этого?

Ограничьте число запросов в полёте и собирайте исход по каждому элементу отдельно, чтобы пул не захлёбывался, а одна ошибка не выбрасывала 199 удачных ответов.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61210)

### 25. Бэкенд добавил поле, переименовал значение enum и сделал строку nullable. Как ваше приложение это переживёт?

Считайте payload недоверенным вводом и сделайте слой данных единственным местом, где изменение контракта имеет право упасть.

[Полный ответ →](https://irbisa.com/ru/topic/networking/#q-61203)
