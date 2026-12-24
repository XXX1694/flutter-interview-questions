# Базовые виджеты: вопросы на собеседовании

Основные виджеты макета: Container, Row, Column, Stack, ListView. Junior · 24 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/basic-widgets/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. В чём разница между `Container`, `SizedBox`, `Padding` и `ColoredBox`?

`SizedBox`, `Padding` и `ColoredBox` делают по одной вещи. `Container` служит виджетом-обёрткой: он объединяет размер, padding, margin, декорацию и трансформацию и сам строит из этих однозадачных виджетов нужную цепочку.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/what-is-the-difference-between-container-sizedbox-padding-and-coloredbox/)

### 2. Что произойдёт при построении этого `Container` и как это исправить?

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

В debug-сборке сработает assert в конструкторе: «Cannot provide both a color and a decoration». `color` служит лишь сокращением для `decoration: BoxDecoration(color: ...)`, поэтому цвет нужно перенести внутрь `BoxDecoration`.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/#q-60417)

### 3. Что в `Row` и `Column` задают `mainAxisAlignment`, `crossAxisAlignment` и `mainAxisSize`?

Главной осью называют направление, в котором выкладываются дети (горизонталь у `Row`, вертикаль у `Column`); поперечная ось перпендикулярна ей. `mainAxisAlignment` расставляет детей вдоль главной оси, а `crossAxisAlignment` расставляет их поперёк.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/in-row-and-column-what-do-mainaxisalignment-crossaxisalignment-and-mainaxissize/)

### 4. В чём разница между `Expanded` и `Flexible`?

`Expanded` представляет собой `Flexible` с `fit: FlexFit.tight`: ребёнок обязан заполнить ровно выделенную ему долю свободного места. Обычный `Flexible` позволяет ребёнку остаться меньше своей доли.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/what-is-the-difference-between-expanded-and-flexible/)

### 5. Что делают `AspectRatio`, `FittedBox` и `ConstrainedBox` и когда каждый из них нужен?

Все три ничего не рисуют, а меняют размер: `AspectRatio` подбирает размер с заданным соотношением ширины и высоты, `FittedBox` масштабирует ребёнка под доступное место, а `ConstrainedBox` добавляет min/max-ограничения поверх ограничений родителя.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/what-do-aspectratio-fittedbox-and-constrainedbox-do/)

### 6. Как работает `Stack` вместе с `Positioned` и когда его выбирают вместо `Row` или `Column`?

`Stack` рисует детей друг поверх друга, последний оказывается сверху. Он нужен всегда, когда виджеты должны перекрываться (подпись поверх фото, бейдж на иконке, лоадер поверх формы), а `Row` и `Column` так не умеют.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/how-does-stack-work-with-positioned/)

### 7. Что делает `Wrap` и чем он отличается от `Row`, который переполняется?

`Wrap` заполняет строку детьми и переносит остальных на новую, как слова в абзаце; у `Row` строка ровно одна, и лишние дети переполняют его с жёлтыми полосами. Теги, фильтры и хэштеги как раз и делают на `Wrap`.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/what-does-wrap-do/)

### 8. Этот ряд работает с короткими именами, но ломается на длинных. Какая ошибка появится и как её исправить?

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

«A RenderFlex overflowed by N pixels on the right» с жёлто-чёрными полосами. `Row` разрешает негибкому ребёнку быть сколь угодно широким, поэтому длинный `Text` остаётся в одну строку и вылезает за край; оберните его в `Expanded` и добавьте `maxLines: 1` с `TextOverflow.ellipsis`.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/#q-60409)

### 9. Что делает `SafeArea` и куда его ставить?

`SafeArea` добавляет ребёнку отступы, чтобы тот не залезал под вырез, статус-бар, скруглённые углы и индикатор «домой». Эти отступы он берёт из `MediaQuery.padding` и передаёт вниз `MediaQuery` уже без них, поэтому вложенный `SafeArea` ничего не добавляет.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/what-does-safearea-do/)

### 10. В чём разница между `ListView(children: ...)`, `ListView.builder` и `Column` внутри `SingleChildScrollView`?

`ListView.builder` создаёт строки по требованию, когда они въезжают в экран, поэтому десять тысяч элементов стоят примерно один экран. `ListView(children:)` создаёт все дочерние виджеты сразу, а `Column` в `SingleChildScrollView` ещё и строит и раскладывает их все.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/what-is-the-difference-between-listview-children-listview-builder-and-a-column/)

### 11. В чём разница между `Visibility`, `Opacity` и `Offstage`?

Они прячут виджет на разных уровнях: `Visibility(visible: false)` убирает его из дерева, `Opacity(opacity: 0)` оставляет его разложенным и кликабельным, но невидимым, а `Offstage` держит его живым, но не занимает места, ничего не рисует и не принимает нажатия.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/what-is-the-difference-between-visibility-opacity-and-offstage/)

### 12. Какие кнопки есть в Material 3 и когда какую выбирать?

Кнопки Material 3 различаются акцентом, и выбирают их по важности действия: `FilledButton` берут для главного действия, `OutlinedButton` для второстепенного, `TextButton` для самого тихого.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/#q-401)

### 13. Почему `InkWell` внутри цветного `Container` не показывает рябь и что использовать вместо этого?

`InkWell` рисует рябь на ближайшем предке `Material`, а цвет `Container` рисуется поверх этого `Material` и закрывает всплеск. Используйте `Ink(color: ...)`: тогда цвет рисуется на `Material`, под всплеском.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/#q-60401)

### 14. Как показать картинку из ассетов, сети, памяти и файла и чем `Image.network` отличается от `NetworkImage`?

У `Image` есть именованный конструктор под каждый источник: `Image.asset`, `Image.network`, `Image.memory`, `Image.file`. `Image.network` является виджетом; внутри он использует `NetworkImage`, то есть `ImageProvider`, который скачивает и декодирует картинку и нужен там, где API ждёт провайдер, а не виджет.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/how-do-you-show-images-from-assets-the-network-memory-and-a-file/)

### 15. Как показать `SnackBar` и зачем нужен `ScaffoldMessenger`?

Вызовите `ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: ...))`. `ScaffoldMessenger` стоит выше всех маршрутов (его создаёт `MaterialApp`) и владеет очередью снекбаров, поэтому сообщение переживает переход на другой экран и показывается на текущем `Scaffold`.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/#q-60413)

### 16. Как сделать вкладки на `TabBar`, `TabBarView` и `DefaultTabController`?

Оберните экран в `DefaultTabController(length: n)`, поставьте `TabBar` в `AppBar.bottom`, а `TabBarView` положите в body. Контроллер синхронизирует между ними выбранную вкладку и положение свайпа.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/#q-60415)

### 17. Объясните правило «ограничения идут вниз, размеры идут вверх, позицию задаёт родитель». Почему `width: 300` у `Container` иногда игнорируется?

Каждый родитель передаёт ребёнку минимальные и максимальные ограничения, ребёнок выбирает размер в их пределах, а родитель решает, где его поставить. При **жёстком** (tight) ограничении (`min == max`) допустим ровно один размер, и `width: 300` молча обрезается до него.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/explain-constraints-go-down-sizes-go-up-parent-sets-position/)

### 18. `ListView` внутри `Column` падает с ошибкой вёрстки. В чём причина и как это исправить?

`Column` даёт детям неограниченную высоту, а `ListView` старается стать настолько высоким, насколько позволяют ограничения, то есть бесконечным. Flutter останавливается с ошибкой «Vertical viewport was given unbounded height».

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/#q-60403)

### 19. Как `GridView` определяет высоту плитки и почему плитки переполняются на более узком телефоне?

Размер плитки задаёт делегат сетки, а содержимое права голоса не имеет: при `crossAxisCount` ширина плитки = (доступная ширина − отступы) ÷ число колонок, а высота = ширина ÷ `childAspectRatio`. На узком телефоне плитка становится ниже, а текст остаётся того же размера и вылезает.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/#q-60408)

### 20. Нажатие на эту кнопку бросает «Scaffold.of() called with a context that does not contain a Scaffold». Почему и как исправить?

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

`Scaffold.of(context)` ищет вверх от `context`, а `context`, переданный в `HomePage.build`, принадлежит `HomePage`, который стоит выше созданного им же `Scaffold`. Дайте кнопке контекст ниже `Scaffold` через `Builder` или вынесите кнопку в отдельный виджет.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/#q-60414)

### 21. Найдите баг: после переключения на другую нижнюю вкладку и обратно лента прыгает наверх и снова загружает данные.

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

`body: _pages[_index]` при каждом переключении кладёт в тот же слот другой виджет, поэтому Flutter размонтирует старую страницу и уничтожает её `State` с позицией скролла и загруженными данными. Нужен `IndexedStack(index: _index, children: _pages)`: тогда все страницы остаются смонтированными.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/#q-60418)

### 22. В чём разница между неявными и явными анимациями и с каких стоит начинать?

Неявная (implicit) анимация сама анимирует свойство, когда меняется его значение. Явная (explicit) даёт вам `AnimationController`, который вы сами запускаете, останавливаете, повторяете и разворачиваете. Начинайте с неявных; контроллер берите, только когда у анимации своя жизнь.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/what-is-the-difference-between-implicit-and-explicit-animations/)

### 23. Как работает `CustomPainter` и когда его использовать?

`CustomPainter` даёт `Canvas`, на котором рисуют то, что не выразить виджетами: графики, кольца прогресса, подписи от руки, нестандартные фигуры. Вы наследуетесь от него, реализуете `paint(canvas, size)` и `shouldRepaint(oldDelegate)` и передаёте его в виджет `CustomPaint`.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/how-does-custompainter-work/)

### 24. Найдите баг: кольцо загрузки застывает на первом значении, хотя родитель вызывает `setState` и передаёт новый `RingPainter(_progress)`.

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

`shouldRepaint` всегда возвращает `false`, поэтому, когда родитель перестраивается с новым painter, рендер-объект оставляет старую картинку и кольцо застывает. Нужно возвращать `true`, когда изменились данные, от которых зависит рисунок: `oldDelegate.progress != progress`.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/#q-60419)
