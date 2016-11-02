El servidor websocketd funciona escribiendo a través stdin y leyendo desde stdout.

Aquí hay un simple programa llamado `echo.dart` que lee líneas stdio y escribe una respuesta básica.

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

Usted puede ejecutarlo de la siguiente manera:

```
websocketd dart echo.dart
```