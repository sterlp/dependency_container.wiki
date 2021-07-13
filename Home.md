## Main Goals

- Simplicity of use
- Easy testing support
- No static references

## Setup the context

Most examples assume that a config function is available, which places all services into the container and inits the required infrastructure like:

```dart
/// Build the app config passing SharedPreferences 
/// to be able to mock it later in the test.
Future<AppContainer> buildContext([Future<SharedPreferences>?  pref]) async {
  pref ??= SharedPreferences.getInstance();
  final f = await pref;
  return AppContainer()
      .add(f)
      .add(YourDao(f))
      .addFactory((container) => YourService(container.get<YourDao>()));
}
```