# Theming & Design Systems interview questions

ThemeData, ColorScheme.fromSeed, Material 3, ThemeExtension, custom fonts, dark mode. Middle · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/theming-design-system/)** · [All Flutter topics](../README.md#all-topics)

### 1. How do you theme a Flutter app with `ThemeData`, and how does a widget read the theme?

You pass a `ThemeData` to `MaterialApp(theme: ...)`, and every widget below reads it with `Theme.of(context)`. Material widgets take their colours, text styles and shapes from it on their own, so most screens need no colour code at all.

[Full answer →](https://irbisa.com/topic/theming-design-system/how-do-you-theme-a-flutter-app-with-themedata/)

### 2. What does `ColorScheme.fromSeed` do, and why is the resulting `primary` not your exact brand colour?

`fromSeed` treats your colour as a seed: it builds tonal palettes from its hue and takes every role (`primary`, `surface`, `error`…) from a fixed tone, so each colour and its `on` partner are readable by construction. That is why `primary` is close to your hex, not equal to it.

[Full answer →](https://irbisa.com/topic/theming-design-system/what-does-colorscheme-fromseed-do/)

### 3. What is `TextTheme`, and why use its roles instead of writing a `TextStyle` on every screen?

`TextTheme` is the set of named text styles inside `ThemeData`: 15 roles from `displayLarge` to `labelSmall`. Using a role means a typography change happens in one place instead of in every file that copied the same `TextStyle`.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65903)

### 4. How do you add custom fonts and custom icons to a Flutter app?

Put the font files in the project, declare them under `flutter: fonts:` in `pubspec.yaml`, and use the family name in `ThemeData(fontFamily: ...)` or a `TextStyle`. Custom icons come either as an icon font used through `IconData`, or as SVG files drawn with the `flutter_svg` package.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65919)

### 5. What is the difference between Material and Cupertino widgets, and can you use Cupertino widgets inside a `MaterialApp`?

Material widgets follow Google's Material Design and are themed by `ThemeData`; Cupertino widgets copy iOS controls and are themed by `CupertinoThemeData`. Both are ordinary Flutter widgets, so you can mix them: a `CupertinoSwitch` inside a `MaterialApp` works.

[Full answer →](https://irbisa.com/topic/theming-design-system/what-is-the-difference-between-material-and-cupertino-widgets/)

### 6. How do you support light and dark mode with `theme`, `darkTheme` and `themeMode`?

Give `MaterialApp` both a `theme` and a `darkTheme`, and let `themeMode` choose: `ThemeMode.system` follows the device setting, `light` and `dark` force one. Build both themes with one function that takes a `Brightness`, so only the colour scheme differs between them.

[Full answer →](https://irbisa.com/topic/theming-design-system/how-do-you-support-light-and-dark-mode-with-theme-darktheme-and-thememode/)

### 7. Find the bug: on some phones the white logo is invisible on the app bar even though the app is in its light theme.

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

`MediaQuery.platformBrightnessOf` reports the phone's system setting, not the theme the app is drawing. With `themeMode: ThemeMode.light` the app stays light while the phone is dark, so the widget picks the white logo and paints it on a light app bar.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65922)

### 8. This widget builds `MaterialApp` with a brand theme, yet the box is painted in the default purple. Why?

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

`Theme.of(context)` looks *up* the tree from the context you pass, and this context belongs to `App`, which sits above the `MaterialApp` it builds. No `Theme` is found there, so the call returns `ThemeData.fallback()` with the baseline purple scheme.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65901)

### 9. Find the bug: after switching to dark mode the card turns dark, but the price on it keeps the light theme's colour.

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

The style is cached in a `late final` field, whose initializer runs once, on the first `build`. A theme change does rebuild the widget, because `Theme.of` registered a dependency, but `build` keeps reusing the light-theme `TextStyle` until the `State` is disposed.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65923)

### 10. This section was meant to get red buttons only, but its text lost the app font and a `ThemeExtension` lookup now returns null. What went wrong?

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

`Theme(data: ThemeData(...))` replaces the whole theme for the subtree instead of patching it: the new `ThemeData` has the default font, default component themes and no extensions. Derive the local theme from the inherited one with `Theme.of(context).copyWith(...)`.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65920)

### 11. `_canPay` is false, yet this button still paints in full brand colour. Why, and how does a Material button resolve its style?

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

`WidgetStatePropertyAll(brand)` answers `brand` for *every* state, disabled included, and a value passed in `style` beats both the component theme and the button's defaults, so the disabled colour from the defaults never gets a say.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65904)

### 12. The design uses Inter at 400, 500, 600 and 700, but on the device several weights look identical. What is wrong with the font setup?

Flutter can only draw weights you declared as files in `pubspec.yaml`. It matches the requested `FontWeight` to the nearest declared file of that family, so a weight with no file of its own silently borrows a neighbour: with only 400 and 700 shipped, `w500` renders as 400 and `w600` as 700.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65907)

### 13. What are design tokens, and how do primitive and semantic tokens map onto a Flutter theme?

Design tokens are the named decisions of a design system (colours, type styles, spacing, radii) kept as data instead of literals. Primitive tokens name raw values (`teal600`), semantic tokens name a purpose (`surfaceMuted`, `textDanger`), and widgets should only ever see the semantic ones.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65921)

### 14. What is `ThemeExtension`, and how do you add custom tokens like a success colour or a spacing value to `ThemeData`?

`ThemeExtension<T>` is the built-in way to carry your own tokens inside `ThemeData`: you subclass it, register instances in `ThemeData.extensions`, and read them with `Theme.of(context).extension<T>()`, so they switch and animate with the theme like the built-in colours.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65905)

### 15. What changes when an app moves from Material 2 to Material 3, and what breaks without anyone noticing?

Material 3, the default since Flutter 3.16, colours every component from `ColorScheme` roles instead of `primaryColor`, separates layers by surface tone instead of shadow, and changes type, shapes and several widgets. Visible changes are easy to spot; quiet regressions come from old overrides.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65908)

### 16. How does a `MaterialApp` theme reach Cupertino widgets, and when do you need `cupertinoOverrideTheme`?

Every `Theme` also provides a `CupertinoTheme` (`MaterialBasedCupertinoThemeData`) that takes just a few values from `ThemeData`: brightness, primary and contrasting colours, scaffold background and selection handles. Everything else, fonts included, stays at iOS defaults unless set in `cupertinoOverrideTheme`.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65909)

### 17. How do you support Material You dynamic colour on Android while keeping a brand fallback, and when should you not use it?

Flutter has no built-in wallpaper palette: read it with the `dynamic_color` package's `DynamicColorBuilder`, use those schemes when they are non-null, and fall back to `ColorScheme.fromSeed(seedColor: brandSeed)` everywhere else.

[Full answer →](https://irbisa.com/topic/theming-design-system/how-do-you-support-material-you-dynamic-colour-on-android-while-keeping-a-brand/)

### 18. When should a design system ship its own `InheritedWidget` instead of putting values in a `ThemeExtension`, and what does each choice cost?

Use a `ThemeExtension` when the value is theme-shaped and should interpolate with the theme; write your own `InheritedWidget` when it is not: a different lifetime, a different change rate, or values `ThemeData` has no business carrying.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65913)

### 19. How does `MaterialApp` animate a theme change, and why might switching to dark mode flash white or make a gradient jump?

`MaterialApp` wraps the app in an `AnimatedTheme` that lerps `ThemeData` over 200 ms (`kThemeAnimationDuration`), so anything that jumps is either outside that widget or a value `ThemeData.lerp` does not interpolate.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65914)

### 20. How would you build one design-system package shared by several apps, and change a token without breaking them?

The package exports semantic tokens, a `ThemeData` factory and brand components (never raw constants), and that surface is versioned like any other public API.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65912)

### 21. How do you stop raw colours and off-scale spacing from creeping back into a codebase that already has a design system?

Make it a CI failure instead of a review comment: a custom lint that flags raw literals outside the design-system package, a committed baseline so the existing count can only fall, and per-theme golden and contrast tests for what a lint cannot see.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65915)

### 22. You inherit an app with 400 hard-coded colours and text styles and cannot freeze releases. How do you move it onto a design system?

Strangle it feature by feature behind a compatibility layer: define the tokens first, point every legacy constant at one, then delete the constants a screen at a time while CI ratchets the remaining count down.

[Full answer →](https://irbisa.com/topic/theming-design-system/#q-65916)
