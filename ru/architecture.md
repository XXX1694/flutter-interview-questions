# Архитектурные паттерны: вопросы на собеседовании

MVC, MVP, MVVM, Clean Architecture, паттерн Repository. Middle · 22 вопроса.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/architecture/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Сравните паттерны MVC, MVP, MVVM и MVI и как они ложатся на Flutter.

Четыре способа отделить UI от логики. Различаются тем, кто кого вызывает; реактивные перестроения Flutter делают естественными MVVM и MVI.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/compare-mvc-mvp-mvvm-and-mvi-patterns-and-how-they-map-to-flutter/)

### 2. Объясните Clean Architecture во Flutter: слои и зоны ответственности.

Clean Architecture делит приложение на три слоя с одним правилом: зависимости направлены только внутрь. Внутренние слои ничего не знают о внешних.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/explain-clean-architecture-in-flutter-with-layers-and-responsibilities/)

### 3. Что рекомендует официальный гайд Flutter по архитектуре и чем он отличается от Clean Architecture?

Гайд на docs.flutter.dev рекомендует MVVM в два слоя: UI-слой из view и view model и слой данных из репозиториев и сервисов. Доменный слой с use case необязателен: его добавляют, только когда логика сложная, переиспользуемая или объединяет несколько репозиториев.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/#q-61512)

### 4. Что значит применять SOLID-принципы во Flutter?

SOLID объединяет пять правил, чтобы классы оставались маленькими и заменяемыми. Во Flutter больше всего окупаются Single Responsibility и Dependency Inversion; остальные три работают в основном на границах пакетов.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/what-does-it-mean-to-apply-solid-principles-in-flutter/)

### 5. Когда Clean Architecture оказывается неверным выбором для Flutter-приложения и что оставить вместо неё?

В маленьком или CRUD-приложении: если вы не можете назвать изменение, которое изолировал бы слой, этот слой превращается в чистые расходы, а там это почти весь код.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/when-is-clean-architecture-the-wrong-choice-for-a-flutter-app/)

### 6. Как чисто маппить между доменными entity и data DTO?

Держите два класса: `UserDto` в слое данных, который знает про JSON, и обычную доменную сущность `User`, которая про JSON не знает. Между ними стоит маппер (extension-метод или маленькая функция).

[Полный ответ →](https://irbisa.com/ru/topic/architecture/#q-15004)

### 7. Ревьюер завернул вашу доменную сущность из-за импорта `package:flutter/material.dart` ради поля `Color`. Это придирка?

Не придирка: один этот импорт разворачивает стрелку зависимостей. Слой, от которого зависят все остальные, теперь компилируется только там, где есть Flutter (ни на сервере, ни в CLI, ни под обычным `dart test`).

[Полный ответ →](https://irbisa.com/ru/topic/architecture/#q-61504)

### 8. В вашем `UserRepository` четырнадцать методов, один в один повторяющих REST-роуты, и все возвращают `Response`. Что вы поменяете?

Это HTTP-клиент, надевший имя репозитория. Форму репозиторию задаёт то, что нужно вызывающим (доменные типы на входе и выходе), а не то, что случайно выставил бэкенд.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/#q-61505)

### 9. Все правила о том, когда `Order` можно отменить, живут в `Cubit`, а `Order` остаётся просто набором полей. Чем это обходится?

Это анемичная доменная модель: сущность хранит только данные, поэтому правила, определяющие, что такое заказ, копируются в каждый state holder, который с ним работает.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/#q-61506)

### 10. QA присылает скриншот: на экране одновременно спиннер и баннер ошибки; состояние экрана хранится в полях `isLoading`, `error` и `items`. Что не так с моделью?

Три независимых поля (`isLoading`, `error`, `items`) дают восемь комбинаций, а законных у экрана всего четыре. Виджет честно рисует состояние, которого не должно было существовать.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/qa-sends-a-screenshot-with-a-spinner-and-an-error-banner-on-screen-together/)

### 11. Какие архитектурные правила нарушает этот `Cubit` и как бы вы его переделали?

```dart
class ProfileCubit extends Cubit<ProfileState> {
  ProfileCubit(this.context) : super(ProfileLoading());
  final BuildContext context;

  Future<void> load() async {
    final res = await Dio().get('https://api.example.com/me');
    final user = User.fromJson(res.data as Map<String, dynamic>);
    emit(ProfileLoaded(user));
    if (user.email == null) {
      ScaffoldMessenger.of(context)
          .showSnackBar(const SnackBar(content: Text('Add your email')));
    }
  }
}
```

Он делает работу трёх слоёв сразу: сам создаёт `Dio`, парсит JSON и держит `BuildContext`, чтобы показывать UI. Внедрите репозиторий, выдавайте каждый исход как состояние, а снекбар пусть показывает виджет в ответ на состояние.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/#q-61513)

### 12. Придя с Android, вы создаёте `ViewModel` как в коде ниже: она перезагружается при каждом ребилде и сбрасывается при переключении вкладок. Где во Flutter живёт `ViewModel`?

```dart
class ProfileTab extends StatelessWidget {
  const ProfileTab({super.key});

  @override
  Widget build(BuildContext context) {
    final vm = ProfileViewModel(context.read<UserRepository>())..load();
    return ListenableBuilder(
      listenable: vm,
      builder: (context, _) => Text(vm.name ?? 'Loading'),
    );
  }
}
```

`ViewModel` живёт в том, что владеет ею в дереве виджетов: `State` или элемент провайдера выше экранов, которые её используют; создаётся один раз и диспоузится вместе с владельцем. Созданная внутри `build`, она становится новым объектом на каждый ребилд: `load()` вызывается заново, а старая утекает.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/#q-61511)

### 13. Вы меняете имя на экране настроек, а в шапке до перезапуска висит старое. Какой слой чинить и как?

Чинить надо репозиторий, а не экраны: каждый экран загрузил свою копию, единого источника правды нет. Пусть репозиторий владеет закэшированным пользователем и отдаёт поток, на который подписаны все экраны.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/#q-61508)

### 14. Найдите баг: без сети экран заказов пишет «У вас пока нет заказов» вместо ошибки с кнопкой «Повторить».

```dart
class OrdersRepository {
  OrdersRepository(this._api);
  final OrdersApi _api;

  Future<List<Order>> fetchOrders() async {
    try {
      final dtos = await _api.getOrders();
      return dtos.map((dto) => dto.toEntity()).toList();
    } catch (e, st) {
      log('fetchOrders failed', error: e, stackTrace: st);
      return [];
    }
  }
}
```

Репозиторий превращает любую ошибку в пустой список, и `Cubit` не может отличить «нет заказов» от «нет сети»: он показывает пустое состояние, кнопка «Повторить» не появляется, а ответ `500` или сломанный маппинг выглядят точно так же.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/#q-61514)

### 15. Как структурировать большое Flutter-приложение (50+ экранов, десять разработчиков), чтобы его можно было поддерживать?

Группируйте файлы по фичам, а не по слоям: в `lib/features/cart/` лежат модели, репозиторий, state holder и экраны корзины, а не разбросаны по `lib/models/`, `lib/blocs/` и `lib/screens/`.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/how-do-you-structure-a-large-flutter-app-50-screens-ten-developers-so-it-stays/)

### 16. Как разбить большое Flutter-приложение на модульные пакеты или workspaces?

Вынесите каждую фичу в отдельный локальный пакет в `packages/`, а тонкий пакет `app/` пусть зависит от них. Пакет видит только то, что объявил в `pubspec.yaml`, поэтому граница из договорённости становится явным списком зависимостей.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/how-do-you-split-a-large-flutter-app-into-modular-packages-or-workspaces/)

### 17. Как настроить dependency injection в масштабе (composition root, scope-ы, окружения)?

Стройте весь граф объектов в одном месте (composition root, обычно `main.dart`) и передавайте зависимости вниз через конструкторы. Бизнес-код никогда не достаёт зависимость сам.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/how-do-you-set-up-dependency-injection-at-scale-composition-root-scopes/)

### 18. Где по слоям вы ловите, преобразуете и показываете ошибки и когда сбой оформляют как `Result`, а не как исключение?

Ловите транспортные исключения один раз, в репозитории, и перебрасывайте их как `sealed class AppError`; view model кладёт её в состояние, а UI делает по ней `switch`. Ожидаемый бизнес-исход («логин занят», отказ карты) возвращается как `Result`, а не как исключение.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/where-in-the-layers-do-you-catch-map-and-render-errors/)

### 19. Как feature flag-и и A/B-тесты вписываются в архитектуру Flutter-приложения?

Feature flag отделяет деплой от релиза: код уезжает выключенным, а включаете вы его позже (части пользователей или всем сразу).

[Полный ответ →](https://irbisa.com/ru/topic/architecture/#q-15007)

### 20. При выходе из аккаунта нужно очистить корзину, закрыть сокет чата и сбросить кэш картинок. Как фичи узнают об этом, не импортируя друг друга?

Не давайте фичам импортировать друг друга: это тот самый цикл, который потом никто не распутает. Либо координатор в composition root дёргает узкий интерфейс каждой фичи, либо auth публикует событие, а желающие подписываются.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/#q-61509)

### 21. Оформление заказа резервирует товар, списывает деньги и чистит корзину. Какой слой владеет этой последовательностью и что делать, если списание упало?

Последовательностью владеет use case: она охватывает три репозитория, ровно для этого и нужен доменный слой. Транзакции на три сервиса не существует, поэтому упавшее списание лечится компенсацией и идемпотентностью, а не откатом.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/#q-61510)

### 22. Вам достался Flutter-проект с логикой в StatefulWidget-ах и синглтонами повсюду. Как улучшить его без переписывания?

Выдавливайте старый код постепенно (паттерн Strangler), а не переписывайте: зафиксируйте старую форму, все новые фичи делайте в целевой, а старое переносите только тогда, когда и так открыли этот файл.

[Полный ответ →](https://irbisa.com/ru/topic/architecture/you-inherit-a-flutter-app-with-logic-in-statefulwidgets-and-singletons/)
