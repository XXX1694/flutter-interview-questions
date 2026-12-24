# Жесты и ввод указателя: вопросы на собеседовании

Арена жестов, hit-test, drag и scale, свои распознаватели, клавиатура, hover, drag-and-drop. Middle · 20 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/gestures-input/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Чем отличаются `GestureDetector`, `InkWell` и `Listener`, и когда что использовать?

`Listener` отдаёт сырые события указателя и ни с кем за них не конкурирует; `GestureDetector` превращает события указателя в жесты (тап, драг, масштабирование) через распознаватели, которые соревнуются в арене жестов; `InkWell` обрабатывает тапы и рисует Material-рябь, подсветку наведения и фокуса.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69001)

### 2. Чем отличаются `IgnorePointer` и `AbsorbPointer`?

Оба не дают поддереву реагировать на касания. `IgnorePointer` исключает поддерево из hit testing, поэтому тапы проходят насквозь к тому, что лежит позади; `AbsorbPointer` попадает под касание как сплошной блок и поглощает тапы, так что виджеты позади тоже ничего не получают.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69019)

### 3. Как сделать свайп для удаления через `Dismissible`, и почему его `key` должен браться из элемента, а не из индекса?

Оберните каждую строку в `Dismissible`, удалите элемент из данных в `onDismissed` и задайте ключ по идентичности элемента, например `ValueKey(item.id)`. Ключ по индексу после сокращения списка переезжает на другой элемент, и Flutter сопоставляет состояние старой строки не с тем элементом.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69010)

### 4. Как арена жестов во Flutter решает, какой жест победил, и почему `onTap` срабатывает только когда палец отрывается?

Каждый распознаватель под пальцем входит в арену этого указателя; любой может принять или отклонить жест, побеждает последний оставшийся. Тап не забирает жест, пока ещё возможен драг, поэтому обычно побеждает при отпускании, когда арену «подметают» (sweep) и выигрывает первый вошедший участник.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69002)

### 5. Что делают `HitTestBehavior.deferToChild`, `opaque` и `translucent`, и почему теряются тапы по пустому месту внутри `GestureDetector`?

`HitTestBehavior` решает, считается ли детектор попавшим под касание там, где его потомок ничего не рисует, и проверяются ли виджеты позади него. При `deferToChild` по умолчанию пустые промежутки в `Row` или внутри отступов касания не получают, и тапы по ним теряются.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69003)

### 6. Что выведет этот код, когда пользователь один раз тапнет по звезде, и что выведет, когда тапнет по отступу вокруг неё?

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

Тап по звезде печатает `star`, но примерно через 300 мс после отпускания пальца; тап по отступу не печатает ничего. Задержка возникает из-за внешнего `onDoubleTap`, а тишина из-за `HitTestBehavior.deferToChild` по умолчанию.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69017)

### 7. Поверх карточки лежит оверлей с `HitTestBehavior.translucent`, чтобы на тап реагировали оба. Что выведет код при тапе по карточке и почему?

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

Только `overlay`. `translucent` позволяет hit test идти дальше, поэтому указатель получают оба детектора, но оба являются распознавателями тапа в одной арене, а у арены один победитель: на отпускании sweep выбирает первого участника, то есть оверлей, потому что `Stack` проверил его первым.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69018)

### 8. Найдите баг: leak_tracker сообщает о неосвобождённом `TapGestureRecognizer` в этой ссылке на условия использования, и их число растёт с каждой перестройкой.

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

Каждый `build` создаёт новый `TapGestureRecognizer`, и никто его не уничтожает, потому что `TextSpan` не владеет своим распознавателем. После каждой перестройки остаётся один неосвобождённый распознаватель; нужно держать один в `State`, обновлять его `onTap` в `build` и освобождать в `dispose()`.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69021)

### 9. Вы добавили `onDoubleTap` строке списка, у которой уже был `onTap`, и весь экран стал казаться тормозным: чего стоила эта одна строка?

Каждый одиночный тап по этой строке теперь срабатывает примерно на 300 мс позже: арена больше не может разрешиться на отпускании пальца, потому что распознаватель двойного тапа удерживает её `kDoubleTapTimeout` в ожидании второго тапа.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69005)

### 10. Строки со свайпом в архив лежат в вертикальном `ListView`, и диагональный свайп то прокручивает список, то двигает строку: что это решает?

Оба драга находятся в одной арене, и каждый принимает жест, как только палец пройдёт `kTouchSlop` (по умолчанию 18 логических px) вдоль своей оси, поэтому на диагонали побеждает ось, порог по которой пересечён первым: крутой свайп прокручивает список, пологий двигает строку. Это гонка, а не иерархия.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69006)

### 11. Этот код pinch-to-zoom падает в debug, а после исправления масштаб через пару кадров улетает. Что с ним не так?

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

Две ошибки. `GestureDetector` срабатывает assert, когда заданы и pan-, и scale-колбэки, потому что scale является надмножеством pan; а `ScaleUpdateDetails.scale` отсчитывается от начала жеста, а не от предыдущего кадра, поэтому умножение на него при каждом обновлении накапливается.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69007)

### 12. Как сделать drag-and-drop через `Draggable` и `DragTarget`, и почему перетаскиваемая копия часто рисуется без стилей?

`Draggable<T>` несёт типизированный `data` и показывает `feedback` под пальцем; `DragTarget<T>` принимает его в `onAcceptWithDetails`. Feedback строится в `Overlay`, поэтому ничего не наследует от экрана вокруг карточки: ни `Material`, ни провайдеров уровня экрана.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/how-do-you-build-drag-and-drop-with-draggable-and-dragtarget/)

### 13. Найдите баг: стикер в начале перетаскивания прыгает вниз и вбок, а потом едет за пальцем со смещением.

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

`d.globalPosition` даёт положение пальца на экране, а `Positioned` ждёт левый верхний угол карточки в координатах самого `Stack`, поэтому карточка прыгает на смещение `Stack` (app bar, отступы) плюс точку, за которую её взяли. Двигать её нужно на `d.delta`.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69020)

### 14. Свайп для удаления срабатывает на резкий взмах, но не когда пользователь протащил далеко, замер и отпустил: что сообщает `DragEndDetails.velocity`?

`Velocity.zero`. Распознаватель драга сообщает скорость, только если отпускание было взмахом (fling); у пальца, который остановился перед отрывом, нет недавнего движения, поэтому скорость обнуляется, и код, который решает только по скорости, не срабатывает.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69012)

### 15. Как добавить зум по двойному тапу в `InteractiveViewer`, и почему изображение прыгает, если пользователь делает pinch во время анимации зума?

В `InteractiveViewer` нет зума по двойному тапу, поэтому его `TransformationController` анимируют вручную; прыжок возникает из-за двух источников записи в одну `Matrix4` (вашей анимации и жеста пользователя). Останавливайте анимацию в `onInteractionStart`, чтобы палец всегда побеждал.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69011)

### 16. Как добавить горячие клавиши через `Shortcuts`, `Actions` и `Focus`, и почему Ctrl+S иногда вообще ничего не делает?

`Shortcuts` сопоставляет сочетание клавиш с `Intent`, `Actions` сопоставляет тип интента с кодом, который нужно выполнить, а поиск начинается от виджета в фокусе, поэтому без фокуса внутри поддерева горячая клавиша не срабатывает. Для пары локальных клавиш хватит `CallbackShortcuts` с `Focus`.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69014)

### 17. Кнопка в углу карточки не реагирует: ни ряби, ни колбэка, ничего в логах. Как выяснить, куда на самом деле уходит тап?

Пройдите путь указателя шаг за шагом и заставьте фреймворк печатать каждый шаг: дошёл ли hit test до кнопки, перехватил ли событие кто-то выше, проиграл ли её распознаватель в арене. Если кнопки нет в пути hit test, искать проблему в жестах бессмысленно.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69016)

### 18. Что даёт `RawGestureDetector` по сравнению с `GestureDetector`, и как написать свой распознаватель, например драг только двумя пальцами?

`RawGestureDetector` принимает фабрики распознавателей, поэтому стандартные можно настроить шире, чем позволяет `GestureDetector` (`supportedDevices`, `allowedButtonsFilter`, своя `duration` долгого нажатия), или подключить свой; сам `GestureDetector` служит тонкой обёрткой над ним.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69008)

### 19. Как колесо мыши, тачпад и стилус доходят до холста во Flutter, и чего лишается на десктопе холст, построенный только на сенсорных жестах?

Не всё это проходит через арену жестов: щелчок колеса приходит как `PointerScrollEvent` в канале pointer signal, pinch на тачпаде приходит как `PointerPanZoom*`, а перо приходит как указатель вида `stylus` с давлением; холст только для касаний теряет зум колесом, pinch на тачпаде, наведение и давление пера.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69013)

### 20. С включённым VoiceOver или TalkBack ваш регулятор яркости, который задаётся драгом, вообще не двигается. Что происходит с вводом указателя, когда работает скринридер?

Скринридер забирает сенсорный экран себе: ваши распознаватели больше не видят свайпов пользователя, а платформа вместо этого отправляет `SemanticsAction` узлу семантики в фокусе. Элемент, который понимает только события указателя, остаётся недоступным.

[Полный ответ →](https://irbisa.com/ru/topic/gestures-input/#q-69015)
