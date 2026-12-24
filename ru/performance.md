# Производительность: вопросы на собеседовании

Конвейер рендеринга, jank, утечки памяти, инструменты профилирования. Senior · 18 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/performance/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Как сократить лишние ребилды виджетов (`const`, мелкие виджеты, `select`)?

Каждый ребилд должен затрагивать как можно меньшую часть дерева: помечайте неизменные поддеревья `const`, держите состояние в том маленьком виджете, который его использует, и подписывайтесь на одно нужное поле, а не на весь объект.

[Полный ответ →](https://irbisa.com/ru/topic/performance/how-do-you-cut-unnecessary-widget-rebuilds-const-smaller-widgets-select/)

### 2. Чем ребилд отличается от перерисовки (repaint) и что на самом деле делает `RepaintBoundary`?

Ребилд заново вызывает `build` и обновляет виджеты и элементы; перерисовка заново записывает команды рисования рендер-объектов. `RepaintBoundary` выделяет поддереву собственный слой, поэтому перерисовка внутри него не перерисовывает соседей, и наоборот.

[Полный ответ →](https://irbisa.com/ru/topic/performance/what-is-the-difference-between-a-rebuild-and-a-repaint/)

### 3. Как профилировать Flutter-приложение и что показывают столбики UI и raster в DevTools?

Запустите `flutter run --profile` на реальном, желательно дешёвом устройстве, повторяйте одно и то же действие и откройте график кадров во вкладке Performance в DevTools. У каждого кадра есть столбик UI и столбик raster (работа GPU); тот, что вышел за бюджет, подсказывает, куда смотреть.

[Полный ответ →](https://irbisa.com/ru/topic/performance/how-do-you-profile-a-flutter-app/)

### 4. `ListView` на тысячи элементов тормозит при скролле. Как сделать длинный список плавным?

Стройте его лениво через `ListView.builder` (или `SliverList` внутри `CustomScrollView`), чтобы существовали только видимые строки и небольшая область кэша, и делайте каждую строку дешёвой в построении, раскладке и отрисовке.

[Полный ответ →](https://irbisa.com/ru/topic/performance/a-listview-with-thousands-of-items-stutters/)

### 5. Найдите баг: этот список заказов теряет кадры при каждом флинге, хотя построен на `ListView.builder`.

```dart
class OrdersList extends StatelessWidget {
  const OrdersList({super.key, required this.orders, required this.query});
  final List<Order> orders; // about 5,000 orders
  final String query;

  @override
  Widget build(BuildContext context) => ListView.builder(
        itemCount: orders.where((o) => o.title.contains(query)).length,
        itemBuilder: (context, i) {
          final visible = orders.where((o) => o.title.contains(query)).toList()
            ..sort((a, b) => b.date.compareTo(a.date));
          return OrderTile(order: visible[i]);
        },
      );
}
```

Каждый вызов `itemBuilder` фильтрует и сортирует все 5 000 заказов ради одной строки, поэтому каждая новая строка стоит полной сортировки за O(n log n), и несколько строк за кадр выходят за бюджет в 16 мс. Видимый список нужно вычислить один раз, вне билдера.

[Полный ответ →](https://irbisa.com/ru/topic/performance/#q-61914)

### 6. Этот спиннер заставляет всю страницу перестраиваться 60 раз в секунду. Почему и как сузить анимацию?

```dart
class _SyncPageState extends State<SyncPage>
    with SingleTickerProviderStateMixin {
  late final _ctrl = AnimationController(
      vsync: this, duration: const Duration(seconds: 1))
    ..addListener(() => setState(() {}))
    ..repeat();

  @override
  Widget build(BuildContext context) => Column(children: [
        Transform.rotate(
          angle: _ctrl.value * 2 * pi,
          child: const Icon(Icons.sync),
        ),
        Expanded(child: HeavyReport(rows: widget.rows)),
      ]);
}
```

Слушатель вызывает `setState` на каждом тике, поэтому весь `build` (вместе с `HeavyReport`) выполняется 60 раз в секунду только ради поворота одной иконки. Пусть за контроллером следит transition-виджет или `AnimatedBuilder`, тогда реагирует только вращающаяся часть.

[Полный ответ →](https://irbisa.com/ru/topic/performance/#q-61903)

### 7. Этот график перерисовывается при каждом ребилде родителя, хотя его данные не меняются. Что не так?

```dart
class ChartPainter extends CustomPainter {
  ChartPainter(this.points);
  final List<double> points;

  @override
  void paint(Canvas canvas, Size size) {
    // draws a polyline through points
  }

  @override
  bool shouldRepaint(ChartPainter oldDelegate) => true;
}

// In the parent's build():
CustomPaint(painter: ChartPainter(state.points.toList()))
```

`shouldRepaint` возвращает `true`, поэтому каждый ребилд, который передаёт `CustomPaint` новый painter, перерисовывает график. Сравнивайте входные данные и возвращайте `false`, если они совпадают, и перестаньте копировать список через `toList()`, иначе проверка по идентичности никогда не сработает.

[Полный ответ →](https://irbisa.com/ru/topic/performance/#q-61905)

### 8. Почему `Opacity`, `BackdropFilter` и клипы со сглаживанием дорогие и чем их заменить?

Они могут вызывать `saveLayer`: поддерево рисуется в offscreen-буфер и смешивается обратно, что стоит времени raster-потока и памяти пропорционально площади. Избегайте этого: альфа в цвете, `FadeTransition` и `Clip.hardEdge`.

[Полный ответ →](https://irbisa.com/ru/topic/performance/#q-1904)

### 9. Что такое Impeller, почему он заменил Skia и что стало с прогревом шейдеров?

Impeller представляет собой движок рендеринга Flutter. Skia компилировал шейдеры в рантайме при первом появлении эффекта, из-за чего на свежей установке случались разовые подёргивания; Impeller компилирует небольшой фиксированный набор шейдеров заранее, при сборке движка, и этих рывков больше нет.

[Полный ответ →](https://irbisa.com/ru/topic/performance/what-is-impeller-why-did-it-replace-skia/)

### 10. Что такое tree shaking в release-сборке Flutter и почему его может сломать неконстантный `IconData`?

Tree shaking означает, что компилятор release-сборки выбрасывает все классы, функции и константы, до которых программа никогда не дойдёт, поэтому неиспользуемый код библиотек не попадает в приложение. Flutter делает то же со шрифтами иконок, но только для глифов, которые видны как константы времени компиляции.

[Полный ответ →](https://irbisa.com/ru/topic/performance/what-is-tree-shaking-in-a-flutter-release-build/)

### 11. При переходе на экран деталей теряются кадры в первой части анимации. Что происходит и как это исправить?

`initState` новой страницы, её первый `build`, раскладка и декодирование изображений выполняются в тех же кадрах, что анимируют переход, поэтому любая тяжёлая работа там вычитается прямо из бюджета анимации.

[Полный ответ →](https://irbisa.com/ru/topic/performance/#q-61906)

### 12. Что вызывает jank во Flutter и как подходить к его устранению в реальном приложении?

Под jank понимают кадр, не уложившийся в бюджет (около 16 мс при 60 Гц, 8 мс при 120 Гц), поэтому он отбрасывается и движение дёргается. Сначала выясните, какой поток вышел за бюджет (UI или raster), потому что причины и исправления у них разные.

[Полный ответ →](https://irbisa.com/ru/topic/performance/what-causes-jank-in-flutter/)

### 13. Как найти и устранить утечки памяти во Flutter-приложении?

Почти за любой утечкой во Flutter стоит disposable-объект, который забыли освободить, или долгоживущий объект (синглтон, глобальный стрим, статическое поле), всё ещё держащий ссылку на `State` закрытого экрана.

[Полный ответ →](https://irbisa.com/ru/topic/performance/how-do-you-find-and-fix-memory-leaks-in-a-flutter-app/)

### 14. Как ускорить холодный старт и почему приложение часто медленное только при первом запуске?

Выведите первый кадр как можно быстрее, а всё остальное делайте после него: в `main()` не должно быть сети и тяжёлой работы с диском, покажите нативный сплэш, необязательные сервисы запускайте лениво. Первый запуск медленнее, потому что кэши, базы и миграции создаются с нуля.

[Полный ответ →](https://irbisa.com/ru/topic/performance/how-do-you-speed-up-cold-start/)

### 15. Приложение весит 90 МБ, продукт хочет вдвое меньше. Как найти, что занимает место, и урезать?

Сначала измерьте: соберите с `--analyze-size`, откройте результат в DevTools App Size и атакуйте самые крупные статьи (обычно это ассеты, нативные SDK из плагинов и отладочные символы), а называйте тот размер, который реально отдаёт стор.

[Полный ответ →](https://irbisa.com/ru/topic/performance/the-app-download-is-90-mb-and-product-wants-it-halved/)

### 16. DevTools показывает Dart-кучу на 40 МБ, а ОС показывает 500 МБ и убивает приложение в фоне. Где память?

Большая часть памяти Flutter-приложения приходится не на Dart-объекты. Декодированные битмапы, текстуры GPU, кэши движка и аллокации плагинов живут в нативной памяти, которую график Dart-кучи никогда не показывает.

[Полный ответ →](https://irbisa.com/ru/topic/performance/#q-61911)

### 17. На вашем телефоне приложение плавное. Как мониторить его производительность у реальных пользователей?

Собирайте тайминги кадров и метрики старта с release-сборок на реальных устройствах и смотрите перцентили по классам устройств: либо через колбэки `FrameTiming`, которые отправляете сами, либо через инструмент вроде Firebase Performance Monitoring или Sentry.

[Полный ответ →](https://irbisa.com/ru/topic/performance/your-app-is-smooth-on-your-phone/)

### 18. Как не дать регрессии времени кадра попасть в main, а не узнавать о ней после релиза?

Опишите сценарий как интеграционный тест, запускайте его в profile-режиме на фиксированном физическом устройстве в CI, суммируйте тайминги кадров и роняйте джобу, когда перцентиль хуже закоммиченного baseline больше чем на оговорённый порог.

[Полный ответ →](https://irbisa.com/ru/topic/performance/#q-61907)
