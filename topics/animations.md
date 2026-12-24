# Animations & Motion interview questions

AnimationController, Ticker, Tween, Curves, AnimatedBuilder, staggered motion, Lottie and Rive. Middle · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/animations/)** · [All Flutter topics](../README.md#all-topics)

### 1. What are `Animation`, `AnimationController`, `Tween` and `Ticker` in Flutter, and how do they work together?

An `AnimationController` produces a number that moves from 0 to 1 over a `duration`, advanced once per frame by a `Ticker`; a `Tween` maps that 0..1 onto the range you need, and the result is an `Animation<T>` that transition widgets listen to and redraw from.

[Full answer →](https://irbisa.com/topic/animations/what-are-animation-animationcontroller-tween-and-ticker-in-flutter/)

### 2. How does an implicit animation widget like `AnimatedContainer` or `AnimatedOpacity` know what to animate?

You rebuild it with a new property value; it compares that value with the previous one and animates from what is on screen now to the new target over its `duration` and `curve`, with a controller it creates and disposes itself.

[Full answer →](https://irbisa.com/topic/animations/how-does-an-implicit-animation-widget-like-animatedcontainer-or-animatedopacity/)

### 3. What is wrong with this `State`, and why does its widget test fail with "was disposed with an active Ticker"?

```dart
class _FaderState extends State<Fader> with SingleTickerProviderStateMixin {
  @override
  Widget build(BuildContext context) {
    final controller = AnimationController(
      vsync: this,
      duration: widget.duration,
    )..forward();
    return FadeTransition(opacity: controller, child: widget.child);
  }
}
```

The controller is created in `build` and never disposed. A test that tears the tree down while it still runs fails with "was disposed with an active Ticker"; a second `build` already throws "multiple tickers were created", and with `TickerProviderStateMixin` every rebuild would leak another controller.

[Full answer →](https://irbisa.com/topic/animations/#q-65403)

### 4. Why does an `AnimationController` need `vsync`, and when do you need `TickerProviderStateMixin` instead of `SingleTickerProviderStateMixin`?

`vsync` supplies the `Ticker` that advances the controller once per frame and mutes it when its subtree is hidden. `SingleTickerProviderStateMixin` hands out exactly one ticker; a `State` with two or more controllers needs `TickerProviderStateMixin`.

[Full answer →](https://irbisa.com/topic/animations/why-does-an-animationcontroller-need-vsync/)

### 5. What does this code print, and why does `stop()` not change the controller's status?

```dart
final c = AnimationController(
  vsync: this,
  duration: const Duration(milliseconds: 400),
)..addStatusListener((s) => debugPrint(s.name));

c.forward();
await Future<void>.delayed(const Duration(milliseconds: 200));
c.stop();
debugPrint('${c.status.name} animating=${c.isAnimating}');
c.reverse();
```

It prints `forward`, then `forward animating=false`, then `reverse`, and about 200 ms later `dismissed`. Status listeners fire only when the status changes, and `stop()` freezes the value without changing the status.

[Full answer →](https://irbisa.com/topic/animations/#q-65402)

### 6. Find the bug: the like heart pops on the first tap, but every later tap toggles the icon without any animation.

```dart
class _LikeState extends State<Like> with SingleTickerProviderStateMixin {
  late final _pop = AnimationController( // disposed in dispose()
      vsync: this, duration: const Duration(milliseconds: 300));
  late final _scale = _pop.drive(TweenSequence([
    TweenSequenceItem(tween: Tween(begin: 1.0, end: 1.3), weight: 1),
    TweenSequenceItem(tween: Tween(begin: 1.3, end: 1.0), weight: 1),
  ]));
  @override
  Widget build(BuildContext context) => IconButton(
        onPressed: () {
          widget.onToggle();
          _pop.forward();
        },
        icon: ScaleTransition(scale: _scale, child: Icon(widget.icon)),
      );
}
```

`forward()` runs the controller toward its upper bound from the current value. After the first tap it is already `completed` at 1.0, so every later `forward()` has nothing to do and the heart never pops again.

[Full answer →](https://irbisa.com/topic/animations/#q-65421)

### 7. How does a `Tween` turn a controller's 0..1 into a `Color`, an `Offset` or a `TextStyle`, and what does `tween.animate(controller)` return?

A `Tween` is a formula, not an animation: give it `begin` and `end`, and `transform(t)` returns the value at `t` between them. `tween.animate(controller)` returns an `Animation<T>` that runs the controller's current value through the tween every time you read `.value`.

[Full answer →](https://irbisa.com/topic/animations/#q-65404)

### 8. Why does `Curves.easeOutBack` break an `Opacity` animation, and how do you keep the overshoot where it is allowed?

`Curves.easeOutBack` and the elastic curves deliberately go past 1 before settling (the in-curves also dip below 0), so downstream tweens receive values like 1.09. That is fine for a scale or a slide, but `Opacity` asserts that its value is within 0..1.

[Full answer →](https://irbisa.com/topic/animations/#q-65405)

### 9. How do you write a custom animation curve, and what must it return at `t = 0` and `t = 1`?

Subclass `Curve` and override `transformInternal(double t)` to map time 0..1 to progress. A curve must return exactly 0 at the start and 1 at the end (`Curve.transform` enforces that for you), so your function only shapes what happens in between.

[Full answer →](https://irbisa.com/topic/animations/how-do-you-write-a-custom-animation-curve/)

### 10. When do you use `AnimatedBuilder`, a custom `AnimatedWidget`, or a built-in `*Transition` widget to show an explicit animation?

All three listen to an `Animation` and redraw on its ticks, so you never call `setState` yourself. Reach first for a built-in `*Transition`, use `AnimatedBuilder` for a one-off effect, and subclass `AnimatedWidget` when the same effect is reused as a named component.

[Full answer →](https://irbisa.com/topic/animations/when-do-you-use-animatedbuilder-a-custom-animatedwidget-or-a-built/)

### 11. You need to pop a screen exactly when its exit animation ends: `await controller.reverse()` or a status listener, and what if the user interrupts it?

`forward()` and `reverse()` return a `TickerFuture` that completes only if the animation reaches its end. If something interrupts it (`stop()`, a call in the other direction, `dispose()`), the future never completes: a plain `await` never resumes, so the code after it, a `finally`, and any caller awaiting your method never run.

[Full answer →](https://irbisa.com/topic/animations/#q-65406)

### 12. Find the bug: after the third wrong PIN, a single shake logs the `pin_error_shown` analytics event three times.

```dart
class _PinFieldState extends State<PinField> with SingleTickerProviderStateMixin {
  late final _shake = AnimationController(vsync: this, duration: Durations.medium4);
  void onWrongPin() {
    _shake.addStatusListener((s) {
      if (s.isCompleted) widget.onShaken();
    });
    _shake.forward(from: 0);
  }
  @override
  Widget build(BuildContext context) => AnimatedBuilder(
        animation: _shake,
        builder: (_, child) => Transform.translate(
            offset: Offset(sin(_shake.value * pi * 6) * 12, 0), child: child),
        child: widget.child,
      );
} // dispose() disposes _shake
```

`onWrongPin` adds a new status listener on every call and never removes it. Listeners live as long as the controller, so the Nth shake has N listeners and `onShaken` (the analytics event, the input reset) runs N times when it completes.

[Full answer →](https://irbisa.com/topic/animations/#q-65422)

### 13. A card fades in, then its title slides up, then the button pops: one controller with `Interval`s or three controllers, and how do you keep them in sync?

One controller: a stagger is a single timeline, the controller *is* that timeline, and each `Interval` says which slice of it a property owns. One `reverse()` then plays the whole sequence backwards from wherever it was interrupted.

[Full answer →](https://irbisa.com/topic/animations/a-card-fades-in-then-its-title-slides-up-then-the-button-pops/)

### 14. A progress badge animates toward a value its parent passes down, and a new value lands mid-flight: what does `TweenAnimationBuilder` do with your tween?

It takes over your tween: on every new `end` it sets `begin` to the value currently on screen, `end` to the new target, and restarts its internal controller from 0. The badge always continues from where it is, but every retarget costs the full `duration` again.

[Full answer →](https://irbisa.com/topic/animations/#q-65410)

### 15. Your `AnimatedSwitcher` swaps the text but never animates: how does it decide the child is new, and how do you fix it?

`AnimatedSwitcher` decides "this is a new child" with `Widget.canUpdate`: same runtime type and same key means the same widget. Two `Text` widgets with different strings and no key look identical to it, so it updates the text in place with no animation.

[Full answer →](https://irbisa.com/topic/animations/your-animatedswitcher-swaps-the-text-but-never-animates/)

### 16. Why does `AnimatedList.removeItem` need a builder for a row you already removed from your data, and what must happen in the same step?

Because the deleted row must stay on screen while it animates out, and your data no longer holds it, so `AnimatedList` asks you to hand the widget back through the builder you pass to `removeItem`.

[Full answer →](https://irbisa.com/topic/animations/#q-65409)

### 17. A designer hands you a four-second celebration animation: when do you choose Lottie, Rive or a hand-built Flutter animation, and how do you play it from code?

Lottie plays a fixed After Effects timeline you start, loop or seek; Rive runs a state machine whose inputs you set from Dart, so it suits animations that react to input; hand-built Flutter motion is ordinary code that follows your theme and app state and is easy to test.

[Full answer →](https://irbisa.com/topic/animations/#q-65411)

### 18. A card grows when a details section opens and its height is unknown until layout runs: how do you animate a size you cannot write a `Tween` for?

Let layout produce the numbers and animate the container instead of the value: `AnimatedSize` measures its child, and when that measurement changes it animates its own size from the old one to the new one; you never write a `begin` or an `end`.

[Full answer →](https://irbisa.com/topic/animations/#q-65414)

### 19. How do you build your own implicit `AnimatedX` widget: what does `ImplicitlyAnimatedWidget` make you implement, and what is the contract of `forEachTween`?

Extend `ImplicitlyAnimatedWidget`, put its `State` on `AnimatedWidgetBaseState`, and implement one method, `forEachTween`: you hand the framework each tween you keep and store back the one it returns.

[Full answer →](https://irbisa.com/topic/animations/#q-65415)

### 20. A bottom sheet has to follow the user's thumb and finish the motion on its own when they let go: how do you wire an `AnimationController` to a drag?

While the finger is down you write `controller.value` yourself on every drag update; when it lifts you pass the gesture's velocity to `controller.fling(velocity: …)`, and the controller finishes the motion with a spring at the speed the thumb left behind.

[Full answer →](https://irbisa.com/topic/animations/#q-65412)

### 21. The card snaps back with `easeOut` and testers say the motion feels dead: when does a physics simulation beat any curve you could pick?

A curve has a fixed shape and a fixed duration, so it cannot use the speed the card already has; a `Simulation` starts from the real velocity and physical constants, and its duration falls out of the physics. "Feels dead" means the card ignored the speed it was released with.

[Full answer →](https://irbisa.com/topic/animations/#q-65413)
