# Адаптивный интерфейс: вопросы на собеседовании

Брейкпоинты, LayoutBuilder, NavigationRail, складные экраны, ориентация, SafeArea, масштаб текста. Middle · 20 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/adaptive-layout/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Чем отличается responsive UI от adaptive UI во Flutter?

Responsive UI перестраивает тот же контент под доступное место, adaptive UI меняет поведение приложения под устройство, способ ввода и платформу. Сетка, которая меняет число колонок, относится к responsive, а замена нижней панели на navigation rail к adaptive.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/what-is-the-difference-between-responsive-and-adaptive-ui-in-flutter/)

### 2. Чем отличается `MediaQuery` от `LayoutBuilder`, и что из них должно определять раскладку виджета?

`MediaQuery` описывает всё окно (размер, отступы, масштаб текста, настройки пользователя), а `LayoutBuilder` отдаёт ограничения, которые родитель реально передал этому виджету. Переиспользуемый виджет выбирает раскладку по `LayoutBuilder`; факты об окне вроде клавиатуры берутся из `MediaQuery`.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/what-is-the-difference-between-mediaquery-and-layoutbuilder/)

### 3. Какие брейкпоинты вы используете, чтобы переключать экран между раскладками телефона, планшета и десктопа, и где должна стоять эта проверка?

Берите window size classes из Material 3: compact до 600 dp, medium 600–839, expanded 840–1199, large 1200–1599, extra-large от 1600. Переводите ширину в enum в одной функции и ветвитесь по нему один раз, наверху экрана.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/what-breakpoints-do-you-use-to-switch-a-screen-between-phone-tablet-and-desktop/)

### 4. Как обрабатывать ориентацию во Flutter: `MediaQuery.orientationOf`, `OrientationBuilder` и блокировка через `SystemChrome`?

Поворот просто даёт новый размер окна: ничего не пересоздаётся, зависящие от размера виджеты перестраиваются. Ориентацию читают через `MediaQuery.orientationOf` или `OrientationBuilder`, блокируют через `SystemChrome.setPreferredOrientations`, но раскладку выбирают по месту, а не по ориентации.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65606)

### 5. Коллега масштабирует все размеры по ширине экрана через `flutter_screenutil`. Почему многие команды так не делают и что используют вместо этого?

Размеры во Flutter уже в логических пикселях, и 16 dp на любом телефоне примерно одного физического размера; масштабирование по ширине лишь показывает на большом экране тот же макет, только крупнее. Команды берут фиксированные dp, гибкие виджеты и брейкпоинты, чтобы большой экран вмещал больше.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/a-teammate-scales-every-size-by-screen-width-with-flutter-screenutil/)

### 6. Открытие клавиатуры перестраивает виджеты, рядом с которыми нет ни одного текстового поля. При чём тут `MediaQuery.of(context)`?

`MediaQuery.of(context)` подписывает виджет на все поля `MediaQueryData`, а клавиатура меняет `viewInsets` на каждом кадре своего появления. Поэтому перестраивается каждый виджет, вызвавший `of`, даже если ему нужен был только `size`; `MediaQuery.sizeOf(context)` зависит только от размера.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65601)

### 7. На iPhone отступ 34 px под этим `SendBar` пропадает, как только открывается клавиатура. Какой отступ читает `SafeArea`, и баг ли это?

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

`SafeArea` читает `MediaQuery.padding`, а это `viewPadding` минус `viewInsets`, поэтому когда клавиатура закрывает home indicator, нижний отступ становится нулём. Это не баг: панель теперь лежит прямо на клавиатуре, и отступ под home indicator там не нужен.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65602)

### 8. Найдите баг: этот экран входа выглядит нормально, пока не откроется клавиатура, а затем внизу появляется жёлто-чёрная полоса переполнения.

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

Шапка занимает 40% высоты окна, но `MediaQuery.sizeOf` не меняется, когда открывается клавиатура, а тело `Scaffold` сжимается на её высоту. На телефоне высотой 812 px шапка в 325 px и форма в 200 px уже не помещаются в оставшиеся примерно 370 px, и `Column` переполняется.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65619)

### 9. Пользователь выставил системный размер шрифта 200%, и ваша самодельная нижняя панель превратила подписи в три точки. Что даёт `MediaQuery.textScalerOf`, и где ограничение масштаба оправдано?

`MediaQuery.textScalerOf(context)` возвращает `TextScaler`, и `scaler.scale(14)` даёт размер, которым реально нарисуется шрифт в 14 px. Чините раскладку так, чтобы она росла вместе с текстом; ограничение масштаба остаётся крайней мерой для единственного элемента интерфейса, который не может перестроиться.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65607)

### 10. Эта сетка шириной 1000 px. Сколько колонок она построит, какой ширины будет каждая карточка, и что изменится в боковой панели шириной 400 px?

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

Четыре колонки по 238 px: число колонок считается как `(1000 / (240 + 16)).ceil()` = 4, ширина как `(1000 − 3 × 16) / 4`. В панели шириной 400 px тот же код даст две колонки по 192 px, и сетка перестраивается от собственной ширины, без списка брейкпоинтов.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65610)

### 11. Ряд карточек обёрнут в `IntrinsicHeight`, чтобы они были одной высоты с самой высокой, и список начал подтормаживать. Во что обходится этот виджет?

`IntrinsicHeight` спрашивает всё поддерево, какой высоты оно хотело бы быть, ещё до настоящей раскладки. Это лишний проход по поддереву на каждый layout, а вложенные intrinsic-виджеты умножают проходы: документация Flutter предупреждает, что стоимость может стать O(N²) от глубины дерева.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65612)

### 12. Найдите баг: `StatCard` правильно раскладывается в сетке, но горизонтальная лента из тех же карточек на дашборде падает с ошибкой layout.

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

Горизонтальный `ListView` даёт детям неограниченную ширину, поэтому `c.maxWidth` равен `double.infinity`, проверка `>= 240` всегда выбирает `Row`, а `Expanded` внутри `Row` с неограниченной шириной бросает «RenderFlex children have non-zero flex but incoming width constraints are unbounded».

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65620)

### 13. При растягивании окна десктопа с ширины телефона на весь экран сбрасывается открытая вкладка. Как подключить нижнюю панель и navigation rail к одному роутеру?

Храните выбранную вкладку в роутере, а не в навигационной панели, и меняйте только панель вокруг одного shell: `NavigationBar` в compact, `NavigationRail` от 600 dp. У `StatefulShellRoute` из go_router shell несёт `GlobalKey`, поэтому при переносе между раскладками стек каждой вкладки сохраняется.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/resizing-a-desktop-window-from-phone-width-to-full-screen-resets-the-tab-you/)

### 14. Сборка под iOS должна ощущаться нативной. Сколько дают конструкторы `.adaptive` во Flutter, и что придётся ветвить руками?

Конструкторы `.adaptive` покрывают короткий список контролов, которые на iOS и macOS рисуют своего Cupertino-двойника. Переходы между экранами, физика скролла и выделение текста уже следуют платформе; app bar, шиты, пикеры и контекстные меню вы ветвите сами.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/the-ios-build-has-to-feel-native/)

### 15. Тот же экран на Flutter теперь едет на десктоп и в web. Что нужно поменять ради мыши и клавиатуры, кроме более широкой раскладки?

Всё, что не было нужно пальцу: подсветку при наведении и курсор-указатель, меню по правому клику, видимое кольцо фокуса с разумным порядком Tab и скролл, который можно тащить мышью там, где пользователь этого ждёт.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65611)

### 16. Входящие представляют собой список на телефоне и список плюс письмо на планшете. После поворота в две панели жест «назад» снимает невидимый роут. Как это моделировать?

Сделайте выбранное письмо состоянием, а не запушенным роутом. Держите `selectedId` выше проверки ширины и выводите навигацию из него: две панели на широком экране, декларативный список страниц `Navigator` на узком. Тогда поворот просто строит другую ветку, и снимать невидимое нечего.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65604)

### 17. Пользователь на десктопе сужает это окно: список прыгает наверх, выбор пропадает. Что происходит с состоянием, когда ширина пересекает 840?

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

При пересечении 840 `WideOrders` заменяется на `NarrowOrders`. Flutter переиспользует элемент, только если совпадают `runtimeType` и ключ, поэтому старое поддерево размонтируется, а каждый `State` и контроллер в нём уничтожается, включая выбор и позицию скролла.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65615)

### 18. Приложение перетащили в split screen на Android, а на складном устройстве половина формы оказалась под шарниром. Что Flutter сообщает об этом железе?

`MediaQuery.displayFeaturesOf(context)` перечисляет сгибы, шарниры и вырезы в координатах окна. Split screen и раскрытие устройства приходят как обычное изменение размера: виджеты остаются живыми и получают новые ограничения, так что раскладка, читающая размер в `build`, просто подстраивается.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65608)

### 19. Дизайн должен держаться на четырёх ширинах и при масштабе текста 200%. Как это протестировать, не поддерживая сорок golden-файлов?

Разделите задачу. На вопрос «Раскладывается ли вообще?» отвечает обычная проверка в widget-тесте, которую можно бесплатно прогнать по всем ширинам и масштабам текста; на вопрос «выглядит ли правильно?» отвечает golden, и таких хватит нескольких.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/#q-65614)

### 20. Телефон, планшет и десктоп из одной кодовой базы Flutter: писать три дерева виджетов или одно дерево, полное условий по ширине?

Ни то, ни другое: делите по слоям. Контентные виджеты никогда не спрашивают ширину окна, а одна тонкая раскладка на каждый window size class расставляет их, поэтому поведение пишется один раз, а отличается только расположение.

[Полный ответ →](https://irbisa.com/ru/topic/adaptive-layout/phone-tablet-and-desktop-from-one-flutter-codebase/)
