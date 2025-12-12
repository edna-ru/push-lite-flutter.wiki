## Обновление нативных библиотек

### Android

В android директории плагина 
`flutter_edna_push_lite/android` откройте файл `build.gradle`.

В блоке `android` обновите `releaseImplementation` и `debugImplementation`.

```groovy
buildscript {
    ...
}

...

allprojects{
    ...
}

...


android {
    
    ...

    dependencies {
        
        ...

        releaseImplementation platform('<version>')
        debugImplementation platform('<version>')

        ...
        
    }
    
    ...
    
}
```

### iOS

В ios директории плагина
`flutter_edna_push_lite/ios` откройте файл `flutter_edna_push_lite.podspec`.

Обновите версии `EDNAPushNE` и `EDNAPushLite`.

```ruby
Pod::Spec.new do |s|

...

s.dependency 'EDNAPushNE', '<version>'
s.dependency 'EDNAPushLite', '<version>'

...

end
```

В директории ios приложения, которое использует flutter PushLite, плагин перейдите в папку `ios` и откройте файл `Podfile`.

Обновите, если необходимо, путь к удаленным зависимостям EDNAPushNE и EDNAPushLite.
```ruby

...

target 'Runner' do
  
  ...

  pod 'EDNAPushNE', :podspec => '<url>/EDNAPushNE.podspec'
  pod 'EDNAPushLite', :podspec => '<url>/EDNAPushLite.podspec'


  ...
  
end

...

target 'notificationService' do
    
    ...
    
    pod 'EDNAPushNE', :podspec => '<url>/EDNAPushNE.podspec'

    ...
end

...
```

