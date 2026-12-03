# Changelog

## 0.2.0

- The plugin first detects the project's DI mechanism (`references/dependency-injection.md`) and follows it, instead of always prescribing `provider`. It does not migrate a project or add a second DI system without the user's decision.
- New `references/lean-di.md` for projects on [Lean DI](https://github.com/leancodepl/lean_di): `Deps.global` with `DepsProvider.global`, page-scoped `DepsProvider`, `Dependency`, `ChangeNotifierDependency`, `Module`, `cacheKey`, `DepsProvider.shared`, reading with `context.get`/`watch`/`select`, tests with a separate `Deps`, and `BlocDependency` with the `flutter_lean_di_bloc` widgets when the project uses that package.
- The `provider` rules moved unchanged to `references/provider.md` and apply to projects that use `provider` for DI.

## 0.1.0

- Initial `flutter-di` plugin in the public marketplace.
