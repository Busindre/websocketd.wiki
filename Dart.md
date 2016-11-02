The websocketd works by writing to stdin and reading from stdout.

Here's a simple `echo.dart` program that reads `stdio` lines and writes a basic response.

```dart
import 'dart:io';
import 'dart:convert';

main() {
  stdin
      .transform(SYSTEM_ENCODING.decoder)
      .transform(new LineSplitter())
      .listen((data) => print('You sent me : $data'));
}
```

You can use it with:

```
websocketd dart echo.dart
```