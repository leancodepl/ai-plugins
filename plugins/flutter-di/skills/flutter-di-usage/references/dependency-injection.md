# Dependency Injection

Follow the dependency injection mechanism the project already uses. Detect it before writing or reviewing DI code, then load the matching reference.

## Detect the project's mechanism

1. Read the direct `dependencies` in the package's `pubspec.yaml`:
   - `flutter_lean_di`, `flutter_lean_di_bloc` or `lean_di`: Lean DI. Use `references/lean-di.md`.
   - `provider`: `provider`. Use `references/provider.md`.
2. Confirm it in the code. The app root and existing pages show how dependencies are registered and read:
   - Lean DI: `Deps.global`, `DepsProvider`, `DepsProvider.global`, `Dependency(...)`, `BlocDependency(...)`, `context.get<T>()`.
   - `provider`: `Provider`, `MultiProvider`, `BlocProvider`, a `GlobalProviders` widget, `context.read<T>()`.
3. `flutter_bloc` depends on `provider`, so `provider` in `pubspec.lock` alone does not mean the project uses `provider` for DI. Go by the direct dependencies and by how existing features register their dependencies.
4. If both mechanisms appear, follow the one used by the feature you are changing and by its nearest neighbours. Do not move code from one to the other unless the user asks for that migration.
5. If the project has no DI mechanism yet, ask which one to use. Do not add a DI package, or a second DI system next to the existing one, without the project's decision.

## Shared principles

These hold for both mechanisms:

- Inject dependencies via the feature entrypoint, typically the page widget, and scope them to the widget tree that needs them.
- Create values directly in the registration's factory (`create`) instead of building them elsewhere and passing them in.
- Keep page-scoped dependencies, especially `Cubit`s and `Bloc`s, inside the page that owns them, so they are disposed with it.
- Register app-wide dependencies where the project already registers them, next to the existing ones.
- Asynchronous initialization of global dependencies that is quick and doesn't require error handling should be handled in the main function before `runApp` is called.
