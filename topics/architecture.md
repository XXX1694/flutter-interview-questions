# Architecture Patterns interview questions

MVC, MVP, MVVM, Clean Architecture, Repository pattern. Middle · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/architecture/)** · [All Flutter topics](../README.md#all-topics)

### 1. Compare MVC, MVP, MVVM, and MVI patterns and how they map to Flutter.

Four ways to split UI from logic. They differ in who calls whom; Flutter's reactive rebuilds make MVVM and MVI the natural fits.

[Full answer →](https://irbisa.com/topic/architecture/compare-mvc-mvp-mvvm-and-mvi-patterns-and-how-they-map-to-flutter/)

### 2. Explain Clean Architecture in Flutter with layers and responsibilities.

Clean Architecture splits an app into three layers with one rule: dependencies point inward only. The inner layers never know about the outer ones.

[Full answer →](https://irbisa.com/topic/architecture/explain-clean-architecture-in-flutter-with-layers-and-responsibilities/)

### 3. What does Flutter's official architecture guide recommend, and how does it differ from Clean Architecture?

The guide on docs.flutter.dev recommends MVVM in two layers: a UI layer of views and view models, and a data layer of repositories and services. A domain layer of use cases is optional, added only when logic is complex, reused, or merges several repositories.

[Full answer →](https://irbisa.com/topic/architecture/#q-61512)

### 4. What does it mean to apply SOLID principles in Flutter?

SOLID is five rules for keeping classes small and swappable. In Flutter, Single Responsibility and Dependency Inversion pay off most; the other three mostly bite at package boundaries.

[Full answer →](https://irbisa.com/topic/architecture/what-does-it-mean-to-apply-solid-principles-in-flutter/)

### 5. When is Clean Architecture the wrong choice for a Flutter app, and what do you keep instead?

In a small or CRUD-style app: when you cannot name the change a layer would isolate, that layer is pure cost, and there it is most of the code.

[Full answer →](https://irbisa.com/topic/architecture/when-is-clean-architecture-the-wrong-choice-for-a-flutter-app/)

### 6. How do you map between domain entities and data DTOs cleanly?

Keep two classes: a `UserDto` in the data layer that knows JSON, and a plain `User` entity in the domain that doesn't. A mapper (an extension method or a small function) converts between them.

[Full answer →](https://irbisa.com/topic/architecture/#q-15004)

### 7. A reviewer rejects your domain entity because it imports `package:flutter/material.dart` for a `Color` field. Is that pedantic?

Not pedantic: that one import reverses the dependency arrow. The layer everything else depends on now compiles only where Flutter exists, not on a server, not in a CLI, not under plain `dart test`.

[Full answer →](https://irbisa.com/topic/architecture/#q-61504)

### 8. Your `UserRepository` has fourteen methods that mirror the REST routes one-for-one and returns `Response` objects. What would you change?

That is an HTTP client wearing a repository's name. A repository is shaped by what its callers need (domain types in, domain types out), not by what the backend happens to expose.

[Full answer →](https://irbisa.com/topic/architecture/#q-61505)

### 9. Every rule about when an `Order` can be cancelled lives in the `Cubit` and `Order` is just a bag of fields. What does that cost you?

That is an anemic domain model: the entity holds data only, so the rules that define what an order *is* get copied into every state holder that touches one.

[Full answer →](https://irbisa.com/topic/architecture/#q-61506)

### 10. QA sends a screenshot with a spinner and an error banner on screen together; the screen state is `isLoading`, `error` and `items` fields. What is wrong with the model?

Three independent fields (`isLoading`, `error`, `items`) can hold eight combinations while the screen has four legal ones. The widget is faithfully rendering a state that should never have existed.

[Full answer →](https://irbisa.com/topic/architecture/qa-sends-a-screenshot-with-a-spinner-and-an-error-banner-on-screen-together/)

### 11. Which architecture rules does this `Cubit` break, and how would you restructure it?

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

It does three layers' jobs at once: it builds its own `Dio`, parses JSON, and keeps a `BuildContext` to show UI. Inject a repository, emit every outcome as state, and let the widget turn a state into the snackbar.

[Full answer →](https://irbisa.com/topic/architecture/#q-61513)

### 12. Coming from Android, you create a `ViewModel` as below; it reloads on every rebuild and resets on a tab switch. Where does a `ViewModel` live in Flutter?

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

A `ViewModel` lives in whatever owns it in the widget tree: a `State` or a provider element above the screens that use it, created once and disposed with that owner. Created inside `build`, it is a new object on every rebuild: `load()` runs again and the old one leaks.

[Full answer →](https://irbisa.com/topic/architecture/#q-61511)

### 13. You edit your name on the settings screen and the header still shows the old one until restart. Which layer do you fix, and how?

Fix the repository, not the screens: each screen fetched its own copy, so there is no single source of truth. Let the repository own the cached user and expose a stream that every screen listens to.

[Full answer →](https://irbisa.com/topic/architecture/#q-61508)

### 14. Find the bug: with no network, the orders screen says "You have no orders yet" instead of an error with a Retry button.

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

The repository turns every failure into an empty list, so the cubit cannot tell "no orders" from "no network": it shows the empty state, the Retry button never appears, and a `500` or a broken mapping looks exactly the same.

[Full answer →](https://irbisa.com/topic/architecture/#q-61514)

### 15. How do you structure a large Flutter app (50+ screens, ten developers) so it stays maintainable?

Group files by feature, not by layer: `lib/features/cart/` holds the cart's models, repository, state holder and screens together, instead of scattering them across `lib/models/`, `lib/blocs/` and `lib/screens/`.

[Full answer →](https://irbisa.com/topic/architecture/how-do-you-structure-a-large-flutter-app-50-screens-ten-developers-so-it-stays/)

### 16. How do you split a large Flutter app into modular packages or workspaces?

Move each feature into its own local package under `packages/` and let a thin `app/` package depend on them. A package sees only what it declares in `pubspec.yaml`, so the boundary becomes an explicit dependency list instead of a convention.

[Full answer →](https://irbisa.com/topic/architecture/how-do-you-split-a-large-flutter-app-into-modular-packages-or-workspaces/)

### 17. How do you set up dependency injection at scale (composition root, scopes, environments)?

Build the whole object graph in one place (the composition root, usually `main.dart`) and pass dependencies down through constructors. Business code never looks a dependency up for itself.

[Full answer →](https://irbisa.com/topic/architecture/how-do-you-set-up-dependency-injection-at-scale-composition-root-scopes/)

### 18. Where in the layers do you catch, map and render errors, and when is a failure a `Result` instead of an exception?

Catch transport exceptions once, in the repository, and rethrow them as a `sealed class AppError`; the view model keeps it in state and the UI `switch`es over it. An expected business outcome ("username taken", a declined card) is a returned `Result`, not an exception.

[Full answer →](https://irbisa.com/topic/architecture/where-in-the-layers-do-you-catch-map-and-render-errors/)

### 19. How do feature flags and A/B tests fit into a Flutter app's architecture?

A feature flag separates deploying code from releasing it: the code ships turned off, and you flip it on later for some users or for everyone.

[Full answer →](https://irbisa.com/topic/architecture/#q-15007)

### 20. Signing out must clear the cart, close the chat socket and drop cached images. How do those features find out without importing each other?

Don't let features import each other; that is the cycle nobody untangles later. Either a coordinator in the composition root calls a narrow interface each feature exposes, or auth publishes an event and interested features subscribe.

[Full answer →](https://irbisa.com/topic/architecture/#q-61509)

### 21. Placing an order reserves stock, charges the card and clears the cart. Which layer owns that sequence, and what happens when the charge fails?

A use case owns the sequence: it spans three repositories, which is exactly what the domain layer is for. There is no transaction across three services, so a failed charge is handled by compensation and idempotency, not by a rollback.

[Full answer →](https://irbisa.com/topic/architecture/#q-61510)

### 22. You inherit a Flutter app with logic in StatefulWidgets and singletons everywhere. How do you improve it without a rewrite?

Strangle it, don't rewrite it: freeze the old shape, build every new feature in the target shape, and migrate old code only when you already have a reason to open that file.

[Full answer →](https://irbisa.com/topic/architecture/you-inherit-a-flutter-app-with-logic-in-statefulwidgets-and-singletons/)
