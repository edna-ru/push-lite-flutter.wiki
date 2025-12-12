## EdnaPushMessage

Данные сообщения уведомления.

### Поля

`String?` **messageId** – Идентификатор сообщения.

`String?` **title** – Заголовок сообщения.

`String?` **message** – Текст сообщения.

`DateTime?` **sentAt** – Дата отправки сообщения.

[`AndroidEdnaPushMessage`](#androidednapushmessage) **android** – Данные, специфичные для Android.

[`IOSEdnaPushMessage`](#iosednapushmessage) **ios** – Данные, специфичные для iOS.

---

## AndroidEdnaPushMessage

Специфичные для Android данные push-сообщения.

### Поля

`bool?` **secured** – Признак секретного уведомления.

`String?` **serverMessageId** – Идентификатор сообщения на сервере.

`String?` **newMessagesAvailable** – Флаг наличия новых сообщений.

`bool?` **read** – Прочитано ли сообщение.

`String?` **sessionKey** – Ключ сессии.

`Map<String, dynamic>` **pushAttributes** – Дополнительные атрибуты push-сообщения.

---

## IOSEdnaPushMessage

Специфичные для iOS данные push-сообщения.

### Поля

`String?` **complexMessageId** – Полный идентификатор уведомления.

`Map<String, dynamic>?` **userInfo** – Данные о пользователе (`userInfo`).

`int?` **sentAtMillis** – Дата отправки в миллисекундах с начала эпохи Unix.

