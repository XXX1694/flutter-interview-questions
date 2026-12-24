# Live Coding Round in Dart interview questions

Debounce, Result types, LRU cache, backoff, concurrency limits, tries, stream transformers. Middle · 19 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/coding-round/)** · [All Flutter topics](../README.md#all-topics)

### 1. Live task: write a reusable primary button with a label, an `onPressed` callback and a loading state. What does a good one look like?

Wrap a `FilledButton` in a small `StatelessWidget` that takes a `label`, a nullable `VoidCallback? onPressed` and a `loading` flag; while loading, pass `null` to `onPressed` so the button disables itself, and show a spinner over the invisible label.

[Full answer →](https://irbisa.com/topic/coding-round/live-task-write-a-reusable-primary-button-with-a-label-an-onpressed-callback/)

### 2. Live task: write a widget that shows the current time and updates every second. How do you keep it accurate and leak-free?

Start a one-second `Timer.periodic` in `initState`, read `DateTime.now()` inside `setState` on every tick, and cancel the timer in `dispose`; without that the timer keeps firing on a dead `State` and you get `setState() called after dispose()`.

[Full answer →](https://irbisa.com/topic/coding-round/live-task-write-a-widget-that-shows-the-current-time-and-updates-every-second/)

### 3. This widget should show what the user types in the `Text` under the field, but the `Text` stays empty: what is wrong, and how do you fix it?

```dart
class Echo extends StatelessWidget {
  const Echo({super.key});

  @override
  Widget build(BuildContext context) {
    final controller = TextEditingController();
    var typed = '';
    return Column(children: [
      TextField(controller: controller, onChanged: (v) => typed = v),
      Text(typed),
    ]);
  }
}
```

`typed` is a local variable of `build`: assigning to it schedules no rebuild, and every rebuild would reset it to `''` anyway. The text has to live in state that outlives `build` and tells the widget to rebuild when it changes.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66819)

### 4. Users report they cannot sign up with addresses that work everywhere else: what does this email validator get wrong, and what would you ship instead?

```dart
final _email = RegExp(r'^[a-zA-Z0-9.]+@[a-zA-Z]+\.[a-zA-Z]{2,3}$');

String? validateEmail(String? value) {
  if (_email.hasMatch(value!)) return null;
  return 'Enter a valid email';
}
```

It rejects real addresses: `+` tags like `anna+shop@gmail.com`, hyphens and digits in the domain, subdomains like `mail.example.co.uk` and every TLD longer than three letters. On the client, check the shape loosely and let the confirmation email do the real validation.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66820)

### 5. Live task: parse a JSON string holding an array of products into `List<Product>` and back. How do you write `fromJson` and `toJson` by hand?

`jsonDecode` the body, cast the result to `List<dynamic>`, and map each element through a `factory Product.fromJson(Map<String, dynamic> json)`; `toJson` returns a `Map<String, dynamic>` that `jsonEncode` accepts.

[Full answer →](https://irbisa.com/topic/coding-round/live-task-parse-a-json-string-holding-an-array-of-products-into-list-product/)

### 6. Live task: build a TODO list screen with add, toggle and remove. How would you structure it in the time you have?

One `StatefulWidget` that owns a `List<Todo>` of immutable items, a `TextField` with a controller for adding, and a `ListView.builder` whose rows toggle through a `CheckboxListTile` and delete through `Dismissible`. Every change goes through `setState` with a new list.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66822)

### 7. Find the bug: some users report that the Save button keeps spinning forever, and only reopening the screen helps.

```dart
bool _saving = false;

Future<void> _save() async {
  setState(() => _saving = true);
  await widget.repo.saveName(_name.text);
  if (!mounted) return;
  setState(() => _saving = false);
  Navigator.of(context).pop();
}

@override
Widget build(BuildContext context) =>
    PrimaryButton(label: 'Save', loading: _saving, onPressed: _save);
```

If `saveName` throws, the exception skips every line after the `await`, so `_saving` stays `true`: the button stays disabled under a spinner until the screen is reopened, and the user never learns the save failed.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66823)

### 8. The API returns a flat list of transactions and the design wants them under date headers: how do you group them, and what makes the `DateTime` key betray you?

Fold the list into a `Map<DateTime, List<Txn>>` keyed by `DateTime(y, m, d)` taken after `toLocal()`, then sort the keys; a raw timestamp as key never groups, because `DateTime` equality is exact to the microsecond.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66802)

### 9. A search field fires a request per keystroke and you cannot add rxdart: how do you write debounce and throttle, and which one loses the last keystroke?

Debounce waits for the burst to end and runs only the last call; a leading-edge throttle runs the first call and drops everything after it, including the last keystroke.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66801)

### 10. Every caller of your repository wraps it in try/catch and half of them forget: how would you write a `Result<T, E>` with `map`, `mapError` and `fold` instead?

A `sealed class Result<T, E>` with `Ok` and `Err` subtypes moves failure into the return type, so the compiler (not code review) forces every caller to deal with it.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66803)

### 11. This memoized pricing function should skip a 40 ms computation, yet it never gets faster and the map keeps growing: why does the cache never hit?

```dart
final _cache = <List<Object>, double>{};

double shippingCost(String zone, double kg) {
  final key = [zone, kg];
  final hit = _cache[key];
  if (hit != null) return hit;
  return _cache[key] = _computeShipping(zone, kg); // 40 ms
}
```

A `List` key compares by identity: `['eu', 2.0] == ['eu', 2.0]` is `false`, so every call builds a new key, misses, computes again and adds one more entry. Key the map with a record `(zone, kg)` instead; records get structural `==` and `hashCode` from the language.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66806)

### 12. Write an in-memory cache whose entries expire after a TTL: where do you check expiry, and what stops it from growing forever?

Store each value with its expiry time and check it on read: an expired entry is removed and reported as a miss. That lazy expiry needs no timers, and a size cap that evicts the oldest entry stops keys nobody reads again from piling up.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66807)

### 13. Find the bug: with this `LruCache` behind the avatar loader, the avatar a user has just changed is often the next entry evicted.

```dart
class LruCache<K, V extends Object> {
  LruCache(this.capacity);
  final int capacity;
  final _map = <K, V>{}; // insertion order: first key = least recent

  V? get(K key) {
    final value = _map.remove(key);
    if (value != null) _map[key] = value; // move to the end: most recent
    return value;
  }

  void put(K key, V value) {
    _map[key] = value;
    if (_map.length > capacity) _map.remove(_map.keys.first);
  }
}
```

`put` on a key that is already there does not move it: assigning to an existing key of a Dart `Map` keeps the key's original insertion slot, so a freshly updated entry still looks least recently used and is the next to go.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66824)

### 14. Your cache holds messages sorted by time and the server returns another sorted page: how do you merge them and drop duplicate ids in one pass?

Walk both lists with two indices, always taking the smaller head, and keep a `Set<String>` of the ids already emitted: O(n + m), one pass, no second sort.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66804)

### 15. A comment thread arrives as a nested tree and `ListView.builder` needs a flat list with indentation: how do you flatten it without recursion?

Pre-order DFS with an explicit stack: push the roots reversed, then pop a node, emit `(comment, depth)`, and push its children reversed so they come back out in reading order.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66805)

### 16. Write a typed event bus with subscribe and unsubscribe: what keeps a listener alive after the screen that registered it is gone?

The app-wide bus keeps every subscription, and the listener closure captures the `State`, so the screen stays reachable until `cancel()` is called; type the bus by event class and return the `StreamSubscription` so callers can cancel it.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66810)

### 17. Write a function that deep-compares two decoded JSON values and returns the path of the first difference instead of a bool: what are the traps?

Walk both structures together carrying a path and return the first mismatch as a string like `$.user.tags[1]`, or `null` when equal; `==` on two maps is identity, and `DeepCollectionEquality` only answers yes or no.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66815)

### 18. Write a limiter that lets at most five uploads start per rolling minute and queues the rest: why is a counter that resets every minute the wrong answer?

Keep a queue of the start times you have already granted: a call goes through immediately while fewer than five of them fall inside the last minute, otherwise it is booked for the moment the oldest one ages out. A resetting counter lets ten through in two seconds across the boundary.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66812)

### 19. A GPS stream fires ten fixes a second: how do you write a transformer that emits at most one every five seconds and skips fixes within ten metres of the last one kept?

Build it with `StreamTransformer.fromBind` over an `async*` function, so the filter state (the last fix you kept) is created fresh on every `bind`, and gate on the fix's own timestamp rather than the device clock.

[Full answer →](https://irbisa.com/topic/coding-round/#q-66814)
