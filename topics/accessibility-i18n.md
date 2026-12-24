# Accessibility & Localization interview questions

Semantics, screen readers, text scaling, flutter_localizations, ARB, intl, plurals, RTL. Middle · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/accessibility-i18n/)** · [All Flutter topics](../README.md#all-topics)

### 1. What does the `Semantics` widget do, and how do `MergeSemantics` and `ExcludeSemantics` differ from it?

`Semantics` describes what a piece of UI means to assistive technology: a label, a role such as `button` or `header`, a value and the actions it supports. `MergeSemantics` folds a whole subtree into one node, and `ExcludeSemantics` removes a subtree from the tree.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66017)

### 2. TalkBack announces your app-bar icon as just "button". How do you give an icon-only control a name?

Give it an accessible name: `IconButton(tooltip: 'Search products')` sends the tooltip to the screen reader as the button's name, and a bare `Icon` takes `semanticLabel`. An icon is only a font glyph, so without either the node has a role and an action but nothing to read.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66001)

### 3. How do you localize a Flutter app: what do `flutter_localizations`, ARB files, `gen-l10n` and `intl` each do?

You write the strings into ARB files, `flutter gen-l10n` turns them into a typed `AppLocalizations` class, `flutter_localizations` supplies the translations of Material and Cupertino's own texts, and `intl` formats plurals, dates and numbers.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/how-do-you-localize-a-flutter-app/)

### 4. How do you make a Flutter app accessible: what do you check on every screen?

Material widgets give you most of it; your work is the custom parts: every control has a name and a role, targets are 48 dp, contrast passes, the layout survives 200% text, and the reading order makes sense with a screen reader on.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/how-do-you-make-a-flutter-app-accessible/)

### 5. What does TalkBack announce for this row, and what changes if you delete `MergeSemantics`?

```dart
bool agreed = false;
MergeSemantics(
  child: Row(
    children: [
      Checkbox(
        value: agreed,
        onChanged: (v) => setState(() => agreed = v ?? false),
      ),
      const Text('I agree to the terms'),
    ],
  ),
)
```

One focus stop that reads the label, role and state together, roughly "I agree to the terms, check box, not checked" (order and wording vary by TalkBack version and language). Without `MergeSemantics` there are two stops: a checkbox with no name and a text with no action.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66019)

### 6. A product card with a title, a price and a tap target is read as three separate stops. How do you make it one button?

Give the card one semantics node of its own with a role, a hand-written label and the tap action, and drop the children's nodes: `Semantics(container: true, button: true, label: ..., onTap: ..., excludeSemantics: true, child: card)`.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66003)

### 7. Find the bug in this custom on/off switch: it looks right and toggles on tap, yet a TalkBack user cannot tell whether it is on.

```dart
Semantics(
  button: true,
  label: label,
  child: GestureDetector(
    onTap: () => onChanged(!value),
    child: AnimatedContainer(
      duration: const Duration(milliseconds: 200),
      width: 64,
      height: 48,
      alignment: value ? Alignment.centerRight : Alignment.centerLeft,
      color: value ? Colors.green : Colors.grey,
      child: const CircleAvatar(radius: 20, backgroundColor: Colors.white),
    ),
  ),
)
```

The node has a name and a `button` role but no state: on and off are shown only by colour and the knob's position, so TalkBack reads the label and "button" either way, and after a double tap the user hears nothing that changed.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66020)

### 8. A filter changes the result count but the screen reader stays silent. How do you announce a change nobody focused?

Mark the text that changes as a live region: `Semantics(liveRegion: true, child: Text('$n results'))`. When that node's label changes, the reader speaks it without moving focus.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66004)

### 9. Tab jumps around your form in an order that makes no sense, though it looks fine. What decides that order?

Geometry decides it, not the order you wrote the widgets in: the default `ReadingOrderTraversalPolicy` sorts focusable widgets by position under the current `Directionality`, row by row.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66005)

### 10. An audit flags your custom chip row for tap-target size and contrast but passes the Material buttons beside it. What is Material doing that you are not?

Material pads every control's hit area to 48x48 dp however small it looks, and takes colours from a `ColorScheme` whose pairs are designed to contrast. A `GestureDetector` around a 24 dp icon gets 24 dp and whatever colour you typed.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66006)

### 11. A user turns on Reduce Motion and your onboarding still parallaxes and auto-advances. Which `MediaQuery` flags exist, and what should change?

Flutter exposes the system accessibility switches on `MediaQuery` but honours few itself (`Text` bolds, a default `AnimationController` runs at 5% duration). Gate the rest (parallax, Lottie, video, auto-advancing carousels) with `MediaQuery.disableAnimationsOf(context)` and use a fade.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66007)

### 12. This label works in English. What does it show in Russian for 1, 2, 5 and 21 items, and how do you fix it?

```dart
String itemsLabel(int n, String lang) {
  if (lang == 'ru') {
    return '$n ${n == 1 ? 'товар' : 'товаров'}';
  }
  return '$n ${n == 1 ? 'item' : 'items'}';
}
```

It shows "1 товар", "2 товаров", "5 товаров" and "21 товаров": two of four are wrong, because Russian picks among three forms by the last digits, not by "one or more". Move the whole phrase into an ARB message with an ICU `plural`.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66008)

### 13. A German user sees a price as $1,234.50 and a date as 12/03/2026, and an event shows the wrong hour. What did the formatting code get wrong?

Two shortcuts: formatting without a locale, and treating the phone's time zone as the event's. Pass the app's locale to every `DateFormat` and `NumberFormat`, use skeletons instead of fixed patterns, and convert event times with the event's own zone.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66009)

### 14. The app comes up in English on a Spanish phone even though `app_es.arb` exists. How does Flutter pick a locale, and how do you add an in-app language switch?

Flutter matches the user's ordered list of preferred locales against `supportedLocales` and falls back to the first supported one. An app stuck in English usually never passed `supportedLocales` (the default is only `en_US`), or on iOS never declared its languages in `Info.plist`.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66010)

### 15. Find the bug: after the user picks German in the in-app language switch, every screen changes language except this one, until it is reopened.

```dart
class _OrdersPageState extends State<OrdersPage> {
  late final l10n = AppLocalizations.of(context)!;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(l10n.ordersTitle)),
      body: widget.orders.isEmpty
          ? Center(child: Text(l10n.noOrders))
          : OrderList(orders: widget.orders),
    );
  }
}
```

The `late final` field reads `AppLocalizations` once, on the first build, and keeps that English instance for the life of the `State`. The locale change does rebuild the page, but the rebuild reads the cached object, so the strings stay English.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66021)

### 16. In Arabic your row's icon stays on the left and the padding sits on the wrong side. What mirrors automatically in Flutter and what never does?

Everything that reads the ambient `Directionality` mirrors itself; everything that names a physical side never does. `Row`, `EdgeInsetsDirectional` and `TextAlign.start` flip, while `EdgeInsets.only(left:)`, `Alignment.centerLeft` and `Positioned(left:)` stay where you put them.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66011)

### 17. Your widget tests assert on `find.text('Save')`, yet a German screen shipped untranslated. How should localized UI be tested?

Pump the widget under a real `Localizations` scope with an explicit locale, and assert against the same generated strings the UI uses. Then a test proves the screen is wired to translations instead of pinning English words.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66012)

### 18. The backend returns `{"code": "INSUFFICIENT_FUNDS"}` and your Bloc stores the sentence it will show. What breaks, and where does translation belong?

Translate at the presentation edge: the data layer turns the wire code into a typed failure, the widget turns that failure into text with `AppLocalizations`, and nothing in between holds display strings.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66013)

### 19. A PR adds an icon-only toolbar. What can a widget test prove about its accessibility, and what still needs a device with TalkBack on?

A widget test proves the mechanical rules through `meetsGuideline`: tap-target size, text contrast and a label on every tappable node. Nothing automated tells you whether what the reader says makes sense, or in what order.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66014)

### 20. TalkBack skips your revenue chart completely. How do you give a `CustomPainter` or a custom `RenderObject` real semantics?

A canvas produces pixels and the accessibility bridge only sees semantics nodes, so a `CustomPaint` is silent unless you describe it: one summary `Semantics` label around it, or per-region nodes from `CustomPainter.semanticsBuilder`.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66015)

### 21. You are growing an app from one language to many. What do you put in CI, and how does pseudo-localization help?

One English ARB is the source of truth, CI syncs it with the translation platform, the build fails on missing translations, and pseudo-localization finds layout damage before any translator does.

[Full answer →](https://irbisa.com/topic/accessibility-i18n/#q-66016)
