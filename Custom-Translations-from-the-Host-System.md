With the release of 2.0.0 of the Trufi Core, we have a new possibility to integrate custom translations into the Trufi Core.

You will need to pass into the TrufiConfiguration Singleton a customTranslation with your translations that you want. This is currently available for `title`, `tagline`, `description`, `aboutContent`.

If you need more specific overwrites feel free to create an issue [here](https://github.com/trufi-association/trufi-core/issues). 

## Example
```dart
void setupTrotroTranslations(TrufiConfiguration config) {
  config.customTranslations
    ..title = {
      Locale("de"): "Trotro App",
      Locale("en"): "Trotro App",
      Locale("es"): "Trotro App",
      Locale("fr"): "Trotro App",
      Locale("it"): "Trotro App",
      Locale("qu"): "Trotro App",
    };
}
```