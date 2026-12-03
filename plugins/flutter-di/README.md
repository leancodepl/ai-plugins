# flutter-di

LeanCode Flutter dependency injection plugin for Claude Code.

Contains the dependency injection rules. They follow the mechanism the project already uses and do not migrate it:

- `skills/flutter-di-usage/references/dependency-injection.md`: how to detect the project's DI mechanism, and principles shared by both
- `skills/flutter-di-usage/references/lean-di.md`: [Lean DI](https://github.com/leancodepl/lean_di) (`lean_di`, `flutter_lean_di`, `flutter_lean_di_bloc`) conventions
- `skills/flutter-di-usage/references/provider.md`: `provider`-based DI conventions
- `skills/flutter-di-usage/SKILL.md`: entry point for this plugin

## Example usage

- `/flutter-di-usage`: get a short explanation of what this plugin does and which asset to use next

## What this plugin is NOT about

General cubit/bloc logic after dependencies are provided lives in [`flutter-bloc`](../flutter-bloc/).

## Related plugins

- [`flutter-bloc`](../flutter-bloc/): BLoC/Cubit state management after dependencies are provided
