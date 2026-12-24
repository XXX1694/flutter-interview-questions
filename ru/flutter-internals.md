# Внутреннее устройство Flutter: вопросы на собеседовании

Три дерева, RenderObject, дерево Element, BuildOwner, конвейер рендеринга. Senior · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/flutter-internals/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое bindings во Flutter (`WidgetsFlutterBinding`, `SchedulerBinding`, `RendererBinding`, `GestureBinding`) и за что отвечает каждый?

Bindings представляют собой синглтоны, которые связывают движок с фреймворком, по одному на область, а `WidgetsFlutterBinding` подмешивает их все в один класс. Каждый миксин отвечает за свою задачу: от событий указателя до build owner.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62301)

### 2. Объясните три дерева Flutter: Widget, Element, RenderObject. Зачем три дерева, а не одно?

Виджеты служат дешёвыми неизменяемыми описаниями, которые постоянно пересоздаются; Element представляют собой долгоживущие экземпляры, которые держат состояние и позицию; RenderObject выполняют дорогую раскладку и отрисовку. Разделение позволяет свободно перестраивать описания и при этом переиспользовать дорогие объекты.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/explain-flutters-three-trees/)

### 3. Как Flutter рисует интерфейс без нативных OEM-виджетов и что делают фреймворк, движок и embedder?

Flutter никогда не просит у платформы кнопку или текстовое поле: он сам рисует каждый пиксель своим рендерером на поверхности, которую даёт платформа. ОС только предоставляет эту поверхность и передаёт ввод и события жизненного цикла; AOT-скомпилированный Dart-код исполняется движком внутри процесса вашего приложения.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/how-does-flutter-draw-its-ui-without-native-oem-widgets/)

### 4. При переключении свитча ниже `Counter` каждый раз сбрасывается в ноль. Почему он теряет `State` и как его сохранить?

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

Потому что в этом слоте меняется тип виджета. Когда `_padded` переключается, второй ребёнок Column превращается из `Counter` в `Padding`; `Widget.canUpdate` возвращает false, старый Element вместе со `State` выбрасывается, а новый `Counter` создаётся с нуля на уровень глубже.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62312)

### 5. Какой жизненный цикл у Element (mount, update, deactivate, activate, unmount) и когда на самом деле вызывается `State.dispose`?

Element монтируется при первом появлении виджета, обновляется на месте, пока тип и key те же, деактивируется при удалении из дерева и размонтируется в конце кадра, если его не забрал обратно `GlobalKey`. `State.dispose` вызывается только при unmount, а не при удалении.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62306)

### 6. Как работает пайплайн отрисовки во Flutter и что происходит между `setState` и пикселями на экране?

`setState` лишь помечает Element грязным и запрашивает кадр. На следующем vsync идут анимации, build, layout, paint и композиция на UI-потоке, затем растеризация на raster-потоке; каждая стадия должна уложиться в интервал обновления: около 16 мс при 60 Гц, 8 мс при 120 Гц.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/how-does-flutters-rendering-pipeline-work/)

### 7. Чем отличаются transient-, persistent- и post-frame-колбэки и когда использовать `addPostFrameCallback`?

Когда приходит vsync, `SchedulerBinding` выполняет три вида колбэков в фиксированном порядке: сначала transient, затем persistent, которые строят кадр, и после его завершения post-frame.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62303)

### 8. Оборачивание ребёнка `Column` в `Positioned` бросает «Incorrect use of ParentDataWidget». Что на самом деле пытался сделать `Positioned`?

`Positioned` ничего не рисует. Он записывает `top`/`left` в слот `parentData` render object'а ребёнка, а слот с такими полями туда кладёт только `Stack`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62304)

### 9. Этот сеттер вызывается при каждом ребилде через `updateRenderObject`, и в таймлайне layout идёт каждый кадр. Что с ним не так?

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

Две вещи: `markNeedsLayout` там, где хватило бы `markNeedsPaint`, и нет проверки на равенство. `updateRenderObject` присваивает все свойства при каждом ребилде, поэтому каждый ребилд перезапускает layout до ближайшей relayout boundary, а за ним и paint, даже если цвет не менялся.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62305)

### 10. Найдите баг: `StatusDot` сохраняет первый цвет, даже когда родитель перестраивает его с новым.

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

`StatusDot` не переопределяет `updateRenderObject`, поэтому новый `color` так и не доходит до render object. Element сохраняет `RenderStatusDot`, созданный при первом билде, и тот продолжает рисовать исходный цвет, пока виджет не будет смонтирован заново.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62315)

### 11. Как работает hit testing во Flutter и почему ребёнок, вылезающий за границы родителя, не нажимается?

При касании Flutter обходит render-дерево от корня и спрашивает каждый `RenderBox`, попадает ли в него точка; все, кто ответил «да», собираются в `HitTestResult` (от самого глубокого к корню), и событие рассылается по этому пути.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-2304)

### 12. Вы открыли непрозрачный маршрут поверх страницы, где работает `AnimationController`. Продолжает ли он тикать под ним?

Нет. `Overlay` строит всё, что скрыто за непрозрачным маршрутом, внутри `TickerMode(enabled: false)`, а заглушённый тикер перестаёт вызывать свой колбэк, поэтому анимация замирает до тех пор, пока маршрут не закроют.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62307)

### 13. Для чего нужен `debugFillProperties` и как сделать, чтобы свой виджет показывал свои поля во Flutter Inspector?

`debugFillProperties` служит хуком `Diagnosticable`, который перечисляет свойства объекта для отладочных инструментов. Переопределите его в своём виджете, `State` или render object и добавьте типизированные свойства, и тогда их покажут Inspector, `debugDumpApp` и сообщения об ошибках фреймворка.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62314)

### 14. Почему Flutter может позволить себе перестраивать тысячи виджетов за кадр и когда это перестаёт быть правдой?

Потому что ребилд виджетов лишь создаёт маленькие неизменяемые объекты и сравнивает их; дорогие Element и RenderObject переиспользуются и трогаются только тогда, когда что-то действительно изменилось. Ребилд стоит аллокаций и вызовов в Dart, а не layout и paint.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/why-can-flutter-afford-to-rebuild-thousands-of-widgets-per-frame/)

### 15. Родитель и один из его потомков оба вызвали `setState` до одного и того же кадра. Сколько раз выполнится build потомка?

Один раз. `BuildOwner` сортирует список грязных Element по глубине, поэтому родитель перестраивается первым, и грязный флаг потомка снимается в том же проходе.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62308)

### 16. При переходе между маршрутами падает «Duplicate GlobalKeys detected in widget tree». Что на самом деле делает `GlobalKey` под капотом?

`GlobalKey` работает как запись в реестре: один ключ указывает ровно на один живой Element. Ошибка значит, что два поддерева претендовали на одну запись в одном кадре, например уходящая и приходящая страницы во время анимации push.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62309)

### 17. Что такое `BuildOwner` и `PipelineOwner` и зачем работа разделена между ними?

Это два менеджера кадра: `BuildOwner` проводит дерево Element через фазу build, `PipelineOwner` проводит дерево RenderObject через layout, compositing bits, paint и семантику.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-2302)

### 18. Render object вызвал `markNeedsLayout`. Как далеко вверх по дереву поднимается эта пометка и что её останавливает?

Она поднимается до ближайшей relayout boundary и там останавливается. Только поэтому изменение размера глубоко внутри списка не приводит к раскладке всего экрана заново.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62302)

### 19. Найдите баг: после изменения текста внутри `RenderCaption` размер не обновляется, а в debug сыплется assert.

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

`performLayout` читает `child.size`, но раскладывает ребёнка без `parentUsesSize: true`. В debug-сборке это падает с «RenderBox.size accessed beyond the scope of…»; в release, когда ребёнок потом меняет размер, подпись сохраняет старый размер, и контент вылезает за границы или остаётся пустое место.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-62316)

### 20. Как работает композиция (compositing) во Flutter и когда render object получает собственный слой?

Paint не создаёт битмап: он записывает команды рисования в дерево слоёв, а композиция превращает это дерево в сцену для raster-потока. Отдельный слой позволяет перерисовать, сдвинуть или сделать прозрачным поддерево, не перерисовывая соседей.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/#q-2303)

### 21. Почему builder у `LayoutBuilder` не может вызвать `setState` у предка и как он вообще строит виджеты посреди раскладки?

Потому что builder выполняется не в фазе build. Он запускается внутри `performLayout`, в build scope, который фреймворк открывает уже во время раскладки, а к этому моменту build предков закончен.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/why-cant-layoutbuilders-builder-call-setstate-on-an-ancestor/)

### 22. Как написать собственный `RenderBox` и когда это правильный инструмент вместо композиции виджетов или `CustomPainter`?

Вы пишете `RenderObjectWidget`, который создаёт и обновляет `RenderBox`, а бокс сам реализует раскладку, отрисовку и hit testing. Берите это, только когда нужно правило раскладки, которое не выразить существующими виджетами, или нужно убрать лишние ребилды и слои на горячем пути.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-internals/how-do-you-write-a-custom-renderbox/)
