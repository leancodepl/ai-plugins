# Changelog

## 0.3.0

- `analytics-wiring.md` registers and reads `LeanAnalytics` through the project's DI mechanism: `Dependency` in `Deps.global` and `context.get` with Lean DI, `Provider` and `context.read` with `provider`. The examples use Lean DI.
- Button labels in the examples come from the package's translation accessor (`context.l10n` or `l10n(context)`), matching `flutter-localization`.

## 0.2.0

- New `analytics-wiring.md`: the app-level `AnalyticsId` class, tappable widgets that register `TapAnalyticsEvent` through `leancode_analytics_base`, and page views reported by the route. The review and scaffold skills check the project's wiring first.

## 0.1.0

- Initial `flutter-analytics` plugin in the public marketplace.
