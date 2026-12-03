# Changelog

## 0.3.0

- Widgets read translations through the accessor the package already defines: `final s = context.l10n;` for a `BuildContext` extension getter, `final s = l10n(context);` for a top-level helper function. Both `flutter-localization-usage/references/localization.md` (new "Accessing translations" section) and `poe2arb-workflow` say so, instead of always prescribing `l10n(context)`.
- The plugin does not add a second accessor or switch the project's style. A package without an accessor uses the generated class directly (`AppLocalizations.of(context)!`) until the user decides on a helper.

## 0.2.0

- `poe2arb-workflow` and the localization conventions (`flutter-localization-usage/references/localization.md`) use `poe2arb upload` to sync ARB changes to POEditor, replacing `poe2arb seed`, which is now only for setting up a fresh project.
- The workflow pulls with `poe2arb poe` before editing ARBs, previews with `poe2arb upload --dry-run`, requires poe2arb 2.6.0 or newer, and passes `--force` only after the user confirms the listed term deletions.
