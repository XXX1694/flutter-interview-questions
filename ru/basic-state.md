# Базовое управление состоянием: вопросы на собеседовании

setState, InheritedWidget, ValueNotifier. Junior · 23 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/basic-state/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Зачем вообще нужен подход к управлению состоянием, если есть `setState`?

Потому что состояние, которое читают несколько виджетов или которое переживает экран, не помещается в один `State`: значения и колбэки приходится протаскивать через каждый конструктор, логику нельзя тестировать вне виджетов, а перестройки получаются слишком широкими.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/why-do-you-need-a-state-management-approach-at-all-when-setstate-exists/)

### 2. Какие подходы к управлению состоянием во Flutter вы знаете и как выбираете подход для проекта?

Встроенные: `setState`, `InheritedWidget`, `ValueNotifier`/`ChangeNotifier`; пакеты: Provider, Riverpod, BLoC/Cubit, реже MobX, Redux, GetX. Правило: `setState` для локального UI, Provider или Riverpod для общего состояния, BLoC для больших команд со строгими событиями.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/which-state-management-approaches-do-you-know-in-flutter/)

### 3. Как работает `setState()`, что происходит при его вызове и почему его нельзя вызывать внутри `build()`?

`setState` сразу выполняет ваше замыкание, затем помечает элемент этого `State` как «грязный» (dirty) и планирует кадр. На этом кадре Flutter снова вызывает `build()` и сравнивает новые виджеты с уже существующими элементами.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/how-does-setstate-work-what-happens-when-you-call-it/)

### 4. Нажатие на кнопку вызывает `setState`, но счётчик всегда показывает 0. Почему, и из-за чего ещё `setState` может «ничего не делать»?

```dart
class _CounterState extends State<Counter> {
  @override
  Widget build(BuildContext context) {
    int count = 0;
    return TextButton(
      onPressed: () => setState(() => count++),
      child: Text('$count'),
    );
  }
}
```

`count` является локальной переменной `build`. `setState` действительно её увеличивает, но запланированная им перестройка снова вызывает `build`, а там объявляется новая `count = 0`, поэтому на экране всегда 0.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-60613)

### 5. Что значит «поднять состояние» (lift state up) во Flutter и когда это нужно делать?

Поднять состояние означает перенести значение в ближайшего общего родителя виджетов, которые его читают или меняют, а затем передавать значение вниз параметром, а изменения отправлять наверх через колбэки.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/what-does-it-mean-to-lift-state-up-in-flutter/)

### 6. Почему колбэк, который вы передаёте в `setState`, должен быть синхронным и что будет, если сделать его `async`?

`setState` сразу выполняет замыкание и затем помечает элемент как dirty. `async`-замыкание возвращает `Future`, который фреймворк выбрасывает, поэтому поля присваиваются намного позже той перестройки, ради которой всё затевалось.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-60604)

### 7. Что нужно освободить в `dispose()` у `State` и что ломается, если про это забыть?

Всё, что `State` создал и что живёт дольше одного `build`: контроллеры, подписки, таймеры и слушатели продолжают работать или держат нативные ресурсы, а те, у кого есть колбэки, ещё и не дают собрать `State`.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-60603)

### 8. Что напечатает этот код после одного нажатия на кнопку (не считая начального `build: 0`) и сколько раз выполнится `build`?

```dart
class _DemoState extends State<Demo> {
  int _count = 0;

  void _tap() {
    setState(() => _count++);
    setState(() => _count++);
    setState(() => _count++);
    print('after: $_count');
  }

  @override
  Widget build(BuildContext context) {
    print('build: $_count');
    return TextButton(onPressed: _tap, child: Text('$_count'));
  }
}
```

Сначала выведется `after: 3`, затем один раз `build: 3`. Каждый `setState` сразу выполняет замыкание, но все три лишь помечают один и тот же элемент как dirty, и перестройка происходит один раз, на следующем кадре.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-60615)

### 9. Пользователь дважды нажимает «Сохранить», и создаются два заказа. Как остановить второе нажатие локальным состоянием?

Один `bool _saving` в `State`: выставьте его до `await`, сбросьте в `finally`, если экран остаётся открытым, и передавайте `onPressed: null`, пока он выставлен; тогда кнопка заметно неактивна, пока идёт работа.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-60605)

### 10. Что будет, если вызвать `setState` после `dispose()`, и зачем проверять `mounted` после каждого `await`?

Это приводит к исключению: в debug «setState() called after dispose()», в release ошибка null-check. Пока вы ждёте `await`, пользователь может уйти, и `State` освобождается; `mounted` показывает, остался ли он в дереве, поэтому проверяйте его до обращения к состоянию или `context`.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/what-happens-if-you-call-setstate-after-dispose/)

### 11. Чем `initState` отличается от `didChangeDependencies`?

Оба вызываются до первого `build`, но `initState` выполняется ровно один раз, а `didChangeDependencies` вызывается сразу после него и затем каждый раз, когда меняется inherited-виджет, от которого зависит этот `State`.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-1005)

### 12. Найдите баг: родитель сбрасывает количество в строке корзины на 1, а этот степпер продолжает показывать старое число.

```dart
class _QuantityStepperState extends State<QuantityStepper> {
  late int _qty;
  @override
  void initState() {
    super.initState();
    _qty = widget.quantity;
  }

  void _inc() {
    setState(() => _qty++);
    widget.onChanged(_qty);
  }
  @override
  Widget build(BuildContext context) =>
      TextButton(onPressed: _inc, child: Text('$_qty'));
}
```

`_qty` копируется из `widget.quantity` только в `initState`. Когда родитель перестраивает виджет с новым `quantity`, Flutter переиспользует тот же `State`, `initState` повторно не вызывается, и степпер продолжает показывать устаревшую копию.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-60618)

### 13. Из-за чего возникает ошибка «setState() or markNeedsBuild() called during build» и как её исправить?

Когда выполняется `build`, Flutter уже обходит дерево, и пометить в этот момент как dirty предка или уже построенный виджет значило бы оставить кадр недостроенным, поэтому фреймворк отказывается.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/what-causes-the-setstate-or-markneedsbuild-called-during-build-error/)

### 14. Чекбокс внутри диалога не обновляется при вызове `setState`. Почему и как это исправить?

Диалог живёт в отдельном маршруте: `setState` страницы перестраивает страницу, а содержимое диалога построено `builder`, который вы передали в `showDialog`, и в поддерево страницы не входит.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-60602)

### 15. Что такое `ValueNotifier`, чем он отличается от `ChangeNotifier` и когда он лучше `setState`?

`ValueNotifier<T>` устроен как `ChangeNotifier`, который хранит одно `value` и уведомляет слушателей, когда это значение заменяют. В паре с `ValueListenableBuilder` перестраивается только маленькое поддерево внутри билдера, причём без всяких пакетов.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/what-is-valuenotifier-how-does-it-differ-from-changenotifier/)

### 16. Тяжёлый график внутри `ValueListenableBuilder` перестраивается на каждом тике. Зачем у билдера параметр `child`?

`child` строится один раз, вне билдера, и передаётся в него без изменений. Поскольку это каждый раз один и тот же экземпляр виджета, элемент переиспользует его и никогда не перестраивает это поддерево.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-60609)

### 17. Форма перестраивает всю страницу на каждое нажатие клавиши, потому что `onChanged` вызывает `setState`. Где на самом деле должен жить этот текст?

В `TextEditingController`. Он уже является `ValueNotifier<TextEditingValue>`, который слушает `TextField`, поэтому поле само перерисовывается на каждый символ, а выше ничего перестраивать не нужно.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-60608)

### 18. Какую проблему решает `InheritedWidget` и как работает `updateShouldNotify`?

`InheritedWidget` раздаёт данные всему, что ниже него, не протаскивая их через каждый конструктор, и перестраивает только те виджеты, которые их читают. На нём построены `Theme.of`, `MediaQuery` и Provider; `updateShouldNotify` решает, перестроятся ли читатели.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/what-problem-does-inheritedwidget-solve/)

### 19. Чем `InheritedWidget` отличается от Provider?

Provider построен на `InheritedWidget`. Он добавляет то, чего нет у «голого» виджета: создание и освобождение объекта, перестройку зависимых, когда `ChangeNotifier` уведомляет, чтение без подписки и выбор одного поля.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/how-is-inheritedwidget-different-from-provider/)

### 20. Какие главные претензии к GetX и почему многие команды его избегают?

GetX объединяет состояние, навигацию, DI, переводы и HTTP в одном пакете, построенном на глобальных синглтонах и API без контекста. Начать с ним быстро, но он прячет жизненные циклы, привязывает всё приложение к одному пакету и усложняет тестирование и обновления.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/what-are-the-main-criticisms-of-getx/)

### 21. Найдите баг в том, как этот `CartBadge` подписывается на корзину, и исправьте его.

```dart
class _CartBadgeState extends State<CartBadge> {
  @override
  void initState() {
    super.initState();
    widget.cart.addListener(() => setState(() {}));
  }

  @override
  void dispose() {
    widget.cart.removeListener(() => setState(() {}));
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Text('${widget.cart.count}');
}
```

`removeListener` получает новое замыкание, которое никогда не добавлялось, поэтому ничего не удаляет. `State` остаётся подписанным после `dispose`: корзина держит его в памяти, а следующий `notifyListeners` вызывает `setState` у мёртвого `State`.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-60619)

### 22. Чем `dependOnInheritedWidgetOfExactType` отличается от `getInheritedWidgetOfExactType` и почему читатель иногда так и не перестраивается?

Должны выполняться три условия: inherited-виджет должен быть **новым экземпляром** с новым значением, его `updateShouldNotify` должен вернуть true, а читатель должен реально зарегистрировать зависимость. Одно из них нарушено.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-60607)

### 23. Каждый виджет, читающий ваш `InheritedWidget`, перестраивается при изменении любого поля. Как сделать так, чтобы он зависел только от одного?

Используйте `InheritedModel`: зависимый виджет при чтении называет **аспект**, и фреймворк для каждого зависимого спрашивает, изменились ли именно те аспекты, которые ему важны.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/#q-60610)
