# Dependency Injection with Lean DI

Use this reference only in a project that uses Lean DI: [`lean_di`](https://pub.dev/packages/lean_di), [`flutter_lean_di`](https://pub.dev/packages/flutter_lean_di) and, for `Bloc`s and `Cubit`s, [`flutter_lean_di_bloc`](https://pub.dev/packages/flutter_lean_di_bloc). See `references/dependency-injection.md` for how to tell. Package READMEs are the source of truth for the API.

Follow how the project already uses it: where global dependencies are registered, whether they are grouped in `Module`s, and which import the feature files use. Do not add `provider`, `GlobalProviders`, `MultiProvider` or `BlocProvider` next to it.

## Registering

- Every `create` callback takes `(DepsReader deps, T? oldValue)`. For a plain factory, ignore `oldValue`: `(deps, _) => ...`. Read other dependencies with `deps.get<T>()`.
- `Dependency((deps, _) => ...)` is created lazily on first read. `Dependency.value(...)` registers an existing value. Pass `dispose:` for cleanup and `lazy: false` to create it on registration.
- `ChangeNotifierDependency` and `ListenableDependency` register `ChangeNotifier`s and other `Listenable`s so `context.watch` rebuilds on their changes. `ChangeNotifierDependency` disposes the value by default.
- Give every dependency in a `Module` an explicit type, as in `Dependency<AuthService>(...)`. Without it, it is registered under `Object`.
- A dependency built from widget parameters takes them as its `cacheKey`. A changed `cacheKey` disposes the old value and creates a new one.

## Scopes

- **App-wide:** register in `Deps.global` before `runApp`, and expose it with `DepsProvider.global` at the root of the app. `Deps.global` is also readable outside the widget tree.

  ```dart
  void main() {
    Deps.global.addAll([
      Dependency.value(Logger()),
      Dependency<ApiClient>((deps, _) => ApiClient(deps.get<Logger>())),
    ]);

    runApp(DepsProvider.global(child: const MyApp()));
  }
  ```

- **Page:** wrap the page content in a `DepsProvider`. What it lists in `register` lives exactly as long as the `DepsProvider`, and every widget below it can read it.

  ```dart
  class OrderPage extends StatelessWidget {
    const OrderPage({super.key, required this.orderId});

    final String orderId;

    @override
    Widget build(BuildContext context) {
      return DepsProvider(
        register: [
          ChangeNotifierDependency<OrderDetails>(
            (deps, _) => OrderDetails(deps.get<ApiClient>(), orderId),
            cacheKey: orderId,
          ),
        ],
        child: const _OrderContent(),
      );
    }
  }
  ```

- `child` is built with the `context` from above the `DepsProvider`, which cannot see its dependencies. Read them in a separate widget, as `_OrderContent` above, or use `builder: (context, _) => ...`.
- Routes, dialogs and bottom sheets do not see the dependencies of the page that opened them, only those registered above the `Navigator`, such as `Deps.global`. Pass what they need, or register it in their own `DepsProvider`.
- **Flow across several routes:** use `DepsProvider.shared(key, register: [...], child: ...)` with the same key on every screen of the flow, and a new key for each run of the flow.

## Reading

- In `build`: `context.watch<T>()` rebuilds on a new instance and on the instance's own changes, `context.select<T, R>(...)` rebuilds when the selected value changes, `context.watchInstance<T>()` rebuilds only on a new instance.
- In callbacks: `context.get<T>()` reads without listening. Use it where a `provider` project would use `context.read<T>()`: `context.read` comes from `provider` and does not see `DepsProvider` registrations.
- `context.deps` gives the nearest `Deps` scope, for example for `tryGet<T>()`.

## Blocs and Cubits

Only when the project depends on `flutter_lean_di_bloc`:

- Register page `Cubit`s and `Bloc`s with `BlocDependency<T>((deps, _) => ...)` in the page's `DepsProvider`. It closes them when the `DepsProvider` is disposed.

  ```dart
  DepsProvider(
    register: [
      BlocDependency<OrderCubit>(
        (deps, _) => OrderCubit(deps.get<ApiClient>(), orderId)..load(),
        cacheKey: orderId,
      ),
    ],
    child: const _OrderContent(),
  );
  ```

- `context.watch<OrderCubit>().state` and `context.select` react to every emitted state.
- `BlocBuilder`, `BlocSelector`, `BlocListener` and `BlocConsumer` from `flutter_lean_di_bloc` resolve their bloc from the nearest `DepsProvider`. The same widgets from `flutter_bloc` look it up through `provider` and do not find a `BlocDependency`. Do not import both packages in the same file.

If the project uses Lean DI without `flutter_lean_di_bloc`, follow how its existing pages provide `Cubit`s and `Bloc`s instead of adding the package.

## Tests

Give each test its own `Deps` with fakes instead of sharing `Deps.global`:

```dart
final deps = Deps()..add(Dependency<ApiClient>.value(FakeApiClient()));
addTearDown(deps.dispose);

await tester.pumpWidget(
  DepsProvider.deps(deps, child: const MaterialApp(home: OrderPage(orderId: '1'))),
);
```
