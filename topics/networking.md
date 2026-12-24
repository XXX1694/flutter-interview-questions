# Networking & REST interview questions

http, Dio, REST APIs, JSON serialization, interceptors. Middle · 25 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/networking/)** · [All Flutter topics](../README.md#all-topics)

### 1. Which HTTP methods and status codes should you know, and how should the app react to 401, 403, 404 and 5xx?

`GET` reads, `POST` creates, `PUT` replaces, `PATCH` changes part, `DELETE` removes; 2xx is success, 3xx redirect, 4xx the client's mistake, 5xx the server's. React by code: refresh a 401 once, do not retry 403 or 404, back off and retry 429 and 5xx.

[Full answer →](https://irbisa.com/topic/networking/#q-61212)

### 2. How do you load data from an API when a screen opens and show loading, error and data states?

Start the request once (in `initState` or in your state-management layer), keep the `Future` in a field, and let `FutureBuilder` render the three states from its snapshot.

[Full answer →](https://irbisa.com/topic/networking/how-do-you-load-data-from-an-api-when-a-screen-opens-and-show-loading-error/)

### 3. This `fetchUser` works in the demo and crashes in production as soon as a user is deleted: what does it get wrong?

```dart
Future<User> fetchUser(int id) async {
  final res = await http.get(Uri.parse('$baseUrl/users/$id'));
  final json = jsonDecode(res.body) as Map<String, dynamic>;
  return User.fromJson(json);
}
```

`package:http` does not throw on 4xx or 5xx; the code decodes whatever body came back and feeds it to `User.fromJson`. A 404 body like `{"error":"not found"}` then fails deep inside the model with a `TypeError`, far from the real cause.

[Full answer →](https://irbisa.com/topic/networking/#q-61215)

### 4. Search returns nonsense as soon as someone types "C# & Java" into the box: what is wrong with the way that request URL is built?

The term is interpolated into a URL string, so `#` starts a fragment and everything after it, `&` included, never reaches the server; it sees only `q=C`.

[Full answer →](https://irbisa.com/topic/networking/#q-61205)

### 5. Which HTTP client and JSON-serialization approach would you pick for a Flutter app, and why?

Past a handful of endpoints, `dio`: interceptors, cancellation, multipart and a base URL come built in. For JSON, generate the code with `json_serializable`, or `freezed` when you also want immutability, `copyWith` and `==`.

[Full answer →](https://irbisa.com/topic/networking/which-http-client-and-json-serialization-approach-would-you-pick-for-a-flutter/)

### 6. Find the bug: `fetchOrders` fails on every call, although the server returns valid JSON with the expected fields.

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

`jsonDecode` builds every JSON array as a `List<dynamic>`, so `as List<Map<String, dynamic>>` throws `type 'List<dynamic>' is not a subtype of ...` at runtime on every response, however valid the JSON is.

[Full answer →](https://irbisa.com/topic/networking/#q-61217)

### 7. The app sits on a spinner for two minutes on a bad connection before anything fails: which Dio timeouts fix that, and what does each one cover?

Set all three: `connectTimeout` for opening the connection, `sendTimeout` for writing the body and `receiveTimeout` for the response. Dio has none by default, so a stalled request waits as long as the OS socket allows.

[Full answer →](https://irbisa.com/topic/networking/#q-61204)

### 8. How do you implement request/response interceptors in Flutter?

In Dio, extend `Interceptor` and override `onRequest`, `onResponse`, `onError`; each calls `handler.next`, `resolve` or `reject`. It runs on every request, response and error, so auth headers, logging, retries, error mapping and token refresh live in one place.

[Full answer →](https://irbisa.com/topic/networking/how-do-you-implement-request-response-interceptors-in-flutter/)

### 9. Logged-out users say the public catalog spins forever, while signed-in users are fine: what is wrong with this interceptor?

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

When there is no token, the callback never calls `handler.next`, so the request stops inside the interceptor chain and its future never completes. Every path through an interceptor must call `next`, `resolve` or `reject` exactly once.

[Full answer →](https://irbisa.com/topic/networking/#q-61216)

### 10. How do you map DioException types into typed domain errors?

Map once, in one place, so HTTP never leaks into business logic: a `DioException` becomes a typed failure your repositories and view models can handle without knowing what a status code is.

[Full answer →](https://irbisa.com/topic/networking/how-do-you-map-dioexception-types-into-typed-domain-errors/)

### 11. The user leaves a screen while its request is still in flight. How do you cancel it?

Give the screen its own `CancelToken`, pass it to every request the screen starts, and call `token.cancel()` from `dispose`.

[Full answer →](https://irbisa.com/topic/networking/#q-61201)

### 12. Find the bug: after fast typing, the search list sometimes shows results that do not match the text in the box.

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

Every keystroke starts a request, and whichever response arrives last wins: if the response for "p" is slower than the one for "phone", it overwrites the newer results and the list no longer matches the box.

[Full answer →](https://irbisa.com/topic/networking/#q-61218)

### 13. A teammate builds a fresh Dio inside every repository method and latency is up a couple of hundred milliseconds per call: what is the app paying for?

A new client means a new connection pool, so every call repeats the DNS lookup and the TCP and TLS handshakes instead of reusing a socket that is already open.

[Full answer →](https://irbisa.com/topic/networking/#q-61209)

### 14. One call in twenty fails on a flaky mobile network: how do you add retries without hammering the server or charging a user twice?

Retry only what is safe to repeat, back off exponentially with jitter, and let the server's `Retry-After` override your own schedule.

[Full answer →](https://irbisa.com/topic/networking/one-call-in-twenty-fails-on-a-flaky-mobile-network/)

### 15. Five screens fire requests at once with an expired access token, and the user lands back on the login screen: what did the refresh interceptor get wrong?

All five 401s started their own refresh: the first one rotated the refresh token, and the other four presented a token the server had just revoked.

[Full answer →](https://irbisa.com/topic/networking/five-screens-fire-requests-at-once-with-an-expired-access-token-and-the-user/)

### 16. How do you upload files (multipart/form-data) in Flutter?

Wrap each file in a `MultipartFile`, put the fields and files into `FormData`, and post that. `dio` does this with `FormData`, `http` with `MultipartRequest`; Dio's API is the ergonomic one.

[Full answer →](https://irbisa.com/topic/networking/#q-12001)

### 17. How do you download a large file with a progress bar and resume it after the connection drops?

Stream the response into a temporary file, report progress from the received-bytes callback, and resume by asking the server for the remaining byte range.

[Full answer →](https://irbisa.com/topic/networking/#q-61202)

### 18. Offset or cursor pagination: which do you ask the backend for, and when should the client request the next page?

Ask for cursor pagination: the server returns an opaque `nextCursor` and the client sends it back, so rows inserted or deleted between pages cannot repeat or skip items. Request the next page a few screens before the end, and never more than one at a time.

[Full answer →](https://irbisa.com/topic/networking/offset-or-cursor-pagination/)

### 19. How do you cache HTTP responses in a Flutter app?

Three layers, each right for a different case: HTTP cache headers, an app-level cache of parsed models, and an image cache.

[Full answer →](https://irbisa.com/topic/networking/how-do-you-cache-http-responses-in-a-flutter-app/)

### 20. How do you detect that the device went offline, and why is `connectivity_plus` alone not enough?

`connectivity_plus` tells you which network interface is up, not whether the internet is reachable: Wi-Fi behind a captive portal reports `wifi`. Use it as a hint to show a banner or wake a sync, and treat a failed request as the real signal.

[Full answer →](https://irbisa.com/topic/networking/#q-61214)

### 21. When is GraphQL worth adding to a Flutter app?

GraphQL is one endpoint where the client describes exactly the data it wants, so a screen gets no more and no less. It pays off when the backend already speaks it and screens need differently shaped, nested data.

[Full answer →](https://irbisa.com/topic/networking/#q-12006)

### 22. How do you connect to a WebSocket and handle reconnection?

Open the channel with `web_socket_channel`, assume it will drop, and reconnect with exponential backoff plus jitter; add a ping so a dead socket is noticed, and reopen it when the app resumes.

[Full answer →](https://irbisa.com/topic/networking/how-do-you-connect-to-a-websocket-and-handle-reconnection/)

### 23. The chat endpoint streams tokens as server-sent events over Dio and the stream dies after ten seconds: what is going on, and how do you parse it?

`receiveTimeout` measures the gap between byte events, not the length of the response, so a stream that stays silent longer than the timeout, for example while the model thinks, trips it. Disable it for this request, and parse the body line by line.

[Full answer →](https://irbisa.com/topic/networking/#q-61211)

### 24. A screen needs details for 200 items, and Future.wait over 200 requests either trips the rate limit or loses 199 good results to one failure: what do you do instead?

Bound how many requests are in flight and collect a per-item outcome, so the pool is never flooded and one failure cannot throw away 199 good results.

[Full answer →](https://irbisa.com/topic/networking/#q-61210)

### 25. The backend adds a field, renames an enum value and makes a string nullable. How does your app survive that?

Treat the payload as untrusted input, and make the data layer the only place where a contract change is allowed to fail.

[Full answer →](https://irbisa.com/topic/networking/#q-61203)
