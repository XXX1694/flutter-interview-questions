# Sliver-ы и скроллинг: вопросы на собеседовании

CustomScrollView, SliverAppBar, ScrollController, physics, NestedScrollView, keep-alive. Senior · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/slivers-scrolling/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое slivers и когда экран стоит строить на `CustomScrollView`, а не на `ListView`?

Sliver (слайвер) представляет собой часть прокручиваемой области, которая раскладывает себя от текущего смещения скролла, а не от размера бокса. `CustomScrollView` складывает несколько slivers в один скролл с одной позицией, а `ListView`, то есть список из одного sliver, так не умеет.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65717)

### 2. Что произойдёт при раскладке этого `CustomScrollView` и как это исправить?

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

В debug-режиме падает, когда viewport строит детей: «A RenderViewport expected a child of type RenderSliver but received a child of type RenderPadding». Каждый элемент `slivers` должен быть sliver, а `Padding` и `ListView` относятся к бокс-виджетам.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65720)

### 3. Как добавить pull-to-refresh и почему `RefreshIndicator` иногда не срабатывает, когда список короче экрана?

Оберните скролл в `RefreshIndicator` и верните `Future` из `onRefresh`: спиннер крутится, пока он не завершится. Список, который помещается на экран, нельзя потянуть, если он не primary и у него нет `AlwaysScrollableScrollPhysics`, и до индикатора ничего не доходит.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65718)

### 4. Как `SliverAppBar` строит схлопывающийся заголовок: за что отвечают `pinned`, `floating`, `snap`, `expandedHeight` и `FlexibleSpaceBar`?

`expandedHeight` задаёт раскрытый размер, тулбар определяет схлопнутый, а флаги решают, что происходит между ними: `pinned` оставляет тулбар на экране, `floating` возвращает бар при любом скролле вверх, `snap` доводит это движение до конца при отпускании.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65703)

### 5. Как `SliverPersistentHeader` сжимает заголовок секции со 180 px до 56 px и держит его закреплённым, и что решает `shouldRebuild`?

Делегат объявляет `maxExtent` и `minExtent`; sliver резервирует `maxExtent` скролла и вызывает `build` с `shrinkOffset`, то есть смещением скролла, ограниченным `maxExtent`; полностью схлопнут заголовок при `maxExtent - minExtent`. С `pinned: true` заголовок затем останавливается на `minExtent`.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65709)

### 6. Что делает `shrinkWrap: true`, почему он бьёт по производительности и как правильно положить список внутрь другого скролла?

`shrinkWrap: true` делает список высотой с его контент вместо того, чтобы заполнять viewport, а чтобы узнать эту высоту, строит и раскладывает каждого ребёнка, так что список перестаёт быть ленивым.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65702)

### 7. Как пользоваться `ScrollController` (слушать смещение, `jumpTo`/`animateTo`, запускать догрузку) и почему чтение `offset` в `initState` падает?

`ScrollController` даёт доступ к подключённой `ScrollPosition`: читайте `offset` или `position.extentAfter` в слушателе и двигайте список через `jumpTo` или `animateTo`. В `initState` ни один scroll view ещё не подключил позицию, поэтому `offset` падает на assert.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65704)

### 8. Что не так с этим кодом бесконечного скролла и почему он запрашивает одну и ту же страницу несколько раз?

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

Слушатель вызывает `onLoadMore` на каждом кадре скролла, пока пользователь в пределах 500 px от конца, поэтому один жест отправляет много запросов за одной и той же страницей. А контроллер создаётся в `build`, так что каждая перестройка делает новый, который никто не освобождает.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65719)

### 9. Найдите баг: после отправки сообщения самое новое сообщение остаётся чуть ниже видимой области.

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

`setState` только помечает список «грязным»; новая строка строится и раскладывается в следующем кадре. `maxScrollExtent`, прочитанный сразу после него, всё ещё указывает на старый конец, поэтому список анимируется туда, где уже стоит, а новое сообщение остаётся на одну строку ниже края экрана.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65722)

### 10. Когда использовать `NotificationListener<ScrollNotification>` вместо `ScrollController` и почему вложенная карусель запускает догрузку ленты?

Контроллер сообщает только о позиции, к которой подключён; `NotificationListener` слышит каждый скролл под собой, включая те, что создавали не вы. Поэтому уведомления горизонтальной карусели доходят до слушателя ленты; фильтруйте по `depth == 0`.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65705)

### 11. Найдите баг: на планшетах лента показывает первую страницу из 10 постов и не грузит следующую; на телефонах пагинация работает.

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

Слушатель `ScrollController` срабатывает только при изменении смещения. На высоком экране первые 10 постов помещаются целиком, `maxScrollExtent` равен 0 и скроллить нечего, поэтому `_onScroll` не вызывается и вторая страница не запрашивается.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65723)

### 12. За что отвечают `ScrollPhysics` (`Bouncing`, `Clamping`, `NeverScrollable`, `AlwaysScrollable`) и как поменять ощущение скролла во всём приложении?

`ScrollPhysics` решает, как позиция скролла реагирует на перетаскивание, на края и на fling. Платформенный дефолт приходит из `ScrollBehavior` (bouncing на iOS и macOS, clamping на остальных), а переданная вами `physics` накладывается поверх этого дефолта через `applyTo`.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65706)

### 13. Сколько строк за пределами видимой области на самом деле строит `ListView.builder` и что это значит для строки, которая делает запрос в `initState`?

Всё в пределах 250 логических пикселей выше и ниже viewport строится и раскладывается, но не рисуется: это дефолтный `cacheExtent`. При строках по 96 px это примерно три лишние строки с каждой стороны.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/how-many-rows-beyond-the-visible-window-does-listview-builder-actually-build/)

### 14. Как прокрутить ленивый список к элементу 500, если эта строка ещё ни разу не строилась?

Нужно смещение строки в скролле, а ленивый список знает его только для уже разложенных строк. При фиксированной или вычислимой высоте строки смещение сводится к арифметике; иначе берите список, который умеет прыгать к индексу, например `scrollable_positioned_list` или `super_sliver_list`.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65721)

### 15. В этом `ReorderableListView` строка, перетянутая вниз, встаёт на слот ниже точки броска, а стейт строк оказывается у чужих задач. Какие тут два бага?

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

`newIndex` считается, пока перетаскиваемая строка ещё в списке, поэтому при движении вниз перед вставкой нужно вычесть единицу. А `ValueKey(i)` привязывает каждый элемент к позиции, а не к задаче, так что стейт остаётся на месте, пока данные переезжают.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65713)

### 16. Как `AutomaticKeepAliveClientMixin` сохраняет строку списка живой после того, как она уехала за экран, как он тихо ломается и чего это стоит?

Ленивый sliver размонтирует строки, вышедшие за viewport плюс cache extent, и уничтожает их `State`. Миксин просит обёртку `KeepAlive` над строкой оставить этот один элемент примонтированным, поэтому играющее видео или наполовину заполненное поле переживают скролл.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65708)

### 17. Когда нужен `NestedScrollView` и почему первые строки каждой вкладки прячутся за его закреплённым `SliverAppBar`?

Он нужен, когда схлопывающийся заголовок стоит над `TabBarView` или `PageView`, страницы которых скроллятся сами. `NestedScrollView` ведёт две позиции скролла, и перекрытие, которое закреплённый заголовок создаёт во внешней, не доходит до внутренних списков, пока вы не передадите его явно.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65710)

### 18. Переключение вкладок сбрасывает список наверх, и после того как Android убил приложение в фоне, оно тоже открывается наверху. Что чинит каждый случай?

Два механизма. `PageStorageKey` хранит смещение в бакете в памяти, который живёт столько же, сколько маршрут; `restorationId` записывает его в данные восстановления состояния платформы, поэтому оно переживает убийство процесса.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65712)

### 19. Десять тысяч строк разной высоты: ползунок скроллбара всё время меняет размер, а `jumpTo(maxScrollExtent)` не доезжает до конца. Почему?

`SliverList` не может знать высоту строки, которую не строил, поэтому `maxScrollExtent` остаётся оценкой, экстраполированной по уже разложенным строкам, и она меняется всякий раз, когда меняется эта выборка.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65716)

### 20. Чат подгружает старые сообщения вверх, а новые приходят вниз, и каждая страница истории сдвигает ленту на целый экран. Как удержать якорь на месте?

Положите обе половины в один `CustomScrollView` с ключом `center`: slivers, перечисленные до центрального, раскладываются на отрицательных смещениях, поэтому добавление истории сдвигает `minScrollExtent`, а не контент под пальцем пользователя.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65714)

### 21. В таблице первая колонка должна быть закреплена, остальное скроллится, и половинки не должны разъехаться ни на пиксель. Как их связать?

Не одним общим `ScrollController`: он может держать несколько позиций, но перетаскивание двигает только свою, а чтение `offset` падает на assert, как только подключены две. Либо зеркальте два контроллера, либо сделайте один скролл.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65711)

### 22. Кастомный `RenderSliver` рисуется где надо, но следующий sliver начинается слишком низко. Что обязан выставить `performLayout` и когда хватает `SliverLayoutBuilder`?

`performLayout` обязан присвоить `geometry`; viewport начинает следующий sliver после вашего `layoutExtent`, а не после того, что вы нарисовали. Если нужно лишь прочитать `SliverConstraints` и выбрать готовые slivers, хватит `SliverLayoutBuilder`.

[Полный ответ →](https://irbisa.com/ru/topic/slivers-scrolling/#q-65701)
