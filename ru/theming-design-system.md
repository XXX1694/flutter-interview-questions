# Темизация и дизайн-система: вопросы на собеседовании

ThemeData, ColorScheme.fromSeed, Material 3, ThemeExtension, шрифты, тёмная тема. Middle · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/theming-design-system/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Как задать тему Flutter-приложению через `ThemeData` и как виджет её читает?

Вы передаёте `ThemeData` в `MaterialApp(theme: ...)`, и любой виджет ниже читает её через `Theme.of(context)`. Material-виджеты сами берут из неё цвета, стили текста и формы, поэтому большинству экранов код с цветами вообще не нужен.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/how-do-you-theme-a-flutter-app-with-themedata/)

### 2. Что делает `ColorScheme.fromSeed` и почему итоговый `primary` не совпадает с вашим брендовым цветом?

`fromSeed` считает ваш цвет семенем: строит из его оттенка тональные палитры и берёт каждую роль (`primary`, `surface`, `error`…) с фиксированного тона, поэтому любой цвет и его пара `on` читаемы по построению. Вот почему `primary` близок к вашему hex, но не равен ему.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/what-does-colorscheme-fromseed-do/)

### 3. Что такое `TextTheme` и зачем пользоваться его ролями вместо `TextStyle`, написанного на каждом экране?

`TextTheme` хранит набор именованных стилей текста внутри `ThemeData`, 15 ролей от `displayLarge` до `labelSmall`. Если вы пользуетесь ролью, изменение типографики делается в одном месте, а не в каждом файле, куда скопировали один и тот же `TextStyle`.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65903)

### 4. Как добавить во Flutter-приложение свои шрифты и свои иконки?

Положите файлы шрифта в проект, объявите их в `pubspec.yaml` в разделе `flutter: fonts:` и используйте имя семейства в `ThemeData(fontFamily: ...)` или в `TextStyle`. Свои иконки подключают либо как иконочный шрифт через `IconData`, либо как SVG-файлы, которые рисует пакет `flutter_svg`.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65919)

### 5. Чем отличаются Material- и Cupertino-виджеты и можно ли использовать Cupertino-виджеты внутри `MaterialApp`?

Material-виджеты следуют Material Design от Google и настраиваются через `ThemeData`; Cupertino-виджеты повторяют контролы iOS и настраиваются через `CupertinoThemeData`. И те и другие являются обычными Flutter-виджетами, поэтому их можно смешивать: `CupertinoSwitch` внутри `MaterialApp` работает.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/what-is-the-difference-between-material-and-cupertino-widgets/)

### 6. Как поддержать светлую и тёмную тему через `theme`, `darkTheme` и `themeMode`?

Передайте в `MaterialApp` и `theme`, и `darkTheme`, а выбор оставьте `themeMode`: `ThemeMode.system` следует настройке устройства, `light` и `dark` включают одну из тем принудительно. Обе темы стройте одной функцией, принимающей `Brightness`, чтобы между ними отличалась только цветовая схема.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/how-do-you-support-light-and-dark-mode-with-theme-darktheme-and-thememode/)

### 7. Найдите баг: на некоторых телефонах белый логотип невидим на `AppBar`, хотя приложение находится в светлой теме.

```dart
class BrandLogo extends StatelessWidget {
  const BrandLogo({super.key});

  @override
  Widget build(BuildContext context) {
    final isDark =
        MediaQuery.platformBrightnessOf(context) == Brightness.dark;
    return Image.asset(
      isDark ? 'assets/logo_white.png' : 'assets/logo_black.png',
      height: 24,
    );
  }
}
```

`MediaQuery.platformBrightnessOf` сообщает системную настройку телефона, а не тему, которой рисует приложение. С `themeMode: ThemeMode.light` приложение остаётся светлым, пока телефон в тёмном режиме, поэтому виджет выбирает белый логотип и рисует его на светлом апп-баре.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65922)

### 8. Этот виджет строит `MaterialApp` с брендовой темой, но прямоугольник закрашен дефолтным фиолетовым. Почему?

```dart
class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) {
    final primary = Theme.of(context).colorScheme.primary;
    return MaterialApp(
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xFF00695C)),
      ),
      home: ColoredBox(color: primary, child: const HomePage()),
    );
  }
}
```

`Theme.of(context)` ищет тему *вверх* по дереву от переданного контекста, а этот контекст принадлежит `App`, который стоит выше построенного им же `MaterialApp`. Там никакой `Theme` нет, поэтому вызов возвращает `ThemeData.fallback()` с базовой фиолетовой схемой.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65901)

### 9. Найдите баг: после переключения на тёмную тему карточка становится тёмной, а цена на ней остаётся цвета светлой темы.

```dart
class _PriceTagState extends State<PriceTag> {
  late final TextStyle _priceStyle = Theme.of(context)
      .textTheme
      .headlineSmall!
      .copyWith(color: Theme.of(context).colorScheme.primary);

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Text(widget.price, style: _priceStyle),
      ),
    );
  }
}
```

Стиль закэширован в поле `late final`, инициализатор которого выполняется один раз, при первом `build`. Смена темы перестраивает виджет, потому что `Theme.of` зарегистрировал зависимость, но `build` продолжает брать `TextStyle` светлой темы, пока `State` не будет уничтожен.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65923)

### 10. В этом блоке хотели только красные кнопки, но текст потерял шрифт приложения, а обращение к `ThemeExtension` теперь возвращает null. Что пошло не так?

```dart
@override
Widget build(BuildContext context) {
  return Theme(
    data: ThemeData(
      colorScheme: ColorScheme.fromSeed(seedColor: Colors.red),
    ),
    child: const DangerZone(), // buttons, text, BrandTokens.of(context)
  );
}
```

`Theme(data: ThemeData(...))` не дополняет тему поддерева, а заменяет её целиком: у новой `ThemeData` дефолтный шрифт, дефолтные темы компонентов и нет расширений. Локальную тему нужно выводить из унаследованной через `Theme.of(context).copyWith(...)`.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65920)

### 11. `_canPay` равен false, но кнопка всё равно закрашена брендовым цветом. Почему и как Material-кнопка определяет свой стиль?

```dart
const brand = Color(0xFF00695C);

FilledButton(
  onPressed: _canPay ? _pay : null,
  style: const ButtonStyle(
    backgroundColor: WidgetStatePropertyAll(brand),
  ),
  child: const Text('Pay'),
);
```

`WidgetStatePropertyAll(brand)` отвечает `brand` на *любое* состояние, включая disabled, а значение из `style` побеждает и тему компонента, и дефолты кнопки, поэтому цвет выключенного состояния из дефолтов просто не получает слова.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65904)

### 12. В дизайне Inter с весами 400, 500, 600 и 700, но на устройстве несколько весов выглядят одинаково. Что не так с настройкой шрифтов?

Flutter рисует только те веса, файлы которых объявлены в `pubspec.yaml`. Запрошенный `FontWeight` он сопоставляет с ближайшим объявленным файлом этого семейства, и вес без своего файла молча берёт соседний: если положили только 400 и 700, `w500` нарисуется как 400, а `w600` нарисуется как 700.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65907)

### 13. Что такое дизайн-токены и как примитивные и семантические токены ложатся на тему Flutter?

Под дизайн-токенами понимают именованные решения дизайн-системы: цвета, стили текста, отступы, радиусы, хранящиеся как данные, а не как литералы. Примитивные токены называют сырые значения (`teal600`), семантические называют назначение (`surfaceMuted`, `textDanger`), и виджеты должны видеть только семантические.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65921)

### 14. Что такое `ThemeExtension` и как добавить в `ThemeData` свои токены, например цвет успеха или шаг отступа?

`ThemeExtension<T>` даёт встроенный способ хранить свои токены внутри `ThemeData`: вы наследуетесь от него, регистрируете экземпляры в `ThemeData.extensions` и читаете их через `Theme.of(context).extension<T>()`, и тогда они переключаются и анимируются вместе с темой, как встроенные цвета.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65905)

### 15. Что меняется при переходе приложения с Material 2 на Material 3 и что ломается так, что никто не замечает?

Material 3, дефолт с Flutter 3.16, красит каждый компонент ролями `ColorScheme` вместо `primaryColor`, разделяет слои тоном поверхности вместо тени и меняет типографику, формы и ряд виджетов. Видимые изменения заметить легко; тихие регрессии приносят старые переопределения.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65908)

### 16. Как тема `MaterialApp` доходит до Cupertino-виджетов и когда нужен `cupertinoOverrideTheme`?

Каждый `Theme` заодно предоставляет `CupertinoTheme` (`MaterialBasedCupertinoThemeData`), которая берёт из `ThemeData` лишь несколько значений: яркость, основной цвет, контрастный к нему цвет и фон scaffold (плюс цвет ручек выделения). Всё остальное, включая шрифты, остаётся дефолтами iOS, пока это не задано в `cupertinoOverrideTheme`.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65909)

### 17. Как поддержать динамические цвета Material You на Android, сохранив брендовый запасной вариант, и когда от них стоит отказаться?

Встроенной палитры обоев во Flutter нет: её читают через `DynamicColorBuilder` из пакета `dynamic_color`, используют эти схемы, когда они не null, а во всех остальных случаях откатываются на `ColorScheme.fromSeed(seedColor: brandSeed)`.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/how-do-you-support-material-you-dynamic-colour-on-android-while-keeping-a-brand/)

### 18. Когда дизайн-системе стоит завести собственный `InheritedWidget` вместо того, чтобы класть значения в `ThemeExtension`, и чем платят в каждом варианте?

Берите `ThemeExtension`, когда значение по природе относится к теме и должно интерполироваться вместе с ней, и свой `InheritedWidget`, когда это не так: другое время жизни, другая частота изменений или значения, которым в `ThemeData` делать нечего.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65913)

### 19. Как `MaterialApp` анимирует смену темы и почему переключение в тёмный режим может моргнуть белым или заставить градиент прыгнуть?

`MaterialApp` оборачивает приложение в `AnimatedTheme`, который интерполирует `ThemeData` за 200 мс (`kThemeAnimationDuration`), поэтому всё, что прыгает, либо находится снаружи этого виджета, либо является значением, которое `ThemeData.lerp` не интерполирует.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65914)

### 20. Как построить один пакет дизайн-системы для нескольких приложений и поменять токен, ничего в них не сломав?

Пакет экспортирует семантические токены, фабрику `ThemeData` и брендовые компоненты (но не сырые константы), и эта поверхность версионируется как любой публичный API.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65912)

### 21. Как не дать сырым цветам и отступам вне шкалы снова расползтись по коду, где дизайн-система уже есть?

Сделайте это падением CI, а не комментарием на ревью: свой линт на сырые литералы вне пакета дизайн-системы, закоммиченный baseline, чтобы число нарушений могло только уменьшаться, и golden- и контрастные тесты по темам для того, чего линт не видит.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65915)

### 22. Вам досталось приложение с 400 захардкоженными цветами и стилями текста, а заморозить релизы нельзя. Как перевести его на дизайн-систему?

Мигрируйте по паттерну strangler, фича за фичей, за слоем совместимости: сначала определите токены, затем направьте каждую легаси-константу на один из них, а дальше удаляйте константы экран за экраном, пока CI храповиком уменьшает остаток.

[Полный ответ →](https://irbisa.com/ru/topic/theming-design-system/#q-65916)
