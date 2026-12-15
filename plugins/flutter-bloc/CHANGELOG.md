# Changelog

## 0.2.0

- `flutter-context-watch-instead-of-top-builder` reads the cubit in handlers the way the project's DI does it: `context.read` with `provider`, `context.get` with Lean DI, instead of always prescribing `context.read`. It keeps the file's existing imports, so a Lean DI project keeps `watch` and the bloc widgets from `flutter_lean_di` or `flutter_lean_di_bloc`.

## 0.1.0

- Initial `flutter-bloc` plugin in the public marketplace.
