## EdnaPushLiteAction

Класс данных взаимодействия с уведомлением.

### Поля

`String?` **id** – Идентификатор сообщения.  
- Android `getMessageId()`  
- iOS: `messageId`

`String?` **title** – Заголовок уведомления.

`String?` **messageId** – Идентификатор push-сообщения, связанного с действием.

[`AndroidEdnaPushLiteAction`](#androidednapushliteaction) **android** – Специфичные для Android данные взаимодействия с уведомлением.

[`IOSEdnaPushLiteAction`](#iosednapushliteaction) **ios** – Специфичные для iOS данные взаимодействия с уведомлением.

---

## AndroidEdnaPushLiteAction

Специфичные для Android данные взаимодействия с уведомлением.

### Поля

`String?` **action** – Действие уведомления (`getAction()`).

`String?` **deepLink** – Глубокая ссылка, связанная с уведомлением.

`String?` **buttonTitle** – Текст кнопки, по которой было открыто уведомление.

`String?` **buttonAction** – Действие кнопки, по которой было открыто уведомление.

[`PushLiteActionType`](#pushliteactiontype) **actionType** – Тип действия (`button`, `deeplink` или `unknown`).

`Map<String, dynamic>` **customParams** – Пользовательские параметры уведомления.

---

## IOSEdnaPushLiteAction

Специфичные для iOS данные взаимодействия с уведомлением.

### Поля

`Map<String, dynamic>` **userInfo** – Словарь с дополнительной информацией (`userInfo`).

---

## PushLiteActionType

Тип действия уведомления.

### Значения

`unknown` – Неизвестный тип действия.

`button` – Действие, связанное с нажатием кнопки.

`deeplink` – Действие, связанное с глубокой ссылкой.

### Методы

`PushLiteActionType.byText(String text)` – Получение типа действия по строковому значению.
