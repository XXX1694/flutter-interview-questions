# State with Riverpod interview questions

Riverpod providers, AsyncNotifier, ref, code generation. Senior · 25 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/advanced-state/)** · [All Flutter topics](../README.md#all-topics)

### 1. Which provider types does Riverpod offer, and when do you pick `Notifier`, `AsyncNotifier` or a plain `FutureProvider`?

Pick by how the state is produced and whether anyone changes it: `Provider` for a computed or injected value, `FutureProvider` or `StreamProvider` for a read-only async value, `Notifier` for synchronous state with methods, `AsyncNotifier` for async state the user also changes.

[Full answer →](https://irbisa.com/topic/advanced-state/which-provider-types-does-riverpod-offer/)

### 2. What is the difference between `ref.watch`, `ref.read` and `ref.listen`?

`watch` subscribes and rebuilds, `read` takes the current value once without subscribing, and `listen` subscribes but runs a callback instead of rebuilding. Mixing them up is the most common Riverpod bug.

[Full answer →](https://irbisa.com/topic/advanced-state/what-is-the-difference-between-ref-watch-ref-read-and-ref-listen/)

### 3. What is the difference between `ConsumerWidget`, `ConsumerStatefulWidget` and the `Consumer` builder?

All three give you a `WidgetRef`. `ConsumerWidget` is a stateless widget whose `build` receives `ref`, `ConsumerStatefulWidget` exposes `ref` as a field of its `ConsumerState`, and `Consumer` is a builder that limits the rebuild to the subtree it wraps.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62012)

### 4. What is the difference between `ref.invalidate` and `ref.refresh`?

`ref.invalidate(p)` marks the provider stale so it rebuilds, at once if something listens and on the next read otherwise; `ref.refresh(p)` does the same but rebuilds immediately and returns the new value.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62014)

### 5. What is `AsyncValue`, and how do you render its loading, error and data states?

`AsyncValue<T>` is the sealed type that async providers expose: `AsyncData`, `AsyncLoading` or `AsyncError`. Because it is sealed, the compiler makes the UI handle all three, and during a reload it can still carry the previous value.

[Full answer →](https://irbisa.com/topic/advanced-state/what-is-asyncvalue-and-how-do-you-render-its-loading-error-and-data-states/)

### 6. What is the `family` modifier, and what must be true of its argument?

`family` turns one declaration into a set of providers keyed by an argument: `productProvider(42)` and `productProvider(7)` are separate instances with separate cached state. You use it to load by id, filter by category, or keep state per tenant.

[Full answer →](https://irbisa.com/topic/advanced-state/what-is-the-family-modifier/)

### 7. How does `autoDispose` work, and when do you need `ref.keepAlive()`?

By default a provider lives as long as its container. `.autoDispose` (the default with code generation) disposes it once nothing listens to it any more, which is what you want for anything scoped to a screen.

[Full answer →](https://irbisa.com/topic/advanced-state/how-does-autodispose-work/)

### 8. How does Riverpod code generation (`@riverpod`) work, and why use it?

`riverpod_generator` is a `build_runner` step: you annotate a function or a class with `@riverpod`, and it writes the provider declaration, choosing the provider type from the signature.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-2003)

### 9. How do you limit rebuilds with `select`, and why does it depend on equality?

`ref.watch(p.select((s) => s.field))` subscribes to one derived value and rebuilds only when that value changes by `==`. It narrows a coarse provider down to what the widget actually shows.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-2005)

### 10. Neither `add` nor `addAgain` updates the cart badge on screen. What is Riverpod doing, and how do you fix it?

```dart
class Cart extends Notifier<List<Item>> {
  @override
  List<Item> build() => [];

  void add(Item item) {
    state.add(item);
  }

  void addAgain(Item item) {
    state = state..add(item);
  }
}

final cartProvider = NotifierProvider<Cart, List<Item>>(Cart.new);
```

Riverpod notifies listeners only when you assign a new `state` that is not `==` to the old one. `add` never assigns at all, and `addAgain` assigns the same list instance, which is always equal to itself, so both updates are filtered out.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62004)

### 11. This results screen fires a new search request on every rebuild and never leaves the loading state. What is wrong?

```dart
class SearchQuery {
  SearchQuery(this.text, this.page);
  final String text;
  final int page;
}

final searchProvider = FutureProvider.autoDispose
    .family<List<Hit>, SearchQuery>(
  (ref, q) => ref.watch(apiProvider).search(q.text, q.page),
);

// inside ResultsView.build(context, ref):
final hits = ref.watch(searchProvider(SearchQuery(text, 1)));
```

`SearchQuery` has no `==` or `hashCode`, so every `build` creates a key that matches no existing family member. Riverpod creates a fresh provider, which starts a new request, and when that request completes the rebuild creates yet another key: an endless loop.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62015)

### 12. Find the bug: tapping a filter chip highlights it, but the list only switches to the new filter after the user toggles a todo.

```dart
final filterProvider =
    NotifierProvider<FilterNotifier, Filter>(FilterNotifier.new);

final visibleTodosProvider = Provider<List<Todo>>((ref) {
  final todos = ref.watch(todosProvider);
  final filter = ref.read(filterProvider);
  return switch (filter) {
    Filter.all => todos,
    Filter.active => todos.where((t) => !t.done).toList(),
    Filter.done => todos.where((t) => t.done).toList(),
  };
});

// a chip's onSelected: ref.read(filterProvider.notifier).set(f)
```

`visibleTodosProvider` reads the filter with `ref.read`, which returns the value once and subscribes to nothing. A filter change never re-runs the provider, so the list keeps the old filter until the next `todosProvider` change rebuilds it.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62017)

### 13. How do you trigger navigation, snackbars or dialogs from Riverpod state?

With `ref.listen` in a widget. A side effect must run once per state change, while `build()` can run many times for the same state, so navigation and snackbars never go into it as plain calls.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-2007)

### 14. A screen writes a provider's state from `initState` and Riverpod throws "Tried to modify a provider while the widget tree was building". Where does that write belong?

`initState` runs during the build phase, and a provider changing there would have to notify widgets that this frame has already built, so Riverpod throws instead of rendering a tree with two different truths.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62005)

### 15. A provider needs data from two other async providers before it can compute anything. How do you write it without nesting `when()` calls?

Await the sources' futures inside the derived provider instead of matching two `AsyncValue` objects against each other.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62002)

### 16. Toggling a todo makes the whole list flash a full-screen spinner although the old rows are still in memory. Why, and how do you keep them on screen?

The old rows are still inside the `AsyncValue`; the spinner appears because the update was marked as a reload, and `when()` renders its loading branch on a reload by default. A hand-written `state = const AsyncLoading()` is the usual cause.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62001)

### 17. How do you unit-test a Riverpod notifier with `ProviderContainer`, and why can its state reset between two calls?

Create a `ProviderContainer` with overrides for the dependencies, keep a listener on the provider under test, and drive the real notifier through `container.read(p.notifier)`. Without a listener an `autoDispose` provider is disposed between your calls, and the next read builds a fresh one.

[Full answer →](https://irbisa.com/topic/advanced-state/how-do-you-unit-test-a-riverpod-notifier-with-providercontainer/)

### 18. QA says the cart total goes wrong after one specific navigation and nobody can reproduce it. How do you make Riverpod tell you which provider changed and when?

Attach a `ProviderObserver` to the root `ProviderScope`. Riverpod then reports every provider that is created, updated, disposed or fails, in order, without a line of logging inside the providers themselves.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62007)

### 19. How do `ProviderScope` overrides work, and what does it take to scope a provider to a subtree?

An override replaces what a provider resolves to inside one container: the root `ProviderScope` for app-wide swaps and test fakes, a nested `ProviderScope` for a subtree. The provider stays the same key; only its implementation changes.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-2006)

### 20. Your `AsyncNotifier` awaits a slow request and then touches `ref`; the user pops the screen mid-flight. What breaks, and how do you write it safely?

When the screen is popped, the `autoDispose` provider is disposed, but your `await` keeps going. The code after it then uses a dead `Ref`, which in Riverpod 3 throws `UnmountedRefException`.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62003)

### 21. A user is halfway through editing a form held in an `AsyncNotifier` when the session token refreshes, and their edits vanish. What happened?

The notifier watched the session inside `build()`, so the token refresh threw the state away and re-ran `build()` from scratch. The draft was written by a mutator, and re-initialization keeps none of it.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62008)

### 22. After the Riverpod 3 upgrade, a screen whose request returns 400 keeps re-firing that request every few seconds. What is doing that, and how do you stop it?

Riverpod 3 retries failed providers automatically: by default up to 10 times, with exponential backoff from 200 ms to 6.4 s. A 400 never fixes itself, so the screen keeps re-firing until you tell Riverpod which errors are worth a retry.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62009)

### 23. What changed in Riverpod 3, and what breaks when you upgrade a 2.x app?

Riverpod 3.0 (September 2025) folded the API into plain `Notifier` and `AsyncNotifier`, made `Ref` untyped, and changed runtime behaviour: `==` filtering everywhere, automatic retry, paused listeners for hidden widgets, and a `Ref` that throws once disposed.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62016)

### 24. A foreground push handler and your `main()` bootstrap both need the repositories the app reads through providers. How do you share them without two copies of the state?

Create the `ProviderContainer` yourself, use it from plain Dart, and hand that same container to the widget tree with `UncontrolledProviderScope`. A plain `ProviderScope` builds its own container, and keeping both is what duplicates the state.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62010)

### 25. Riverpod asks you to declare providers as top-level `final` variables. Isn't that exactly the global mutable state everyone warns about?

The global holds no state. A provider object is an immutable descriptor (a factory plus its modifiers), and the value it describes lives in whichever `ProviderContainer` reads it.

[Full answer →](https://irbisa.com/topic/advanced-state/#q-62011)
