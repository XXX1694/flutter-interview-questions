# Gestures & Pointer Input interview questions

Gesture arena, hit testing, drag and scale, custom recognizers, keyboard, hover, drag-and-drop. Middle · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/gestures-input/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is the difference between `GestureDetector`, `InkWell` and `Listener`, and when do you use each?

`Listener` reports raw pointer events and never competes for them; `GestureDetector` turns pointer events into gestures (tap, drag, scale) through recognizers that compete in the gesture arena; `InkWell` handles taps and also paints the Material ripple, hover and focus highlight.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69001)

### 2. What is the difference between `IgnorePointer` and `AbsorbPointer`?

Both stop a subtree from reacting to touches. `IgnorePointer` removes the subtree from hit testing, so taps pass through to whatever is behind it; `AbsorbPointer` is hit as a solid block and swallows the taps, so widgets behind it get nothing either.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69019)

### 3. How do you implement swipe-to-delete with `Dismissible`, and why must its `key` come from the item rather than the index?

Wrap each row in `Dismissible`, remove the item from your data in `onDismissed`, and key the row by the item's identity, such as `ValueKey(item.id)`. An index key moves to a different item when the list shrinks, so Flutter matches the old row's state to the wrong item.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69010)

### 4. How does Flutter's gesture arena decide which gesture wins, and why does `onTap` fire only when the finger lifts?

Every recognizer under the finger joins an arena for that pointer; each can accept or reject, and the last one left wins. A tap does not claim the gesture while a drag is still possible, so it usually wins at pointer-up, when the arena is swept and the first member to have joined wins.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69002)

### 5. What do `HitTestBehavior.deferToChild`, `opaque` and `translucent` do, and why do taps on empty space inside a `GestureDetector` get lost?

`HitTestBehavior` decides whether a detector counts as hit where its child paints nothing, and whether widgets behind it are hit-tested too. With the default `deferToChild`, the empty gaps in a `Row` or inside padding are not hit, so taps there are lost.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69003)

### 6. In this code, what is printed when the user taps the star once, and what when they tap the padding around it?

```dart
GestureDetector(
  onTap: () => print('card'),
  onDoubleTap: () => print('card: double'),
  child: Padding(
    padding: const EdgeInsets.all(24),
    child: GestureDetector(
      onTap: () => print('star'),
      child: const Icon(Icons.star),
    ),
  ),
)
```

Tapping the star prints `star`, but about 300 ms after the finger lifts; tapping the padding prints nothing. The delay comes from the outer `onDoubleTap`, the silence from the default `HitTestBehavior.deferToChild`.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69017)

### 7. An overlay with `HitTestBehavior.translucent` sits over a card so that both react to a tap. What does this print when the card is tapped, and why?

```dart
Stack(
  children: [
    GestureDetector(
      onTap: () => print('card'),
      child: const ColoredBox(color: Colors.white, child: SizedBox.expand()),
    ),
    Positioned.fill(
      child: GestureDetector(
        behavior: HitTestBehavior.translucent,
        onTap: () => print('overlay'),
      ),
    ),
  ],
)
```

Only `overlay`. `translucent` lets the hit test continue, so both detectors receive the pointer, but both are tap recognizers in one arena and an arena has a single winner: at pointer-up the sweep picks the first member, the overlay, because the `Stack` hit-tested it first.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69018)

### 8. Find the bug: leak_tracker reports an undisposed `TapGestureRecognizer` for this terms-of-service link, and the count grows on every rebuild.

```dart
class TermsNotice extends StatelessWidget {
  const TermsNotice({super.key, required this.onOpenTerms});
  final VoidCallback onOpenTerms;

  @override
  Widget build(BuildContext context) => Text.rich(
        TextSpan(text: 'By continuing you accept the ', children: [
          TextSpan(
            text: 'Terms of Service',
            style: const TextStyle(decoration: TextDecoration.underline),
            recognizer: TapGestureRecognizer()..onTap = onOpenTerms,
          ),
        ]),
      );
}
```

Every `build` creates a new `TapGestureRecognizer` and nothing ever disposes it, because a `TextSpan` does not own its recognizer. Each rebuild leaves one undisposed recognizer behind; keep a single one in a `State`, refresh its `onTap` in `build` and dispose it in `dispose()`.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69021)

### 9. You add `onDoubleTap` to a list row that already has `onTap`, and the whole screen starts to feel laggy: what did that one line cost?

Every single tap on that row now fires about 300 ms late: the arena can no longer resolve at pointer-up, because the double-tap recognizer holds it for `kDoubleTapTimeout` in case a second tap arrives.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69005)

### 10. Swipe-to-archive rows sit inside a vertical `ListView`, and a diagonal swipe sometimes scrolls the list and sometimes moves the row: what decides it?

Both drags are in the same arena, and each accepts as soon as the finger travels `kTouchSlop` (18 logical px by default) along its own axis, so on a diagonal the axis crossed first wins: a steep swipe scrolls the list, a flat one moves the row. It is a race, not a hierarchy.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69006)

### 11. This pinch-to-zoom code throws in debug, and once that is fixed the zoom runs away after a few frames. What is wrong with it?

```dart
GestureDetector(
  onPanUpdate: (d) => setState(() => _offset += d.delta),
  onScaleUpdate: (d) => setState(() => _scale *= d.scale),
  child: Transform.translate(
    offset: _offset,
    child: Transform.scale(scale: _scale, child: const MapSurface()),
  ),
)
```

Two bugs. `GestureDetector` asserts when pan and scale callbacks are both set, because scale is a superset of pan; and `ScaleUpdateDetails.scale` is measured from the start of the gesture, not from the previous frame, so multiplying it in on every update compounds it.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69007)

### 12. How do you build drag-and-drop with `Draggable` and `DragTarget`, and why does the dragged copy often render without styles?

A `Draggable<T>` carries a typed `data` payload and shows `feedback` under the finger; a `DragTarget<T>` accepts it in `onAcceptWithDetails`. The feedback is built in the `Overlay`, so it inherits nothing from the screen around the card: no `Material` and no screen-level providers.

[Full answer →](https://irbisa.com/topic/gestures-input/how-do-you-build-drag-and-drop-with-draggable-and-dragtarget/)

### 13. Find the bug: the sticker jumps down and sideways the moment the user starts dragging it, then follows the finger at an offset.

```dart
class _StickerBoardState extends State<StickerBoard> {
  Offset _pos = const Offset(40, 40);
  @override
  Widget build(BuildContext context) => Stack(
        children: [
          Positioned(
            left: _pos.dx,
            top: _pos.dy,
            child: GestureDetector(
              onPanUpdate: (d) => setState(() => _pos = d.globalPosition),
              child: const StickerCard(),
            ),
          ),
        ],
      );
}
```

`d.globalPosition` is where the finger is on the screen, but `Positioned` wants the card's top-left corner in the `Stack`'s own coordinates, so the card jumps by the `Stack`'s offset (app bar, padding) plus the point where it was grabbed. Move it by `d.delta` instead.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69020)

### 14. Your swipe-to-delete commits on a flick but not when the user drags far, pauses and then lifts: what is `DragEndDetails.velocity` reporting?

`Velocity.zero`. The drag recognizer reports a velocity only when the release was a fling; a finger that stopped before lifting has no recent movement, so the velocity is zeroed and code that commits on velocity alone never fires.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69012)

### 15. How do you add double-tap-to-zoom to an `InteractiveViewer`, and why does the image jump when the user pinches during the zoom animation?

`InteractiveViewer` has no double-tap zoom, so you animate its `TransformationController` yourself; the jump comes from two writers to one `Matrix4`, your animation and the user's pinch. Stop the animation in `onInteractionStart` so the finger always wins.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69011)

### 16. How do you add keyboard shortcuts with `Shortcuts`, `Actions` and `Focus`, and why does Ctrl+S sometimes do nothing at all?

`Shortcuts` maps a key combination to an `Intent`, `Actions` maps that intent type to the code to run, and the lookup starts from the focused widget, so with no focus inside the subtree the shortcut never fires. For a few local keys, `CallbackShortcuts` with a `Focus` is enough.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69014)

### 17. A button in the corner of a card is dead: no ripple, no callback, nothing in the logs. How do you find out where that tap actually goes?

Follow the pointer step by step and make the framework print each one: did the hit test reach the button, did something above it swallow the event, or did its recognizer lose the arena. If the button never shows up in the hit path, gestures are the wrong place to look.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69016)

### 18. What does `RawGestureDetector` give you over `GestureDetector`, and how do you write a custom recognizer such as a two-finger-only drag?

`RawGestureDetector` takes recognizer factories, so you can configure stock recognizers beyond `GestureDetector` (`supportedDevices`, `allowedButtonsFilter`, a custom long-press `duration`) or plug in your own; `GestureDetector` is a thin wrapper around it.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69008)

### 19. How do mouse wheel, trackpad and stylus input reach a Flutter canvas, and what does a canvas built only on touch gestures miss on desktop?

Not all of it goes through the gesture arena: a wheel tick is a `PointerScrollEvent` on the pointer-signal channel, a trackpad pinch is `PointerPanZoom*`, a pen is a `stylus` pointer with pressure; a touch-only canvas misses wheel zoom, trackpad pinch, hover and pen pressure.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69013)

### 20. With VoiceOver or TalkBack on, your drag-to-set brightness control cannot be moved at all. What happens to pointer input when a screen reader is running?

The screen reader takes over the touch screen: your recognizers no longer see the user's swipes, and the platform sends `SemanticsAction`s to the focused semantics node instead. A control that only understands pointer events cannot be operated at all.

[Full answer →](https://irbisa.com/topic/gestures-input/#q-69015)
