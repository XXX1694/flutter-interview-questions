# Вопросы на собеседовании по Flutter с ответами

[English version](README.md)

987 вопросов на собеседовании по Flutter и Dart в 47 темах, от junior до senior, к каждому краткий ответ. Каждый вопрос ведёт к полному ответу и коду на **[irbisa.com](https://irbisa.com/ru/flutter/)**: там их можно тренировать с интервальным повторением, на mock-интервью на время и пройти пятиминутную диагностику, которая покажет слабые темы.

**По уровням:** [Junior Flutter](https://irbisa.com/ru/flutter/junior/) · [Middle Flutter](https://irbisa.com/ru/flutter/middle/) · [Senior Flutter](https://irbisa.com/ru/flutter/senior/)

## Содержание

- [Самые частые вопросы](#самые-частые-вопросы)
- [Все темы](#все-темы)
- [Тренировка](#тренировка)

## Самые частые вопросы

Вопросы по Flutter, которые чаще всего задают на реальных собеседованиях.

### 1. В чём разница между `final` и `const` в Dart?

Оба значат, что переменной присваивают значение один раз. `final` получает значение в рантайме, когда выполняется эта строка; `const` должен быть константой времени компиляции, а созданный объект глубоко неизменяем и канонизирован: это один общий экземпляр.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-is-the-difference-between-final-and-const-in-dart/) · [Основы Dart](ru/dart-basics.md)

### 2. Что такое sound null safety в Dart и чем отличаются nullable и non-nullable типы?

Тип без `?` никогда не может содержать `null`, и компилятор это гарантирует; `String?` явно разрешает `null`. «Sound» (надёжная) означает, что гарантия действует и в рантайме: non-nullable переменная никогда не бывает `null`, и компилятор может на это опираться.

[Полный ответ →](https://irbisa.com/ru/topic/dart-basics/what-is-sound-null-safety-in-dart/) · [Основы Dart](ru/dart-basics.md)

### 3. Что такое миксин, когда его выбирают вместо наследования и что делает конструкция `on`?

Миксин представляет собой переиспользуемый набор членов, который добавляется в класс через `with`, даже в несвязанные иерархии. Он нужен для способности, которая есть у нескольких классов, но не выражает отношение «является»; `on Base` разрешает применять миксин только к подклассам `Base`, поэтому внутри можно вызывать члены `Base` и `super`.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/what-is-a-mixin-when-do-you-use-one-instead-of-inheritance/) · [ООП в Dart](ru/oop-dart.md)

### 4. Что такое extension-методы, что они дают по сравнению с функциями-хелперами и когда они не срабатывают?

Extension добавляет методы, геттеры, сеттеры или операторы к типу, который вам не принадлежит (`String`, `DateTime`, `BuildContext`), без наследования. По сравнению с `StringUtils.capitalize(s)` вызов `s.capitalize()` виден в автодополнении и естественно встраивается в цепочки.

[Полный ответ →](https://irbisa.com/ru/topic/oop-dart/what-are-extension-methods-what-do-they-give-you-over-helper-functions/) · [ООП в Dart](ru/oop-dart.md)

### 5. Что такое Flutter, чем он отличается от React Native и других кроссплатформенных фреймворков и какие у него ограничения?

Flutter представляет собой UI-фреймворк от Google для мобильных, веб- и десктопных приложений из одной кодовой базы на Dart. В отличие от React Native он не оборачивает нативные контролы, а рисует каждый пиксель сам своим движком рендеринга.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-is-flutter-how-does-it-differ-from-react-native-and-other-cross-platform/) · [Основы Flutter](ru/flutter-fundamentals.md)

### 6. В чём разница между StatelessWidget и StatefulWidget и почему не сделать все виджеты stateful?

`StatelessWidget` не хранит собственных данных и перерисовывается, только когда родитель передал новые значения. `StatefulWidget` хранит меняющиеся данные и перерисовывает себя сам по `setState`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-is-the-difference-between-statelesswidget-and-statefulwidget/) · [Основы Flutter](ru/flutter-fundamentals.md)

### 7. Что такое `BuildContext`, что он представляет в дереве и зачем он нужен?

`BuildContext` обозначает место виджета в дереве, а по сути является его `Element`. Каждый вызов `.of(context)` ищет через него **вверх** то, что предоставляет предок: тему, `Navigator`, `Scaffold`, провайдер.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-is-buildcontext-what-does-it-represent-in-the-tree/) · [Основы Flutter](ru/flutter-fundamentals.md)

### 8. В каком порядке вызываются методы жизненного цикла State, от создания до уничтожения?

`createState` → `initState` → `didChangeDependencies` → `build`, а в конце `deactivate` → `dispose`. Между ними `build` повторяется после каждого `setState`, а `didUpdateWidget` срабатывает на новые параметры от родителя.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/in-what-order-do-a-state-objects-lifecycle-methods-run-from-creation/) · [Основы Flutter](ru/flutter-fundamentals.md)

### 9. Что такое ключи во Flutter и когда нужны `ValueKey`, `ObjectKey`, `UniqueKey` и `GlobalKey`?

Ключ задаёт идентичность виджета. При перестройке Flutter сопоставляет новый виджет с существующим элементом по типу, позиции и ключу, поэтому с ключом элемент и его `State` следуют за виджетом, когда соседи меняются местами.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-are-keys-in-flutter/) · [Основы Flutter](ru/flutter-fundamentals.md)

### 10. В чём разница между hot reload, hot restart и полным перезапуском?

Hot reload подставляет изменённый код и сохраняет состояние приложения; hot restart загружает код и заново запускает `main()`, а состояние теряется; полный перезапуск останавливает приложение, пересобирает и переустанавливает его.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-is-the-difference-between-hot-reload-hot-restart-and-full-restart/) · [Основы Flutter](ru/flutter-fundamentals.md)

### 11. Для чего нужен `pubspec.yaml` и что означает `^` в версии зависимости?

`pubspec.yaml` служит манифестом проекта: имя, версия, ограничение на SDK, зависимости, dev-зависимости, а также ассеты и шрифты, которые попадут в сборку. `flutter pub get` разрешает его и записывает точные выбранные версии в `pubspec.lock`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-is-pubspec-yaml-for/) · [Основы Flutter](ru/flutter-fundamentals.md)

### 12. Что такое режимы debug, profile и release во Flutter и как с ними связаны JIT- и AOT-компиляция?

Debug запускает ваш Dart-код на VM с JIT-компилятором: hot reload работает, но приложение медленное и assert включены. Profile и release компилируются AOT в нативный машинный код: release уходит пользователям, а profile добавляет ровно столько трассировки, чтобы измерить производительность.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/what-are-flutters-debug-profile-and-release-modes/) · [Основы Flutter](ru/flutter-fundamentals.md)

### 13. Как приложение узнаёт, что ушло в фон, и что там нужно делать?

Подмешайте в свой `State` миксин `WidgetsBindingObserver`, и Flutter будет вызывать `didChangeAppLifecycleState` каждый раз, когда приложение уходит в фон и возвращается. Регистрируйтесь в `initState` через `WidgetsBinding.instance.addObserver(this)`, снимайте регистрацию в `dispose`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-fundamentals/how-does-your-app-find-out-that-it-went-to-the-background/) · [Основы Flutter](ru/flutter-fundamentals.md)

### 14. В чём разница между `Container`, `SizedBox`, `Padding` и `ColoredBox`?

`SizedBox`, `Padding` и `ColoredBox` делают по одной вещи. `Container` служит виджетом-обёрткой: он объединяет размер, padding, margin, декорацию и трансформацию и сам строит из этих однозадачных виджетов нужную цепочку.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/what-is-the-difference-between-container-sizedbox-padding-and-coloredbox/) · [Базовые виджеты](ru/basic-widgets.md)

### 15. Что в `Row` и `Column` задают `mainAxisAlignment`, `crossAxisAlignment` и `mainAxisSize`?

Главной осью называют направление, в котором выкладываются дети (горизонталь у `Row`, вертикаль у `Column`); поперечная ось перпендикулярна ей. `mainAxisAlignment` расставляет детей вдоль главной оси, а `crossAxisAlignment` расставляет их поперёк.

[Полный ответ →](https://irbisa.com/ru/topic/basic-widgets/in-row-and-column-what-do-mainaxisalignment-crossaxisalignment-and-mainaxissize/) · [Базовые виджеты](ru/basic-widgets.md)

### 16. Что такое `Navigator`, что такое маршрут (route) и как работают `push` и `pop`?

`Navigator` представляет собой виджет, который управляет стеком объектов `Route`: `push` кладёт новый экран наверх, `pop` снимает верхний и снова показывает экран под ним.

[Полный ответ →](https://irbisa.com/ru/topic/navigation-routing/what-is-the-navigator-what-is-a-route/) · [Навигация и маршрутизация](ru/navigation-routing.md)

### 17. Какие подходы к управлению состоянием во Flutter вы знаете и как выбираете подход для проекта?

Встроенные: `setState`, `InheritedWidget`, `ValueNotifier`/`ChangeNotifier`; пакеты: Provider, Riverpod, BLoC/Cubit, реже MobX, Redux, GetX. Правило: `setState` для локального UI, Provider или Riverpod для общего состояния, BLoC для больших команд со строгими событиями.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/which-state-management-approaches-do-you-know-in-flutter/) · [Базовое управление состоянием](ru/basic-state.md)

### 18. Как работает `setState()`, что происходит при его вызове и почему его нельзя вызывать внутри `build()`?

`setState` сразу выполняет ваше замыкание, затем помечает элемент этого `State` как «грязный» (dirty) и планирует кадр. На этом кадре Flutter снова вызывает `build()` и сравнивает новые виджеты с уже существующими элементами.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/how-does-setstate-work-what-happens-when-you-call-it/) · [Базовое управление состоянием](ru/basic-state.md)

### 19. Какую проблему решает `InheritedWidget` и как работает `updateShouldNotify`?

`InheritedWidget` раздаёт данные всему, что ниже него, не протаскивая их через каждый конструктор, и перестраивает только те виджеты, которые их читают. На нём построены `Theme.of`, `MediaQuery` и Provider; `updateShouldNotify` решает, перестроятся ли читатели.

[Полный ответ →](https://irbisa.com/ru/topic/basic-state/what-problem-does-inheritedwidget-solve/) · [Базовое управление состоянием](ru/basic-state.md)

### 20. Что такое `Future`, как работают `async` и `await` и как обрабатывать ошибки Future?

`Future<T>` представляет значение или ошибку, которые придут позже. `async` помечает функцию, возвращающую Future, а `await` приостанавливает эту функцию до завершения Future и затем отдаёт значение или бросает его ошибку.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/what-is-a-future-how-do-async-and-await-work/) · [Асинхронность и Future](ru/async-futures.md)

### 21. Как работает event loop в Dart и чем очередь микрозадач отличается от очереди событий?

Каждый изолят работает в одном потоке с event loop и двумя очередями. Цикл берёт одно событие, выполняет его до конца, затем полностью опустошает очередь микрозадач и только потом берёт следующее событие, поэтому микрозадачи всегда идут первыми.

[Полный ответ →](https://irbisa.com/ru/topic/async-futures/how-does-darts-event-loop-work/) · [Асинхронность и Future](ru/async-futures.md)

### 22. Расскажите о себе как о Flutter-разработчике: что вы выпускаете сейчас и как пришли к кроссплатформенной разработке?

Подготовьте **рассказ на две минуты** из трёх частей: Flutter-приложение, над которым вы работаете сейчас, и ваша роль в нём, путь, который привёл вас в кроссплатформу, и почему эта команда стала логичным следующим шагом.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-behavioral-interview/introduce-yourself-as-a-flutter-developer/) · [Поведенческое интервью](ru/flutter-behavioral-interview.md)

### 23. Почему вы хотите уйти с текущей Flutter-позиции и что привлекло вас в нашей команде?

Назовите один честный **фактор притяжения**: то, что есть в этой команде и чего не хватает на текущей работе, и подкрепите его конкретной деталью об их приложении или Flutter-стеке.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-behavioral-interview/why-do-you-want-to-leave-your-current-flutter-role/) · [Поведенческое интервью](ru/flutter-behavioral-interview.md)

### 24. Каким Flutter-проектом вы гордитесь больше всего и какую часть сделали лично вы?

Выберите один выпущенный проект, одной фразой назовите **проблему пользователей**, которую он решил, а основную часть ответа отдайте своим решениям и цифре, которая доказывает результат.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-behavioral-interview/which-flutter-project-are-you-proudest-of/) · [Поведенческое интервью](ru/flutter-behavioral-interview.md)

### 25. На какую зарплату вы рассчитываете на Flutter-позиции этого уровня?

Назовите **вилку из исследования рынка** для Flutter-разработчиков вашего уровня, уточните, до или после налогов и за месяц или за год, и добавьте, что важно всё предложение целиком.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-behavioral-interview/what-salary-range-are-you-targeting-for-a-flutter-position-at-this-level/) · [Поведенческое интервью](ru/flutter-behavioral-interview.md)

### 26. Чем `Future` отличается от `Stream` и когда что использовать?

`Future` отдаёт один результат или одну ошибку, один раз; `Stream` отдаёт сколько угодно значений и ошибок со временем и потом может завершиться. `Future` подходит для разовой операции, `Stream` нужен, когда значения продолжают приходить.

[Полный ответ →](https://irbisa.com/ru/topic/streams/what-is-the-difference-between-a-future-and-a-stream/) · [Потоки (Streams)](ru/streams.md)

### 27. Что такое `Stream` в Dart и чем single-subscription стрим отличается от broadcast?

`Stream<T>` представляет собой асинхронную последовательность событий: данные, ошибки и финальное завершение (done). Single-subscription стрим допускает одного слушателя за всю жизнь и копит события, пока тот не появится; broadcast допускает много слушателей, но теряет события, которые никто не слушает.

[Полный ответ →](https://irbisa.com/ru/topic/streams/what-is-a-stream-in-dart/) · [Потоки (Streams)](ru/streams.md)

### 28. Что такое изолят в Dart и когда стоит выносить в него работу?

Изолят представляет собой независимый Dart-воркер со своей памятью и своим event loop, поэтому он выполняется по-настоящему параллельно с UI-изолятом. Выносить в него стоит работу, которая нагружает CPU и на главном изоляте заняла бы дольше кадра (около 16 мс).

[Полный ответ →](https://irbisa.com/ru/topic/advanced-dart/what-is-an-isolate-in-dart/) · [Продвинутый Dart](ru/advanced-dart.md)

### 29. Чем отличаются `context.watch`, `context.read`, `context.select` и `Consumer`?

`watch` возвращает значение и перестраивает весь виджет на каждое уведомление, `read` возвращает его один раз без подписки, `select` перестраивает только когда меняется одно производное значение, а `Consumer` перестраивает только свой builder. Правило: `read` используют в колбэках, а остальные три в `build`.

[Полный ответ →](https://irbisa.com/ru/topic/provider/what-is-the-difference-between-context-watch-context-read-context-select/) · [Состояние на Provider](ru/provider.md)

### 30. Чем Riverpod отличается от Provider, какие проблемы Provider он решает и когда всё же стоит выбрать Provider?

Автор тот же: Riverpod представляет собой переработку, в которой поиск зависимостей больше не идёт через дерево виджетов. Провайдеры являются глобальными типизированными объектами, поэтому нет `ProviderNotFoundException` и не нужен `BuildContext`. Для нового кода берите Riverpod; в работающем приложении на Provider оставайтесь.

[Полный ответ →](https://irbisa.com/ru/topic/provider/how-does-riverpod-differ-from-provider-which-provider-problems-does-it-fix/) · [Состояние на Provider](ru/provider.md)

## Все темы

| Тема | Уровень | Вопросов |
|---|---|---:|
| [Основы Dart](ru/dart-basics.md) | Junior | 22 |
| [ООП в Dart](ru/oop-dart.md) | Junior | 22 |
| [Основы Flutter](ru/flutter-fundamentals.md) | Junior | 26 |
| [Базовые виджеты](ru/basic-widgets.md) | Junior | 24 |
| [Навигация и маршрутизация](ru/navigation-routing.md) | Junior | 24 |
| [Базовое управление состоянием](ru/basic-state.md) | Junior | 23 |
| [Асинхронность и Future](ru/async-futures.md) | Junior | 23 |
| [Формы, ввод и фокус](ru/forms-and-input.md) | Junior | 21 |
| [Git и командная работа](ru/flutter-git-workflow.md) | Junior | 18 |
| [Поведенческое интервью](ru/flutter-behavioral-interview.md) | Junior | 17 |
| [Потоки (Streams)](ru/streams.md) | Middle | 23 |
| [Продвинутый Dart](ru/advanced-dart.md) | Middle | 15 |
| [Состояние на Provider](ru/provider.md) | Middle | 21 |
| [Состояние на BLoC](ru/bloc.md) | Middle | 22 |
| [Сеть и REST](ru/networking.md) | Middle | 25 |
| [Локальное хранилище](ru/local-storage.md) | Middle | 25 |
| [Тестирование](ru/testing.md) | Middle | 25 |
| [Архитектурные паттерны](ru/architecture.md) | Middle | 22 |
| [Анимации и движение](ru/animations.md) | Middle | 21 |
| [Адаптивный интерфейс](ru/adaptive-layout.md) | Middle | 20 |
| [Firebase и бэкенд-сервисы](ru/firebase-flutter.md) | Middle | 24 |
| [Темизация и дизайн-система](ru/theming-design-system.md) | Middle | 22 |
| [Доступность и локализация](ru/accessibility-i18n.md) | Middle | 21 |
| [Моделирование состояния](ru/state-modeling.md) | Middle | 19 |
| [Паттерны и записи в Dart 3](ru/dart3-patterns.md) | Middle | 19 |
| [Кодогенерация и build_runner](ru/code-generation.md) | Middle | 18 |
| [Линты, анализатор и ревью кода](ru/lints-and-analysis.md) | Middle | 21 |
| [Пакеты и зависимости](ru/dart-packages.md) | Middle | 19 |
| [Live coding на Dart](ru/coding-round.md) | Middle | 19 |
| [Изображения, видео и камера](ru/flutter-media.md) | Middle | 21 |
| [Жесты и ввод указателя](ru/gestures-input.md) | Middle | 20 |
| [Встроенные покупки во Flutter](ru/flutter-in-app-purchases.md) | Middle | 18 |
| [SOLID и принципы проектирования](ru/flutter-solid-principles.md) | Middle | 18 |
| [Паттерны проектирования](ru/design-patterns.md) | Senior | 22 |
| [Структуры данных и алгоритмы](ru/dsa.md) | Senior | 24 |
| [Платформенные каналы](ru/platform-channels.md) | Senior | 24 |
| [Производительность](ru/performance.md) | Senior | 18 |
| [Состояние на Riverpod](ru/advanced-state.md) | Senior | 25 |
| [Безопасность](ru/security.md) | Senior | 24 |
| [CI/CD и DevOps](ru/cicd.md) | Senior | 19 |
| [Внутреннее устройство Flutter](ru/flutter-internals.md) | Senior | 22 |
| [Sliver-ы и скроллинг](ru/slivers-scrolling.md) | Senior | 22 |
| [Изоляты и настоящая многопоточность](ru/dart-isolates.md) | Senior | 18 |
| [Система типов Dart в глубину](ru/dart-type-system.md) | Senior | 18 |
| [Flutter в вебе и на десктопе](ru/flutter-web-desktop.md) | Senior | 20 |
| [Add-to-app и нативная интеграция](ru/flutter-add-to-app.md) | Senior | 16 |
| [System Design на Flutter](ru/flutter-system-design.md) | Senior | 17 |

## Тренировка

Прочитать ответ и ответить самому: не одно и то же. На [irbisa.com](https://irbisa.com/ru/flutter/) ты сначала отвечаешь, потом сверяешься с ответом, а вопросы, на которых споткнулся, возвращаются, пока не запомнятся.

---

Вопросы и ответы пишутся и обновляются на [irbisa.com](https://irbisa.com/ru/). Этот список собран из того же источника.
