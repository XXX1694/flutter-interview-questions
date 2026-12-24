# Responsive & Adaptive UI interview questions

Breakpoints, LayoutBuilder, NavigationRail, foldables, orientation, SafeArea, text scaling. Middle · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/adaptive-layout/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is the difference between responsive and adaptive UI in Flutter?

Responsive UI rearranges the same content to fit the space it has; adaptive UI changes how the app behaves for the device, input and platform. A grid that changes its column count is responsive; swapping a bottom bar for a navigation rail is adaptive.

[Full answer →](https://irbisa.com/topic/adaptive-layout/what-is-the-difference-between-responsive-and-adaptive-ui-in-flutter/)

### 2. What is the difference between `MediaQuery` and `LayoutBuilder`, and which one should decide a widget's layout?

`MediaQuery` describes the whole window (size, insets, text scale, user settings), while `LayoutBuilder` gives you the constraints the parent actually passed to this widget. A reusable widget picks its layout from `LayoutBuilder`; window facts like the keyboard come from `MediaQuery`.

[Full answer →](https://irbisa.com/topic/adaptive-layout/what-is-the-difference-between-mediaquery-and-layoutbuilder/)

### 3. What breakpoints do you use to switch a screen between phone, tablet and desktop layouts, and where does that check go?

Use Material 3's window size classes: compact under 600 dp, medium 600–839, expanded 840–1199, large 1200–1599, extra-large from 1600. Map the width to an enum in one function and branch on it once, at the top of the screen.

[Full answer →](https://irbisa.com/topic/adaptive-layout/what-breakpoints-do-you-use-to-switch-a-screen-between-phone-tablet-and-desktop/)

### 4. How do you handle orientation in Flutter: `MediaQuery.orientationOf`, `OrientationBuilder`, and locking with `SystemChrome`?

Rotation is just a new window size: nothing is recreated, and widgets that depend on the size rebuild. Read it with `MediaQuery.orientationOf` or `OrientationBuilder`, lock it with `SystemChrome.setPreferredOrientations`, but pick layouts from the available size, not the orientation.

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65606)

### 5. A teammate scales every size by screen width with `flutter_screenutil`. Why do many teams avoid that, and what do they use instead?

Flutter sizes are already logical pixels, so 16 dp is about the same physical size on every phone; scaling by width just makes a bigger screen show the same layout, larger. Teams keep fixed dp, flexible widgets and breakpoints, so a bigger screen shows more.

[Full answer →](https://irbisa.com/topic/adaptive-layout/a-teammate-scales-every-size-by-screen-width-with-flutter-screenutil/)

### 6. Opening the keyboard rebuilds widgets that have no text field anywhere near them. What does `MediaQuery.of(context)` have to do with it?

`MediaQuery.of(context)` subscribes a widget to every field of `MediaQueryData`, and the keyboard changes `viewInsets` on each frame of its slide-in. So every widget that called `of`, even just to read `size`, rebuilds; `MediaQuery.sizeOf(context)` depends on the size alone.

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65601)

### 7. On an iPhone the 34 px gap under this `SendBar` vanishes as soon as the keyboard opens. Which inset is `SafeArea` reading, and is this a bug?

```dart
Scaffold(
  body: Column(
    children: [
      const Expanded(child: MessageList()),
      SafeArea(
        top: false,
        child: SendBar(controller: _controller),
      ),
    ],
  ),
);
```

`SafeArea` reads `MediaQuery.padding`, which is `viewPadding` minus `viewInsets`, so once the keyboard covers the home indicator the bottom padding is zero. That is not a bug: the bar now sits on top of the keyboard, where no home-indicator gap is needed.

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65602)

### 8. Find the bug: this sign-in screen looks fine until the keyboard opens, then a yellow-and-black overflow stripe appears at the bottom.

```dart
class SignInScreen extends StatelessWidget {
  const SignInScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final height = MediaQuery.sizeOf(context).height;
    return Scaffold(
      appBar: AppBar(title: const Text('Sign in')),
      body: Column(children: [
        SizedBox(height: height * 0.4, child: const Center(child: FlutterLogo(size: 96))),
        const SignInForm(), // two fields and a button, about 200 px
      ]),
    );
  }
}
```

The header is 40% of the window height, but `MediaQuery.sizeOf` does not change when the keyboard opens, while the `Scaffold` body shrinks by the keyboard height. On an 812 px tall phone a 325 px header and a 200 px form no longer fit into the roughly 370 px left, so the `Column` overflows.

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65619)

### 9. Your custom bottom bar shows three dots for labels at 200% system font size. What does `MediaQuery.textScalerOf` give you, and where is clamping defensible?

`MediaQuery.textScalerOf(context)` returns a `TextScaler`, and `scaler.scale(14)` is the size a 14 px font is really drawn at. Fix the layout so it grows with the text; clamping the scale is a last resort for the one piece of chrome that cannot reflow.

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65607)

### 10. This grid is 1000 px wide. How many columns does it lay out, how wide is each card, and what changes inside a 400 px side pane?

```dart
GridView.builder(
  gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
    maxCrossAxisExtent: 240,
    crossAxisSpacing: 16,
    mainAxisSpacing: 16,
    childAspectRatio: 0.75,
  ),
  itemCount: products.length,
  itemBuilder: (context, i) => ProductCard(product: products[i]),
);
```

Four columns of 238 px: the count is `(1000 / (240 + 16)).ceil()` = 4, and the width is `(1000 − 3 × 16) / 4`. In a 400 px pane the same code gives two columns of 192 px; the grid reflows from its own width, with no breakpoint list.

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65610)

### 11. A row of cards is wrapped in `IntrinsicHeight` so they match the tallest one, and the list starts to jank. What is that widget costing you?

`IntrinsicHeight` asks its whole subtree how tall it would like to be before laying it out for real. That is an extra pass over the subtree on every layout, and nested intrinsic widgets multiply the passes; Flutter's docs warn it can be O(N²) in the depth of the tree.

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65612)

### 12. Find the bug: `StatCard` lays out correctly in a grid, but the dashboard's horizontal strip of the same cards throws a layout error.

```dart
class StatCard extends StatelessWidget {
  const StatCard({super.key, required this.stat});
  final Stat stat;
  @override
  Widget build(BuildContext context) => LayoutBuilder(
        builder: (context, c) => c.maxWidth >= 240
            ? Row(children: [Expanded(child: Text(stat.label)), Text(stat.value)])
            : Column(children: [Text(stat.label), Text(stat.value)]),
      );
}
// dashboard: a strip of cards that scrolls sideways
Widget statStrip(List<Stat> stats) => ListView(
      scrollDirection: Axis.horizontal,
      children: [for (final s in stats) StatCard(stat: s)],
    );
```

A horizontal `ListView` gives its children unbounded width, so `c.maxWidth` is `double.infinity`, the `>= 240` check always picks the `Row`, and an `Expanded` inside a `Row` with unbounded width throws "RenderFlex children have non-zero flex but incoming width constraints are unbounded".

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65620)

### 13. Resizing a desktop window from phone width to full screen resets the tab you were on. How do you wire a bottom bar and a navigation rail to one router?

Keep the selected tab in the router, not in the chrome, and swap only the chrome around one shell: `NavigationBar` when compact, `NavigationRail` from 600 dp. With go_router's `StatefulShellRoute` the shell carries a `GlobalKey`, so moving it between layouts keeps every tab's stack.

[Full answer →](https://irbisa.com/topic/adaptive-layout/resizing-a-desktop-window-from-phone-width-to-full-screen-resets-the-tab-you/)

### 14. The iOS build has to feel native. How much do Flutter's `.adaptive` constructors give you, and what is left to branch by hand?

The `.adaptive` constructors cover a short list of controls that draw their Cupertino twin on iOS and macOS. Page transitions, scroll physics and text selection already follow the platform; app bars, sheets, pickers and context menus you branch yourself.

[Full answer →](https://irbisa.com/topic/adaptive-layout/the-ios-build-has-to-feel-native/)

### 15. The same Flutter screen now ships to desktop and web. What has to change for a mouse and keyboard beyond a wider layout?

Everything a finger never needed: hover feedback and a pointer cursor, a right-click menu, a visible focus ring with a sensible tab order, and scroll views a mouse can drag where users expect it.

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65611)

### 16. Your inbox is a list on a phone and list-plus-message on a tablet. After rotating into two panes, the back gesture pops an invisible route. How do you model this?

Make the selected message state, not a pushed route. Keep `selectedId` above the width check and derive navigation from it: two panes when wide, a declarative `Navigator` page list when narrow. A rotation then builds the other branch and there is nothing hidden to pop.

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65604)

### 17. A desktop user drags this window narrower: the list jumps back to the top and the selection is gone. What happens to the state when the width crosses 840?

```dart
class OrdersScreen extends StatelessWidget {
  const OrdersScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, c) => c.maxWidth >= 840
          ? const WideOrders()    // StatefulWidget: list + detail, owns _selectedId
          : const NarrowOrders(), // StatefulWidget: list only, owns _selectedId
    );
  }
}
```

Crossing 840 swaps `WideOrders` for `NarrowOrders`. Flutter reuses an element only when the new widget has the same `runtimeType` and key, so it unmounts the old subtree and disposes every `State`, `ScrollController` and `TextEditingController` in it, selection and scroll offset included.

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65615)

### 18. The app is dragged into Android split screen, and on a foldable half the form ends up under the hinge. What does Flutter tell you about that hardware?

`MediaQuery.displayFeaturesOf(context)` lists folds, hinges and cutouts in window coordinates. Split screen and unfolding arrive as an ordinary size change: widgets stay alive and get new constraints, so a layout that reads its size in `build` simply follows.

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65608)

### 19. The design has to hold at four widths and at 200% text scale. How do you test that without maintaining forty golden files?

Split the job. "Does it lay out at all?" is a plain widget-test assertion you can loop over every width and text scale for free; "does it look right?" is a golden, and a handful of those is enough.

[Full answer →](https://irbisa.com/topic/adaptive-layout/#q-65614)

### 20. Phone, tablet and desktop from one Flutter codebase: do you write three widget trees or one tree full of width conditionals?

Neither: split by layer. Content widgets never ask how wide the window is, and one thin layout per window size class arranges them, so behaviour is written once and only the arrangement differs.

[Full answer →](https://irbisa.com/topic/adaptive-layout/phone-tablet-and-desktop-from-one-flutter-codebase/)
