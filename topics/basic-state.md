# Basic State Management interview questions

setState, InheritedWidget, ValueNotifier. Junior · 23 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/basic-state/)** · [All Flutter topics](../README.md#all-topics)

### 1. Why do you need a state-management approach at all when `setState` exists?

Because state that several widgets read, or that outlives a screen, does not fit in one `State`: you end up passing values and callbacks through every constructor, logic stays untestable inside widgets, and rebuilds are too broad.

[Full answer →](https://irbisa.com/topic/basic-state/why-do-you-need-a-state-management-approach-at-all-when-setstate-exists/)

### 2. Which state-management approaches do you know in Flutter, and how do you choose one for a project?

Built in: `setState`, `InheritedWidget`, `ValueNotifier`/`ChangeNotifier`; packages: Provider, Riverpod, BLoC/Cubit, rarely MobX, Redux, GetX. Rule of thumb: `setState` for local UI, Provider or Riverpod for shared state, BLoC for large teams that want strict events.

[Full answer →](https://irbisa.com/topic/basic-state/which-state-management-approaches-do-you-know-in-flutter/)

### 3. How does `setState()` work, what happens when you call it, and why must you not call it inside `build()`?

`setState` runs your closure right away, then marks this `State`'s element dirty and schedules a frame. On that frame Flutter calls `build()` again and compares the new widgets with the existing elements.

[Full answer →](https://irbisa.com/topic/basic-state/how-does-setstate-work-what-happens-when-you-call-it/)

### 4. Tapping this button calls `setState`, yet the counter always shows 0. Why, and what else makes `setState` seem to do nothing?

```dart
class _CounterState extends State<Counter> {
  @override
  Widget build(BuildContext context) {
    int count = 0;
    return TextButton(
      onPressed: () => setState(() => count++),
      child: Text('$count'),
    );
  }
}
```

`count` is a local variable of `build`. `setState` does increment it, but the rebuild it schedules runs `build` again, which declares a fresh `count = 0`, so the screen always shows 0.

[Full answer →](https://irbisa.com/topic/basic-state/#q-60613)

### 5. What does it mean to "lift state up" in Flutter, and when should you do it?

Lifting state up means moving a value to the lowest common parent of the widgets that read or change it, then passing the value down as a parameter and changes back up through callbacks.

[Full answer →](https://irbisa.com/topic/basic-state/what-does-it-mean-to-lift-state-up-in-flutter/)

### 6. Why must the callback you pass to `setState` be synchronous, and what happens if you make it `async`?

`setState` runs your closure immediately and then marks the element dirty. An `async` closure returns a `Future` the framework throws away, so the fields are assigned long after the rebuild they were meant to cause.

[Full answer →](https://irbisa.com/topic/basic-state/#q-60604)

### 7. What has to be released in a State's `dispose()`, and what goes wrong when you forget?

Everything the `State` created that outlives one `build`: controllers, subscriptions, timers and listeners keep running or hold native resources, and the ones with callbacks keep the `State` alive.

[Full answer →](https://irbisa.com/topic/basic-state/#q-60603)

### 8. What does this code print when the button is tapped once (not counting the initial `build: 0`), and how many times does `build` run?

```dart
class _DemoState extends State<Demo> {
  int _count = 0;

  void _tap() {
    setState(() => _count++);
    setState(() => _count++);
    setState(() => _count++);
    print('after: $_count');
  }

  @override
  Widget build(BuildContext context) {
    print('build: $_count');
    return TextButton(onPressed: _tap, child: Text('$_count'));
  }
}
```

It prints `after: 3` first and then `build: 3` once. Each `setState` runs its closure immediately, but all three only mark the same element dirty, and the rebuild happens once, on the next frame.

[Full answer →](https://irbisa.com/topic/basic-state/#q-60615)

### 9. A user double-taps Save and two orders get created. How do you stop the second tap with local state?

One `bool _saving` on the `State`: set it before the `await`, clear it in a `finally` when the screen stays open, and pass `onPressed: null` while it is set, so the button is visibly disabled during the work.

[Full answer →](https://irbisa.com/topic/basic-state/#q-60605)

### 10. What happens if you call `setState` after `dispose()`, and why do you check `mounted` after every `await`?

It throws: in debug "setState() called after dispose()", in release a null-check error. While you `await`, the user can leave and the `State` gets disposed; `mounted` says whether it is still in the tree, so check it before touching state or `context`.

[Full answer →](https://irbisa.com/topic/basic-state/what-happens-if-you-call-setstate-after-dispose/)

### 11. What is the difference between `initState` and `didChangeDependencies`?

Both run before the first `build`, but `initState` runs exactly once, while `didChangeDependencies` runs right after it and again every time an inherited widget this `State` depends on changes.

[Full answer →](https://irbisa.com/topic/basic-state/#q-1005)

### 12. Find the bug: the parent resets the cart line to 1, but this quantity stepper keeps showing the old number.

```dart
class _QuantityStepperState extends State<QuantityStepper> {
  late int _qty;
  @override
  void initState() {
    super.initState();
    _qty = widget.quantity;
  }

  void _inc() {
    setState(() => _qty++);
    widget.onChanged(_qty);
  }
  @override
  Widget build(BuildContext context) =>
      TextButton(onPressed: _inc, child: Text('$_qty'));
}
```

`_qty` is copied from `widget.quantity` only in `initState`. When the parent rebuilds with a new `quantity`, Flutter reuses the same `State`, `initState` does not run again, and the stepper keeps showing its stale copy.

[Full answer →](https://irbisa.com/topic/basic-state/#q-60618)

### 13. What causes the "setState() or markNeedsBuild() called during build" error, and how do you fix it?

Flutter is already walking the tree when `build` runs, and marking an ancestor or a widget that was already built as dirty in that window would leave the frame half built, so it refuses.

[Full answer →](https://irbisa.com/topic/basic-state/what-causes-the-setstate-or-markneedsbuild-called-during-build-error/)

### 14. A checkbox inside a dialog never updates when you call `setState`. Why, and what is the fix?

The dialog is a separate route: your page's `setState` rebuilds the page, while the dialog's content was built by the `builder` you handed to `showDialog` and is not part of the page's subtree.

[Full answer →](https://irbisa.com/topic/basic-state/#q-60602)

### 15. What is `ValueNotifier`, how does it differ from `ChangeNotifier`, and when do you prefer it over `setState`?

`ValueNotifier<T>` is a `ChangeNotifier` that holds one `value` and notifies its listeners when that value is replaced. Paired with `ValueListenableBuilder`, only the small subtree inside the builder rebuilds, no package needed.

[Full answer →](https://irbisa.com/topic/basic-state/what-is-valuenotifier-how-does-it-differ-from-changenotifier/)

### 16. An expensive chart inside a `ValueListenableBuilder` rebuilds on every tick. What is the builder's `child` parameter for?

`child` is built once, outside the builder, and passed back into it unchanged. Because it is the same widget instance every time, the element reuses it and never rebuilds that subtree.

[Full answer →](https://irbisa.com/topic/basic-state/#q-60609)

### 17. A form rebuilds the whole page on every keystroke because `onChanged` calls `setState`. Where should that text actually live?

In the `TextEditingController`. It is already a `ValueNotifier<TextEditingValue>` that the `TextField` listens to, so the field repaints itself on every character and nothing above it needs to rebuild.

[Full answer →](https://irbisa.com/topic/basic-state/#q-60608)

### 18. What problem does `InheritedWidget` solve, and how does `updateShouldNotify` work?

`InheritedWidget` hands data to everything below it without passing it through every constructor, and rebuilds only the widgets that read it. `Theme.of`, `MediaQuery` and Provider are built on it; `updateShouldNotify` decides whether readers rebuild.

[Full answer →](https://irbisa.com/topic/basic-state/what-problem-does-inheritedwidget-solve/)

### 19. How is `InheritedWidget` different from Provider?

Provider is built on `InheritedWidget`. It adds what the raw widget lacks: creating and disposing the object, rebuilding dependents when a `ChangeNotifier` notifies, reading without subscribing, and selecting a single field.

[Full answer →](https://irbisa.com/topic/basic-state/how-is-inheritedwidget-different-from-provider/)

### 20. What are the main criticisms of GetX, and why do many teams avoid it?

GetX bundles state, navigation, DI, translations and HTTP into one package built on global singletons and context-free APIs. It is fast to start with, but it hides lifecycles, ties the whole app to one package and makes testing and upgrades harder.

[Full answer →](https://irbisa.com/topic/basic-state/what-are-the-main-criticisms-of-getx/)

### 21. Find the bug in how this `CartBadge` subscribes to the cart, and fix it.

```dart
class _CartBadgeState extends State<CartBadge> {
  @override
  void initState() {
    super.initState();
    widget.cart.addListener(() => setState(() {}));
  }

  @override
  void dispose() {
    widget.cart.removeListener(() => setState(() {}));
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Text('${widget.cart.count}');
}
```

`removeListener` gets a new closure that was never added, so it removes nothing. The `State` stays subscribed after `dispose`: the cart keeps it in memory, and the next `notifyListeners` calls `setState` on a dead `State`.

[Full answer →](https://irbisa.com/topic/basic-state/#q-60619)

### 22. What is the difference between `dependOnInheritedWidgetOfExactType` and `getInheritedWidgetOfExactType`, and why does a reader sometimes never rebuild?

Three links have to hold: the inherited widget must be a **new instance** with a new value, its `updateShouldNotify` must return true, and the reader must actually have registered a dependency. One of them is broken.

[Full answer →](https://irbisa.com/topic/basic-state/#q-60607)

### 23. Every widget that reads your `InheritedWidget` rebuilds when any single field changes. How do you make a reader depend on one field only?

Use `InheritedModel`: a dependent names an **aspect** when it reads, and the framework asks per dependent whether the aspects that widget cares about actually changed.

[Full answer →](https://irbisa.com/topic/basic-state/#q-60610)
