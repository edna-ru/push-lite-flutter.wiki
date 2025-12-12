## FlutterEdnaPushLite

---

Точка входа. Основной класс плагина.

### Поля

`Stream`<EdnaPushLiteAction> ***pushActionStream*** - стрим для получения PushAction

`Stream`<String?> ***deviceAddressStream*** - стрим для получения адреса устройства.

- Android - вызывается при первом запуске приложения и при изменении адреса устройства.
- iOS - вызывается при старте приложения (даже если не первый запуск) и при изменении адреса
  устройства

`Stream`<EdnaPushLiteAction> ***hideByActionStream*** - стрим для получения PushAction
инициировавшего скрытие уведомления

`Stream`<List<int>?> ***messagesWereReadAndroidStream*** - стрим со списком идентификаторов
прочитанных pushсообщений

`Stream<String?>` ***statusChangedAndroidStream*** - стрим изменения push-адреса

`Stream<String?>` ***deviceAddressProblemStream*** - стрим с информацией о проблемах,
препятствующих генерации deviceAddress

`Stream<List<EdnaPushMessage>` ***pushMessagesReceivedStream*** - стрим со списком новых
PushMessage c push сервера.

- Android - список PushMessages из метода onLongPushReceived.
- iOS - список EDNAPushMessage из метода onPushMessagesReceived.

`Stream<EdnaPushMessage>` ***pushReceivedStream*** - стрим с получении нового EdnaPushMessage.

- Android - PushNotification из метода onShortPushReceived.
- iOS - список EDNAPushMessage из метода onPushReceived.

### Методы

***init*** - инициализация плагина

`Future<String?>` ***getDeviceUid*** - получить uid устройства

`Future<String?>` ***getDeviceAddress*** - получить адрес устройства

`Future<String?>` ***getVersion*** - получить версию библиотеки

`Future<EdnaDeviceInfo?>` ***getDeviceInfo*** - получить информацию об устройстве

`Future<void>` ***resetNewMessageCounter*** - сбросить счетчик новых уведомлений

`Future<void>` ***markAsRead*** - отметить уведомления как прочитанные. Получает список id
уведомлений

- Android - список messagesId.
- iOS - список complexMessageId.

`Future<void>` ***notifyMessageUpdateNeededAndroid*** - Только Android. Принудительно загружает
сообщения с сервера.

`Future<void>` ***setLogPrefix*** - Установить произвольный префикс для логов библиотеки
