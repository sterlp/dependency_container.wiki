```dart
Future<void> main() async {
  await SentryFlutter.init(
        (options) {
      options.dsn = 'https://xxxx@yyyyy.ingest.sentry.io/zzzz';
    },
    appRunner: () => runApp(MyApp())
  );
}

const title = 'Your App Name';

class MyApp extends StatelessWidget {

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: title,
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: FutureBuilder<AppContainer>(
        future: buildContext(),
        builder: (context, snapshot) {
          // load the first page or your page router
          if (snapshot.hasData) return MyHomePage(snapshot.requireData, title: title);
          else if (snapshot.hasError) {
            // error screen
            Sentry.captureException(snapshot.error, hint: 'main start');
            return Scaffold(
                appBar: AppBar(title: const Text(title)),
                body: Center(child: Text(snapshot.error.toString()))
            );
          } else {
            // Loading screen
            return Scaffold(
                appBar: AppBar(title: const Text(title)),
                body: const Center(child: CircularProgressIndicator())
            );
          }
        }
      ),
    );
  }
}
```