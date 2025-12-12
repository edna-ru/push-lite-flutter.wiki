## Настройка пушей для iOS

<a href="https://fdd.edna.ru/d/4f5be129a69048a0ba5b/files/?p=%2Fedna-PushService-MobileSDK-iOS-Lite_3.1.1.pdf">Руководство</a> по настройке Android приложения

### Первичная настройка

Выполните пункты 3.1, 3.2, 3.3.3 из руководства по настройке Android приложения

### Добавление зависимостей

В Podfile проекта в секцию target Runner добавьте зависимости Edna EDNAPushNE и EDNAPushLite.

И строки:

```ruby
use_frameworks! :linkage => :static

use_modular_headers!
```

Для корректного подключения зависимостей

Пример:
```ruby
target 'Runner' do
  use_frameworks! :linkage => :static
  use_modular_headers!

  pod 'EDNAPushNE', :podspec => 'https://maven-pub.edna.ru/repository/maven-public/com/edna/ios/push-ne/3.1.0/EDNAPushNE.podspec'
  pod 'EDNAPushLite', :podspec => 'https://maven-pub.edna.ru/repository/maven-public/com/edna/ios/push-lite/3.1.0/EDNAPushLite.podspec'


  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))
  target 'RunnerTests' do
    inherit! :search_paths
  end
end
```

Для notificationService также добавьте зависимость EDNAPushNE:

```ruby
target 'notificationService' do
    use_frameworks! :linkage => :static
    pod 'EDNAPushNE', :podspec => 'https://maven-pub.edna.ru/repository/maven-public/com/edna/ios/push-ne/3.1.0/EDNAPushNE.podspec'
end
```

Чтобы в процессе сборки приложения не создавалась циклическая зависимость между Runner и расширением notificationService, которая приводит к ошибке:

```
Error (Xcode): Cycle inside Runner; building could produce unreliable results.
```

- Откройте ios папку проекта через Xcode
- В Targets -> Runner -> Build Phases прокрутите до секции **Embed Foundation Extensions**
- Отметьте галочку рядом с **Copy only when installing**

![img.png](img.png)

В Targets -> Runner -> Signing & Capabilities Нажмите на **+ Capability** и добавьте **Push Notifications**.

![img_1.png](img_1.png)