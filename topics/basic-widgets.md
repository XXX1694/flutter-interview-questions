# Basic Widgets interview questions

Core layout widgets: Container, Row, Column, Stack, ListView. Junior · 24 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/basic-widgets/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is the difference between `Container`, `SizedBox`, `Padding` and `ColoredBox`?

`SizedBox`, `Padding` and `ColoredBox` each do one job. `Container` is a convenience widget that combines size, padding, margin, decoration and transform, and builds those single-purpose widgets for you.

[Full answer →](https://irbisa.com/topic/basic-widgets/what-is-the-difference-between-container-sizedbox-padding-and-coloredbox/)

### 2. What happens when this `Container` is built, and how do you fix it?

```dart
Container(
  color: Colors.white,
  padding: const EdgeInsets.all(16),
  decoration: BoxDecoration(
    borderRadius: BorderRadius.circular(12),
  ),
  child: const Text('Card'),
)
```

In debug it fails an assertion in the constructor: "Cannot provide both a color and a decoration". `color` is only a shorthand for `decoration: BoxDecoration(color: ...)`, so move the colour into the `BoxDecoration`.

[Full answer →](https://irbisa.com/topic/basic-widgets/#q-60417)

### 3. In `Row` and `Column`, what do `mainAxisAlignment`, `crossAxisAlignment` and `mainAxisSize` control?

The main axis is the direction the children are laid out in (horizontal for `Row`, vertical for `Column`); the cross axis is perpendicular to it. `mainAxisAlignment` places children along the main axis, `crossAxisAlignment` across it.

[Full answer →](https://irbisa.com/topic/basic-widgets/in-row-and-column-what-do-mainaxisalignment-crossaxisalignment-and-mainaxissize/)

### 4. What is the difference between `Expanded` and `Flexible`?

`Expanded` is `Flexible` with `fit: FlexFit.tight`: the child is forced to fill exactly the share of free space it was given. Plain `Flexible` lets the child stay smaller than its share.

[Full answer →](https://irbisa.com/topic/basic-widgets/what-is-the-difference-between-expanded-and-flexible/)

### 5. What do `AspectRatio`, `FittedBox` and `ConstrainedBox` do, and when do you use each?

All three change size rather than draw anything: `AspectRatio` picks a size with a fixed width-to-height ratio, `FittedBox` scales its child to fit the space, and `ConstrainedBox` adds min/max limits on top of the parent's constraints.

[Full answer →](https://irbisa.com/topic/basic-widgets/what-do-aspectratio-fittedbox-and-constrainedbox-do/)

### 6. How does `Stack` work with `Positioned`, and when do you use it instead of `Row` or `Column`?

`Stack` paints its children on top of each other, the last one on top. Use it whenever widgets must overlap (a caption over a photo, a badge on an icon, a loader over a form), which `Row` and `Column` cannot do.

[Full answer →](https://irbisa.com/topic/basic-widgets/how-does-stack-work-with-positioned/)

### 7. What does `Wrap` do, and how is it different from a `Row` that overflows?

`Wrap` fills a line with children and then starts a new one, like words in a paragraph; a `Row` has exactly one line, so too many children overflow it with yellow stripes. Tag chips, filters and hashtags belong in a `Wrap`.

[Full answer →](https://irbisa.com/topic/basic-widgets/what-does-wrap-do/)

### 8. This row works for short names but breaks on long ones. What error appears, and how do you fix it?

```dart
Row(
  children: const [
    Icon(Icons.person),
    SizedBox(width: 8),
    Text('Konstantin Konstantinopolsky-Vasilevsky, Senior Software Engineer, Platform Team'),
    Icon(Icons.chevron_right),
  ],
)
```

"A RenderFlex overflowed by N pixels on the right", drawn as yellow-and-black stripes. A `Row` lets a non-flexible child be as wide as it wants, so the long `Text` stays on one line and runs past the edge; wrap it in `Expanded` and add `maxLines: 1` with `TextOverflow.ellipsis`.

[Full answer →](https://irbisa.com/topic/basic-widgets/#q-60409)

### 9. What does `SafeArea` do, and where should you put it?

`SafeArea` pads its child so it stays clear of the notch, the status bar, rounded corners and the home indicator. It reads those insets from `MediaQuery.padding` and passes down a `MediaQuery` with them removed, so a nested `SafeArea` adds nothing.

[Full answer →](https://irbisa.com/topic/basic-widgets/what-does-safearea-do/)

### 10. What is the difference between `ListView(children: ...)`, `ListView.builder` and a `Column` in a `SingleChildScrollView`?

`ListView.builder` creates rows on demand as they scroll into view, so ten thousand items cost about one screenful. `ListView(children:)` creates every child widget up front, and a `Column` in a `SingleChildScrollView` builds and lays out all of them.

[Full answer →](https://irbisa.com/topic/basic-widgets/what-is-the-difference-between-listview-children-listview-builder-and-a-column/)

### 11. What is the difference between `Visibility`, `Opacity` and `Offstage`?

They hide a widget at different levels: `Visibility(visible: false)` removes it from the tree, `Opacity(opacity: 0)` keeps it laid out and tappable but invisible, and `Offstage` keeps it alive but takes no space, paints nothing and ignores taps.

[Full answer →](https://irbisa.com/topic/basic-widgets/what-is-the-difference-between-visibility-opacity-and-offstage/)

### 12. What are the Material 3 button widgets, and when do you pick each?

Material 3 buttons differ in emphasis, and you pick by how important the action is: `FilledButton` for the main action, `OutlinedButton` for a secondary one, `TextButton` for the quietest.

[Full answer →](https://irbisa.com/topic/basic-widgets/#q-401)

### 13. Why does an `InkWell` inside a coloured `Container` show no ripple, and what do you use instead?

`InkWell` paints its ripple on the nearest `Material` ancestor, and the `Container` colour is painted above that `Material`, covering the splash. Use `Ink(color: ...)` so the colour is drawn on the `Material` under the splash.

[Full answer →](https://irbisa.com/topic/basic-widgets/#q-60401)

### 14. How do you show images from assets, the network, memory and a file, and how is `Image.network` different from `NetworkImage`?

`Image` has a named constructor per source: `Image.asset`, `Image.network`, `Image.memory` and `Image.file`. `Image.network` is a widget; inside it uses `NetworkImage`, an `ImageProvider` that downloads and decodes and is the thing you pass where an API wants a provider, not a widget.

[Full answer →](https://irbisa.com/topic/basic-widgets/how-do-you-show-images-from-assets-the-network-memory-and-a-file/)

### 15. How do you show a `SnackBar`, and what is `ScaffoldMessenger` for?

Call `ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: ...))`. `ScaffoldMessenger` sits above all routes (`MaterialApp` creates one) and owns the snackbar queue, so a message survives a route change and shows on whichever `Scaffold` is current.

[Full answer →](https://irbisa.com/topic/basic-widgets/#q-60413)

### 16. How do you build tabs with `TabBar`, `TabBarView` and `DefaultTabController`?

Wrap the screen in `DefaultTabController(length: n)`, put a `TabBar` in `AppBar.bottom` and a `TabBarView` in the body. The controller keeps the selected tab and the swipe position in sync between the two.

[Full answer →](https://irbisa.com/topic/basic-widgets/#q-60415)

### 17. Explain "constraints go down, sizes go up, parent sets position". Why is `width: 300` on a `Container` sometimes ignored?

Each parent passes its child min/max constraints, the child picks a size within them, and the parent decides where to place it. A child cannot break its constraints: under a **tight** constraint (`min == max`) there is exactly one allowed size, so `width: 300` is silently clamped to it.

[Full answer →](https://irbisa.com/topic/basic-widgets/explain-constraints-go-down-sizes-go-up-parent-sets-position/)

### 18. Putting a `ListView` inside a `Column` throws a layout error. What causes it, and what are the fixes?

A `Column` gives its children unbounded height, and a `ListView` tries to be as tall as its constraints allow: here, infinite. Flutter stops with "Vertical viewport was given unbounded height".

[Full answer →](https://irbisa.com/topic/basic-widgets/#q-60403)

### 19. How does `GridView` decide a tile's height, and why do tiles overflow on a narrower phone?

The grid delegate sets the tile size and the content gets no vote: with `crossAxisCount`, tile width = (available width − spacing) ÷ count, and height = width ÷ `childAspectRatio`. A narrower phone means a shorter tile while the text keeps its size, so it overflows there.

[Full answer →](https://irbisa.com/topic/basic-widgets/#q-60408)

### 20. Tapping this button throws "Scaffold.of() called with a context that does not contain a Scaffold". Why, and how do you fix it?

```dart
class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      drawer: const Drawer(child: Text('Menu')),
      body: Center(
        child: TextButton(
          onPressed: () => Scaffold.of(context).openDrawer(),
          child: const Text('Open menu'),
        ),
      ),
    );
  }
}
```

`Scaffold.of(context)` searches upward from `context`, and the `context` passed to `HomePage.build` belongs to `HomePage`, which sits above the `Scaffold` it creates. Give the button a context below the `Scaffold` with a `Builder`, or move the button into its own widget.

[Full answer →](https://irbisa.com/topic/basic-widgets/#q-60414)

### 21. Find the bug: after switching to another bottom tab and back, the feed jumps to the top and loads its data again.

```dart
class _HomeShellState extends State<HomeShell> {
  int _index = 0;
  static const _pages = [FeedPage(), SearchPage(), ProfilePage()];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: _pages[_index],
      bottomNavigationBar: NavigationBar(
        selectedIndex: _index,
        onDestinationSelected: (i) => setState(() => _index = i),
        destinations: _destinations,
      ),
    );
  }
}
```

`body: _pages[_index]` puts a different widget into the same slot on every switch, so Flutter unmounts the old page and disposes its `State` together with the scroll position and the loaded data. Use `IndexedStack(index: _index, children: _pages)` so every page stays mounted.

[Full answer →](https://irbisa.com/topic/basic-widgets/#q-60418)

### 22. What is the difference between implicit and explicit animations, and which should you reach for first?

An implicit animation animates a property for you whenever its value changes. An explicit one gives you an `AnimationController` that you start, stop, repeat and reverse yourself. Start with implicit; take a controller only when the animation has a life of its own.

[Full answer →](https://irbisa.com/topic/basic-widgets/what-is-the-difference-between-implicit-and-explicit-animations/)

### 23. How does `CustomPainter` work, and when would you use it?

`CustomPainter` gives you a `Canvas` to draw what widgets cannot express: charts, progress rings, signatures, custom shapes. You extend it, implement `paint(canvas, size)` and `shouldRepaint(oldDelegate)`, and pass it to a `CustomPaint` widget.

[Full answer →](https://irbisa.com/topic/basic-widgets/how-does-custompainter-work/)

### 24. Find the bug: this upload ring stays at its first value, although the parent calls `setState` and passes a new `RingPainter(_progress)`.

```dart
class RingPainter extends CustomPainter {
  RingPainter(this.progress);
  final double progress; // 0.0 to 1.0

  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = 8;
    final rect = (Offset.zero & size).deflate(4);
    canvas.drawArc(rect, -math.pi / 2, progress * 2 * math.pi, false, paint);
  }

  @override
  bool shouldRepaint(RingPainter oldDelegate) => false;
}
```

`shouldRepaint` always returns `false`, so when the parent rebuilds with a new painter, the render object keeps the old picture and the ring stays stuck. Return `true` when an input that affects the drawing changed: `oldDelegate.progress != progress`.

[Full answer →](https://irbisa.com/topic/basic-widgets/#q-60419)
