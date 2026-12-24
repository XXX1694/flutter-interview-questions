# Slivers & Scrolling interview questions

CustomScrollView, SliverAppBar, ScrollController, ScrollPhysics, NestedScrollView, keep-alives. Senior · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/slivers-scrolling/)** · [All Flutter topics](../README.md#all-topics)

### 1. What are slivers, and when do you build a screen with `CustomScrollView` instead of a `ListView`?

A sliver is a piece of a scrollable area that lays itself out from the current scroll offset instead of from a box size. `CustomScrollView` stacks several slivers in one scroll with one position, which a `ListView` (a single sliver list) cannot do.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65717)

### 2. What happens when this `CustomScrollView` is laid out, and how do you fix it?

```dart
CustomScrollView(
  slivers: [
    const SliverAppBar(title: Text('Orders'), pinned: true),
    const Padding(
      padding: EdgeInsets.all(16),
      child: Text('Recent orders'),
    ),
    ListView.builder(
      itemCount: orders.length,
      itemBuilder: (_, i) => OrderTile(order: orders[i]),
    ),
  ],
)
```

In debug mode it throws as the viewport builds its children: "A RenderViewport expected a child of type RenderSliver but received a child of type RenderPadding". Every entry in `slivers` must be a sliver, and `Padding` and `ListView` are box widgets.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65720)

### 3. How do you add pull-to-refresh, and why does `RefreshIndicator` sometimes not trigger when the list is shorter than the screen?

Wrap the scrollable in `RefreshIndicator` and return a `Future` from `onRefresh`; the spinner stays until it completes. A list that fits on screen is not draggable unless it is primary or has `AlwaysScrollableScrollPhysics`, so nothing reaches the indicator.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65718)

### 4. How does `SliverAppBar` build a collapsing header: what do `pinned`, `floating`, `snap`, `expandedHeight` and `FlexibleSpaceBar` each do?

`expandedHeight` is the open size, the toolbar is the collapsed size, and the flags decide what happens in between: `pinned` keeps the toolbar on screen, `floating` brings the bar back on any upward scroll, `snap` finishes that motion on release.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65703)

### 5. How does `SliverPersistentHeader` shrink a section header from 180 px to 56 px and keep it pinned, and what does `shouldRebuild` decide?

The delegate declares `maxExtent` and `minExtent`; the sliver reserves `maxExtent` of scroll and calls `build` with a `shrinkOffset` that is the scroll offset capped at `maxExtent`; the header is fully collapsed at `maxExtent - minExtent`. With `pinned: true` it then parks at `minExtent`.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65709)

### 6. What does `shrinkWrap: true` do, why is it a performance smell, and how do you put a list inside another scrollable correctly?

`shrinkWrap: true` makes a list as tall as its content instead of filling the viewport, and to know that height it builds and lays out every child, so the list is no longer lazy.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65702)

### 7. How do you use a `ScrollController` (listen to the offset, `jumpTo`/`animateTo`, trigger load-more), and why does reading `offset` in `initState` throw?

A `ScrollController` gives you the attached `ScrollPosition`: read `offset` or `position.extentAfter` in a listener and move with `jumpTo` or `animateTo`. In `initState` no scroll view has attached a position yet, so `offset` asserts.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65704)

### 8. What is wrong with this infinite-scroll code, and why does it request the same page several times?

```dart
class _FeedState extends State<Feed> {
  @override
  Widget build(BuildContext context) {
    final controller = ScrollController();
    controller.addListener(() {
      if (controller.position.extentAfter < 500) {
        widget.onLoadMore();
      }
    });
    return ListView.builder(
      controller: controller,
      itemCount: widget.items.length,
      itemBuilder: (_, i) => ItemTile(item: widget.items[i]),
    );
  }
}
```

The listener calls `onLoadMore` on every scroll frame while the user is within 500 px of the end, so one gesture sends many requests for the same page. And the controller is created in `build`, so every rebuild makes a new one that is never disposed.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65719)

### 9. Find the bug: after the user sends a message, the newest message is hidden just below the visible area.

```dart
void _send(Message m) {
  setState(() => _messages.add(m));
  _scroll.animateTo(
    _scroll.position.maxScrollExtent,
    duration: const Duration(milliseconds: 250),
    curve: Curves.easeOut,
  );
}

@override
Widget build(BuildContext context) => ListView.builder(
      controller: _scroll,
      itemCount: _messages.length,
      itemBuilder: (_, i) => Bubble(message: _messages[i]),
    );
```

`setState` only marks the list dirty; the new row is built and laid out in the next frame. `maxScrollExtent` read right after it is still the old end, so the list animates to where it already is and the new message stays one row below the fold.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65722)

### 10. When do you use `NotificationListener<ScrollNotification>` instead of a `ScrollController`, and why does a nested carousel trigger your feed's load-more?

A controller reports only the position it is attached to; a `NotificationListener` hears every scrollable below it, including ones you did not create. That is why the horizontal carousel's notifications reach the feed's listener; filter on `depth == 0`.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65705)

### 11. Find the bug: on tablets the feed shows the first page of 10 posts and never loads the next one; on phones paging works.

```dart
@override
void initState() {
  super.initState();
  _scroll.addListener(_onScroll); // the parent has already loaded page 1
}

void _onScroll() {
  if (_scroll.position.extentAfter < 400) widget.onLoadMore(); // guarded
}

@override
Widget build(BuildContext context) => ListView.builder(
      controller: _scroll,
      itemCount: widget.posts.length,
      itemBuilder: (_, i) => PostTile(post: widget.posts[i]),
    );
```

A `ScrollController` listener runs only when the offset changes. On a tall screen the first 10 posts fit, `maxScrollExtent` is 0 and there is nothing to scroll, so `_onScroll` never runs and page 2 is never requested.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65723)

### 12. What do `ScrollPhysics` control (`Bouncing`, `Clamping`, `NeverScrollable`, `AlwaysScrollable`), and how do you change the scroll feel for the whole app?

`ScrollPhysics` decides how a scroll position reacts to a drag, to the edges and to a fling. The platform default comes from `ScrollBehavior` (bouncing on iOS and macOS, clamping elsewhere), and a `physics` you pass is applied on top of that default through `applyTo`.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65706)

### 13. How many rows beyond the visible window does `ListView.builder` actually build, and what does that mean for a row that fires a request in `initState`?

Everything within 250 logical pixels above and below the viewport is built and laid out but not painted: that is the default `cacheExtent`. With 96 px rows that is about three extra rows on each side.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/how-many-rows-beyond-the-visible-window-does-listview-builder-actually-build/)

### 14. How do you scroll a lazy list to item 500 when that row has never been built?

You need the row's scroll offset, and a lazy list knows it only for rows it has laid out. With a fixed or computable row height the offset is arithmetic; otherwise use a list that can jump to an index, such as `scrollable_positioned_list` or `super_sliver_list`.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65721)

### 15. In this `ReorderableListView`, a row dragged downward lands one slot below the drop point, and row state ends up on the wrong task. What are the two bugs?

```dart
ReorderableListView.builder(
  itemCount: tasks.length,
  onReorder: (oldIndex, newIndex) {
    setState(() {
      final task = tasks.removeAt(oldIndex);
      tasks.insert(newIndex, task);
    });
  },
  itemBuilder: (context, i) => TaskTile(
    key: ValueKey(i),
    task: tasks[i],
  ),
)
```

`newIndex` is measured while the dragged row is still in the list, so a downward move must subtract one before inserting. And `ValueKey(i)` ties each element to a position instead of to a task, so state stays put while the data moves.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65713)

### 16. How does `AutomaticKeepAliveClientMixin` keep a list row alive after it scrolls away, how does it fail silently, and what does it cost?

A lazy sliver unmounts rows that leave the viewport plus cache extent, disposing their `State`. The mixin asks the enclosing `KeepAlive` wrapper to keep that one element mounted instead, so a playing video or a half-typed field survives.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65708)

### 17. When do you need `NestedScrollView`, and why do the first rows of each tab hide behind its pinned `SliverAppBar`?

You need it when a collapsing header sits above a `TabBarView` or `PageView` whose pages scroll on their own. It runs two scroll positions, and the overlap a pinned header creates in the outer one does not reach the inner lists unless you pass it across.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65710)

### 18. Switching tabs resets the list to the top, and after Android kills the app in the background it also starts at the top. What fixes each case?

Two mechanisms. `PageStorageKey` keeps the offset in an in-memory bucket that lives as long as the route; `restorationId` writes it into the platform's state-restoration data, so it survives the process being killed.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65712)

### 19. Ten thousand rows of varying height: the scrollbar thumb keeps resizing as you scroll and `jumpTo(maxScrollExtent)` never reaches the end. Why?

A `SliverList` cannot know the height of a row it has not built, so `maxScrollExtent` is an estimate extrapolated from the rows laid out so far, and it changes whenever that sample changes.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65716)

### 20. A chat loads older messages upward and new ones downward, and every history page shoves the thread down a screenful. How do you keep the anchor still?

Put both halves in one `CustomScrollView` with a `center` key: slivers listed before the centre sliver are laid out at negative scroll offsets, so prepending history moves `minScrollExtent` instead of the content under the user's thumb.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65714)

### 21. A table needs its first column pinned while the rest scrolls, and the two halves must never drift a pixel apart. How do you link them?

Not with one shared `ScrollController`: it can hold several positions, but a drag moves only its own position, and reading `offset` asserts once two are attached. Either mirror two controllers, or make it one scrollable.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65711)

### 22. A custom `RenderSliver` paints in the right place but the next sliver starts too low. What must `performLayout` set, and when is `SliverLayoutBuilder` enough?

`performLayout` must assign `geometry`; the viewport starts the next sliver after your `layoutExtent`, not after what you painted. If you only need to read `SliverConstraints` and choose existing slivers, `SliverLayoutBuilder` is enough.

[Full answer →](https://irbisa.com/topic/slivers-scrolling/#q-65701)
