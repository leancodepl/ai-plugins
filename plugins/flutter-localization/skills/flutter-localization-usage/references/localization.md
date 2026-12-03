# Localization

All translations are stored in package specific `app_<language_code>.arb` files. `POEditor` with `poe2arb` tools are used to handle them.

- Never hardcode translations explicitly. Always add required translations to all `app_<language_code>.arb` files
- Always use translations in presentation layer (inside `Widgets`). Access translations through the accessor the project already defines, as described in "Accessing translations" below
- Never use translations outside presentation layer. If needed map message models to localized value in presentation layer
- Always run `flutter gen-l10n` if any translation was added
- Always run `poe2arb poe` before editing ARB files so they hold the latest translations from `POEditor`
- Always run `poe2arb upload` if any translation was added, changed, or removed to sync them to `POEditor`. Run `poe2arb upload --dry-run` first and never pass `--force` without the user's confirmation
- Use `poe2arb seed` only to set up a fresh `POEditor` project

## Accessing translations

Projects wrap the generated localizations class (the `output-class` in `l10n.yaml`) in one of two accessors. Use the one the package already has:

- A `BuildContext` extension getter, for example `extension AppLocalizationsX on BuildContext { AppLocalizations get l10n => AppLocalizations.of(this)!; }`. Read translations as `final s = context.l10n;`
- A top-level helper function, for example `AppLocalizations l10n(BuildContext context) => AppLocalizations.of(context)!;`. Read translations as `final s = l10n(context);`

Find it before writing widget code: search the package's `lib/` for a function or getter returning the generated class, or look at how existing widgets read translations. Each package with its own `l10n.yaml` has its own generated class and may have its own accessor; use the one from the package the widget belongs to.

- Do not add a second accessor or switch the project to the other style.
- If the package has no accessor yet, call the generated class directly, as in `AppLocalizations.of(context)!` (without `!` when `l10n.yaml` sets `nullable-getter: false`), and ask before adding a helper.
