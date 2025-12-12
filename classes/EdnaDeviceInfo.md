# EdnaDeviceInfo

Класс, описывающий информацию об устройстве.

## Поля

`String?` **deviceAddress** Адрес устройства.

`String?` **deviceUID** - Уникальный идентификатор устройства.

`String?` **deviceName** - Имя устройства.

`String?` **systemName** - Название операционной системы устройства.

`String?` **appPackage** - Название пакета приложения.

`String?` **locale** - Локаль устройства.

`String?` **timezone** - Часовой пояс устройства.

`bool?` **notificationAlertAllowed** - Разрешено ли отображение уведомлений.

([`EdnaDeviceInfoIOS`](#ednadeviceinfoios)) **ios** - Специфичные данные для устройств на платформе iOS.

---

# EdnaDeviceInfoIOS

Класс, описывающий специфичные настройки уведомлений для iOS.

## Поля

`bool?` **notificationDelayedViewEnabled** - Разрешено ли отложенное отображение уведомлений.

`bool?` **timeSensitiveNotificationAllowed** - Разрешены ли уведомления с отметкой «time-sensitive» (срочные уведомления).

