###Подключение Flutter пакета
Добавить зависимость в pubspec.yaml

- Через path
```
dependencies:
  flutter:
    sdk: flutter

  flutter_edna_push_lite:
    path: path-to-plugin
```

- Через git
```
dependencies:
  flutter:
    sdk: flutter

  flutter_edna_push_lite:
    git:
      url: git-url-to-plugin
```

###Использование

```
import 'package:flutter_edna_push_lite/flutter_edna_push_lite.dart';

FlutterEdnaPushLite.instance.<someStream>.listen((event) {
    /// Обработка событий
});
```

###Отладка
- **flutter run**. Для отадки уведомлений на переднем плане и в свернутом виде запустите
  **flutter run --release**. Может понадобиться для отладки в закрытом виде&