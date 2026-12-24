# Анимации и движение: вопросы на собеседовании

AnimationController, Ticker, Tween, Curves, AnimatedBuilder, staggered-анимации, Lottie и Rive. Middle · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/animations/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое `Animation`, `AnimationController`, `Tween` и `Ticker` во Flutter и как они работают вместе?

`AnimationController` выдаёт число, которое за `duration` проходит от 0 до 1 и продвигается раз в кадр с помощью `Ticker`; `Tween` переводит эти 0..1 в нужный диапазон, и в итоге получается `Animation<T>`, которую слушают transition-виджеты и по которой перерисовываются.

[Полный ответ →](https://irbisa.com/ru/topic/animations/what-are-animation-animationcontroller-tween-and-ticker-in-flutter/)

### 2. Как неявный анимированный виджет вроде `AnimatedContainer` или `AnimatedOpacity` понимает, что анимировать?

Вы перестраиваете его с новым значением свойства; он сравнивает его с предыдущим и анимирует от того, что сейчас на экране, к новой цели за свои `duration` и `curve`, причём контроллером, который сам создаёт и сам уничтожает.

[Полный ответ →](https://irbisa.com/ru/topic/animations/how-does-an-implicit-animation-widget-like-animatedcontainer-or-animatedopacity/)

### 3. Что не так с этим `State` и почему его виджет-тест падает с «was disposed with an active Ticker»?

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

Контроллер создаётся в `build` и нигде не уничтожается. Тест, который разбирает дерево, пока он ещё работает, падает с «was disposed with an active Ticker»; уже второй `build` бросает «multiple tickers were created», а с `TickerProviderStateMixin` каждая перестройка протекала бы ещё одним контроллером.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65403)

### 4. Зачем контроллеру анимации нужен `vsync` и когда вместо `SingleTickerProviderStateMixin` нужен `TickerProviderStateMixin`?

`vsync` выдаёт `Ticker`, который продвигает контроллер раз в кадр и глушит его, когда поддерево скрыто. `SingleTickerProviderStateMixin` даёт ровно один тикер; `State` с двумя и более контроллерами требует `TickerProviderStateMixin`.

[Полный ответ →](https://irbisa.com/ru/topic/animations/why-does-an-animationcontroller-need-vsync/)

### 5. Что выведет этот код и почему `stop()` не меняет статус контроллера?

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

Он выведет `forward`, затем `forward animating=false`, затем `reverse`, а примерно через 200 мс выведет `dismissed`. Слушатели статуса срабатывают только при смене статуса, а `stop()` замораживает значение, не меняя статус.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65402)

### 6. Найдите баг: сердечко лайка пульсирует на первом тапе, а на всех следующих иконка переключается без анимации.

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

`forward()` ведёт контроллер к верхней границе от текущего значения. После первого тапа он уже в `completed` на 1.0, поэтому каждый следующий `forward()` ничего не делает и сердечко больше не пульсирует.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65421)

### 7. Как `Tween` превращает 0..1 контроллера в `Color`, `Offset` или `TextStyle` и что возвращает `tween.animate(controller)`?

`Tween` задаёт формулу, а не анимацию: вы задаёте `begin` и `end`, а `transform(t)` возвращает значение в точке `t` между ними. `tween.animate(controller)` возвращает `Animation<T>`, которая прогоняет текущее значение контроллера через tween при каждом чтении `.value`.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65404)

### 8. Почему `Curves.easeOutBack` ломает анимацию `Opacity` и как оставить перелёт там, где он допустим?

`Curves.easeOutBack` и семейство elastic намеренно заходят за 1, прежде чем осесть (in-кривые ещё и уходят ниже 0), поэтому tween-ы дальше по цепочке получают значения вроде 1.09. Для масштаба или сдвига это нормально, а `Opacity` ассертит, что значение лежит в 0..1.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65405)

### 9. Как написать свою кривую анимации и что она обязана возвращать при `t = 0` и `t = 1`?

Наследуйтесь от `Curve` и переопределите `transformInternal(double t)`, который переводит время 0..1 в прогресс. Кривая обязана возвращать ровно 0 в начале и 1 в конце (это за вас гарантирует `Curve.transform`), так что ваша функция задаёт только то, что происходит между ними.

[Полный ответ →](https://irbisa.com/ru/topic/animations/how-do-you-write-a-custom-animation-curve/)

### 10. Когда использовать `AnimatedBuilder`, свой `AnimatedWidget` или встроенный `*Transition`-виджет для явной анимации?

Все три слушают `Animation` и перерисовываются на её тиках, так что `setState` вызывать самим не нужно. В первую очередь берите встроенный `*Transition`, для разового эффекта подойдёт `AnimatedBuilder`, а от `AnimatedWidget` наследуйтесь, когда тот же эффект переиспользуется как именованный компонент.

[Полный ответ →](https://irbisa.com/ru/topic/animations/when-do-you-use-animatedbuilder-a-custom-animatedwidget-or-a-built/)

### 11. Экран нужно закрыть ровно в момент окончания анимации ухода: `await controller.reverse()` или status listener, и что будет, если пользователь её прервёт?

`forward()` и `reverse()` возвращают `TickerFuture`, который завершается, только если анимация дошла до конца. Если её прервали (`stop()`, вызов в обратную сторону, `dispose()`), future не завершится никогда: голый `await` не продолжится, поэтому код после него, `finally` и любой вызывающий, который ждёт ваш метод, никогда не выполнятся.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65406)

### 12. Найдите баг: после третьего неверного PIN одна тряска отправляет событие аналитики `pin_error_shown` три раза.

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

`onWrongPin` при каждом вызове добавляет новый status listener и никогда его не удаляет. Слушатели живут столько же, сколько контроллер, поэтому на N-й тряске их N, и `onShaken` (событие аналитики, сброс ввода) по её завершении выполняется N раз.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65422)

### 13. Карточка проявляется, потом заголовок выезжает вверх, потом пружинит кнопка: один контроллер с `Interval` или три контроллера, и как держать их синхронными?

Один контроллер: stagger представляет собой единый таймлайн, контроллер *и есть* этот таймлайн, а каждый `Interval` говорит, какой его кусок принадлежит свойству. Тогда один `reverse()` проигрывает всю последовательность назад с той точки, где её прервали.

[Полный ответ →](https://irbisa.com/ru/topic/animations/a-card-fades-in-then-its-title-slides-up-then-the-button-pops/)

### 14. Бейдж прогресса анимируется к значению, которое передаёт родитель, и новое значение приходит прямо в полёте: что `TweenAnimationBuilder` делает с вашим tween?

Он забирает ваш tween себе: при каждом новом `end` ставит в `begin` значение, которое сейчас на экране, в `end` ставит новую цель и перезапускает внутренний контроллер с 0. Бейдж всегда продолжает с текущего места, но каждое перенацеливание снова стоит полный `duration`.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65410)

### 15. Ваш `AnimatedSwitcher` меняет текст, но ничего не анимирует: как он решает, что ребёнок новый, и как это исправить?

`AnimatedSwitcher` решает «ребёнок новый» через `Widget.canUpdate`: тот же runtime-тип и тот же key означают тот же виджет. Два `Text` с разными строками и без ключа для него одинаковы, поэтому он просто обновляет текст на месте, без анимации.

[Полный ответ →](https://irbisa.com/ru/topic/animations/your-animatedswitcher-swaps-the-text-but-never-animates/)

### 16. Зачем `AnimatedList.removeItem` просит билдер для строки, которую вы уже убрали из данных, и что должно произойти в том же шаге?

Потому что удалённая строка должна оставаться на экране, пока проигрывается её исчезновение, а в данных её уже нет, поэтому `AnimatedList` просит вас отдать виджет самим через билдер, переданный в `removeItem`.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65409)

### 17. Дизайнер отдаёт четырёхсекундную анимацию праздника: когда выбрать Lottie, Rive или собрать анимацию на Flutter и как проиграть её из кода?

Lottie проигрывает фиксированный таймлайн из After Effects, который вы запускаете, зацикливаете или перематываете; Rive крутит state machine, входы которой вы задаёте из Dart, поэтому подходит для анимаций, реагирующих на ввод; анимация на Flutter остаётся обычным кодом, который следует теме и состоянию приложения и легко тестируется.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65411)

### 18. Карточка растёт, когда раскрывается блок деталей, а её высота неизвестна до прохода layout: как анимировать размер, для которого нельзя написать `Tween`?

Пусть числа даёт layout, а анимируется контейнер, а не значение: `AnimatedSize` измеряет ребёнка и, когда измерение меняется, плавно ведёт собственный размер от старого к новому; ни `begin`, ни `end` вы не пишете.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65414)

### 19. Как сделать свой неявный `AnimatedX`-виджет: что заставляет реализовать `ImplicitlyAnimatedWidget` и каков контракт `forEachTween`?

Наследуйтесь от `ImplicitlyAnimatedWidget`, сделайте его `State` наследником `AnimatedWidgetBaseState` и реализуйте один метод, `forEachTween`: вы отдаёте фреймворку каждый хранимый tween и сохраняете обратно тот, что он вернул.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65415)

### 20. Нижняя шторка должна следовать за пальцем, а после отпускания доводить движение сама: как связать `AnimationController` с драгом?

Пока палец на экране, вы сами пишете в `controller.value` на каждом обновлении драга; когда палец отрывается, отдаёте скорость жеста в `controller.fling(velocity: …)`, и контроллер доводит движение пружиной с той скоростью, которую оставил палец.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65412)

### 21. Карточка возвращается на место с `easeOut`, и тестировщики говорят, что движение мёртвое: когда физическая симуляция выигрывает у любой кривой?

У кривой фиксированные форма и длительность, поэтому она не может использовать скорость, которая у карточки уже есть; `Simulation` стартует с реальной скорости и физических констант, а её длительность получается из физики. «Мёртвое» движение и значит, что карточка проигнорировала скорость, с которой её отпустили.

[Полный ответ →](https://irbisa.com/ru/topic/animations/#q-65413)
