# Flutter Internals interview questions

Three trees, RenderObject, Element tree, BuildOwner, rendering pipeline. Senior · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/flutter-internals/)** · [All Flutter topics](../README.md#all-topics)

### 1. What are Flutter's bindings (`WidgetsFlutterBinding`, `SchedulerBinding`, `RendererBinding`, `GestureBinding`), and what does each one own?

Bindings are singletons that connect the engine to the framework, one per area, and `WidgetsFlutterBinding` mixes them all into one class. Each mixin owns one job, from pointer events to the build owner.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62301)

### 2. Explain Flutter's three trees: Widget, Element, RenderObject. Why three trees instead of one?

Widgets are cheap immutable descriptions rebuilt all the time, Elements are the long-lived instances that hold state and position, and RenderObjects do the expensive layout and painting. Splitting them lets Flutter rebuild descriptions freely while reusing the costly objects.

[Full answer →](https://irbisa.com/topic/flutter-internals/explain-flutters-three-trees/)

### 3. How does Flutter draw its UI without native OEM widgets, and what do the framework, engine and embedder each do?

Flutter never asks the platform for a button or a text view: it paints every pixel itself with its own renderer into a surface the platform provides. The OS only hosts that surface and delivers input and lifecycle events; the AOT-compiled Dart code runs in the engine inside your app process.

[Full answer →](https://irbisa.com/topic/flutter-internals/how-does-flutter-draw-its-ui-without-native-oem-widgets/)

### 4. Toggling the switch below resets `Counter` to zero every time. Why does it lose its `State`, and how do you keep it?

```dart
@override
Widget build(BuildContext context) {
  const counter = Counter(); // StatefulWidget that keeps its own count
  return Column(
    children: [
      Switch(
        value: _padded,
        onChanged: (v) => setState(() => _padded = v),
      ),
      _padded
          ? const Padding(padding: EdgeInsets.all(16), child: counter)
          : counter,
    ],
  );
}
```

Because the widget at that slot changes type. When `_padded` flips, the Column's second child goes from `Counter` to `Padding`; `Widget.canUpdate` fails, so the old element and its `State` are thrown away and a fresh `Counter` is inflated one level deeper.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62312)

### 5. What is an Element's lifecycle (mount, update, deactivate, activate, unmount), and when does `State.dispose` actually run?

An Element is mounted when its widget first appears, updated in place while the widget keeps the same type and key, deactivated when it leaves the tree, and unmounted at the end of that frame unless a `GlobalKey` claimed it back. `State.dispose` runs only at unmount, not at removal.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62306)

### 6. How does Flutter's rendering pipeline work, and what happens between a `setState` and pixels on screen?

`setState` only marks an element dirty and requests a frame. On the next vsync Flutter runs a fixed pipeline (animate, build, layout, paint, composite on the UI thread, then rasterize on the raster thread), and each stage must fit into one refresh interval: about 16 ms at 60 Hz, 8 ms at 120 Hz.

[Full answer →](https://irbisa.com/topic/flutter-internals/how-does-flutters-rendering-pipeline-work/)

### 7. What is the difference between transient, persistent and post-frame callbacks, and when do you use `addPostFrameCallback`?

When vsync arrives, `SchedulerBinding` runs three kinds of callback in a fixed order: transient ones first, then persistent ones that build the frame, then post-frame ones once it is finished.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62303)

### 8. Wrapping a `Column` child in `Positioned` throws "Incorrect use of ParentDataWidget". What was `Positioned` actually trying to do?

`Positioned` draws nothing. It writes `top`/`left` into the child render object's `parentData` slot, and only a `Stack` puts a slot there that has those fields.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62304)

### 9. This setter runs on every rebuild through `updateRenderObject`, and the timeline shows layout every frame. What is wrong with it?

```dart
class RenderBadge extends RenderBox {
  RenderBadge({required Color color}) : _color = color;

  Color _color;
  set color(Color value) {
    _color = value;
    markNeedsLayout();
  }

  @override
  void performLayout() => size = constraints.constrain(const Size.square(24));

  @override
  void paint(PaintingContext context, Offset offset) => context.canvas
      .drawCircle(offset + size.center(Offset.zero), 12, Paint()..color = _color);
}
```

Two things: it calls `markNeedsLayout` where `markNeedsPaint` is enough, and it has no equality guard. Since `updateRenderObject` re-assigns every property on every rebuild, each rebuild re-runs layout up to the nearest relayout boundary, and paint after it, even when the colour did not change.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62305)

### 10. Find the bug: `StatusDot` keeps its first color even after its parent rebuilds it with a new one.

```dart
class StatusDot extends LeafRenderObjectWidget {
  const StatusDot({super.key, required this.color});
  final Color color;
  @override
  RenderStatusDot createRenderObject(BuildContext context) => RenderStatusDot(color);
}
class RenderStatusDot extends RenderBox {
  RenderStatusDot(this._color);
  Color _color;
  set color(Color v) { if (v == _color) return; _color = v; markNeedsPaint(); }
  @override void performLayout() => size = constraints.constrain(const Size.square(12));
  @override void paint(PaintingContext context, Offset offset) => context.canvas.drawCircle(offset + size.center(Offset.zero), 6, Paint()..color = _color);
}
```

`StatusDot` never overrides `updateRenderObject`, so a new `color` never reaches the render object. The element keeps the `RenderStatusDot` it created on the first build, and that keeps painting the original color until the widget is remounted.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62315)

### 11. How does hit testing work in Flutter, and why is a child that overflows its parent not tappable?

On pointer down Flutter walks the render tree from the root and asks each `RenderBox` whether the point is inside it; everything that says yes is collected into a `HitTestResult`, deepest first, and the event is dispatched along that path.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-2304)

### 12. You push an opaque route over a page whose `AnimationController` is running. Does that controller keep ticking underneath?

No. The `Overlay` builds everything hidden behind an opaque route inside `TickerMode(enabled: false)`, and a muted ticker stops calling its callback, so the animation freezes until the route is popped.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62307)

### 13. What is `debugFillProperties` for, and how do you make a custom widget show its fields in the Flutter Inspector?

`debugFillProperties` is the `Diagnosticable` hook that lists an object's properties for debugging tools. Override it in your widget, `State` or render object and add typed properties; the Inspector, `debugDumpApp` and framework error messages will then show them.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62314)

### 14. Why can Flutter afford to rebuild thousands of widgets per frame, and when does that stop being true?

Because rebuilding widgets only creates small immutable objects and compares them; the expensive Elements and RenderObjects are reused and touched only when something actually changed. A rebuild costs Dart allocations and calls, not layout and paint.

[Full answer →](https://irbisa.com/topic/flutter-internals/why-can-flutter-afford-to-rebuild-thousands-of-widgets-per-frame/)

### 15. A parent and one of its descendants both call `setState` before the same frame. How many times does the descendant build?

Once. `BuildOwner` sorts the dirty list by depth, so the parent builds first, and the descendant's own dirty flag is consumed by that same pass.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62308)

### 16. A route transition throws "Duplicate GlobalKeys detected in widget tree". What is a `GlobalKey` actually doing under the hood?

A `GlobalKey` is a registry entry: one key points at exactly one live element. The error means two subtrees claimed the same entry in one frame, for example the outgoing and incoming page during a push animation.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62309)

### 17. What are `BuildOwner` and `PipelineOwner`, and why is the work split between them?

They are the two managers of a frame: `BuildOwner` drives the Element tree through the build phase, `PipelineOwner` drives the RenderObject tree through layout, compositing bits, paint and semantics.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-2302)

### 18. A render object calls `markNeedsLayout`. How far up the tree does that dirt travel, and what stops it?

It climbs to the nearest relayout boundary and stops there. That is the only reason a size change deep inside a list does not re-lay-out the whole screen.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62302)

### 19. Find the bug: after the text inside `RenderCaption` changes, the padded caption keeps its old size or the debug build asserts.

```dart
class RenderCaption extends RenderShiftedBox {
  RenderCaption() : super(null);
  static const double padding = 8;

  @override
  void performLayout() {
    final child = this.child!;
    child.layout(constraints.deflate(const EdgeInsets.all(padding)));
    (child.parentData! as BoxParentData).offset = const Offset(padding, padding);
    size = constraints.constrain(
      Size(child.size.width + padding * 2, child.size.height + padding * 2),
    );
  }
}
```

`performLayout` reads `child.size` but lays the child out without `parentUsesSize: true`. Debug builds throw "RenderBox.size accessed beyond the scope of…"; in release, when the child later changes size, the caption keeps its old size, so content overflows or leaves a gap.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-62316)

### 20. How does compositing work in Flutter, and when does a render object get its own layer?

Paint does not produce a bitmap: it records drawing commands into a tree of layers, and compositing turns that layer tree into a scene for the raster thread. A separate layer lets a subtree be repainted, moved or faded without repainting its neighbours.

[Full answer →](https://irbisa.com/topic/flutter-internals/#q-2303)

### 21. Why can't `LayoutBuilder`'s builder call `setState` on an ancestor, and how does it build widgets in the middle of layout at all?

Because the builder does not run in the build phase. It runs inside `performLayout`, in a build scope the framework opens while layout is already in progress, and by then the ancestors' build is over.

[Full answer →](https://irbisa.com/topic/flutter-internals/why-cant-layoutbuilders-builder-call-setstate-on-an-ancestor/)

### 22. How do you write a custom `RenderBox`, and when is it the right tool instead of composing widgets or a `CustomPainter`?

You write a `RenderObjectWidget` that creates and updates a `RenderBox`, and the box implements layout, paint and hit testing itself. Reach for it only when you need a layout rule no combination of existing widgets expresses, or need to avoid extra rebuilds and layers on a hot path.

[Full answer →](https://irbisa.com/topic/flutter-internals/how-do-you-write-a-custom-renderbox/)
